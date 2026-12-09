# RewindDB — Wiki

**Aplicá. Probá. Deshacé.** Scripts SQL multi-motor con reversión, vista previa de impacto y trazabilidad de origen, desde una CLI, una API y una GUI tipo IDE.

RewindDB aplica un conjunto ordenado de scripts `.sql` a una base de datos y guarda, por cada uno, su rollback: si algo sale mal —o simplemente cambiás de idea— podés tirar todo atrás con una sola orden. No compite con Flyway, DbUp ni Liquibase: es el circuito de prueba-y-vuelta pensado para cambios que todavía se están validando, incluso sin saber programar (por ejemplo, un QA que quiere probar un conjunto de cambios).

## Empezá acá

- [[Primeros pasos]] — tu primera prueba en 2 minutos, sin servidor.
- [[Instalación]] — requisitos, CLI como `dotnet tool`, correr API + GUI desde el código, PWA instalable.
- [[Conceptos]] — el circuito completo: plan → vista previa → prueba → aplicar → deshacer.
- [[Guía de la GUI]] — paneles, panel **Trabajo**, editor, consola de pruebas y layout acomodable.
- [[Línea de comandos]] — referencia completa de comandos `rewind`.

## Todo el contenido

| Página | Qué cubre |
| --- | --- |
| [[Primeros pasos]] | Primera prueba con SQLite en memoria en minutos. |
| [[Conceptos]] | Scripts y sus reversiones (`*_VOLVER.sql`), journal, pruebas reversibles, deshacer, selección y orden. |
| [[Guía de la GUI]] | Ventana principal, panel Trabajo, Conexión y su diálogo, editor, ejecución, historial, temas y atajos. |
| [[Línea de comandos]] | Todos los comandos, opciones comunes y ejemplos. |
| [[API y Swagger]] | Los 35 endpoints documentados en `/swagger`, con ejemplos y errores. |
| [[Conexiones, perfiles y proyectos]] | Elegir conexión, gestionar perfiles/proyectos, pruebas rápidas, sin contraseñas. |
| [[Orígenes remotos]] | GitHub, Azure DevOps, GitLab y Git local: traer cambios y materializarlos. |
| [[Sugerencias con IA]] | Sugerencia de rollback con Ollama/Gemini: siempre borrador, nunca automática. |
| [[Seguridad]] | Raíces permitidas, secretos por entorno, confirmaciones, journal e idempotencia. |
| [[Instalación]] | Requisitos, instalación, arranque, actualización y el estado del escritorio nativo. |
| [[Problemas frecuentes]] | Soluciones a los errores más comunes de CLI, API y GUI. |
| [[Desarrollo]] | Stack, estructura del repo, tests, CI y cómo contribuir. |
| [[Licencia y Acerca de]] | Licencia MIT, copyright y dónde verlos dentro de la app. |

## Manual completo (fuente de detalle)

La wiki resume y enlaza; la referencia exhaustiva vive en el repo:

- [Manual de usuario](https://github.com/DamianGuidone/RewindDB/blob/main/docs/MANUAL_USUARIO.md) — sistema completo, sección por sección.
- [Manual de la GUI](https://github.com/DamianGuidone/RewindDB/blob/main/docs/GUI_MANUAL.md) — pantalla por pantalla, con capturas.
- [CHANGELOG](https://github.com/DamianGuidone/RewindDB/blob/main/docs/CHANGELOG.md) — historia de versiones y cambios.
- [Releases](https://github.com/DamianGuidone/RewindDB/releases) — paquetes `.nupkg` descargables.

¿Buscás un endpoint puntual? Andá directo a **`/swagger`** corriendo la API (ver [[API y Swagger]]).
