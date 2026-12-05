# Key Combos

Each slot is cast through a key combo. The Options+ action for the slot sends the
combo, and the addon binds it in WoW to a hidden button that casts the slot.

Default combos, slot *n* = 1–9 on each page:

| Page | Default combo | Slot 1 example |
|---|---|---|
| 1 | `ALT-CTRL-SHIFT-F`*n* | `ALT-CTRL-SHIFT-F1` |
| 2 | `ALT-CTRL-F`*n* | `ALT-CTRL-F1` |
| 3 | `ALT-SHIFT-F`*n* | `ALT-SHIFT-F1` |
| 4 | `ALT-CTRL-SHIFT-`*n* (number row) | `ALT-CTRL-SHIFT-1` |
| 5 | `ALT-CTRL-SHIFT-NUMPAD`*n* | `ALT-CTRL-SHIFT-NUMPAD1` |

`CTRL-SHIFT-F1`…`F9` is left free on purpose.

## Changing a combo

```
/mxk key 5 CTRL-SHIFT-F5
/mxk key 2:1 ALT-CTRL-F1
/mxk keys reset
```

A combo is any of `ALT`, `CTRL` and `SHIFT`, plus one of `F1`–`F24`, `A`–`Z`,
`0`–`9` or `NUMPAD0`–`NUMPAD9`. Modifiers can be written in any order and case
(`shift-ctrl-f5` works). The same combo can't be used by two slots.

The plugin reads the combos from the same saved file, so after **Save & Reload**
the keypad sends the new combo. Combos are shared by all your characters.

## Conflicts

- **In WoW:** the addon warns you if a combo is also bound to something else in
  WoW. While the addon is loaded, its binding takes priority.
- **Outside WoW:** the combos for pages 2–5 are assumed to be free in macOS and
  Windows, but that hasn't been checked for every setup. If a key doesn't cast,
  look up its combo with `/mxk list` and change it.
- Bindings can't change in combat; changes wait until combat ends.
