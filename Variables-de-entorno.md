# Variables de entorno

Las variables cambian según los servicios y el entorno. Usa la plantilla versionada como referencia y guarda los secretos únicamente en el entorno local o en el gestor de secretos correspondiente.

- [Guía y listado de variables](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/docs/variables-entorno.md)
- [Plantilla .env.example](https://github.com/Vialtros-ORG/Vialtros/blob/Develop/.env.example)

No publiques valores reales de contraseñas, claves Django, tokens ni credenciales. En React, las variables compiladas con prefijo REACT_APP_ se exponen al navegador y no son secretas.