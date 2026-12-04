# Arquitectura de CampusStudy

Este documento explica cómo está construido CampusStudy y cómo se despliega en Azure. Está pensado para que un compañero nuevo entienda el sistema en 10 minutos.

- [1. Visión general](#1-visión-general)
- [2. Componentes](#2-componentes)
- [3. Diagrama de despliegue en Azure](#3-diagrama-de-despliegue-en-azure)
- [4. Cómo viaja una petición](#4-cómo-viaja-una-petición)
- [5. Datos: una base de datos por servicio](#5-datos-una-base-de-datos-por-servicio)
- [6. Seguridad](#6-seguridad)
- [7. Recursos de Azure](#7-recursos-de-azure)
- [8. Construcción y despliegue](#8-construcción-y-despliegue)
- [9. Operación: logs y accesos](#9-operación-logs-y-accesos)
- [10. Costos y apagado](#10-costos-y-apagado)
- [11. Decisiones y limitaciones](#11-decisiones-y-limitaciones)
- [12. Mejoras previstas](#12-mejoras-previstas)

## 1. Visión general

CampusStudy sigue una arquitectura de **microservicios** detrás de un **API gateway**:

- Seis servicios de negocio (usuarios y autenticación, materias, grupos, tareas, notificaciones, estadísticas), cada uno en su propio lenguaje y con **su propia base de datos**.
- Un **gateway** (FastAPI) que es el único punto de entrada de la API: `https://<gateway>/api/v1/...`.
- Un **frontend** (Next.js) que consume el gateway.
- Un **secreto JWT compartido**: `users-auth` firma los tokens y todos los demás los validan.

La razón de usar varios lenguajes es académica (Sistemas Distribuidos): cada equipo implementó un servicio con la tecnología que prefirió, y el contrato entre ellos es HTTP + JSON + JWT.

## 2. Componentes

| Servicio | Tecnología | Puerto local | Puerto en Azure | Base de datos |
|---|---|---|---|---|
| `frontend` | Next.js | 3000 | 3000 | — |
| `api-gateway` | FastAPI | 8000 | 8000 | — |
| `users-auth-service` | Spring Boot | 8081 | 8081 | PostgreSQL `auth_db` |
| `materias-service` | ASP.NET Core | 8006 | 8080 | Azure SQL `MateriasDb` |
| `grupos-service` | Spring Boot | 8082 | 8082 | PostgreSQL `grupos_db` |
| `tareas-service` | ASP.NET Core (.NET 8) | 8001 | 8080 | PostgreSQL `tareas_db` |
| `notificaciones-service` | NestJS | 3000 | 3000 | MongoDB `notificaciones_db` |
| `estadisticas-service` | Python | 8003 | 8003 | PostgreSQL `estadisticas_db` |

> Los puertos locales son los del `docker-compose.yml`. En Azure, cada contenedor escucha en el puerto que expone su imagen (los servicios .NET usan 8080).

### Rutas que expone el gateway

| Ruta | Servicio destino |
|---|---|
| `/api/v1/auth/registro`, `/login`, `/validate` | users-auth |
| `/api/v1/usuarios/buscar`, `/me`, `/{id}` | users-auth |
| `/api/v1/materias` | materias |
| `/api/v1/grupos` | grupos |
| `/api/v1/tareas` | tareas |
| `/api/v1/notificaciones/me` | notificaciones |
| `/api/v1/estadisticas/me`, `/materia/{id}`, `/grupo/{id}` | estadísticas |
| `/health` | el propio gateway |

## 3. Diagrama de despliegue en Azure

![Arquitectura de CampusStudy en Azure](img/arquitectura-azure.png)

La misma arquitectura, como diagrama editable en texto (se dibuja solo en GitHub):

```mermaid
flowchart TB
    U([Estudiantes y profesor<br/>navegador o Postman])

    subgraph SUB[Suscripción Azure for Students]
      subgraph RG[Grupo de recursos rg-campusstudy]

        subgraph MX[Región México Central]
          subgraph CAE[Container Apps Environment]
            subgraph ESC[Grupo de autoescalado · diseño previsto, aún sin configurar]
              FE[frontend]
              GW[api-gateway]
              AUTH[users-auth]
              MAT[materias]
              GRU[grupos]
              TAR[tareas]
              EST[estadisticas]
              NOT[notificaciones]
            end
          end
          ACR[(Container Registry)]
          MI[Identidad administrada<br/>rol AcrPull]
          PG1[(PostgreSQL<br/>auth_db)]
          PG2[(PostgreSQL<br/>grupos_db)]
          PG3[(PostgreSQL<br/>tareas_db)]
          PG4[(PostgreSQL<br/>estadisticas_db)]
          SQL[(Azure SQL<br/>MateriasDb)]
        end

        subgraph CA[Región Canadá Central]
          MONGO[(DocumentDB<br/>notificaciones_db)]
        end

      end
    end

    GL[GitLab CI<br/>construye las imágenes] -.->|az acr import| ACR
    TF[Terraform<br/>crea la infraestructura] -.->|terraform apply| RG
    MI -->|AcrPull| ACR

    U -->|HTTPS| FE
    U -->|HTTPS /api/v1| GW
    FE --> GW
    GW --> AUTH & MAT & GRU & TAR & EST & NOT
    AUTH --> PG1
    GRU --> PG2
    TAR --> PG3
    EST --> PG4
    MAT --> SQL
    NOT -->|TLS entre regiones| MONGO
```

**Nota sobre PostgreSQL:** en el diagrama cada servicio tiene su base de datos para mostrar el aislamiento lógico. Físicamente, las cuatro bases PostgreSQL (`auth_db`, `grupos_db`, `tareas_db`, `estadisticas_db`) están en **un único servidor PostgreSQL Flexible Server**, que reduce el costo. Cada servicio solo conoce el nombre de su base.

## 4. Cómo viaja una petición

Ejemplo: un estudiante crea una tarea desde el frontend.

```mermaid
sequenceDiagram
    autonumber
    actor E as Estudiante
    participant GW as api-gateway
    participant T as tareas-service
    participant M as materias-service
    participant G as grupos-service
    participant DB as PostgreSQL tareas_db
    participant N as notificaciones-service
    participant S as estadisticas-service

    E->>GW: POST /api/v1/tareas (Bearer JWT)
    GW->>GW: Valida el JWT
    GW->>T: Reenvía la petición con el token
    T->>T: Valida el JWT (mismo secreto)
    T->>M: Comprueba la materia (con el token del usuario)
    opt La tarea es de un grupo
        T->>G: Comprueba el grupo (con el token del usuario)
    end
    T->>DB: Guarda la tarea
    T-->>GW: 201 Created
    GW-->>E: 201 Created
    T-)N: Evento: tarea creada (tiempos cortos, no bloquea)
    T-)S: Evento: tarea creada (tiempos cortos, no bloquea)
```

Detalles de diseño que se ven en el diagrama:

- **El dueño sale del token**, nunca del cuerpo de la petición: nadie puede crear tareas a nombre de otro usuario.
- **Token relay:** `tareas` reenvía el token del usuario a `materias` y `grupos` para validar que la materia o el grupo existen y le pertenecen.
- **Los avisos no frenan al usuario:** las llamadas a notificaciones y estadísticas tienen reintentos y *timeouts* cortos (Polly). Si fallan, la tarea ya quedó creada.
- **Consistencia eventual:** hoy los eventos viajan por HTTP; la idea es cambiarlos a una cola (RabbitMQ). Por eso las pruebas E2E esperan con reintentos a que el aviso aparezca.

## 5. Datos: una base de datos por servicio

| Servicio | Motor | Base de datos | Dónde |
|---|---|---|---|
| users-auth | PostgreSQL 16 | `auth_db` | México Central |
| grupos | PostgreSQL 16 | `grupos_db` | México Central |
| tareas | PostgreSQL 16 | `tareas_db` | México Central |
| estadisticas | PostgreSQL 16 | `estadisticas_db` | México Central |
| materias | Azure SQL (SQL Server) | `MateriasDb` | México Central |
| notificaciones | Azure DocumentDB (compatible con MongoDB) | `notificaciones_db` | Canadá Central |

Reglas:

- **Sin claves foráneas entre servicios.** Por ejemplo, una tarea guarda `materia_id` y `grupo_id` como números, pero la base de tareas no sabe qué contiene la de materias. La integridad se comprueba por API.
- **Migraciones al arrancar:** `tareas` aplica sus migraciones de Entity Framework al iniciar.
- **Acceso desde Azure:** los servicios entran a PostgreSQL por la regla "permitir servicios de Azure". No se debe desactivar, porque Container Apps en modo Express no tiene IP de salida fija.

## 6. Seguridad

### Autenticación de usuarios (JWT)

- `users-auth` emite tokens **HS256** con un secreto compartido (`JWT_SECRET`).
- El gateway y cada servicio validan firma y expiración. No validan emisor ni audiencia, porque `users-auth` no los incluye.
- El secreto es de **al menos 32 caracteres**, vive como secreto de Container Apps y **nunca** se escribe en el repositorio.
- Los servicios de negocio tienen ingreso externo en Azure, pero **todas sus rutas exigen token**. Solo `/health` es público.

### Acceso al portal de Azure (RBAC)

Los compañeros acceden con su cuenta institucional. Los permisos se dan por alcance:

| Rol | Alcance | Qué permite |
|---|---|---|
| **Lector** (Reader) | Grupo de recursos `rg-campusstudy` | Ver los recursos y su estado, sin cambiar nada. |
| **Container Apps Operator** | La app de su equipo | Ver los logs de su servicio y operarlo. No sirve para las apps de otros equipos. |
| **Propietario** | Todo | Solo el responsable de la infraestructura. |

**Por qué hacen falta los dos roles:** Lector no permite ver el flujo de registro (*log stream*). Container Apps Operator sí (su descripción incluye leer, `logstream` y `exec`). Sin Lector en el grupo de recursos, además, no podrían navegar por el portal hasta su aplicación.

> Los accesos son permanentes por simplicidad del curso. Al terminar se retiran.

### Secretos

- Contraseñas de bases de datos y `JWT_SECRET` se pasan como **variables secretas** de Container Apps, definidas desde Terraform con variables sensibles.
- El archivo `.env` local y el estado de Terraform (`*.tfstate`) **no se versionan**: deben estar en `.gitignore`, porque el estado contiene valores sensibles en texto plano.
- Si una credencial se llega a subir a Git por error, **se rota**: borrarla del archivo no basta, el historial la conserva.

## 7. Recursos de Azure

| Recurso | Tipo | Región | Notas |
|---|---|---|---|
| `rg-campusstudy` | Grupo de recursos | México Central | Contiene todo lo demás. |
| `cae-campusstudy` | Container Apps Environment | México Central | Aloja las 8 apps. |
| 8 apps | Container Apps | México Central | `frontend`, `api-gateway` y seis servicios. |
| Container Registry | ACR (Basic) | México Central | Guarda las imágenes de los 8 servicios. |
| Identidad administrada | Managed Identity | México Central | Rol `AcrPull` sobre el registro: descarga imágenes sin contraseñas. |
| Servidor PostgreSQL | Flexible Server (Burstable B1ms, v16) | México Central | Aloja 4 bases de datos. Zona de disponibilidad 2. |
| Servidor SQL | Azure SQL Database | México Central | Base `MateriasDb`. |
| Clúster DocumentDB | Azure DocumentDB | Canadá Central | Base `notificaciones_db`, nivel gratuito. |
| Log Analytics | Workspace | México Central | Creado con el entorno; en modo Express no recibe los logs de las apps. |
| Presupuesto | Alerta de costos | — | Aviso por correo al acercarse al límite. |

## 8. Construcción y despliegue

```mermaid
flowchart LR
    DEV[Código en Git] --> CI[GitLab CI<br/>build · imagen · prueba de humo · latest]
    CI --> GLR[(Registry de GitLab)]
    GLR -->|az acr import| ACR[(Azure Container Registry)]
    ACR --> CAE[Container Apps]
    TF[Terraform] -->|crea y configura| CAE
```

1. **GitLab CI** construye cada servicio, lo publica con la etiqueta del commit (`$CI_COMMIT_SHORT_SHA`), levanta un contenedor de **prueba de humo** (comprueba `/health`) y recién entonces promueve la etiqueta `latest`.
2. Las imágenes se copian al **Azure Container Registry** con `az acr import`. Este paso es **manual** por ahora.
3. **Terraform** define las 8 apps con un módulo reutilizable (`container_app`): imagen, puerto, variables de entorno y secretos. Ignora cambios que Azure modifica por su cuenta (perfil de carga, pesos de tráfico, intervalos de escalado).
4. Cada despliegue de Terraform usa `terraform apply`, con las credenciales cargadas desde un archivo local (`entorno.sh`) que no se versiona.

## 9. Operación: logs y accesos

**Ver logs desde el portal** (con el rol Container Apps Operator): abrir la app → **Supervisión → Secuencia de registro** → categoría **Aplicación** (lo que imprime el código) o **Sistema** (eventos de Azure, como reinicios).

**Ver logs desde la CLI:**

```bash
az containerapp logs show -n <app> -g rg-campusstudy --type console --tail 100
```

**Comprobar que una app está viva:**

```bash
curl https://<gateway>/health
```

> En modo Express, la tabla `ContainerAppConsoleLogs` de Log Analytics no se llena. Por eso los logs se leen con la secuencia de registro o la CLI.

## 10. Costos y apagado

El proyecto corre con **Azure for Students**, con crédito limitado. Para no gastarlo cuando nadie lo usa:

- **Alerta de presupuesto** configurada con aviso por correo.
- **Pausar sin destruir:** escalar a cero las apps y detener el servidor PostgreSQL entre sesiones.
- **Apagar todo:** `terraform destroy` borra los recursos del grupo. Antes, exportar lo que se quiera conservar (los datos de las bases no se recuperan).

## 11. Decisiones y limitaciones

| Decisión o limitación | Razón y consecuencia |
|---|---|
| **Container Apps Express** | Despliegue más simple y barato para un proyecto académico. No ofrece red interna ni descubrimiento de servicios. |
| **Los servicios se llaman por su URL pública** | Express no tiene red interna. Por eso los servicios de negocio tienen ingreso externo; la protección es el JWT en todas sus rutas. |
| **Mongo en otra región** | El clúster de DocumentDB está en Canadá Central, mientras el resto está en México Central, así que `notificaciones` cruza regiones por TLS. Añade latencia y es otra región que vigilar en costos y cumplimiento. |
| **Un solo servidor PostgreSQL** | Una instancia es suficiente y más barata que cuatro. El aislamiento es por base de datos, no por servidor. |
| **Una identidad administrada para el registro** | Los servicios descargan imágenes sin guardar contraseñas del registro. |
| **Imágenes importadas a mano** | El flujo de entrega continua hacia Azure no está automatizado todavía. |
| **Terraform con estado local** | Suficiente para una sola persona; impide trabajar en equipo y debería pasar a un estado remoto. |

## 12. Mejoras previstas

Lo que haría falta para llevar esto a un entorno empresarial:

- **Red virtual con subredes y *private endpoints*** para las bases de datos, de modo que no tengan IP pública.
- **Azure Front Door o Application Gateway con WAF** delante del frontend y del gateway.
- **Key Vault** para los secretos, con identidad administrada.
- **Zonas de disponibilidad y alta disponibilidad** en PostgreSQL y réplicas mínimas mayores a uno.
- **Entrega continua automática**: un job de GitLab que importe la imagen con etiqueta única y actualice la app (`az containerapp update --image`).
- **Autoescalado configurado** (reglas por peticiones HTTP o CPU) en cada servicio.
- **Alertas** de reinicios y errores 5xx, con el correo del equipo.
- **Estado remoto de Terraform** con bloqueo.
- **Mensajería (RabbitMQ o Service Bus)** para los eventos entre tareas, notificaciones y estadísticas.
- **Usuarios de solo lectura** en las bases de datos para consultas del equipo, en lugar del administrador.
