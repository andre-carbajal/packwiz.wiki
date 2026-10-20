# Referencia de comandos

Ejecuta las órdenes en la carpeta del pack (la que contiene `pack.toml`). La
ayuda de la versión instalada es la referencia más precisa para sus opciones:

```sh
packwiz --help
packwiz <comando> --help
packwiz modrinth --help
```

## Comandos habituales

| Objetivo | Comando |
| --- | --- |
| Crear un pack | `packwiz init` |
| Añadir desde Modrinth | `packwiz modrinth add <URL-o-slug>` |
| Añadir desde CurseForge | `packwiz curseforge add <URL-o-slug>` |
| Añadir una versión publicada en GitHub | `packwiz github add <URL-o-slug>` |
| Añadir desde una URL directa | `packwiz url add <nombre> <URL>` |
| Ver los mods | `packwiz list` |
| Mostrar identificadores de metadatos | `packwiz list --slug` |
| Actualizar un archivo | `packwiz update <identificador>` |
| Revisar y actualizar todos los archivos compatibles | `packwiz update --all` |
| Evitar que un archivo se actualice automáticamente | `packwiz pin <identificador>` |
| Permitir de nuevo sus actualizaciones | `packwiz unpin <identificador>` |
| Quitar un archivo administrado | `packwiz remove <identificador>` |
| Reconstruir el índice después de cambios manuales | `packwiz refresh` |
| Exportar a Modrinth o CurseForge | `packwiz modrinth export` o `packwiz curseforge export` |
| Probar el pack con HTTP local | `packwiz serve` |

Los `<identificador>` son los nombres de archivo de los metadatos `.pw.toml` sin
esa extensión; `packwiz list --slug` los muestra. Las palabras entre `< >` son
marcadores que debes reemplazar, no texto literal.

Para importar, indica la ruta del archivo: `packwiz modrinth import <archivo.mrpack>`
o `packwiz curseforge import <archivo>`.

## Versiones de Minecraft y modloader

Para migrar un pack existente, consulta el comando específico:

```sh
packwiz migrate minecraft --help
packwiz migrate loader --help
```

También puedes consultar o cambiar las versiones de Minecraft aceptadas por el
pack con `packwiz settings acceptable-versions --help`.

## Opciones globales útiles

- `--pack-file <ruta>`: usar un archivo de pack distinto a `pack.toml`.
- `--cache <directorio>`: elegir dónde guardar la caché de descargas.
- `--yes` / `-y`: aceptar automáticamente las opciones predeterminadas o
  afirmativas. Úsalo con cuidado en búsquedas interactivas: puede elegir un
  resultado que no querías.

Para exponer opciones avanzadas como la carpeta de metadatos, ejecuta
`packwiz --help` o la ayuda del subcomando correspondiente.
