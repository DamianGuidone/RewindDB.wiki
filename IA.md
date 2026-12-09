# Sugerencias con IA

Opcional y **nunca automática**: la IA puede *sugerir* un rollback, pero jamás lo aplica ni lo guarda sola. Toda sugerencia nace como borrador para tu revisión.

## Proveedores

| Proveedor | Uso | Configuración |
| --- | --- | --- |
| **Ollama** (local) | Privado: el SQL no sale de tu máquina | `REWINDDB_OLLAMA_ENDPOINT` (def. `http://localhost:11434`), `REWINDDB_OLLAMA_MODEL` (def. `llama3.2`) |
| **Gemini** (opt-in) | Remoto, sólo con tu clave | `REWINDDB_AI_KEY`, `REWINDDB_AI_MODEL` (def. `gemini-2.5-flash`) |

El estado de ambos se consulta sin secretos: panel de IA de la GUI o `GET /api/ai/status` (ver [[API y Swagger]]).

## Cómo se pide una sugerencia

- **GUI**: con un script abierto, pedí el rollback sugerido y se guarda **sólo si pulsás *Guardar rollback*** — como cualquier borrador, lo revisás en la vista **Rollback** contra el original y la base.
- **CLI**:

```bash
ollama pull llama3.2
rewind rollback-suggest --script ./scripts/01_create_tabla.sql
rewind rollback-suggest --script ./scripts/01_create_tabla.sql --ai-provider gemini
```

## Límites y garantías

- Antes de enviar a un proveedor remoto, el script se **sanitiza**: se quitan comentarios y los literales se reemplazan por `'?'`.
- Si el modelo no puede revertir la operación, responde `CANNOT_REVERSE` en vez de inventar.
- Toda sugerencia se marca **no verificada** y requiere revisión humana. Para rollbacks **determinísticos** (desde la definición vigente en la BD), la vía es el botón **Generar** del panel Trabajo — sin IA (ver [[Conceptos]]).
- Sin proveedores configurados, el botón de sugerencia lo dice y no pasa nada: el circuito normal (editar el `_VOLVER.sql` a mano o generarlo desde la BD) no depende de la IA.
