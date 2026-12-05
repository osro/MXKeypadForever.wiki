# Troubleshooting

## The plugin doesn't show in Options+

- Restart the Logi Plugin Service or Options+.
- To rule out plugin support on your keypad, try the tiny `KeypadTest` plugin from
  the repository (`plugin/KeypadTest`, one press-counter key).
- The plugin shows a warning status if it can't find WoW's saved file for the
  addon (`MXKeypadForever.lua`). Log in to WoW once with the addon enabled and
  `/reload`, or tell the plugin where WoW is (below).

## Pressing a key doesn't cast

- WoW must be the app in front: the key combo goes to the frontmost app.
- Check the slot's combo with `/mxk list`, and check that nothing else on your
  system uses that combo (see [[Key Combos]]).
- Fallback: in Options+, give the key the same combo as a plain keyboard
  shortcut. The key keeps casting but loses the live icon.

## The key shows the old spell, or no name or icon

- Click **Save & Reload** in the window (or `/mxk reload`). WoW writes its saved
  file only on reload, logout or exit.
- The keypad always shows the character played most recently.
- Icons: see [[Spell Icons]]. A plain tile with dots is still downloading; without
  internet, icons not yet cached stay plain tiles.

## The keypad's page buttons don't change pages

The page buttons only flip between pages that exist in the active Options+
profile (the **MX Keypad Forever** profile while WoW is in front). A new profile
has one page. Add pages and put the **More pages** actions on them, as described
in [[Pages and Keypad Setup]].

## Nothing changes in combat

WoW blocks binding and secure-button changes in combat. Slot changes are refused
with a chat message, and the bindings are applied when combat ends.

## The plugin can't find WoW

The plugin looks for `_forever_/WTF/Account/*/SavedVariables/MXKeypadForever.lua`.
It checks these in order:

1. The plugin setting `wowPath`.
2. The environment variable `MXKEYPADFOREVER_WOW`.
3. The config file (`~/Library/Application Support/MXKeypadForever/config.txt`
   on macOS, `%APPDATA%\MXKeypadForever\config.txt` on Windows):

   ```
   # The WoW install folder, the _forever_ folder, or the .lua file itself
   wow=D:\Games\World of Warcraft
   # Optional: use only this account folder
   account=MYACCOUNT
   ```

4. The default install folders: `/Applications/World of Warcraft` on macOS;
   `C:\Program Files (x86)\World of Warcraft`, `C:\Program Files\World of Warcraft`
   and `D:\World of Warcraft` on Windows.

If several accounts have the file, the newest one wins.

## The plugin log

- macOS: `~/Library/Application Support/Logi/LogiPluginService/Logs/plugin_logs/MXKeypadForever.log`
- Windows: the matching `Logs\plugin_logs` folder under `%LOCALAPPDATA%\Logi\LogiPluginService\`

The log starts with the plugin version when it loads.

## Starting over

- **Key combos:** `/mxk keys reset`.
- **A slot:** `/mxk clear 1` or right-click it.
- **Everything:** with WoW closed, delete `MXKeypadForever.lua` (and its `.bak`)
  in `WTF/Account/<ACCOUNT>/SavedVariables/`. This removes the slots of all
  characters.
- **Icons:** delete the icon cache folder (see [[Spell Icons]]).

## The addon is "out of date"

The addon's TOC says `## Interface: 16001` (client 1.60.1). After a client update,
enable "Load out of date AddOns" or get a newer release.
