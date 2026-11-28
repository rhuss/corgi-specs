# Data Model: Workspace Section Tint

## Preference: `workspace_tint`

| Field | Type | Default | Validation | Stored in |
| --- | --- | --- | --- | --- |
| `workspace_tint` | integer percent | `0` (Off) | integer in `0..100`; anything else reads as `0` | `viewer.json` (per viewer) |

- **Lifecycle**: read at viewer start by `preferences.parse()`. Previewed live while the setup slider moves (`CorgiSetup.previewSlider("workspace_tint", prefs)`). Saved on key step or drag release through the `Apply { kind: "workspace_tint", value }` path in `controller.applySetup`.

## Derived values (per frame, never stored)

| Name | Definition |
| --- | --- |
| `cap` | `clamp(0.6 * dist(colors.bg, colors.selected) / dist(colors.bg, colors.text), 0.02, 0.25)` |
| `section_bg` | `value === 0 ? colors.bg : blend(colors.bg, colors.text, value / 100 * cap)` |
| `ws_panel` | `value === 0 ? panel : Style(fg muted) + bgRgb(section_bg)` |
| `ws_hover_bg` | `bgRgb(mix(section_bg, colors.selected, 50))` |

`blend` is the fractional form of `palette.mix` (`a + (b - a) * t`, rounded per channel). It lives in `palette.ts` next to `mix`, so the 0.02 to 0.25 range isn't lost to whole-percent rounding.

## View state additions (`sidebar.View`)

| Field | Type | Set by | Meaning |
| --- | --- | --- | --- |
| `workspace_tint` | number | `render.ts` (preview-aware, like `corgi_intensity`) | slider value 0..100 |
| `workspace_hover` | number \| null | `render.ts` from `View.hit` tag `workspace` | absolute index of the hovered workspace |

## Setup model changes (`corgi_setup.ts`)

| Item | Change |
| --- | --- |
| `SliderId` | new: `"corgi_intensity" \| "workspace_tint"` |
| `Option.slider_id` | new, set when `slider` is set |
| `Line` `intensity` / `intensity_ends` | gain `slider: SliderId` |
| `Hit` `{ intensity: number }` | becomes `{ slider: SliderId; value: number }` |
| `intensity_drag` | becomes `slider_drag: { id: SliderId; value: number } \| null` |
| `Apply` | adds `{ kind: "workspace_tint"; value: number }` |
