# Referencia completa de comandos

Ejecuta Packwiz desde la carpeta del modpack (la que contiene `pack.toml`). Esta
lista incluye los comandos y subcomandos del árbol actual de Packwiz. Para ver
los argumentos y opciones de un comando en tu versión, añade `--help`:

```sh
packwiz --help
packwiz <comando> --help
packwiz modrinth add --help
```

Las palabras entre `< >` son marcadores que debes sustituir. Por ejemplo,
`<nombre>` no se escribe literalmente.

## Crear y mantener el pack

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz init` | — | Crear un modpack. |
| `packwiz list` | — | Listar sus mods; las opciones filtran por lado, proveedor o estado fijado. |
| `packwiz update <nombre>` o `packwiz update --all` | `upgrade` | Actualizar un archivo administrado o todos los que tengan un actualizador compatible. |
| `packwiz link [<nombre>]` | — | Completar el vínculo a la otra plataforma para un archivo instalado. Usa `--all` para procesar los que falten en todo el pack. |
| `packwiz pin <nombre>` | `hold` | Evitar que Packwiz actualice automáticamente ese archivo. |
| `packwiz unpin <nombre>` | `unhold` | Permitir de nuevo las actualizaciones automáticas. |
| `packwiz remove <nombre>` | `delete`, `uninstall`, `rm` | Quitar un archivo externo administrado por Packwiz. |
| `packwiz refresh` | — | Reconstruir el índice después de cambios manuales. |
| `packwiz rehash <formato-hash>` | — | Migrar hashes a `sha1`, `sha256` o `sha512`. |
| `packwiz serve` | `server` | Iniciar un servidor HTTP local para probar el pack. |

Para obtener el `<nombre>` aceptado por estos comandos, ejecuta `packwiz list
--slug`; usa el identificador mostrado, sin la extensión `.pw.toml`.

### Vincular un archivo con `packwiz link`

`link` sirve para registrar en CurseForge y Modrinth referencias del **mismo
archivo instalado**. Packwiz comprueba que los bytes sean idénticos; que dos
archivos tengan un nombre o una versión parecidos no basta.

```sh
# Buscar automáticamente el mismo archivo en la otra plataforma
packwiz link sodium

# Completar referencias que falten en todos los mods
packwiz link --all

# Indicar una página/versión concreta si hay más de una coincidencia
packwiz link sodium --modrinth <URL-de-Modrinth>
packwiz link sodium --curseforge <URL-de-CurseForge>
```

En un vínculo individual puedes indicar `--modrinth` **o** `--curseforge`, pero
no ambos. Una URL indicada debe apuntar a un archivo con contenido idéntico.
Para exportar, resolver archivos que falten o permitir excepciones de
exportación, consulta [Importar y exportar](Importar-y-exportar).

## Añadir, importar y exportar contenido

### CurseForge (`packwiz curseforge`; alias: `cf`, `curse`)

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz curseforge add [URL/slug/búsqueda]` | `install`, `get` | Añadir un proyecto desde URL, slug, ID o búsqueda. |
| `packwiz curseforge detect` | — | Detectar JAR en la carpeta de mods (**experimental**). |
| `packwiz curseforge import <ruta-del-modpack>` | — | Importar un ZIP de modpack o un JSON de metadatos instalado. |
| `packwiz curseforge export` | — | Exportar el modpack a un ZIP para CurseForge. |
| `packwiz curseforge open <nombre>` | `doc` | Abrir en el navegador la página de un archivo de CurseForge. |

### Modrinth (`packwiz modrinth`; alias: `mr`)

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz modrinth add [URL/slug/búsqueda]` | `install`, `get` | Añadir un proyecto desde URL, slug, ID o búsqueda. |
| `packwiz modrinth import <ruta-del-modpack>` | — | Importar un modpack `.mrpack`. |
| `packwiz modrinth export` | — | Exportar el modpack a `.mrpack`. |

### GitHub (`packwiz github`; alias: `gh`)

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz github add [URL/slug]` | `install`, `get` | Añadir un proyecto publicado en un repositorio de GitHub. |

### Descarga directa

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz url` | — | Mostrar las opciones para añadir descargas directas. |
| `packwiz url add <nombre> <URL>` | `install`, `get` | Añadir un archivo desde una URL directa de un sitio no integrado. |

## Minecraft, modloader y configuración

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz migrate` | — | Mostrar los subcomandos de migración. |
| `packwiz migrate minecraft <versión>` | `mc` | Migrar la versión de Minecraft del pack. |
| `packwiz migrate loader <versión/latest/recommended>` | — | Migrar la versión del modloader. |
| `packwiz settings` | — | Mostrar los subcomandos de configuración. |
| `packwiz settings acceptable-versions <versiones>` | `av` | Consultar o gestionar las versiones de Minecraft aceptadas por el pack. |

## Ayuda y utilidades

| Comando | Alias | Para qué sirve |
| --- | --- | --- |
| `packwiz help [comando]` | — | Mostrar ayuda general o de un comando concreto. También puedes usar `--help`. |
| `packwiz utils` | — | Mostrar las utilidades de Packwiz. |
| `packwiz completion` | — | Mostrar cómo generar autocompletado para un shell. |
| `packwiz completion bash` | — | Generar autocompletado para Bash. |
| `packwiz completion fish` | — | Generar autocompletado para Fish. |
| `packwiz completion powershell` | — | Generar autocompletado para PowerShell. |
| `packwiz completion zsh` | — | Generar autocompletado para Zsh. |
| `packwiz utils markdown` | `md` | Generar documentación Markdown de todos los comandos. |

## Opciones globales

Estas opciones pueden usarse con los comandos que las admiten:

- `--pack-file <ruta>`: usar otro archivo de pack (por defecto, `pack.toml`).
- `--meta-folder <carpeta>`: elegir dónde se guardan los archivos de metadatos.
- `--meta-folder-base <carpeta>`: cambiar la base para resolver esa carpeta.
- `--cache <carpeta>`: elegir dónde se guardan las descargas en caché.
- `--config <ruta>`: usar un archivo de configuración específico.
- `--yes` / `-y`: responder automáticamente con la opción predeterminada o afirmativa; puede seleccionar un resultado no deseado en búsquedas.
