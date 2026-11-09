# Arquitectura de Vialtros

Vista simplificada del entorno local: el navegador usa el frontend; este consume la API HTTP y el canal de seguimiento del backend; PostgreSQL conserva los datos.

~~~mermaid
flowchart LR
  U[Usuario en navegador] --> F[Frontend React :3000]
  F -->|HTTP REST| B[Backend Django :8000]
  F <-->|WebSocket| B
  B -->|SQL| D[(PostgreSQL :5432)]
  D --- V[(Volumen persistente)]
~~~

Para componentes, responsabilidades, seguridad y decisiones técnicas, consulta la [arquitectura detallada](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/arquitectura.md).