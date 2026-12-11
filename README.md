Pixel UI Kit
Menu and HUD chrome: 47 original 16x16 sprites, drawn in code (CC0). Palette: 16 colours.

Files:
- sprites/: 16px PNG per sprite
- ui-kit-pixel-sheet.png: 128x128 sheet, 8 columns x 8 rows of 16px cells (rows 6-7 are blank)
- preview.png: sheet at 4x for a quick look
- manifest.json, LICENSE.txt, ui-kit-pixel.zip

Scope: buttons, 9-slice panel, frame, bars, cursors, slot, checkbox, radio, tabs, scroll bar, badges. Icons are in the separate ui-icons pack.

Notes: 16px cells only (no 32px or x4 versions yet). Panel and frame parts are simple bevels.

| Sprite | File |
| --- | --- |
| btn_normal | sprites/btn_normal.png |
| btn_hover | sprites/btn_hover.png |
| btn_pressed | sprites/btn_pressed.png |
| btn_disabled | sprites/btn_disabled.png |
| btn_selected | sprites/btn_selected.png |
| btn_danger | sprites/btn_danger.png |
| btn_go | sprites/btn_go.png |
| btn_info | sprites/btn_info.png |
| panel_tl | sprites/panel_tl.png |
| panel_t | sprites/panel_t.png |
| panel_tr | sprites/panel_tr.png |
| panel_l | sprites/panel_l.png |
| panel_c | sprites/panel_c.png |
| panel_r | sprites/panel_r.png |
| panel_bl | sprites/panel_bl.png |
| panel_b | sprites/panel_b.png |
| panel_br | sprites/panel_br.png |
| frame_tl | sprites/frame_tl.png |
| frame_t | sprites/frame_t.png |
| frame_tr | sprites/frame_tr.png |
| frame_l | sprites/frame_l.png |
| frame_r | sprites/frame_r.png |
| frame_bl | sprites/frame_bl.png |
| frame_b | sprites/frame_b.png |
| frame_br | sprites/frame_br.png |
| bar_track_l | sprites/bar_track_l.png |
| bar_track_m | sprites/bar_track_m.png |
| bar_track_r | sprites/bar_track_r.png |
| bar_fill_red | sprites/bar_fill_red.png |
| bar_fill_green | sprites/bar_fill_green.png |
| bar_fill_blue | sprites/bar_fill_blue.png |
| bar_fill_gold | sprites/bar_fill_gold.png |
| cursor_arrow | sprites/cursor_arrow.png |
| cursor_ibeam | sprites/cursor_ibeam.png |
| cursor_cross | sprites/cursor_cross.png |
| slot_off | sprites/slot_off.png |
| slot_on | sprites/slot_on.png |
| check_off | sprites/check_off.png |
| check_on | sprites/check_on.png |
| radio_off | sprites/radio_off.png |
| radio_on | sprites/radio_on.png |
| tab_off | sprites/tab_off.png |
| tab_on | sprites/tab_on.png |
| scroll_track | sprites/scroll_track.png |
| scroll_thumb | sprites/scroll_thumb.png |
| badge_red | sprites/badge_red.png |
| badge_green | sprites/badge_green.png |

Rebuild: node scripts/ui-kit-pixel-gen.mjs
No random numbers: the drawing is fixed code, so the output is the same on each run.
