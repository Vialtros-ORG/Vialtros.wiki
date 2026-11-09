# Entorno local con Docker Compose

## Requisitos

Git y Docker Desktop (Windows/macOS) o Docker Engine con Compose v2 (Linux). Copia el archivo de ejemplo y sustituye los secretos locales antes de iniciar.

~~~powershell
Copy-Item .env.example .env
docker compose config --quiet
docker compose up --build -d
docker compose ps
~~~

Servicios: frontend en http://localhost:3000, backend en http://localhost:8000 y PostgreSQL en el puerto 5432. Detén los contenedores con docker compose down; el volumen de base de datos se conserva.

Consulta las fuentes para requisitos y solución de problemas: [guía Docker Compose](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/docker-compose.md), [variables de entorno](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/variables-entorno.md) y [README](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/README.md).