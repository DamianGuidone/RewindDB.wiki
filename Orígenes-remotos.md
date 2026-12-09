# Orígenes remotos

RewindDB puede traer los `.sql` de donde viven tus cambios —un PR, una rama, un shelveset— y materializarlos en una carpeta local permitida, conservando la **trazabilidad de origen** de cada archivo. Desde la GUI, el panel **Orígenes remotos**; desde la CLI, `rewind source ...`.

## Sistemas soportados

| Sistema | Qué lista | Credencial |
| --- | --- | --- |
| **GitHub** | Ramas y Pull Requests | PAT (repo) |
| **Azure DevOps** | Shelvesets TFVC y Git Pull Requests | PAT |
| **GitLab** | Merge Requests | token de API |
| **Git local** | Rama/commits del repo local | sin token (usa tu git) |

`rewind source providers` lista los seis orígenes del sistema (incluye variantes) con sus capacidades.

## Flujo típico

1. **Conectar**: en el panel de orígenes pegás el token del servicio. Se valida en el momento y queda **sólo en la memoria del proceso de la API** —nunca en disco ni en el navegador—. Podés quitarlo cuando termines (el estado `hasToken` se ve sin exponer el secreto).
2. **Listar cambios**: el sistema lista los conjuntos (PR/MR, rama, shelveset) con sus archivos `.sql` y su `kind` de cambio.
3. **Materializar**: elegís un conjunto y una carpeta destino permitida (`AllowedRoots`). Los archivos se escriben tal cual, con su origen registrado (`github-branch:…`, `azure-shelveset:id`, `git:…`) para que el panel **Trabajo** los trate como cualquier script local.

Por CLI es el mismo circuito:

```bash
rewind source providers
rewind source github use <rama> --owner O --repo R --base main --out ./scripts
```

## Obtener el token de cada servicio

- **GitHub**: *Settings → Developer settings → Personal access tokens* (fine-grained o clásico, con acceso de lectura al repo). Para ramas y PRs alcanza lectura del contenido.
- **Azure DevOps**: PAT con permisos de lectura de código (y, para shelvesets TFVC, de *Shelve*). La organización, el proyecto y el repositorio se configuran por flags o variables (`REWINDDB_AZURE_*`).
- **GitLab**: *User Settings → Access tokens* con `read_api`. Host configurable (`REWINDDB_GITLAB_HOST`, por defecto `https://gitlab.com`).
- **Git local**: sin token; usa el repositorio de tu máquina (`REWINDDB_GIT_PATH` / `REWINDDB_GIT_BASE`).

## Notas de seguridad

- El token viaja **una sola vez** a la API local, se valida y queda en memoria del proceso. Reiniciar la API lo descarta.
- Como respaldo para la CLI, los mismos valores se pueden dar por **variables de entorno** (`REWINDDB_GITHUB_TOKEN`, etc.). Ver [[Seguridad]].
- La materialización sólo escribe dentro de las **raíces permitidas**.
