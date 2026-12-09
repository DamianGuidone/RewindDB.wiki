# Línea de comandos (`rewind`)

La misma herramienta sin GUI. Instalación en [[Instalación]]; circuito completo en [[Conceptos]].

## Comandos

| Comando | Qué hace |
| --- | --- |
| `rewind help [--culture en]` | Ayuda y uso general |
| `rewind providers` | Lista motores, capacidades y si el DDL es reversible |
| `rewind plan --scripts <carpeta>` | Muestra orden, selección, rollback y origen (sin ejecutar) |
| `rewind preview ...` | Impacto sin escrituras |
| `rewind trial ...` | Ejecuta en transacción; por defecto descarta |
| `rewind apply ...` | Aplica el plan y escribe el journal |
| `rewind rollback ...` | Ejecuta los rollbacks en orden inverso |
| `rewind undo ... --journal <clave>` | Deshace un script aplicado y limpia el journal |
| `rewind rollback-suggest --script <archivo>` | Sugerencia de rollback con IA (borrador) |
| `rewind profiles [--folder <carpeta>]` | Perfiles guardados |
| `rewind source providers` | Lista los orígenes soportados |
| `rewind source <origen> list\|use ... --out <carpeta>` | Trae `.sql` de un origen |

## Opciones comunes de `apply`

| Opción | Efecto |
| --- | --- |
| `--dry-run` | Calcula el plan pero no ejecuta |
| `--stop-on-error` | Se detiene en el primer error y revierte lo aplicado |
| `--single-transaction` | Una transacción para todo el plan (en vez de commit por script) |
| `--user <usuario>` | Autenticación por usuario; la contraseña va por `REWINDDB_DB_PASSWORD` |
| `--login-timeout <segundos>` | Timeout de conexión/login al motor |
| `--query-timeout <segundos>` | Timeout de cada consulta |

## Ejemplos

```bash
rewind providers
rewind source providers
rewind plan --scripts ./scripts

rewind preview --provider postgresql --server localhost --database db --scripts ./scripts

rewind trial --provider postgresql --server localhost --database db \
  --script "SELECT count(*) FROM clientes;"

rewind trial --provider sqlite --file ./consulta.sql --commit

rewind apply --provider postgresql --server localhost --database db \
  --scripts ./scripts --stop-on-error

rewind rollback --provider postgresql --server localhost --database db --scripts ./scripts

rewind undo --provider postgresql --server localhost --database db \
  --scripts ./scripts --journal 01_create_tabla.sql
```

## Journal e idempotencia

Cada script aplicado se registra en `rewinddb_journal` dentro de la base destino. Volver a ejecutar el mismo plan **omite los ya aplicados**: para reaplicar, primero `undo`. Ver [[Conceptos]].

## Credenciales

Por variables de entorno, nunca en archivos ni en argumentos: `REWINDDB_DB_USER` / `REWINDDB_DB_PASSWORD` para la base; tokens de orígenes según el servicio. Tabla completa en [[Instalación]] § Configuración y en [[Seguridad]].
