# Installation

You need:

- World of Warcraft Forever (the `_forever_` client)
- A Logitech MX Keypad and **Logi Options+** with plugin support (Logi Plugin Service 6.4 or newer)
- macOS or Windows (only macOS is tested so far)

Get both files from the [latest release](https://github.com/osro/MXKeypadForever/releases/latest):

| File | What it is |
|---|---|
| `MXKeypadForever-addon-vX.Y.Z.zip` | the WoW addon |
| `MXKeypadForever-plugin-vX.Y.Z.lplug4` | the Options+ plugin |
| `checksums.txt` | SHA-256 of both, to check the downloads |

## 1. The addon

Unzip `MXKeypadForever-addon-vX.Y.Z.zip` into WoW Forever's AddOns folder. You
should end up with an `AddOns/MXKeypadForever/` folder (containing
`MXKeypadForever.toc`):

- macOS: `/Applications/World of Warcraft/_forever_/Interface/AddOns/`
- Windows: `C:\Program Files (x86)\World of Warcraft\_forever_\Interface\AddOns\`
  (your install may be elsewhere)

Start WoW Forever and make sure **MX Keypad Forever** is enabled in the AddOns
list on the character screen.

## 2. The plugin

Double-click `MXKeypadForever-plugin-vX.Y.Z.lplug4`.

On macOS, `.lplug4` files open in Logitech's **LogiPluginServiceTool**, which
comes with Options+ and installs the plugin. (Checked: the file type belongs to
that tool on a Mac with Options+. Not checked: installing from the release file
from start to finish, and Windows.)

If the plugin doesn't appear in Options+, restart the Logi Plugin Service or
Options+.

## 3. Options+

See [[Getting Started]] for putting the actions on the keys.

## Updating

Replace the `MXKeypadForever` AddOns folder with the new zip's folder, and
double-click the new `.lplug4`. Your slots are kept: they live in WoW's saved
variables, not in the addon folder.

## Building from source

For developers. You need the [.NET 10 SDK](https://dotnet.microsoft.com/download)
and the Logi plugin tool:

```bash
dotnet tool install --global LogiPluginTool
```

- **Addon:** copy or symlink `addon/MXKeypadForever` into the AddOns folder.
  For example, on macOS from the repository folder:

  ```bash
  ln -s "$PWD/addon/MXKeypadForever" "/Applications/World of Warcraft/_forever_/Interface/AddOns/MXKeypadForever"
  ```

- **Plugin:** building it in `plugin/MXKeypadForever` also installs it: the build
  writes a link file into the Logi Plugin Service's `Plugins` folder and asks the
  service to reload the plugin.

  ```bash
  cd plugin/MXKeypadForever && dotnet build -c Release
  ```

- **Release files:** `tools/build-release.sh` builds the same zip and `.lplug4`
  as a release into `dist/` (see [[Releasing]]).
