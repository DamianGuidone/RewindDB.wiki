# Problemas frecuentes

## GUI

| Síntoma | Solución |
| --- | --- |
| `Ruta fuera de raíces permitidas` | Configurá `RewindDB__AllowedRoots__0` (o la carpeta `__n`) o usá una carpeta dentro de las raíces mostradas en *Archivos locales*. |
| *Usar selección* deshabilitado | Esperar a que termine el listado y marcar al menos un script. |
| *Cargar archivos* deshabilitado | Falta la carpeta de scripts: elegila en *Archivos locales* o cargá un proyecto guardado (diálogo *Gestionar conexiones…*). |
| El editor muestra el archivo original tras editar | Guardar con `Ctrl+S` antes de aplicar (la aplicación ejecuta el archivo en disco). |
| La prueba desaparece | Expiró por inactividad (TTL) y el servidor la revirtió: volver a probar. Refrescá con una corrida nueva en vez de reintentar la vieja (recibirás 404 «prueba no encontrada»). |
| Idioma/tema no cambia | La preferencia se guarda en `localStorage` del navegador; si el navegador bloquea el almacenamiento (modo privado), vuelve al defecto al recargar. |
| Monaco no resalta SQL del motor | Elegir un motor válido en *Conexión* (el resaltado usa las palabras clave del motor activo). |
| La app se ve vieja tras actualizar | La PWA sirve desde cache: recargá la página (la navegación es network-first y se actualiza sola en la próxima visita). |
| Un panel no aparece | Abrilo desde la barra de actividad, la barra de tareas o el menú **Ver**: un panel oculto vuelve exactamente como estaba. Si el layout quedó raro, *Restablecer layout* en **Ver** lo devuelve a los valores por defecto. |

## Conexión y ejecución

| Síntoma | Solución |
| --- | --- |
| «Motor inválido» / `providerId` desconocido | Consultá `rewind providers` o `GET /api/engines`: usá un `id` exacto de la lista. |
| Falla la autenticación con usuario | La contraseña **nunca** va en el body: definila en `REWINDDB_DB_PASSWORD` del entorno del proceso de la API (y el usuario con `REWINDDB_DB_USER` o en la conexión). |
| Un script no se puede deshacer | No tiene `*_VOLVER.sql`: generálo desde la BD en el panel **Trabajo** (columna Rollback → *Generar*), revisalo y guardá el borrador antes de aplicar. |
| El plan «omite» scripts al reaplicar | Están en el `rewinddb_journal`: ya fueron aplicados. Para reaplicar, primero `undo` de ese script. |
| `404` al deshacer | La clave del journal no coincide con ningún script de la carpeta: revisá la ruta relativa exacta del panel Trabajo. |
| Vista previa/aplicación contra otra base | Revisá el resumen *motor · base* de la barra de estado y el perfil activo en *Conexión* antes de confirmar. |

## API y CLI

| Síntoma | Solución |
| --- | --- |
| La GUI abre pero todo falla (red) | La API no está corriendo: `dotnet run --project src/RewindDB.Api` (puerto 5036). Si usás Vite (`5173`), el proxy apunta a `REWINDDB_API` (defecto `http://localhost:5036`). |
| `rewind` no se encuentra | Instalá el dotnet tool (ver [[Instalación]]) o corré desde el código. Tras instalar una versión nueva, `dotnet tool update --global DamianGuidone.RewindDB`. |
| Swagger no carga en `/swagger` | La UI lee `/openapi/v1.json`: verificá que la API sea la versión actual build (el documento se genera al arrancar). |
| «Carpeta no encontrada» al listar | La ruta debe existir y estar dentro de las raíces permitidas; en la GUI, *Explorar* navega sólo por lo permitido. |
| Tests de integración omitidos | Son opt-in por entorno (`IntegrationFact`): se saltean sin credenciales de motores/orígenes reales. Es el comportamiento esperado en CI. |

¿No está tu caso? Abrí un issue en el repo con el comando/paso exacto, el mensaje completo y la versión que usás: los issues se organizan en épicas y milestones públicos (ver [[Desarrollo]]).
