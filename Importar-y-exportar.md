# Importar y exportar

## Importar un pack existente

Packwiz puede convertir un pack local de CurseForge o un `.mrpack` de Modrinth
a metadatos de Packwiz:

```sh
packwiz curseforge import /ruta/al/pack.zip
packwiz modrinth import /ruta/al/pack.mrpack
```

CurseForge también acepta el archivo `manifest.json` o `minecraftinstance.json`
de una instancia. La importación se aplica en la carpeta de Packwiz actual: crea
o modifica metadatos, versiones e índices, y puede copiar archivos de
configuración incluidos en el pack. Hazla en una carpeta nueva o guarda una
copia de seguridad si no quieres reemplazar archivos existentes.

## Exportar a una plataforma

Desde la carpeta del pack, ejecuta el comando correspondiente:

```sh
packwiz modrinth export
packwiz curseforge export
```

Esto genera un `.mrpack` de Modrinth o un `.zip` de CurseForge. Puedes elegir la
ubicación con `-o <archivo-o-directorio>`. La exportación de CurseForge incluye
por defecto los archivos para el cliente; para un pack de servidor usa
`--side server`.

Antes de exportar, Packwiz revisa los metadatos y actualiza el índice. Para que
las plataformas puedan resolver los mods, el modo estricto requiere una
referencia válida al archivo de destino para cada mod administrado. Si falta,
Packwiz detiene la exportación e indica qué resolver.

## Vincular un mismo archivo entre CurseForge y Modrinth

Si un pack tiene referencias de una sola plataforma, intenta completar las
referencias faltantes para todos los mods:

```sh
packwiz link --all
```

También puedes indicar el archivo de la otra plataforma para un mod concreto:

```sh
packwiz link sodium --curseforge https://www.curseforge.com/minecraft/mc-mods/sodium/files/ID
packwiz link sodium --modrinth https://modrinth.com/mod/sodium/version/ID
```

La vinculación verifica que el archivo tenga **exactamente el mismo contenido**
en ambas plataformas. Un nombre o número de versión coincidente no basta. Las
búsquedas pueden requerir acceso a la API de CurseForge; si una consulta falla,
revisa el mensaje de error y la configuración de la compilación que estás
usando.

## Exportar archivos sin referencia de plataforma

Puedes permitir explícitamente que archivos sin referencia se empaqueten como
overrides:

```sh
packwiz curseforge export --allow-overrides
packwiz modrinth export --allow-overrides
```

La plataforma de destino puede rechazar esos archivos. Usa esta opción solo si
entiendes esa limitación; los overrides locales de configuración y recursos no
son lo mismo que permitir mods sin referencia.
