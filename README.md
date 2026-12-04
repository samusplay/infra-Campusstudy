# CampusStudy · Infraestructura

Repositorio de infraestructura de **CampusStudy**, una plataforma de microservicios para organizar la vida académica de los estudiantes: materias, grupos de estudio, tareas, notificaciones y estadísticas.

Aquí vive todo lo necesario para levantar el sistema completo:

- **Entorno local** con `docker compose` (8 servicios y sus 6 bases de datos).
- **Documentación de la arquitectura** y de su despliegue en Azure: [`docs/ARQUITECTURA.md`](docs/ARQUITECTURA.md).

```mermaid
flowchart LR
    U([Estudiante]) -->|HTTPS| FE[frontend<br/>Next.js]
    U -->|HTTPS /api/v1| GW[api-gateway<br/>FastAPI]
    FE --> GW
    GW --> AUTH[users-auth<br/>Spring Boot]
    GW --> MAT[materias<br/>.NET]
    GW --> GRU[grupos<br/>Spring Boot]
    GW --> TAR[tareas<br/>.NET]
    GW --> NOT[notificaciones<br/>NestJS]
    GW --> EST[estadisticas<br/>Python]
    AUTH --- D1[(PostgreSQL)]
    MAT --- D2[(SQL Server)]
    GRU --- D3[(PostgreSQL)]
    TAR --- D4[(PostgreSQL)]
    NOT --- D5[(MongoDB)]
    EST --- D6[(PostgreSQL)]
```

Cada microservicio tiene **su propia base de datos** (*database per service*): ningún servicio lee las tablas de otro, solo le habla por su API.

## Servicios

| Servicio | Tecnología | Puerto local | Base de datos |
|---|---|---|---|
| `api-gateway` | FastAPI (Python) | 8000 | — |
| `users-auth` | Spring Boot (Java) | 8081 | PostgreSQL |
| `materias-service` | ASP.NET Core (.NET) | 8006 | SQL Server |
| `grupos-service` | Spring Boot (Java) | 8082 | PostgreSQL |
| `tareas-service` | ASP.NET Core (.NET 8) | 8001 | PostgreSQL |
| `notificaciones-service` | NestJS (Node.js) | 3000 | MongoDB |
| `estadisticas-service` | Python | 8003 | PostgreSQL |
| `frontend` | Next.js (React) | 3000 | — |

El **gateway** es el único punto de entrada de la API (`/api/v1/...`). El token JWT lo firma `users-auth` y lo valida cada servicio con el mismo secreto compartido.

## Levantar el entorno local

### Requisitos

- Docker Desktop (o Docker Engine + Compose v2).
- Los repositorios de cada servicio clonados **como carpetas hermanas** de este repo. El `docker-compose.yml` los busca con estas rutas relativas:

```text
../Users_Auth/users-auth
../MateriasService/MateriasService
../GRUPOS-campusStudy/grupos-service
../TareasService/TareasService
../Notification_Service
../Estadisticas_CampusStudy
../Api-Gateway-CampusStudy/ms-api-integracion
../tests-campusstudy
```

### Pasos

```bash
# 1. Variables de entorno
cp .env.example .env
#    Edita .env: pon un JWT_SECRET propio (mínimo 32 caracteres).

# 2. Levantar todo
docker compose up --build

# 3. Comprobar que el gateway responde
curl http://localhost:8000/health
```

Para parar y borrar los datos locales: `docker compose down -v`.

### Pruebas de extremo a extremo

La suite de [`tests-campusstudy`](https://github.com/samusplay/tests-campusstudy) corre contra el gateway y está detrás de un *profile* para que no arranque siempre:

```bash
docker compose --profile tests run --rm tests
```

### Puertos que se publican en tu máquina

| Contenedor | Puerto en tu PC |
|---|---|
| `postgres-auth` | 5432 |
| `postgres-grupos` | 5433 |
| `postgres-tareas` | 5434 |
| `postgres-estadisticas` | 5435 |
| `sqlserver-materias` | 1433 |
| `mongo-notificaciones` | 27018 (para no chocar con un MongoDB instalado) |

## Variables de entorno

Se definen en `.env` (copia de [`.env.example`](.env.example)). **El archivo `.env` nunca se sube a Git.**

| Variable | Para qué sirve |
|---|---|
| `JWT_SECRET` | Secreto compartido: `users-auth` firma y el resto valida. Mínimo 32 caracteres. |
| `*_DB_NAME`, `*_DB_USER`, `*_DB_PASSWORD` | Base de datos de cada servicio (auth, grupos, tareas, estadisticas, notificaciones). |
| `MATERIAS_DB_PASSWORD` | Contraseña del usuario `sa` de SQL Server. Debe cumplir la política de complejidad de SQL Server. |

## Despliegue en Azure

El mismo sistema corre en Azure con **Azure Container Apps**, **Azure Container Registry**, **PostgreSQL Flexible Server**, **Azure SQL** y **Azure DocumentDB**, creados con **Terraform** (módulo reutilizable `container_app`) y con imágenes construidas por **GitLab CI**.

El detalle (recursos, flujo de una petición, seguridad, accesos por rol, costos y decisiones de diseño) está en [`docs/ARQUITECTURA.md`](docs/ARQUITECTURA.md).

## Estructura del repositorio

```text
.
├── docker-compose.yml     # Entorno local completo
├── .env.example           # Plantilla de variables (sin secretos reales)
├── docs/
│   └── ARQUITECTURA.md    # Arquitectura y despliegue en Azure
└── README.md
```

## Repositorios relacionados

| Repositorio | Contenido |
|---|---|
| [`auth-service-campusStudy`](https://github.com/samusplay/auth-service-campusStudy) | Servicio de autenticación y usuarios |
| [`Tareas-campus`](https://github.com/samusplay/Tareas-campus) | Servicio de tareas |
| [`campusStudy-frontend`](https://github.com/samusplay/campusStudy-frontend) | Aplicación web |
| [`tests-campusstudy`](https://github.com/samusplay/tests-campusstudy) | Pruebas E2E contra el gateway |

## Autor

**Samuel Esteban Rodríguez** · [@samusplay](https://github.com/samusplay) · Proyecto de Sistemas Distribuidos, UNIMINUTO.
