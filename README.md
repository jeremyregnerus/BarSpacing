# BarSpacing

A World of Warcraft: Forever addon that rearranges **Blizzard's default action-bar buttons** into a staggered, keyboard-inspired QWERTY layout without ElvUI. It also includes optional Shaman totem support and a few interface cleanup options.

**Version:** 0.13.0  
**Interface:** 16001

## Installation

1. Copy the `BarSpacing` folder into `World of Warcraft/_forever_/Interface/AddOns/` (the folder should contain `BarSpacing.lua` and `BarSpacing.toc`).
2. Enable the addon and Blizzard's relevant action bars.
3. In Edit Mode, configure Bars **1–3** with 12 buttons and **Bar 4** with 7 buttons (horizontal, one row). Set Bar 5 independently to your preferred arrangement, such as a 3 × 4 grid.
4. Exit Edit Mode and use `/reload`. The addon applies its layout at login and after Edit Mode closes; `/barspacing apply` or `/bs apply` manually refreshes it.

### Layout and bindings

| Blizzard bar | Button numbers | Intended key positions |
| --- | --- | --- |
| Bar 1 | 1–7 / 8–12 | `` ` ``, 1–6 / Q, W, R, T, Y |
| Bar 2 | 1–3 / 4–8 / 9–12 | A, G, H / Z, X, C, V, B / F1–F4 |
| Bar 3 | 1–4 / 5–9 / 10–12 | F5–F8 / Shift+1–5 / Shift+Q, Shift+W, Shift+R |
| Bar 4 | 1 / 2–3 / 4–7 | Shift+T / Shift+A, Shift+G / Shift+Z, Shift+X, Shift+C, Shift+V |
| Bar 5 | All | Managed entirely through Blizzard Edit Mode |

The addon **moves buttons; it does not remap or transfer your saved spells and regular action-button keybindings**. Assign the desired keys to their corresponding action slots in WoW settings. Gaps between keyboard groups and staggered rows are intentional. Bar 4 buttons 8–12 are unassigned/reserved.

## Settings

Edit the `SETTINGS` section near the beginning of `BarSpacing.lua`, then `/reload` after making changes.

```lua
local ENABLE_SHAMAN_TOTEMS = true
local CALL_OF_ELEMENTS_POSITION = "TILDE" -- "TILDE" or "F5"
local HIDE_UNUSED_TOTEM_BAR = true
local SHOW_TOTEM_KEYBINDS = true
local HIDE_MACRO_NAMES = true
local HIDE_STANCE_BAR = true
local TOTEM_BUTTON_SCALE = 1.0
local TOTEM_FLYOUT_SCALE = 1.2
local TOTEM_ARROW_SCALE = 1.2
local TOTEM_HOTKEY_OFFSET_X = 0
local TOTEM_HOTKEY_OFFSET_Y = 2
```

### Shaman Call of the Elements toggle

The native Shaman elemental flyout buttons occupy F1–F4. `CALL_OF_ELEMENTS_POSITION` chooses where the native **Call of the Elements** button and its preset flyout appear:

- `"TILDE"` (default): replaces **Bar 1, Button 1** (backtick/tilde position), leaving **Bar 3, Button 1 (F5)** available for a regular action.
- `"F5"`: replaces **Bar 3, Button 1 (F5)**, leaving **Bar 1, Button 1** available for a regular action.

The replacement inherits the original slot's assigned binding (or uses a fallback of `GRAVE` or `F5` if none is assigned). **Only the selected position is replaced; the other position is a normal action button.** Switch this option outside combat and reload. Totemic Recall may be placed on a regular action-bar slot (such as F6). The original Totem Bar's remaining artwork and Recall control can be hidden with `HIDE_UNUSED_TOTEM_BAR` without hiding its relocated totem controls.

### Other behavior

- `HIDE_MACRO_NAMES` hides macro name labels while leaving keybinding labels visible; includes Bar 5 visually, without changing its layout.
- `SHOW_TOTEM_KEYBINDS` displays the inherited bindings on Shaman's native totem buttons.
- `HIDE_STANCE_BAR` hides the native stance bar; normal action buttons and separately created stance macros are unaffected.
- The addon disables mouse input on the decorative `MainActionBar` parent during regular play so it cannot block repositioned buttons, and restores it when entering Edit Mode.

## Troubleshooting

- Protected action-button repositioning and binding changes are deferred during combat. Test new layouts after leaving combat.
- If Blizzard resets positions after an Edit Mode change, exit Edit Mode and use `/bs apply`.
- Enable Lua errors with `/console scriptErrors 1`, then `/reload`.
- This version is not yet verified in a running Forever client; validate the Call flyout, inherited binding, and ordinary F5 action after enabling `"TILDE"`.

## Version history

- **0.13.0:** Optional Call of the Elements flyout location: backtick/tilde or F5.
- **0.12.0:** Relocated the native Call flyout to F5; optionally hid the original Totem Bar remnants.
- **0.11.0:** Optional stance bar hiding and manual totem hotkey-font adjustments.
- **0.10.0:** Native totem button binding labels.
- **0.9.0:** Macro-name visibility option.
- **0.8.0:** Revised secondary action bar button assignments.
- **0.1.0:** Initial native Blizzard action-bar port of ElvUI_Spacing.
