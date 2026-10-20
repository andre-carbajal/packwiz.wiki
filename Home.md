# packwiz User Guide

A practical guide to creating, maintaining, and sharing Minecraft modpacks with packwiz from the command line.

## Guides

- [Getting started](Getting-Started): create a pack and add, update, or remove files.
- [Importing and exporting](Importing-and-Exporting): work with CurseForge and Modrinth packs and link files across platforms.
- [Command reference](Commands): every command, alias, and global option.

## How a pack is organized

Run commands from the folder containing `pack.toml`. Packwiz stores pack information in TOML files:

- `pack.toml`: the pack name and version, plus its Minecraft and mod-loader versions.
- `index.toml`: an index of the pack's files.
- `*.pw.toml`: metadata for each externally managed file, such as its source, version, and update settings.

You can version these metadata files and any local files you want to include, such as configurations. You do not need to add CurseForge- or Modrinth-managed JARs to your Git repository.

Packwiz does not install the game or act as a launcher. It can export a pack for a platform or serve it locally for testing. For player installation and automatic updates with packwiz-installer, see the [official guide](https://packwiz.infra.link/tutorials/installing/packwiz-installer/).

## Typical workflow

```sh
packwiz init
packwiz modrinth add sodium
packwiz list
packwiz update --all
packwiz modrinth export
```

Choose Minecraft and mod-loader versions that are compatible with the mods you plan to add.
