# Desarrollo

## Stack

| Capa | Tecnología |
| --- | --- |
| CLI + API | .NET 10 (API de endpoints mínimos + OpenAPI 3.1) |
| GUI | React 19 + Vite + TypeScript, Monaco 0.53 **local** (sin CDN) |
| Docking | flexlayout-react 0.11.2 (árbol de pestañas estilo VS, persistido) |
| Panel de conexión | Paquete reutilizable `@rewinddb/db-connection-panel` |
| i18n | `.resx` como única fuente (es/en); la SPA consume JSON generado |
| Docs | `docs/` en el repo + GitHub Pages (`docs-site/`) y esta wiki |

## Estructura del repo

```text
src/
  RewindDB.Cli/            comando `rewind`
  RewindDB.Api/            API HTTP + Swagger (+ sirve la SPA desde wwwroot)
  RewindDB.Application/    casos de uso (ApplyPlan, ExecuteRollback, …)
  RewindDB.Domain/         entidades y puertos
  RewindDB.Infrastructure/ motores SQL, orígenes remotos, IA, persistencia
  RewindDB.Web/            SPA (React + Monaco), PWA
packages/db-connection-panel/  panel de conexión reutilizable
docs/                      manual de usuario, manual GUI, use-cases, CHANGELOG
docs-site/                 sitio GitHub Pages
scripts/                   auditoría de secretos y helpers
tests/RewindDB.Tests/      tests .NET
```

## Tests y puertas de calidad (CI)

`quality-gates` corre en cada PR, en orden:

1. **Auditoría de secretos** (`scripts/audit-secrets.sh`): falla si detecta tokens o bases trackeadas.
2. **SPA**: `tsc --noEmit`, tests y build (`npm test`).
3. **Build sin advertencias** de la solución .NET.
4. **Tests funcionales** (`dotnet test`): los de integración son opt-in por entorno y se saltean sin credenciales reales.
5. **Presupuestos de rendimiento**.

En local:

```bash
dotnet test
cd src/RewindDB.Web && npm test && npm run build
```

## Flujo de trabajo

El proyecto se desarrolla por **casos de uso (UC)** con este circuito, sin atajos:

1. Issue en GitHub (con la épica y el milestone que correspondan).
2. Rama desde `main` actualizado.
3. **Spec previa** en `docs/use-cases/UC-XX-*.md`, commiteada antes del código.
4. Implementación + tests.
5. Documentación viva al día (manuales y `docs/CHANGELOG.md` en el mismo cambio).
6. PR con CI verde → merge a `main` (rama protegida: PR obligatorio) → issue cerrada y tablero actualizado.

La organización pública del trabajo (épicas con sub-issues, milestones por época y el Project *RewindDB – Roadmap*) está descripta en `docs/GITHUB_SETUP.md`.

## i18n: una sola fuente

Los textos viven en `src/RewindDB.Infrastructure/Localization/Messages.resx` (es) y `Messages.en.resx` (en). Al agregar una clave, regenerá el JSON de la SPA desde la raíz del repo:

```bash
python .opencode/tools/check_resx_parity.py \
  src/RewindDB.Infrastructure/Localization/Messages.resx \
  src/RewindDB.Infrastructure/Localization/Messages.en.resx \
  --json-out src/RewindDB.Web/src/i18n
```

El chequeo de paridad debe dar **OK** con la misma cantidad de claves en ambos idiomas.

## OpenAPI y tipos de la SPA

El documento se genera desde la API en runtime (`/openapi/v1.json`, con descripciones, errores, ejemplos y DTOs documentados — ver [[API y Swagger]]). Si cambia el contrato, regenerá los tipos TypeScript:

```bash
# con la API corriendo:
# guardar http://localhost:5036/openapi/v1.json en src/RewindDB.Web/openapi/v1.json
cd src/RewindDB.Web && npm run generate:api
```

## Convenciones que importan

- **Seguridad ante todo**: ningún secreto en el repo, en el navegador ni en disco (ver [[Seguridad]]); la auditoría de CI lo vigila.
- **Nada ejecuta sin confirmación**: cualquier escritura nueva (aplicar, guardar, materializar) pasa por confirmación explícita y por las raíces permitidas.
- **Reversibilidad visible**: prueba con vencimiento, journal, deshacer y reversión autogenerada son parte del producto, no extras.
- **Layout persistido**: lo que el usuario acomoda queda como estaba (`rewinddb.layout.v2`); un panel oculto no pierde su lugar.
