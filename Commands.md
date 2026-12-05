# Commands

`/mxk` or `/mxkeypadforever`. Slot numbers are 1–9 on the page shown in the
window; `page:slot` (for example `2:4`) works in every command.

| Command | What it does |
|---|---|
| `/mxk` | Show or hide the window (`/mxk show`, `/mxk hide` also work) |
| `/mxk set 1 Fireball` | Put a spell (name or spell ID) in slot 1 |
| `/mxk set 2:4 Moonfire` | Put a spell in page 2, slot 4 |
| `/mxk set 2 item Hearthstone` | Put an item (name or item ID; a name must be in your bags or cache) in slot 2 |
| `/mxk set 3 macro Mount` | Put a macro in slot 3 |
| `/mxk clear 4` | Empty slot 4 |
| `/mxk key 5 CTRL-SHIFT-F5` | Change slot 5's key combo |
| `/mxk keys reset` | Back to the default combos for every page |
| `/mxk page 2` | Show page 2 in the window |
| `/mxk pages 4` | Use 4 pages (1–5; default 3) |
| `/mxk list` | Print the version, the profile, and every page's slots and keys |
| `/mxk reload` | Save & Reload: reload the UI so WoW writes your slots and the keypad updates |
| `/mxk minimap` | Show or hide the minimap button |
| `/mxk version` | Show the addon version |

Anything else prints the list of commands.

Slot and key changes are refused in combat (`Can't change slots in combat.`), and
`/mxk reload` is not available in combat. After a change, the addon reminds you
to Save & Reload so the keypad updates.

## The window and minimap button

- **Minimap button:** left-click shows or hides the window; drag it around the
  minimap rim. It's also in the addon compartment menu.
- **Window:** drag it by its background to move it; Escape closes it.
- **Slots:** drag something in, right-click to clear, drag to another slot to
  move or swap.
