# Getting started

## 1. Create a pack

Install packwiz using one of the options in the [README](https://github.com/andre-carbajal/packwiz#install), create a folder for your project, and run `init`:

```sh
mkdir my-modpack
cd my-modpack
packwiz init
```

The setup wizard asks for the pack name, author, version, Minecraft version, and mod loader, then creates the initial structure. Keep any local files you want to include in the pack here, such as configuration or resource files.

## 2. Add content

To find mods on a platform, provide a slug or URL; you can also start an interactive search:

```sh
packwiz modrinth add sodium
packwiz curseforge add sodium
```

Platform commands accept a URL, slug, ID, or search terms. If multiple versions match, packwiz lets you choose one. For projects published on GitHub, use `packwiz github add <URL-or-slug>`. For sites without a dedicated packwiz integration, use a direct URL:

```sh
packwiz url add "My file" "https://example.com/file.jar"
```

Use `url add` when the source does not have its own packwiz command. Direct URL entries do not offer the same update or version-selection features as the native integrations.

## 3. Review and maintain the pack

```sh
packwiz list
packwiz list --provider
packwiz list --side client
packwiz update sodium
packwiz update --all
packwiz remove sodium
```

The arguments for `update`, `remove`, `pin`, and `unpin` are metadata identifiers, which may differ from the displayed name. Find identifiers with `packwiz list --slug`. To keep a version from changing during `update --all`, pin it; unpin it to allow updates again:

```sh
packwiz pin sodium
packwiz unpin sodium
```

If you manually edit or move pack files, rebuild the index:

```sh
packwiz refresh
```

## 4. Save and share the project

When sharing the pack with Git, include `pack.toml`, `index.toml`, the `*.pw.toml` files, and any local files that belong in the pack. Files downloaded from the platforms do not need to be added to the repository. Back up an existing directory before importing another pack into it; see [Importing and exporting](Importing-and-Exporting).

## More help

```sh
packwiz --help
packwiz modrinth add --help
```

The first command lists the available commands. Append `--help` to any command to see its syntax and options.
