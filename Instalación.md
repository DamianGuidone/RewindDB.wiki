# Instalación

## Requisitos

- **.NET 10 SDK** (para la CLI, la API y compilar desde el código).
- **Node 24** sólo si vas a compilar la SPA desde el código.
- Permisos de DDL sobre la base destino (para crear/consultar `rewinddb_journal`).
- Opcional: Ollama local para sugerencias de IA (ver [[Sugerencias con IA]]).

## CLI como dotnet tool (desde el paquete)

Desde el `.nupkg` adjunto en [GitHub Releases](https://github.com/DamianGuidone/RewindDB/releases):

```bash
dotnet tool install --global --add-source ./carpeta-del-nupkg DamianGuidone.RewindDB
rewind help
rewind help --culture en
```

Actualizar / desinstalar:

```bash
dotnet tool update --global DamianGuidone.RewindDB
dotnet tool uninstall --global DamianGuidone.RewindDB
```

> La publicación en **nuget.org** está en preparación (paso manual del autor, requiere su API key); hasta entonces se instala desde el `.nupkg` del Release o desde el código.

## API y GUI desde el código

```bash
# 1) compilar la SPA (genera src/RewindDB.Web/dist)
cd src/RewindDB.Web && npm ci && npm run build && cd ../..

# 2) compilar la API: el target CopyWebDistToWwwroot copia dist/ a wwwroot
dotnet build RewindDB.slnx

# 3) arrancar
dotnet run --project src/RewindDB.Api
```

- GUI: `http://localhost:5036/`
- Swagger UI: `http://localhost:5036/swagger` (ver [[API y Swagger]])
- OpenAPI 3.1: `http://localhost:5036/openapi/v1.json`
- Desarrollo con Vite: `npm run dev` en `src/RewindDB.Web` (proxy a `REWINDDB_API`, por defecto `http://localhost:5036`).

## Instalar como app (PWA)

La GUI es una **PWA instalable**: servida por la API en `localhost` (o por HTTPS), Chrome/Edge ofrecen **Instalar app** y queda como ventana propia con icono, sin barra del navegador. La API local tiene que estar corriendo: la PWA es la interfaz; el servidor sigue siendo el proceso local.

## Escritorio nativo (Tauri): postergado

El empaquetado nativo con **Tauri 2** (instalador, API como proceso acompañante oculto, abrir `.sql` desde el Explorador) está **decidido** (gate UC-44a) pero **postergado** por decisión del proyecto hasta nuevo aviso — hoy el canal de escritorio es la PWA de arriba. Seguimiento: issue #152 / épica #151 en el repo.

## Configuración por entorno

Todas las credenciales se leen del **entorno**; nunca se guardan en archivos ni viajan en el body de la API. Resumen (detalle completo en el [manual](https://github.com/DamianGuidone/RewindDB/blob/main/docs/MANUAL_USUARIO.md#3-configuración)):

| Variable | Uso | Defecto |
| --- | --- | --- |
| `REWINDDB_CULTURE` | Idioma CLI/API (`es-AR`, `en`) | `es-AR` |
| `REWINDDB_DB_USER` / `REWINDDB_DB_PASSWORD` | Usuario/clave de la base destino | vacío |
| `REWINDDB_GITHUB_TOKEN`, `REWINDDB_AZURE_PAT`, `REWINDDB_GITLAB_TOKEN` | Tokens de orígenes (respaldo CLI) | — |
| `REWINDDB_OLLAMA_ENDPOINT` / `REWINDDB_OLLAMA_MODEL` | IA local | `http://localhost:11434`, `llama3.2` |
| `REWINDDB_AI_KEY` / `REWINDDB_AI_MODEL` | Gemini (opt-in) | `gemini-2.5-flash` |
| `RewindDB__AllowedRoots__0`, `__1`, … | Raíces permitidas de archivos | Sin configurar: las unidades locales fijas de la máquina (+ CWD y temporal), pensado para `localhost`; restringí antes de exponerla a una red |
| `RewindDB__TrialIdleMinutes` | Inactividad máxima de una prueba | `5` |

La GUI guarda en el navegador (localStorage): idioma, tema, carpeta/motor/base, selección y orden, preferencias del editor, historial y el **layout completo**. **Nunca guarda contraseñas.**
