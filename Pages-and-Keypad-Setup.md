# Pages and Keypad Setup

The addon has **3 pages** of 9 slots by default, and up to **5** (`/mxk pages 4`
sets the number; see [[Commands]]). Every slot on every page has its own key
combo ([[Key Combos]]), and all of them are bound in WoW at the same time. So the
keypad's page buttons only change which keys Options+ shows. Nothing has to sync,
and it works instantly, even in combat.

## In the game

- Pick a page with the arrows at the bottom left of the window (**Page 1/3**), or
  with `/mxk page 2`.
- Drag spells onto the slots as on page 1.
- **Moving between pages:** drag a slot onto a page arrow. The page turns and the
  spell stays on your cursor; drop it on a slot.

Dragging works like the action bars:

- Dropped on an empty slot, it moves there.
- Dropped on a filled slot, the two swap.
- Dropped anywhere else, its old slot stays empty.
- A spell from the spellbook dropped on a filled slot replaces it, and the old
  one goes onto your cursor.
- Key combos belong to the slot positions, so after a move each key casts what is
  now in its slot.
- Slots can't be moved in combat.

## In Options+

Each Options+ page has its own nine keys, and the keypad's page buttons flip
between the pages of the **active profile**. While WoW is in front, that's the
**MX Keypad Forever** (World of Warcraft) profile, not the global one. A new
profile has only one page, so the page buttons do nothing until you add more:

1. In WoW, `/reload` once, so the plugin knows how many pages the addon uses.
2. In Options+, select the MX Keypad and pick the **MX Keypad Forever** profile
   in the profile/application selector at the top (not "All applications").
3. Add a page to that profile (the page control next to the keys).
4. On the new page, drag **More pages › Page 2 › Page 2 · Slot 1 … Slot 9** onto
   the keys. Your page 1 keys stay as they are.
5. Repeat for page 3 and so on, with **Page 3**.

The **More pages** list only shows the pages the addon uses. After changing
`/mxk pages`, Save & Reload once.

The small label in the key's corner is the slot number on page 1 and
`page·slot` (for example `2·3`) on later pages.
