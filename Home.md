# Vialtros

![Logotipo de Vialtros](https://raw.githubusercontent.com/Vialtros-ORG/Vialtros/Develop/docs/assets/vialtros-logo.svg)

> Gestión de rutas y seguimiento GPS en tiempo real.

Vialtros conecta una interfaz React con un backend Django que ofrece API REST y WebSockets. En el entorno local, Docker Compose inicia el frontend, backend y PostgreSQL.

[Repositorio](https://github.com/Vialtros-ORG/Vialtros) · [GitHub Project](https://github.com/orgs/Vialtros-ORG/projects/1/views/1) · [Trello](https://trello.com/b/Uu3eBPav/vialtros)

## Explora el proyecto

- [Arquitectura del sistema](https://github.com/Vialtros-ORG/Vialtros/wiki/docs-arquitectura.md)
- [Ejecución local con Docker Compose](https://github.com/Vialtros-ORG/Vialtros/wiki/Entorno-local-con-Docker-Compose)
- [Entrega 1 y guía de demo](https://github.com/Vialtros-ORG/Vialtros/wiki/Entrega-1)
- [Tableros y seguimiento del equipo](https://github.com/Vialtros-ORG/Vialtros/wiki/Tableros-y-Seguimiento)
- [Documentación técnica de referencia](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/README.md)

## Arquitectura en una vista

```mermaid
flowchart LR
    Browser[ Navegador ] -->|Carga la interfaz| Frontend[ React SPA · puerto 3000 ]
    Browser -->|HTTP · API REST| Backend[ Django · Daphne · puerto 8000 ]
    Browser <-->|WebSocket · tracking| Backend
    Backend -->|red Compose · db:5432| Database[(PostgreSQL 16)]
    Database --- Volume[(postgres_data)]
```

## Código y documentación

- `backend/`: API, reglas de negocio y WebSockets.
- `frontend/`: interfaz React, páginas y servicios cliente.
- `docker-compose.yml`: entorno local con frontend, backend y base de datos.
- `docs/`: documentación técnica mantenida junto con el código.

La Wiki ofrece una vista general y material para la presentación. El [README](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/README.md) y los documentos en `docs/` son la referencia para instalar, configurar y mantener el proyecto.

<!-- Añadir aquí una captura del dashboard con datos ficticios cuando esté disponible. -->