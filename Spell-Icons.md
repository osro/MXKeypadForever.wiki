# Spell Icons

Each keypad key shows the slot's real WoW icon, with a thin frame and the slot
label in the top-left corner. Options+ prints the name under the key.

## Where the icons come from

The addon saves each slot's icon file ID. The plugin downloads that icon once from
[wago.tools](https://wago.tools), a community site that serves WoW's game files
by file ID, including WoW Forever builds:

```
https://wago.tools/api/casc/<iconFileId>?product=wowf
```

- **What is sent:** no account, no key and nothing about you; the requests use a
  generic User-Agent.
- **How often:** one request per icon, ever, at most two at a time, each with a
  10-second timeout and two retries. A failed icon isn't requested again for ten
  minutes, or until your next Save & Reload.
- **Format:** the plugin converts the icon from Blizzard's BLP format to PNG
  itself and caches it.

## The cache

- macOS: `~/Library/Application Support/Logi/LogiPluginService/PluginData/MXKeypadForever/icons/`
- Windows: `PluginData\MXKeypadForever\icons\` under the Logi Plugin Service data
  folder (not tested yet)

Delete a file there to fetch that icon again.

## Without an icon

Cached icons work offline. Until an icon is there, or if it can't be fetched,
the key is a plain dark tile with just its slot label, with three small dots
while it's downloading. Empty slots look the same, without the dots. The key
switches to the real icon by itself when it arrives.

## Turning downloads off

Set the plugin setting `webIcons` to `off`, or add this line to the plugin's
config file:

```
webicons=off
```

The config file is `~/Library/Application Support/MXKeypadForever/config.txt` on
macOS and `%APPDATA%\MXKeypadForever\config.txt` on Windows. Icons already in
the cache are still shown.

## About the art

The icon art belongs to Blizzard Entertainment. It's downloaded to your own
computer only, and isn't part of the repository, the addon or the plugin package.
wago.tools is an independent site and publishes no terms or rate limits for its
API; if it goes away, icons not yet cached stay plain tiles.
