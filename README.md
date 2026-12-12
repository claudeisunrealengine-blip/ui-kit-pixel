Pixel UI Kit (v1.1.0)
Fantasy/RPG menu and HUD chrome: 55 original 16x16 sprites, drawn in code (CC0). One 16-colour palette across the whole kit.

Look: stone-and-parchment panels with gilt trim and garnet corner plates, a gilded frame with sapphire studs, bevelled buttons with a 2 px lip, glossy bars, gem badges and outlined cursors. Light comes from the top-left throughout.

Files:
- sprites/: 16px PNG per sprite
- ui-kit-pixel-sheet.png: 128x128 sheet, 8 columns x 8 rows of 16px cells (row 7 is blank)
- mockup-1x.png (in the zip) / mockup.png (x3): a sample dialog built only from the kit's own cells
- preview.png: sheet at 4x for a quick look
- manifest.json, LICENSE.txt, ui-kit-pixel.zip

How to use:
- Panel: 9-slice. Corners panel_tl/tr/bl/br once each, repeat panel_t/b across, panel_l/r down, panel_c to fill. Every edge and the centre repeat seamlessly (texture period 16 px).
- Frame: same 9-slice layout with a transparent centre (no frame_c), for portraits and item slots.
- Buttons: btn_normal, btn_hover, btn_pressed (drops 2 px with an inner shadow), btn_disabled, btn_selected, plus btn_go, btn_danger, btn_info and btn_close.
- Bars: bar_track_l, repeat bar_track_m, bar_track_r. Fills (red, green, blue, gold) cover only the inner rows, so lay a fill cell straight over a bar_track_m cell. slider_knob sits on the same track.
- Controls: check_off/on, radio_off/on, tab_on/off (tab_on is open at the bottom so it joins the panel), scroll_track (repeats vertically) and scroll_thumb, slot_off/on, arrow_l/r.
- Cursors: cursor_arrow, cursor_hand, cursor_sword (hotspot top-left pixel), cursor_ibeam, cursor_cross (hotspot centre).

Scope: chrome for menus and HUDs. Icons are in the separate ui-icons pack. 16px cells only.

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
| tab_on | sprites/tab_on.png |
| tab_off | sprites/tab_off.png |
| scroll_track | sprites/scroll_track.png |
| scroll_thumb | sprites/scroll_thumb.png |
| badge_red | sprites/badge_red.png |
| badge_green | sprites/badge_green.png |
| badge_blue | sprites/badge_blue.png |
| badge_gold | sprites/badge_gold.png |
| cursor_hand | sprites/cursor_hand.png |
| cursor_sword | sprites/cursor_sword.png |
| slider_knob | sprites/slider_knob.png |
| btn_close | sprites/btn_close.png |
| arrow_l | sprites/arrow_l.png |
| arrow_r | sprites/arrow_r.png |

No random numbers: the drawing is fixed code, so the output is the same on each run.
