# Entrega 1 — Documentación técnica completa

**Proyecto:** Vialtros · Desarrollo de Software II  
**Alcance:** aplicación, arquitectura, base de datos, despliegue, contenedores, código de entrega y organización de trabajo.  
**Repositorio:** [Vialtros](https://github.com/Vialtros-ORG/Vialtros) · **Rama de integración:** [Develop](https://github.com/Vialtros-ORG/Vialtros/tree/Develop) · **Tablero:** [GitHub Projects](https://github.com/orgs/Vialtros-ORG/projects/1) · [Trello](https://trello.com/b/Uu3eBPav/vialtros)

Este documento describe el código de Develop revisado para Entrega 1. Los diagramas se mantienen en Mermaid. Los valores de secretos son ejemplos; el archivo .env real no se publica.

## 1. Alcance E1–E9

| Entregable | Evidencia documentada |
|---|---|
| **E1. Repositorio** | Código organizado en frontend/, backend/, docs/ y .github/; rama de integración Develop. |
| **E2. Dockerfile** | frontend/Dockerfile y backend/Dockerfile, transcritos completos en esta página. |
| **E3. docker-compose.yml** | Servicios frontend, backend y db; red bridge y volumen persistente. |
| **E4. Variables de entorno** | Plantilla raíz .env.example; los secretos reales permanecen privados. |
| **E5. Aplicación funcional** | React, Django/Daphne y PostgreSQL ejecutables por Compose; comprobaciones reproducibles en sección 9. |
| **E6. Evidencias** | Capturas de docker compose ps, interfaz, Django Admin, API y tablero tomadas durante la ejecución a entregar. |
| **E7. Documentación técnica** | Arquitectura, casos de uso, modelo de datos, despliegue, operación y códigos de contenedores en este documento. |
| **E8. Tablero** | [GitHub Projects](https://github.com/orgs/Vialtros-ORG/projects/1) y [Trello](https://trello.com/b/Uu3eBPav/vialtros); consultar el estado actual en vivo. |
| **E9. Presentación** | Demostración de arranque, flujo por rol, actualización de ruta, arquitectura y límites conocidos. |

## 2. Aplicación y arquitectura

Vialtros organiza rutas escolares o compartidas. El administrador administra usuarios, conductores, pasajeros y asignaciones; el conductor consulta sus rutas y registra posiciones o estados; el pasajero consulta su ruta y actividad autorizadas. Una simulación de movimiento no equivale a una lectura GPS física.

### 2.1 Componentes y comunicación

~~~mermaid
flowchart LR
  U[Usuario] --> B[Navegador]
  B -->|descarga SPA| FE[React :3000]
  B -->|HTTP REST JSON y JWT /api| BE[Django REST + Daphne ASGI :8000]
  B <-->|WebSocket /ws con JWT en subprotocolo| BE
  BE -->|ORM y SQL por db:5432| DB[(PostgreSQL 16)]
  DB --- V[(Volumen postgres_data)]
  BE -->|eventos Channels| CH[Channel layer]
  FE -.->|mapas/rutas con claves opcionales| MAP[Google Maps / Routes · Mapbox opcional]
~~~

El navegador llega al backend por el puerto publicado del host, normalmente localhost:8000. Django llega a la base usando el DNS interno db:5432 en la red Compose; el navegador no puede usar el nombre db. REST intercambia JSON. WebSocket mantiene una conexión para eventos. Sin REDIS_URL, Channels usa la capa en memoria local, adecuada para una instancia; una instalación con varias instancias necesita una capa compartida (Redis no está en este Compose).

### 2.2 Secuencia de autenticación y seguimiento

~~~mermaid
sequenceDiagram
  actor Usuario
  participant UI as React en navegador
  participant API as Django REST / Daphne
  participant DB as PostgreSQL
  participant WS as Django Channels
  Usuario->>UI: Ingresa credenciales
  UI->>API: POST /api/token/
  API->>DB: Valida credenciales y rol
  DB-->>API: Usuario
  API-->>UI: Access y refresh JWT
  UI->>API: GET /api/routes/ con Bearer token
  API->>DB: Consulta recursos del rol
  DB-->>API: Rutas autorizadas
  API-->>UI: Respuesta JSON
  UI->>WS: /ws/tracking/{route_id}/ con subprotocolo JWT
  WS->>DB: Comprueba usuario activo y acceso a ruta
  WS-->>UI: Acepta y emite eventos del grupo
  Usuario->>UI: Conductor registra posición o estado
  UI->>API: POST /api/tracking/ingest/ o actualización de estado
  API->>DB: Persiste cambio autorizado
  API->>WS: Publica evento Channels
  WS-->>UI: Difunde actualización a suscriptores autorizados
~~~

La ingesta de posiciones llega por REST; el WebSocket de tracking es de solo lectura y rechaza mensajes del cliente. Para autenticarse el frontend envía los subprotocolos vialtros y vialtros.jwt.&lt;access-token&gt;, sin poner el JWT en la URL. El backend valida acceso a la ruta: admin a rutas existentes, driver a rutas asignadas y user a rutas de su pasajero. El código se encuentra en backend/tracking/ y backend/users/.

## 3. Diagrama de uso

~~~mermaid
flowchart LR
  Admin[Administrador]
  Driver[Conductor]
  Passenger[Pasajero]
  subgraph App[Vialtros]
    Login([Iniciar sesión])
    Users([Administrar usuarios y perfiles])
    Routes([Crear rutas y asignar personas])
    Monitor([Consultar mapa e historial autorizados])
    DriverRoutes([Consultar rutas asignadas])
    Position([Enviar ubicación por ingesta REST])
    Pickup([Actualizar recogida/parada])
    RouteView([Consultar ruta, conductor y estado])
    Events([Recibir eventos en tiempo real])
  end
  Admin --> Login
  Admin --> Users
  Admin --> Routes
  Admin --> Monitor
  Driver --> Login
  Driver --> DriverRoutes
  Driver --> Position
  Driver --> Pickup
  Driver --> Events
  Passenger --> Login
  Passenger --> RouteView
  Passenger --> Events
  Monitor --> Events
~~~

Los permisos se validan en backend; ocultar una opción visual no sustituye la autorización del API. El rol pasajero se almacena como User.role = 'user' y se vincula a un perfil Passenger.

## 4. Diseño relacional de la base de datos

PostgreSQL se usa en Compose. La fuente del esquema es Django ORM en backend/users/models.py y las migraciones; no existe un SQL manual que sea fuente oficial.

~~~mermaid
erDiagram
  USER ||--o| DRIVER : perfil
  USER ||--o| PASSENGER : perfil
  DRIVER ||--o{ ROUTE : conduce
  ROUTE }o--o{ PASSENGER : asigna
  ROUTE ||--o{ TRACKING : registra
  PASSENGER o|--o{ TRACKING : evento_de
  USER ||--o{ NOTIFICATION : recibe
  ROUTE o|--o{ NOTIFICATION : referencia
  ROUTE ||--o{ ROUTE_RATING : recibe
  USER ||--o{ ROUTE_RATING : conductor_calificado
  USER ||--o{ PASSWORD_RESET_TOKEN : recupera
  USER {
    int id PK
    string username UK
    string email
    string role
    string phone_number
    bool is_active
  }
  DRIVER {
    int id PK
    int user_id FK
    string license_number
  }
  PASSENGER {
    int id PK
    int user_id FK
    string phone
    string pickup_address
    float pickup_lat
    float pickup_lng
  }
  ROUTE {
    int id PK
    string name
    string origin
    string destination
    float origin_lat
    float origin_lng
    float destination_lat
    float destination_lng
    int driver_id FK
    string status
    datetime completed_at
  }
  TRACKING {
    int id PK
    int route_id FK
    int passenger_id FK
    string status
    float latitude
    float longitude
    float speed_kmh
    datetime timestamp
  }
  NOTIFICATION {
    int id PK
    int user_id FK
    int route_id FK
    string type
    string title
    string message
    bool read
    datetime created_at
    json metadata
  }
  ROUTE_RATING {
    int id PK
    int route_id FK
    int driver_id FK
    int stars
    string comment
    datetime created_at
  }
  PASSWORD_RESET_TOKEN {
    int id PK
    int user_id FK
    string token UK
    datetime created_at
    bool used
  }
~~~

**Relaciones:** Driver.user y Passenger.user son uno a uno. Route puede tener cero o un conductor y muchos pasajeros; Passenger se puede asignar a varias rutas. Tracking pertenece a una ruta y puede referirse a pasajero; passenger nulo representa un punto de vehículo. RouteRating.driver apunta al modelo User. Existe unicidad por ruta y conductor. Tracking tiene índices temporales e índice compuesto de ruta y timestamp.

## 5. Diagrama de despliegue

~~~mermaid
flowchart TB
  subgraph Host[Equipo local]
    Browser[Navegador]
    subgraph Docker[Docker Engine / Compose]
      subgraph Net[Red bridge vialtros-network]
        FE[Contenedor vialtros-frontend<br/>React build + serve<br/>3000:3000]
        BE[Contenedor vialtros-backend<br/>Django + Daphne<br/>8000:8000]
        DB[Contenedor vialtros-postgres<br/>PostgreSQL 16<br/>5432:5432]
      end
      Vol[(Volumen postgres_data)]
    end
  end
  Browser -->|localhost:3000| FE
  Browser -->|localhost:8000 API/WS| BE
  BE -->|db:5432| DB
  DB --> Vol
~~~

### 5.1 Imágenes, contenedores y persistencia

| Recurso | Cantidad configurada | Propósito |
|---|---:|---|
| Imágenes de servicios | **3** | frontend y backend se construyen desde Dockerfile; db usa postgres:16-alpine. |
| Contenedores en ejecución | **3** | vialtros-frontend, vialtros-backend y vialtros-postgres, uno por servicio Compose. |
| Dockerfiles | **2** | frontend/Dockerfile y backend/Dockerfile. PostgreSQL usa imagen oficial. |
| Etapas frontend | **2** | build compila React; serve publica el bundle. La etapa build es intermedia, no cuarto contenedor de runtime. |
| Red | **1** | vialtros-network permite comunicación interna por nombre de servicio. |
| Volumen | **1** | postgres_data mantiene datos entre recreaciones del contenedor. |

Son cantidades lógicas declaradas en Compose, no un inventario de imágenes almacenadas en un computador. Las capas de build y caché pueden permanecer después de detener servicios. docker compose down conserva el volumen; docker compose down -v lo elimina junto con los datos.

### 5.2 Código de docker-compose.yml

~~~yaml
services:
  db:
    image: postgres:16-alpine
    container_name: vialtros-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - vialtros-network

  backend:
    build:
      context: ./backend
    container_name: vialtros-backend
    restart: unless-stopped
    environment:
      DB_ENGINE: django.db.backends.postgresql
      DB_NAME: ${POSTGRES_DB}
      DB_USER: ${POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      DB_HOST: db
      DB_PORT: "5432"
      DB_SSLMODE: disable
      DJANGO_SECRET_KEY: ${DJANGO_SECRET_KEY}
      DJANGO_DEBUG: ${DJANGO_DEBUG}
      DJANGO_ALLOWED_HOSTS: ${DJANGO_ALLOWED_HOSTS}
      FRONTEND_URL: ${FRONTEND_URL:-http://localhost:3000}
      CORS_ALLOWED_ORIGINS: ${CORS_ALLOWED_ORIGINS:-http://localhost:3000}
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - vialtros-network

  frontend:
    build:
      context: ./frontend
      args:
        REACT_APP_API_URL: ${REACT_APP_API_URL:-http://localhost:8000/api}
        REACT_APP_WS_URL: ${REACT_APP_WS_URL:-ws://localhost:8000/ws}
        REACT_APP_GOOGLE_MAPS_API_KEY: ${REACT_APP_GOOGLE_MAPS_API_KEY:-}
        REACT_APP_GOOGLE_MAPS_MAP_ID: ${REACT_APP_GOOGLE_MAPS_MAP_ID:-}
        REACT_APP_GOOGLE_ROUTES_API_KEY: ${REACT_APP_GOOGLE_ROUTES_API_KEY:-}
        REACT_APP_MAPBOX_TOKEN: ${REACT_APP_MAPBOX_TOKEN:-}
    container_name: vialtros-frontend
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      - backend
    networks:
      - vialtros-network

volumes:
  postgres_data:

networks:
  vialtros-network:
    driver: bridge
~~~

### 5.3 backend/Dockerfile

~~~dockerfile
FROM python:3.14-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
COPY requirements.lock ./requirements.lock
RUN pip install --no-cache-dir --require-hashes --only-binary=:all: -r requirements.lock \
    && groupadd --system app \
    && useradd --system --gid app --home-dir /app --shell /usr/sbin/nologin app \
    && mkdir -p /app/staticfiles \
    && chown -R app:app /app
COPY --chown=root:root manage.py entrypoint.sh ./
COPY --chown=root:root core ./core
COPY --chown=root:root tracking ./tracking
COPY --chown=root:root users ./users
RUN sed -i 's/\r$//' /app/entrypoint.sh \
    && chmod 0555 /app/entrypoint.sh
USER app
RUN DJANGO_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(64))')" python manage.py collectstatic --noinput
EXPOSE 8000
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["daphne", "-b", "0.0.0.0", "-p", "8000", "core.asgi:application"]
~~~

### 5.4 frontend/Dockerfile

~~~dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG REACT_APP_API_URL=http://localhost:8000/api
ARG REACT_APP_WS_URL=ws://localhost:8000/ws
ARG REACT_APP_GOOGLE_MAPS_API_KEY=
ARG REACT_APP_GOOGLE_MAPS_MAP_ID=
ARG REACT_APP_GOOGLE_ROUTES_API_KEY=
ARG REACT_APP_MAPBOX_TOKEN=
ENV REACT_APP_API_URL=${REACT_APP_API_URL}
ENV REACT_APP_WS_URL=${REACT_APP_WS_URL}
ENV REACT_APP_GOOGLE_MAPS_API_KEY=${REACT_APP_GOOGLE_MAPS_API_KEY}
ENV REACT_APP_GOOGLE_MAPS_MAP_ID=${REACT_APP_GOOGLE_MAPS_MAP_ID}
ENV REACT_APP_GOOGLE_ROUTES_API_KEY=${REACT_APP_GOOGLE_ROUTES_API_KEY}
ENV REACT_APP_MAPBOX_TOKEN=${REACT_APP_MAPBOX_TOKEN}
RUN npm run build
FROM node:20-alpine AS serve
WORKDIR /app
RUN npm install --global serve
COPY --from=build /app/build ./build
EXPOSE 3000
CMD ["serve", "-s", "build", "-l", "3000"]
~~~

### 5.5 backend/entrypoint.sh

~~~sh
#!/bin/sh
set -e
python manage.py migrate --noinput
exec "$@"
~~~

El backend instala versiones con hashes desde requirements.lock, crea un usuario sin privilegios, recopila estáticos en build y ejecuta migraciones antes de Daphne.

## 6. Variables de entorno

Copia la plantilla a .env y reemplaza los valores de secretos. No publiques .env ni uses change_me en un sistema expuesto.

~~~dotenv
POSTGRES_DB=vialtros
POSTGRES_USER=vialtros
POSTGRES_PASSWORD=change_me

DJANGO_SECRET_KEY=change_me
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1,backend
CORS_ALLOWED_ORIGINS=http://localhost:3000
FRONTEND_URL=http://localhost:3000

REACT_APP_API_URL=http://localhost:8000/api
REACT_APP_WS_URL=ws://localhost:8000/ws

REACT_APP_GOOGLE_MAPS_API_KEY=
REACT_APP_GOOGLE_MAPS_MAP_ID=
REACT_APP_GOOGLE_ROUTES_API_KEY=
REACT_APP_MAPBOX_TOKEN=
~~~

Las variables REACT_APP_* forman parte del bundle y son visibles en el navegador; solo deben contener claves cliente restringidas por dominio/API. Un cambio requiere reconstruir frontend. En Compose, Django usa DB_HOST=db; el navegador debe utilizar la URL publicada en el host.

## 7. Organización del equipo

La asignación de roles sigue la distribución indicada por el equipo. Patrick y Estefani tienen los mismos roles y responsabilidades porque realizaron el mismo trabajo. La consulta del tablero público no mostró resultados al filtrar por “Dockerfile” o “docker”; las asignaciones de los Dockerfiles se consignan según la información proporcionada por el equipo.

| Persona | Rol / squad | Responsabilidad en Entrega 1 |
|---|---|---|
| Patrick | Debug · QA · review de Pull Requests · apoyo DevOps · estrategia, tickets y metodología | Integra el squad Debug en dupla con la otra persona; realiza depuración, QA, revisión de PR y apoyo DevOps. Comparte la definición de estrategia, priorización de tickets y metodología. |
| Estefani | Debug · QA · review de Pull Requests · apoyo DevOps · estrategia, tickets y metodología | Integra el squad Debug en dupla con la otra persona; realiza depuración, QA, revisión de PR y apoyo DevOps. Comparte la definición de estrategia, priorización de tickets y metodología. |
| Sofia | Dev | Integra el squad Dev con Luduy y creó el Dockerfile del frontend. |
| Luduy | Dev | Integra el squad Dev con Sofia y creó el Dockerfile del backend. |

**Squads:** Debug = Patrick + Estefani; Dev = Sofia + Luduy. Patrick y Estefani tienen las mismas funciones: ambos integran el squad Debug, realizan depuración, QA, revisión de PR y apoyo DevOps, y comparten la definición de estrategia de trabajo, priorización de tickets y metodología. Sofia y Luduy comparten el rol Dev; la responsabilidad específica de los Dockerfiles se distribuye por servicio: frontend para Sofia y backend para Luduy. Estas funciones son responsabilidades del equipo, no servicios de Docker. Vincular tareas, responsables, estado y evidencia al [tablero del proyecto](https://github.com/orgs/Vialtros-ORG/projects/1).

### 7.1 Metodología de trabajo

El equipo aplicó una metodología híbrida que combina Scrum, Kanban para gestionar los tickets y prácticas DevOps. La combinación permitió organizar el trabajo en iteraciones, mantener visible el avance de cada tarea y automatizar la integración y las verificaciones técnicas.

| Enfoque | Cómo se aplicó | Por qué se combinó |
|---|---|---|
| Scrum | Organización del desarrollo por sprints, con planificación y revisión de los avances. | Da un ritmo de trabajo y objetivos por iteración para entregar funcionalidades de forma incremental. |
| Kanban | Seguimiento visual de tickets por estado en el tablero: backlog, pendiente/listo, en curso, revisión y completado, según las columnas disponibles. | Muestra quién está trabajando en cada tarea, qué sigue y dónde hay bloqueos; facilita priorizar y evitar que el trabajo quede invisible. |
| DevOps | Dockerfiles y Docker Compose para ejecutar frontend, backend y base de datos de forma reproducible; Pull Requests y CI para integrar cambios y validar build, pruebas y configuración. | Acerca desarrollo, integración y operación: permite detectar incompatibilidades antes de integrar, repetir el entorno y entregar cambios con más consistencia. |

Scrum organizó el ciclo de trabajo; Kanban dio visibilidad al flujo diario de tickets; DevOps apoyó la integración continua y la reproducibilidad del sistema contenerizado. No son procesos excluyentes: se complementan para coordinar el equipo y reducir sorpresas al integrar frontend, backend y base de datos.

## 8. Flujo Git, commits y Pull Request

~~~mermaid
flowchart LR
  T[Ticket priorizado] --> B[Rama basada en Develop]
  B --> C[Cambios pequeños y commit descriptivo]
  C --> L[Validación local]
  L --> P[Pull Request a Develop]
  P --> R[Review por otra persona]
  R --> CI[Checks CI y calidad]
  CI -->|aprobado y verde| M[Merge a Develop]
  CI -->|fallo/cambios solicitados| C
  M --> U[Actualizar ticket y evidencias]
~~~

~~~bash
git switch Develop
git pull --ff-only origin Develop
git switch -c task/<ID>-documentacion-entrega-1
# editar y revisar cambios
git status
git diff --check
git diff
git add docs/archivo.md
git commit -m "docs: completa documentación técnica de Entrega 1"
git push -u origin task/<ID>-documentacion-entrega-1
~~~

Usar el identificador real del ticket; no inventarlo. El PR debe apuntar a Develop, incluir tarea/Trello e issue si existe, solicitar revisor y adjuntar evidencia. Los cambios solicitados y fallos de CI se corrigen en la misma rama. Prefijos de commit del proyecto: feat, fix, docs, style, refactor, test y chore.

### Validación automatizada

CI valida build, django check, pruebas y arranque del backend; instala dependencias, Jest y build del frontend; valida Compose e integración; además comprueba whitespace, enlaces locales del README y Markdown modificado. Los resultados se citan desde el run actual del PR; una captura antigua no acredita el estado presente.

## 9. Instalación y operación local

Requisitos: Git, Docker Desktop/Engine, Docker Compose v2 y puertos 3000, 8000 y 5432 disponibles.

~~~powershell
Copy-Item .env.example .env
# Editar .env: cambiar POSTGRES_PASSWORD y DJANGO_SECRET_KEY
docker compose config --quiet
docker compose up --build -d
docker compose ps
docker compose logs --tail=100 frontend backend db
docker compose exec backend python manage.py check
docker compose exec backend python manage.py test
~~~

Frontend: http://localhost:3000 · API: http://localhost:8000/api/ · Django Admin: http://localhost:8000/admin/.

~~~powershell
docker compose exec backend python manage.py createsuperuser
~~~

El usuario creado conserva role=user. Para permisos de administración en Vialtros, cambia role a admin en Django Admin y vuelve a iniciar sesión. is_staff/is_superuser no sustituyen el rol de negocio.

~~~bash
docker compose down
~~~

Este comando conserva postgres_data. docker compose down -v elimina también el volumen y los datos.

## 10. Evidencias de ejecución

| Evidencia | Debe acreditar | Fuente |
|---|---|---|
| Servicios | Tres servicios activos y PostgreSQL healthy | docker compose ps / Docker Desktop. |
| Interfaz | Pantalla funcional correspondiente al rol de prueba | Navegador. |
| Backend | Respuesta del API y acceso a Admin | URLs locales indicadas arriba. |
| Persistencia | Volumen asociado a db | Compose / Docker Desktop. |
| CI | Checks del Pull Request de entrega | PR y run vigente de Actions. |
| Gestión | Tickets, responsables y estados | GitHub Projects/Trello actuales. |

Las capturas se deben tomar en la ejecución que se entrega; aquí no se inventa una cantidad de imágenes ya capturadas ni el estado vivo de servicios. Ocultar datos personales y secretos.

## 11. Límites y decisiones

- El Compose es local; no incluye TLS ni proxy inverso por sí mismo.
- Redis no forma parte del Compose predeterminado; Channels en memoria no coordina varias instancias.
- Mapas y cálculo de rutas dependen de proveedores, claves y conexión.
- Movimiento simulado no es GPS físico.
- .env real, claves privadas y contraseñas se excluyen del repositorio y de capturas.
- Número de tareas/checks puede cambiar; el diagrama documenta composición lógica declarada en Compose.

## 12. Código fuente de referencia

- [Arquitectura](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/arquitectura.md) · [Modelos](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/modelos.md) · [API REST/WebSocket](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/api.md)
- [Docker Compose](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/docker-compose.md) · [Variables](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/variables-entorno.md) · [Contribución/PR](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/CONTRIBUTING.md)
- [GitHub Project](https://github.com/orgs/Vialtros-ORG/projects/1) · [Trello](https://trello.com/b/Uu3eBPav/vialtros)
