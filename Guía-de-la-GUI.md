# Guía de la GUI

![Ventana principal](https://raw.githubusercontent.com/DamianGuidone/RewindDB/main/docs/manual/manual-gui.png)

La GUI es un shell tipo escritorio **totalmente acomodable** (docking estilo Visual Studio): una sola fila superior con la marca, el menú principal y las herramientas a la derecha; barra de tareas personalizable; un **árbol de grupos de pestañas** con splits arrastrables donde cada panel es una pestaña movible; ventanas flotantes internas; y barra de estado. **Todo persiste entre sesiones** (`rewinddb.layout.v2`): un panel oculto vuelve exactamente como estaba al mostrarlo.

> Guía exhaustiva pantalla por pantalla: [docs/GUI_MANUAL.md](https://github.com/DamianGuidone/RewindDB/blob/main/docs/GUI_MANUAL.md).

## El circuito, en orden

1. **Archivos locales**: explorá tus carpetas permitidas y marcá los scripts (*Usar selección*).
2. **Trabajo** (panel de la derecha): la lista de archivos que se están trabajando — nombre, orden, inclusión y estado de rollback. *Cargar archivos* la puebla desde la carpeta elegida.
3. **Conexión**: elegí el perfil/proyecto activo (o una prueba rápida en memoria). La gestión vive en su diálogo aparte (abajo).
4. **Editor**: abrí un script desde la lista, editá, compará (diff vs rollback / vs BD) y guardá con `Ctrl+S`.
5. **Prueba / Ejecución**: probá en transacción reversible (**Prueba**) o analizá el impacto y recién ahí **Aplicar plan…** (con confirmación). Si algo sale mal: rollback o undo, también confirmados.

## Panel Trabajo

![Panel Trabajo con los archivos en orden](https://raw.githubusercontent.com/DamianGuidone/RewindDB/main/docs/manual/manual-flow.png)

- El panel se explica en su primera línea: «Estos son los archivos que vas a probar o aplicar, en este orden».
- **Carpeta de scripts** + **Cargar archivos**; la carpeta de rollbacks en disco es opcional y vive colapsada en *Carpeta de rollbacks (opcional)*.
- Columnas: reordenar (⠿ o ↑/↓), **Incluir**, número, **nombre del archivo** (ruta completa al pasar el mouse) y **Rollback**: chip «con rollback», «sin rollback» (+ **Generar** desde la BD) o «borrador listo».
- Resaltados: número relleno = va a ejecutarse; barra lateral = abierto en el editor.
- Sin nada cargado, una **guía de un paso** ocupa el área vacía: qué carpeta elegir y qué botón tocar.

## Conexión: selección liviana + diálogo de gestión

El panel **Conexión** muestra sólo la conexión activa: selector de **perfil guardado**, selector de **proyecto**, el resumen (motor · servidor/base) y las pruebas rápidas **SQLite/DuckDB en memoria**.

Todo lo demás vive en el diálogo **Gestionar conexiones…** (menú/panel → *Gestionar conexiones y perfiles*): formulario del motor con *Probar conexión*, guardar perfiles, lista de perfiles (Usar/Eliminar) y proyectos (crear con perfil y carpetas, Usar/Eliminar). Se cierra con `Esc`, la × o el fondo. Ver [[Conexiones, perfiles y proyectos]].

![Diálogo Gestionar conexiones y perfiles](https://raw.githubusercontent.com/DamianGuidone/RewindDB/main/docs/manual/manual-connections.png)

## Editor

- Monaco a todo el alto disponible, tabs de documentos con borrador propio (punto ámbar = sin guardar), minimapa y resaltado según el motor activo.
- Vista **Script | Rollback**: el mismo editor edita el `*_VOLVER.sql` (borrador o archivo).
- Comparación en tres modos: *Editor*, *Diff vs rollback* y *Diff vs BD* — este último trae la definición vigente del objeto desde la base, con **Usar original como rollback**.
- Con texto seleccionado: **Ejecutar selección** (sólo ese fragmento, en la consola de pruebas) y **Rollback con selección**.
- `Ctrl+S` guarda el script (o el rollback en edición).

## Consola de pruebas y Ejecución

- **Prueba**: transacción reversible con grilla de resultados estilo SSMS (columnas reales, `NULL`, copiar TSV/CSV), plan de ejecución sin ejecutar (**Ver plan**) y depuración por pasos. Confirmar o descartar; expira sola si queda abierta.
- **Ejecución**: resumen de la corrida (scripts, motor, base), *Analizar impacto*, **Aplicar plan…**, **Ejecutar rollback…** y **Deshacer…** — todo con confirmación y resumen previo.

## Acomodá la ventana a tu manera

- **Mover pestañas**: arrastrá la pestaña al centro de un grupo (queda como tab) o a un borde (parte el área). El contenido conserva su estado.
- **Bordes colapsables**: clic derecho en una pestaña → *Mover al borde…* la deja como tira plegada.
- **Flotantes**: botón flotar del header o *Desanclar (flotante)* en el menú contextual; doble clic en su header (o *Anclar panel*) la devuelve como pestaña.
- **Barra de tareas/mi menú Ver** muestran y ocultan paneles; los **presets** (Secuencia / Escritura / Ejecución) y *Restablecer layout* reordenan todo de una. La barra de tareas se personaliza (agregar, quitar, reordenar; presets Mínima/Trabajo/Completa).
- **Temas**: selector **Tema** (Oscuro / **Claro papel suave, sin blanco puro** / Alto contraste), persistido. **Idioma** es/en en caliente.

## Atajos

| Atajo | Acción |
| --- | --- |
| `Ctrl+S` | Guardar script (o rollback en edición) |
| `Ctrl+Shift+P` | Paleta de comandos |
| `Alt+1…8` | Saltar al panel indicado |
| `Alt+letra` | Abrir un menú (A Archivo · E Editar · V Ver · X Ejecutar · H Herramientas · Y Ayuda) |
| `Ctrl+Supr` | Cerrar la pestaña enfocada |
| `Esc` | Cerrar diálogos, menús y el menú contextual |

## Ayuda integrada y Acerca de

- **Ayuda → Manual de usuario** (`Ctrl+Shift+P` → *Manual de usuario*, o el último icono de la barra de actividad): guía paso a paso con capturas reales.
- **Ayuda → Acerca de RewindDB**: marca, copyright y el resumen de la licencia MIT (ver [[Licencia y Acerca de]]).
