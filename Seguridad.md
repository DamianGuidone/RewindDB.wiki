# Seguridad

RewindDB está pensado para correr **local** (`localhost`), contra bases reales. Estas son las reglas que lo hacen seguro por diseño:

## Raíces permitidas (`AllowedRoots`)

- La API valida **cada** archivo contra las raíces permitidas antes de leerlo, listarlo o escribirlo.
- Sin configuración explícita, las raíces por defecto son las **unidades locales fijas** de la máquina donde corre la API (+ CWD y temporal) — pensado para uso local: quien alcance la API puede explorar y leer/escribir `.sql` con los permisos del proceso.
- **Antes de exponer la API fuera de la máquina**, restringí con `RewindDB__AllowedRoots__0`, `__1`, … Fuera de raíz, la respuesta es `400`.

## Sin secretos en el navegador ni en disco

- **Contraseñas de base**: nunca viajan en el body (`ConnectionDto` no tiene campo password) ni se guardan en el navegador. Se resuelven en el servidor desde `REWINDDB_DB_USER` / `REWINDDB_DB_PASSWORD`.
- **Tokens de orígenes** pegados en la GUI: viajan una vez a la API local, se validan y quedan **sólo en la memoria del proceso**. Reiniciar la API los descarta. Como respaldo CLI, están las variables de entorno.
- **Perfiles y proyectos** se guardan sin contraseñas (`%AppData%\RewindDB`).
- La GUI persiste en `localStorage` preferencias (idioma, tema, layout, selección): **nunca credenciales**.

## El navegador nunca lee el disco

Todo acceso a archivos pasa por la API y su política de rutas. La SPA no abre rutas locales por sí misma: si una carpeta no está permitida, el explorador ni la muestra.

## Nada se ejecuta sin confirmación

Aplicar, revertir, deshacer y confirmar una prueba requieren una **segunda acción explícita** con resumen previo. La vista previa y el plan de ejecución son de sólo lectura; la definición de objetos (comparar contra la BD) tampoco ejecuta el script ni toca el journal.

## Journal e idempotencia

Cada aplicación queda registrada en `rewinddb_journal` dentro de la propia base: reaplicar el mismo plan omite lo ya hecho, y `undo` sabe exactamente qué revertir. En una corrida con error, la opción de *rollback de lo ya aplicado* deja la base como al principio.

## Trials con vencimiento

Las pruebas en transacción expiran solas por inactividad (TTL) y el servidor las revierte: no quedan transacciones colgadas de un olvido.

## IA revisable

Las sugerencias con IA nunca se aplican solas, se marcan no verificadas y, con Gemini, el script viaja sanitizado (sin comentarios ni literales). Ver [[Sugerencias con IA]].

## Auditoría

El script `scripts/audit-secrets.sh` corre en CI y **falla si detecta secretos o bases de datos trackeadas** en el repo. La superficie pública del proyecto (repo, releases, wiki) no contiene credenciales de ejemplo reales — los ejemplos usan valores dummy (`:memory:`, `localhost`).
