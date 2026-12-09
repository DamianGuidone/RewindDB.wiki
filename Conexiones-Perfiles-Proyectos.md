# Conexiones, perfiles y proyectos

## Dos capas: elegir (panel) y gestionar (diálogo)

El panel **Conexión** está pensado para seleccionar rápido, no para administrar: muestra el **perfil guardado** o el **proyecto** activo, el resumen de la conexión (motor · servidor/base) y las **pruebas rápidas**. Nada más ocupa espacio ahí.

Todo lo demás —crear, probar, guardar, modificar o eliminar— vive en el diálogo **Gestionar conexiones…** (botón en el panel), que se abre como ventana modal y se cierra con `Esc`, la × o el fondo:

- **Formulario del motor**: motor, servidor, base, usuario opcional y timeouts, con **Probar conexión** y su resultado (incluye si el DDL es reversible).
- **Guardar perfil como** → **Guardar perfil**; lista de **Perfiles guardados** con **Usar** y **Eliminar**.
- **Proyectos**: nombre, perfil asociado (precarga la base), base, carpetas de scripts/rollback/logs y habilitado → **Guardar proyecto**; lista con **Usar** (precarga las carpetas en el panel Trabajo) y **Eliminar**.

![Diálogo Gestionar conexiones y perfiles](https://raw.githubusercontent.com/DamianGuidone/RewindDB/main/docs/manual/manual-connections.png)

## Perfiles

Un perfil es una conexión guardada: motor, servidor, base, usuario opcional y timeouts. Se persiste en `%AppData%\RewindDB\profiles.json` **sin contraseña**: la clave se resuelve siempre en el servidor desde `REWINDDB_DB_PASSWORD`. Guardar con un nombre existente lo reemplaza.

## Proyectos

Un proyecto combina un perfil, una base y las carpetas de trabajo (scripts, rollbacks, logs). Se persiste en `%AppData%\RewindDB\projects.json`. **Usar** un proyecto precarga sus carpetas en el panel **Trabajo** y deja el borrador listo para editar. Requiere nombre y carpeta de scripts.

## Pruebas rápidas (sin servidor)

Los botones **SQLite en memoria** y **DuckDB en memoria** configuran `:memory:` al instante. Ideales para aprender, para que alguien que no programa pruebe un conjunto de cambios sin tocar datos reales, y para la primera corrida de [[Primeros pasos]].

## Autenticación

- **Integrada** (sin usuario): el proceso de la API usa su contexto.
- **Por usuario**: completás el usuario; la contraseña **nunca** viaja en el body ni se guarda en el navegador — vive en `REWINDDB_DB_PASSWORD` del entorno del servidor.
- El motor elegido gobierna el resaltado SQL del editor y los avisos de DDL no reversible.

## Por CLI

Los perfiles también se consultan con `rewind profiles`. La conexión de cada corrida se pasa por flags (`--provider`, `--server`, `--database`, `--user`, timeouts): ver [[Línea de comandos]].
