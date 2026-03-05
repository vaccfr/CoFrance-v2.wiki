# Tag Formats Schema

Schema file: `.github/schema/tag_formats.schema.json`<br>
Target file: `tag_formats.json`

## Purpose

Defines named tag-format profiles and their rule sets, including filter conditions, styling, and layout tokens.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `version` | `string` | Yes | Schema/config version in semantic format `X.Y.Z`. |
| `tag_formats` | `array[TagFormat]` | No | List of tag format definitions. |

## Tag Format Object (`tag_formats[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `name` | `string` | No | Human-readable format name. |
| `rules` | `array[Rule]` | No | Rule list used to match flights and apply display settings. |

`additionalProperties` is allowed at this level.

## Rule Object (`rules[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `name` | `string` | No | Rule name. |
| `filtered` | `boolean` | No | Filter override flag (schema description notes code negates this value). |
| `conditions` | `object` | No | Matching conditions for flights. |
| `style` | `object` | No | Visual style overrides for matching tags/tracks. |
| `taglayouts` | `object` | No | Layout definition for main/minimised/extended tag rendering. |

Schema note: each rule has `required: ["name", "priority", "filtered"]` even though `priority` is not defined in `properties`.

## `conditions` Properties

| Property | Type | Function |
|---|---|---|
| `isArrival` | `boolean` | Match arrival flights. |
| `isDeparture` | `boolean` | Match departure flights. |
| `isIFR` | `boolean` | Match IFR flights. |
| `isVFR` | `boolean` | Match VFR flights. |
| `arrival_airports` | `array[string]` | Arrival ICAO/wildcard list (`^[A-Z*]{4}$`). |
| `departure_airports` | `array[string]` | Departure ICAO/wildcard list (`^[A-Z*]{4}$`). |
| `airports` | `array[string]` | Combined shorthand for arrival/departure airports (`^[A-Z*]{4}$`). |
| `arrival_runways` | `array[string]` | Arrival runway list (`01-36` + optional `L`/`R`). |
| `departure_runways` | `array[string]` | Departure runway list (`01-36` + optional `L`/`R`). |
| `runways` | `array[string]` | Combined runway shorthand (`01-36` + optional `L`/`R`). |
| `squawk` | `array[string]` | Squawk code/pattern list; wildcard `*` allowed (intended pattern `^[0-7*]{4}$`). |
| `points` | `array[string]` | Included waypoints/fixes; 3 or 5 chars with wildcard support. |
| `noPoints` | `array[string]` | Excluded waypoints/fixes; 3 or 5 chars with wildcard support. |
| `flightstate` | `array[string]` | Allowed flight states (`unconcerned`, `notified`, `transferin`, `assumed`, `transferredout`, `monitored`, `ghost`). |

`conditions` does not allow unknown keys.

## `style` Properties

| Property | Type | Function |
|---|---|---|
| `foreground_color` | `string` or `number` | Foreground text/symbol color. |
| `background_color` | `string` or `number` | Background color. |
| `conflict_group_color` | `string` or `number` | Conflict group highlight color. |
| `field_highlight_color` | `string` or `number` | Highlight color for fields. |
| `hovered_field_color` | `string` or `number` | Hover highlight color. |
| `track_symbol` | `enum` | Primary track symbol (`square`, `circle`, `triangle`, `diamond`, `cross`, `invertedtriangle`). |
| `track_symbol_fill` | `boolean` | Fill track symbol when true. |
| `history_trail_symbol` | `enum` | History marker symbol (`circle`, `dots`, `line`). |
| `track_symbol_subtext` | `string` | Up to 4 chars (`^[A-Z0-9]{0,4}$`). |
| `draw_detailed_background` | `boolean` | Enables detailed background rendering. |
| `draw_hovered_field` | `boolean` | Enables hovered field rendering. |

`style` does not allow unknown keys.

## `taglayouts` Properties

| Property | Type | Function |
|---|---|---|
| `tag_layout` | `array[token or object]` | Default full tag layout sequence. |
| `minimised_layout` | `array[token or object]` | Compact layout sequence. |
| `extended_layout` | `array[token or object]` | Expanded layout sequence. |
| `extended_tab_layouts` | `object` | Per-tab extended layouts. |

### `extended_tab_layouts` Properties

| Property | Type | Function |
|---|---|---|
| `tab_traj` | `array[token or object]` | Layout for trajectory tab. |
| `tab_info` | `array[token or object]` | Layout for info tab. |
| `tab_id` | `array[token or object]` | Layout for identification tab. |
| `tab_misc` | `array[token or object]` | Layout for miscellaneous tab. |

All layout arrays accept either:
- A known layout token string (large fixed enum in schema).
- A layout object (`type: object`) for custom structured entries.

## Validation Rules

- `version` pattern: `^\d+\.\d+\.\d+$`.
- `conditions`, `style`, `taglayouts`, and `extended_tab_layouts` are strict (`additionalProperties: false`).
- `tag_formats`, each format object, and each rule allow additional properties beyond declared keys.

## Small JSON Example

```json
{
        "$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/tag_formats.schema.json",
	"version": "1.0.0",
	"tag_formats": [
		{
			"name": "Default",
			"rules": [
				{
					"name": "Arrivals LFP*",
					"priority": 10,
					"filtered": false,
					"conditions": {
						"isArrival": true,
						"arrival_airports": ["LFP*"]
					},
					"style": {
						"foreground_color": "#FFFFFF",
						"background_color": "#204060",
						"track_symbol": "square"
					},
					"taglayouts": {
						"tag_layout": ["callsign", "afl", "wpt"]
					}
				}
			]
		}
	]
}
```
