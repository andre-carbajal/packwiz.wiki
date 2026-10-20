# Primeros pasos

## 1. Crear un pack

Instala Packwiz siguiendo las opciones de [README](https://github.com/andre-carbajal/packwiz#instalar), crea
una carpeta para el proyecto y ejecuta `init`:

```sh
mkdir mi-modpack
cd mi-modpack
packwiz init
```

El asistente solicita nombre, autor, versión, Minecraft y modloader, y crea la
estructura inicial. Guarda aquí los archivos locales que quieras incluir en el
pack, como configuraciones o recursos.

## 2. Añadir contenido

Para buscar mods por plataforma, pasa un slug o URL; también puedes iniciar una
búsqueda interactiva:

```sh
packwiz modrinth add sodium
packwiz curseforge add sodium
```

Los comandos de plataforma aceptan una URL, un slug o términos de búsqueda.
Cuando haya varias versiones posibles, el programa te permite elegir. Para
otros proyectos publicados en GitHub, usa `packwiz github add <URL-o-slug>`.
Para sitios no compatibles con esos comandos, usa una URL directa:

```sh
packwiz url add "Mi archivo" "https://ejemplo.com/archivo.jar"
```

Usa `url add` solo cuando la fuente no tenga un comando propio de Packwiz; ese
modo no ofrece las mismas funciones de actualización o selección de versiones
que las integraciones nativas.

## 3. Revisar y mantener la lista

```sh
packwiz list
packwiz list --provider
packwiz list --side client
packwiz update sodium
packwiz update --all
packwiz remove sodium
```

Los argumentos para `update`, `remove`, `pin` y `unpin` son los identificadores
de los metadatos, no necesariamente el nombre mostrado. Consulta los
identificadores con `packwiz list --slug`. Para evitar que una versión cambie
durante `update --all`, fíjala o libérala:

```sh
packwiz pin sodium
packwiz unpin sodium
```

Si editas o mueves archivos del pack manualmente, reconstruye el índice:

```sh
packwiz refresh
```

## 4. Guardar el proyecto

Al compartir el pack mediante Git, incluye `pack.toml`, `index.toml`, los
archivos `*.pw.toml` y los archivos locales que deban formar parte del pack.
Los archivos descargados desde las plataformas no necesitan subirse al
repositorio. Mantén una copia de seguridad si vas a importar otro pack sobre un
directorio existente; consulta [Importar y exportar](Importar-y-exportar).

## Más ayuda

```sh
packwiz --help
packwiz modrinth add --help
```

La primera orden lista los comandos disponibles. Cualquier comando acepta
`--help` para mostrar su sintaxis y opciones.
