# GML GUI Creator

**A free, browser-based visual editor for GameMaker `Draw GUI` code.** Lay out your HUD by clicking and dragging, and copy clean, resolution-aware GML straight into your project — no install, no account, no dependencies. One HTML file.

🔗 **[Open the tool »](https://ganjaviruss.github.io/GML-GUI-Creator/)**

✦ Built with AI · part of the **[GML Tools](https://github.com/GanjaViruss)** suite

---

## Why

Hand-writing `Draw GUI` events is fiddly: magic-number positions that break at other resolutions, `draw_set_*` state that leaks into other draw events, and a lot of trial-and-error to line things up. This tool turns that into a visual layout you can see, then generates the code for you — with anchors that use `display_get_gui_width()` / `display_get_gui_height()` so your HUD scales correctly, and an automatic `draw_set_default()` so nothing leaks.

It's built for people who already write GML and want to lay out a HUD faster — not a replacement for knowing the language.

## Features

- **Visual canvas** with resolution presets (1920×1080, 1280×720, 640×360, 320×180, custom) and a live preview of your GUI.
- **Elements:** text (multi-line + shadow), rectangle, sprite, line, circle, and health bar (`draw_healthbar`).
- **Sprite modes:** `draw_sprite_ext` (scale + angle), `draw_sprite_stretched` (w × h), and `draw_sprite_part` (sub-region) — each with its own preview.
- **Resolution-aware anchors.** Anchor an element to a corner, edge or center and the generated code uses `display_get_gui_*()` instead of hard-coded pixels. Auto-anchor picks the nearest one for you.
- **Draw-to-create + resize handles.** Drag to size rectangles, bars, lines and circles as you place them; grab the green corner handle to resize.
- **Sprite library.** Upload your sprites, name them to match your GameMaker assets, then drag them onto the canvas. Referenced sprites in imported code link automatically by name.
- **Import existing code.** Paste a `Draw GUI` snippet and the tool rebuilds it on the canvas — it even resolves your own `var`s and `display_get_gui_*()` expressions (see below).
- **Clean output.** Per-element state is only emitted when it changes, and the code always ends with `draw_set_default()`.
- **Undo/redo, duplicate, nudge, layers, hide/show, grid snap, pan/zoom/pinch.** Everything saves locally in your browser.

## How to use

1. Set your **GUI resolution** (the size you pass to `display_set_gui_size`, or your window size).
2. Pick a tool and **click or drag** on the screen to draw an element.
3. Use the **Select** tool to move things, the green corner handle to resize, or arrow keys to nudge (Shift = 10 px).
4. Tweak in the **properties panel** — font, color, alpha, alignment, anchor, etc.
5. **Copy the generated code** and paste it into your object's Draw GUI event.

### Anchors

Anchors are the trick to clean, resolution-independent GUI code. Anchor an element to the center and the code emits `display_get_gui_width()/2`; anchor to the right edge and it emits `display_get_gui_width() - 8`. Move the resolution slider and your layout stays correct. The small green cross on a selected element shows its anchor point.

## Importing existing code

Paste a Draw GUI snippet and the tool rebuilds it visually. It reads positions from your code, so **paste the variable definitions too**, not just the draw line:

```gml
var _gui_w = display_get_gui_width();
var _x = _gui_w/2 + 70;
draw_sprite_stretched(s_bar, 0, _x, 100, 128, 64);
```

**What it can compute:** numbers, `+ - * / ( )`, `display_get_gui_width()/height()`, `sprite_get_width()/height(spr)`, and any `var _x = …` defined above the draw line.

**What it can't** (things that only exist while the game runs): arrays (`player_weapon[…]`), function calls (`func_draw_bar()`, `string()`), enums (`WEAPON_ID.X`), and `global.` values. Anything using those appears **red at 0,0** with the reason — replace it with a number (or add the missing `var`) and re-import, or just drag it into place. Text taken from a variable shows as `[expr]` so you can fix the wording.

Add your sprites to the library (named exactly as in GameMaker) before importing, so the preview shows the real images.

### Supported draw functions

`draw_text` · `draw_text_transformed` · `draw_rectangle` (+ `_colour`) · `draw_circle` · `draw_healthbar` · `draw_line` / `draw_line_width` · `draw_sprite` · `draw_sprite_ext` · `draw_sprite_stretched` (+ `_ext`) · `draw_sprite_part` (+ `_ext`) — plus the `draw_set_font/halign/valign/colour/alpha` state in between.

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+D` | Duplicate selected |
| `Delete` | Delete selected |
| Arrow keys | Nudge 1 px (`Shift` = 10 px) |
| Mouse wheel / pinch | Zoom |
| Drag empty space | Pan |

## Notes

- Everything runs locally in your browser. Your layout is saved to `localStorage` — uploaded sprite images are for preview only and are not saved.
- After updating the hosted version, hard-refresh with `Ctrl+Shift+R` (some browsers cache aggressively).
- Works on desktop and mobile (tap a sprite then tap the canvas to place it).

## License

MIT — free to use, modify and share.

---

*Built by [GanjaViruss](https://github.com/GanjaViruss) with Claude Opus 4.8 & Sonnet 4.6. Part of the [GML Tools](https://github.com/GanjaViruss) suite — small, focused, open-source tools for GameMaker developers.*
