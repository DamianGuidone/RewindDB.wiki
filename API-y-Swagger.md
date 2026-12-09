# API y Swagger

La API es el corazón del sistema: la GUI, la PWA y cualquier cliente hablan HTTP con ella. Sirve la SPA en `http://localhost:5036/` y expone:

- **Swagger UI**: `http://localhost:5036/swagger` — interactiva, con botón de prueba.
- **OpenAPI 3.1**: `http://localhost:5036/openapi/v1.json` — documento completo y versionado (`v1`).

## Cómo viene documentada (UC-51)

Las **35 operaciones** están presentadas para leerse sin mirar el código:

- **Descripción completa** de cada endpoint: qué hace, sus efectos secundarios (journal, transacción de prueba, escritura en disco) y notas de seguridad.
- **Errores tipados**: `400` (ProblemDetails) donde el handler valida, y `404` donde busca algo que puede no existir (trials vencidos, archivos, carpetas).
- **Parámetros de ruta/query descritos** (`id`, `folder`, `path`, `service`, `name`).
- **Ejemplos de request** en los 19 POST/PUT con body (JSON realista y seguro: SQLite `:memory:`, carpetas de ejemplo), listos para el botón de prueba.
- **DTOs descritos** por tipo y propiedad, **tags con su texto** (Meta, Catalog, Plans, Execution, Impact, AI, Trials, Sources, Scripts) y la **licencia MIT** en el `info`.

## Grupos de endpoints

| Tag | Qué cubre |
| --- | --- |
| **Meta** | `GET /api/health` — estado del servicio y cantidad de proveedores. |
| **Catalog** | Motores (`/api/engines`), probar conexión, journal, perfiles y proyectos, definición vigente de objetos (sólo lectura), plan de ejecución sin ejecutar. |
| **Plans** | `POST /api/plans` — orden, selección y estado de rollback por archivo, sin ejecutar nada. |
| **Execution** | `POST /api/apply` y `POST /api/rollback` — corrida real con journal. |
| **Impact** | `POST /api/preview` (dry-run) y `POST /api/undo`. |
| **AI** | `GET /api/ai/status` y `POST /api/rollback-suggest`. |
| **Trials** | `POST /api/trials` + execute/commit/rollback/heartbeat (transacción reversible con TTL). |
| **Sources** | Orígenes remotos: cambios, materialización y credenciales sólo en memoria. |
| **Scripts** | Archivos locales permitidos: listar, navegar, leer y guardar `.sql` y rollbacks. |

El detalle operación por operación (resumen, descripción y errores) está en la propia UI de Swagger: expandí cualquier endpoint y ahí están su descripción, sus respuestas `400`/`404` y el ejemplo de request.

## Contrato y seguridad

- **Sin secretos en el body**: ningún DTO lleva contraseña. Las credenciales de base se resuelven en el servidor desde variables de entorno; los tokens de orígenes pegados desde la GUI viven sólo en la memoria del proceso.
- Las rutas de archivos se validan contra las **raíces permitidas** (`AllowedRoots`); fuera de raíz responden `400`. Ver [[Seguridad]].
- Cultura de mensajes: la GUI/CLI negocia `es-AR`/`en` y la API responde en la cultura pedida.

## Tipos para clientes

Los tipos TypeScript de la SPA se **generan desde este mismo documento** (`openapi/v1.json` → `schema.d.ts`), así que Swagger y la GUI nunca pueden divergir en contrato: si un endpoint cambia, el documento —y la UI— se actualizan en el mismo cambio.
