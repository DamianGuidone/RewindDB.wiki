# Conceptos

El circuito de RewindDB en una página: **plan → vista previa → prueba → aplicar → (si hace falta) deshacer**.

## Scripts y rollbacks

Los scripts son archivos `.sql` en una carpeta. Cada script principal puede tener su pareja de reversión, el archivo `*_VOLVER.sql` junto a él:

```text
scripts/
  01_create_tabla.sql
  01_create_tabla_VOLVER.sql
  02_insertar_datos.sql
  02_insertar_datos_VOLVER.sql
  subgrupo/
    03_actualizar.sql
```

- Los `_VOLVER.sql` **no** cuentan como scripts principales: se emparejan automáticamente.
- El orden base es alfabético por carpeta y archivo: usá prefijos numéricos (`01_`, `02_`, …) para controlarlo.
- La carga es recursiva y respeta los subgrupos: el panel **Trabajo** los muestra como grupos de carpeta.
- Un script sin rollback aparece en la lista, pero `undo` **no podrá deshacerlo**. Conviene generarlo antes de aplicar (ver abajo).

## El plan (panel Trabajo)

El plan es la secuencia que vas a ejecutar **tal cual**: qué archivos entran (casilla **Incluir**), **en qué orden** (arrastrá ⠿ o ↑/↓; el orden persiste entre sesiones y lo respetan plan, preview, apply y rollback) y con qué rollback cuenta cada uno. Sólo se ejecuta lo marcado.

Si falta un rollback, **Generar** lo crea desde la definición vigente en la base —sin IA—: individual por fila o en lote con *Generar rollbacks faltantes (n)*. El resultado es un **borrador**: se revisa en la vista **Rollback** del editor (con diff contra el original y contra la base) y recién se guarda en disco con *Guardar generados (n)*.

## Vista previa (impacto)

**Analizar impacto** estima, sentencia por sentencia, qué va a pasar (categoría, reversibilidad, filas estimadas, avisos) **sin escribir nada** en la base. Es el paso de lectura antes de aplicar.

## Prueba (transacción reversible)

La consola de pruebas ejecuta SQL dentro de una **transacción reversible**:

- Abrís la prueba, ejecutás (una o muchas veces), ves filas y errores por sentencia.
- **Confirmar** aplica; **Descartar** no deja nada.
- Si la prueba queda abierta sin actividad, **expira** (TTL configurable) y el servidor la revierte sola.
- La **depuración por pasos** pausa sentencia por sentencia (breakpoints, Paso, Continuar); dentro de un SP el cuerpo es atómico.
- **Ver plan** calcula el plan de ejecución de un SELECT/WITH **sin ejecutarlo** (JSON en PostgreSQL/MySQL/DuckDB, XML en SQL Server, texto en SQLite).

## Aplicar y journal

**Aplicar plan…** ejecuta la secuencia elegida (commit por script o transacción única, corte ante el primer error, rollback de lo ya aplicado si algo falla) y registra cada script en el journal del servidor (`rewinddb_journal`).

- **Idempotencia:** volver a ejecutar el mismo plan **omite** los scripts ya aplicados. Para reaplicar, primero `undo`.
- Toda aplicación, reversión, deshacer y confirmación de prueba pide **confirmación explícita** antes de tocar la base.

## Cómo volver atrás

| Situación | Acción |
| --- | --- |
| Probaste y no te gustó | *Descartar* en la consola de pruebas, o `rewind trial` sin `--commit` |
| Olvidaste una prueba abierta | Expira por inactividad y el servidor la revierte |
| Un script aplicado hay que deshacerlo | `undo` / *Deshacer…* (ejecuta su rollback y limpia su entrada del journal) |
| Todo el conjunto aplicado | *Ejecutar rollback…* / `rewind rollback` (inverso a la secuencia) |
| Un script sin rollback | Generarlo desde la BD antes de aplicar (columna Rollback del panel Trabajo) |
| La corrida falló a la mitad | Con *rollback de lo ya aplicado* activado, la propia aplicación revierte lo ejecutado; el journal conserva el estado real |

## Origen (trazabilidad)

Cada script conserva de dónde vino: carpeta local u origen remoto (`github-branch:…`, `azure-shelveset:id`, `git:…`). La trazabilidad viaja con el archivo materializado y con el journal. Ver [[Orígenes remotos]].

## Selección y orden son del usuario

Ni el servidor ni el motor deciden qué entra: la selección marcada y el orden arrastrado viajan en cada pedido (`selectedPaths`) y los respetan plan, vista previa, prueba, aplicación, reversión y deshacer por igual.
