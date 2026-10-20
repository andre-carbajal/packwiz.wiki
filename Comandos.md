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

| Comando | Para qué sirve |
| --- | --- |
| `packwiz init` | Crear un modpack. |
| `packwiz list` | Listar sus mods; las opciones filtran por lado, proveedor o estado fijado. |
| `packwiz update <nombre>` | Actualizar un archivo administrado. `packwiz update --all` actualiza todos. |
| `packwiz link <nombre>` | Completar el vínculo a la otra plataforma para un archivo instalado. |
| `packwiz pin <nombre>` | Evitar que Packwiz actualice automáticamente ese archivo. |
| `packwiz unpin <nombre>` | Permitir de nuevo las actualizaciones automáticas. |
| `packwiz remove <nombre>` | Quitar un archivo externo administrado por Packwiz. |
| `packwiz refresh` | Reconstruir el índice después de cambios manuales. |
| `packwiz rehash` | Migrar los hashes de los archivos del pack a otro formato. |
| `packwiz serve` | Iniciar un servidor HTTP local para probar el pack. |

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

| Comando | Para qué sirve |
| --- | --- |
| `packwiz curseforge add <URL-o-slug>` | Añadir un proyecto desde URL, slug, ID o búsqueda. |
| `packwiz curseforge detect` | Detectar JAR en la carpeta de mods (**experimental**). |
| `packwiz curseforge import <archivo>` | Importar un ZIP de modpack o un JSON de metadatos instalado. |
| `packwiz curseforge export` | Exportar el modpack a un ZIP para CurseForge. |
| `packwiz curseforge open <nombre>` | Abrir en el navegador la página de un archivo de CurseForge. |

### Modrinth (`packwiz modrinth`; alias: `mr`)

| Comando | Para qué sirve |
| --- | --- |
| `packwiz modrinth add <URL-o-slug>` | Añadir un proyecto desde URL, slug, ID o búsqueda. |
| `packwiz modrinth import <archivo.mrpack>` | Importar un modpack `.mrpack`. |
| `packwiz modrinth export` | Exportar el modpack a `.mrpack`. |

### GitHub (`packwiz github`; alias: `gh`)

| Comando | Para qué sirve |
| --- | --- |
| `packwiz github add <URL-o-slug>` | Añadir un proyecto publicado en un repositorio de GitHub. |

### Descarga directa

| Comando | Para qué sirve |
| --- | --- |
| `packwiz url add <nombre> <URL>` | Añadir un archivo desde una URL directa de un sitio no integrado. |

## Minecraft, modloader y configuración

| Comando | Para qué sirve |
| --- | --- |
| `packwiz migrate` | Mostrar los subcomandos de migración. |
| `packwiz migrate minecraft` | Migrar la versión de Minecraft del pack. |
| `packwiz migrate loader` | Migrar la versión del modloader. |
| `packwiz settings` | Mostrar los subcomandos de configuración. |
| `packwiz settings acceptable-versions` | Consultar o gestionar las versiones de Minecraft aceptadas por el pack. |
| `packwiz url` | Mostrar las opciones para añadir descargas directas. |
| `packwiz utils` | Mostrar las utilidades de Packwiz. |

## Ayuda y utilidades

| Comando | Para qué sirve |
| --- | --- |
| `packwiz help [comando]` | Mostrar ayuda general o de un comando concreto. También puedes usar `--help`. |
| `packwiz completion` | Mostrar cómo generar autocompletado para un shell. |
| `packwiz completion bash` | Generar autocompletado para Bash. |
| `packwiz completion fish` | Generar autocompletado para Fish. |
| `packwiz completion powershell` | Generar autocompletado para PowerShell. |
| `packwiz completion zsh` | Generar autocompletado para Zsh. |
| `packwiz utils markdown` | Generar documentación Markdown de todos los comandos. |

## Opciones globales

Estas opciones pueden usarse con los comandos que las admiten:

- `--pack-file <ruta>`: usar otro archivo de pack (por defecto, `pack.toml`).
- `--meta-folder <carpeta>`: elegir dónde se guardan los archivos de metadatos.
- `--meta-folder-base <carpeta>`: cambiar la base para resolver esa carpeta.
- `--cache <carpeta>`: elegir dónde se guardan las descargas en caché.
- `--config <ruta>`: usar un archivo de configuración específico.
- `--yes` / `-y`: responder automáticamente con la opción predeterminada o afirmativa; puede seleccionar un resultado no deseado en búsquedas.
