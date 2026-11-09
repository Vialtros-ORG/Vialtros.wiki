# Modelos de datos — Vialtros

El dominio reúne usuarios y roles de conductor/pasajero, rutas y registros de seguimiento. Notificaciones y valoraciones complementan el flujo. Este resumen es conceptual; nombres de campos, restricciones y relaciones exactas están en el modelo versionado.

~~~mermaid
erDiagram
  USER ||--o| DRIVER : tiene_rol
  USER ||--o| PASSENGER : tiene_rol
  DRIVER ||--o{ ROUTE : opera
  ROUTE ||--o{ TRACKING : registra
  ROUTE ||--o{ NOTIFICATION : genera
  ROUTE ||--o{ ROUTE_RATING : recibe
  PASSENGER ||--o{ ROUTE_RATING : realiza
~~~

[Consultar modelos de datos y relaciones completos](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/modelos.md)