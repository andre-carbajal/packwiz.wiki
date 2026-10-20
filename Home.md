# Wiki de uso de packwiz

Guía práctica para crear, mantener e intercambiar modpacks con Packwiz desde la terminal.

## Navegación

- [Primeros pasos](Primeros-pasos): crear un pack y añadir, actualizar o quitar archivos.
- [Importar y exportar](Importar-y-exportar): trabajar con packs de CurseForge y Modrinth y vincular archivos entre plataformas.
- [Referencia de comandos](Comandos): operaciones habituales y opciones globales.

## Cómo organiza un pack

Ejecuta los comandos desde la carpeta que contiene `pack.toml`. Packwiz mantiene la definición en archivos TOML:

- `pack.toml`: nombre, versión y versiones de Minecraft/modloader.
- `index.toml`: índice de los archivos del pack.
- `*.pw.toml`: metadatos de cada archivo externo, como su origen, versión y configuración de actualización.

Puedes versionar esos metadatos y los archivos locales que quieras incluir, por ejemplo configuraciones. No necesitas agregar al repositorio Git los JAR administrados desde CurseForge o Modrinth.

Packwiz no instala el juego ni funciona como launcher. Puede exportar el pack para una plataforma o servirlo localmente para pruebas. Para la instalación y actualización automática de jugadores con packwiz-installer, consulta la [guía oficial](https://packwiz.infra.link/tutorials/installing/packwiz-installer/).

## Flujo típico

```sh
packwiz init
packwiz modrinth add sodium
packwiz list
packwiz update --all
packwiz modrinth export
```

Elige versiones de Minecraft y modloader compatibles con los mods que vas a añadir.