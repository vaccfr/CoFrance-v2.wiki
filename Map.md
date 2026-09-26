# Map GeoJSON

Schema file: `.github/schema/map.schema.json`<br>
Target files: GeoJSON map files under `maps/`

## Purpose

Describes one map layer: its geometry, how CoFrance draws it, and when it is shown. Every file
listed in [Manifest](Manifest) is loaded at start-up and can be toggled from the maps menu.

The plugin reads the styling, activation and zoom keys documented below. Any other property is
kept but ignored, so a file can carry extra metadata and stay valid GeoJSON for external editors.

## File Layout

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `FeatureCollection`. |
| `features` | `array[Feature]` | Yes | The features this map draws. |
| `zoomin` | `integer` | No | Zoom range applied to every feature that does not set its own. See [Zoom Range](#zoom-range). |
| `zoomout` | `integer` | No | Same, for the other end of the range. |
| `$schema` | `string` | No | Schema URI, for editor validation. |
| `version` | `string` | No | Semantic version `X.Y.Z`, maintained by the repository workflow. Not read by the plugin. |
| `name` | `string` | No | Free text. Not displayed. |
| `crs` | `object` | No | Ignored. Coordinates are always WGS84. |

The name shown in the maps menu comes from the file path, not from `name`: a file at
`maps/LFFF/LFPG/Carte_EL.geojson` is listed as `LFFF/LFPG/Carte_EL`.

## Feature Object (`features[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `Feature`. |
| `geometry` | `object` | Yes | GeoJSON geometry. Coordinates are `[longitude, latitude]`. |
| `properties` | `object` | Yes | Drawing, zoom and activation keys. |

### Geometry Types

| Type | Drawn as |
|---|---|
| `Polygon`, `MultiPolygon` | Area filled with `fillStyle` and outlined with `lineStyle`. |
| `LineString`, `MultiLineString` | Line using `lineStyle`. |
| `MultiPoint` | A symbol and/or a label at every coordinate, from `pointStyle` and `textStyle`. |
| `Point` | **Nothing is drawn.** Use a `MultiPoint` holding a single coordinate instead. |

### Feature Properties

| Property | Type | Default | Function |
|---|---|---|---|
| `z-index` | `integer` | `4` | Draw order, lowest first. Sector level labels are drawn at `2`. |
| `zoomin` / `zoomout` | `integer` | - | Zoom range for this feature. See [Zoom Range](#zoom-range). |
| `lineStyle` | `object` | - | Line and outline appearance. |
| `fillStyle` | `object` | - | Polygon fill appearance. |
| `pointStyle` | `object` | - | Symbol drawn at each `MultiPoint` coordinate. |
| `textStyle` | `object` | - | Label drawn at each `MultiPoint` coordinate. |
| `activation` | `object` | - | Conditions deciding whether the feature is drawn at all. See [Activation](#activation). |

Colours are `[red, green, blue]` arrays with values from 0 to 255. A malformed colour falls back
to the default.

#### `lineStyle`

| Property | Type | Default | Function |
|---|---|---|---|
| `width` | `number` | `1` | Width in pixels, truncated to a whole number, never below 1. |
| `color` | `[int, int, int]` | `[54, 54, 54]` | Line colour. |
| `dashArray` | `[number, number]` | - | Dash length and gap length. Present means dashed, absent means solid. |

A polygon without `lineStyle` is filled without an outline. A line without `lineStyle` is drawn
with the defaults above.

#### `fillStyle`

| Property | Type | Default | Function |
|---|---|---|---|
| `color` | `[int, int, int]` | `[65, 65, 65]` | Fill colour. |
| `opacity` | `number` | `1.0` | `0.0` fully transparent to `1.0` fully opaque. |

#### `pointStyle`

| Property | Type | Default | Function |
|---|---|---|---|
| `type` | `string` | - | Symbol name, see [Symbols](#symbols). An unknown name draws nothing. |
| `color` | `[int, int, int]` | `[255, 255, 255]` | Symbol colour. |

#### `textStyle`

| Property | Type | Default | Function |
|---|---|---|---|
| `text` | `string` | - | Label text. `\n` starts a new line. |
| `fontSize` | `integer` | `10` | Font height in pixels, also used as the line spacing. |
| `fontFamily` | `string` | system default | Font name, for example `Arial`. |
| `fontWeight` | `integer` | `400` | `400` normal, `700` bold. |
| `color` | `[int, int, int]` | `[255, 255, 255]` | Text colour. |

The first line is centred on the coordinate and further lines follow below it.

A name in braces is replaced by the frequency of that sector's current owner, taken from
[Sector Ownership](Sector-Ownership). It resolves to nothing while the sector is offline.

```json
"textStyle": { "text": "DEG\n{LFFFDEG}", "fontSize": 12, "color": [110, 119, 103] }
```

## Symbols

Values accepted by `pointStyle.type`:

**Shapes**
`point`, `circle`, `square`, `diamond`, `diamond_cross`, `circle_cross`, `cross`, `cross_large`,
`x`, `asterix`, `triangle_hollow`, `triangle_filled`, `triangle_hollow_thick_bottom_border`,
`triangle_with_circle_rings`, `circle_with_outer_rings`

**Navaids**, following ICAO chart symbology
`vor`, `vor_dme`, `dme`, `ndb`, `navaid` (unspecified navaid), `tacan`, `vortac`, plus the older
`vor_classic` and `ndb_classic`

**Aerodromes**
`aerodrome` (unpaved runway or landing strip), `aerodrome_paved` (paved runway), and
`aerodrome_ticks` / `aerodrome_paved_ticks` for the same two with tick marks

Symbols are drawn at a fixed pixel size and do not scale with the zoom.

## Zoom Range

`zoomin` and `zoomout` limit a feature to a range of zoom levels, on the same scale as saved
views. A higher level means further zoomed in.

| Property | Function |
|---|---|
| `zoomin` | Lowest level at which the feature is drawn. Zoom in to reveal it. |
| `zoomout` | Highest level at which the feature is drawn. It disappears once you zoom past it. |

Set both to bound the range on both sides, keeping `zoomin` lower than or equal to `zoomout`.
Set on the file, the range applies to every feature; a feature carrying its own value overrides
the file's. Features without either value are drawn at every zoom.

Approximate scale, for a 4:3 window over central France:

| View width | 5 NM | 10 | 20 | 40 | 80 | 150 | 300 | 600 | 1200 | 2400 |
|---|---|---|---|---|---|---|---|---|---|---|
| Zoom level | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 |

```json
"properties": { "zoomin": 8 }
```

## Activation

Without an `activation` object a feature is always drawn. With one, it is drawn only while the
conditions below hold. A feature whose `activation` holds no recognised condition is never drawn.

| Condition | Type | Function |
|---|---|---|
| `activeRunways` | `object` | Drawn while at least one of the listed runways is active. |
| `unactiveRunway` | `object` | Drawn while none of the listed runways is active. Also accepted as `unactiveRunways`. |
| `sectorOwnedByMe` | `array[string]` | Drawn while I own any of the listed sectors. |
| `sectorOwnedByOthers` | `array[string]` | Drawn while any of the listed sectors is owned by another controller. |

### Runway conditions

Both runway conditions take the same shape: airport ICAO codes, each with `dep` for departure
runways and `arr` for arrival runways. Either list may be omitted.

```json
"activation": {
  "activeRunways": { "LFPG": { "dep": ["27L"], "arr": ["27R"] } }
}
```

`unactiveRunway` is the opposite of `activeRunways`: it is satisfied while none of the runways it
lists is active in the role given.

```json
"activation": {
  "unactiveRunway": { "LFPG": { "arr": ["26L"] } }
}
```

### Sector conditions

Sector names come from [Sector Ownership](Sector-Ownership). Joining names with `+` inside one
entry requires all of them at once, while separate entries are alternatives. Below, the feature
is drawn while I own both `LFFFUR` and `LFFFUH`, or `LFFFUZ` on its own:

```json
"activation": { "sectorOwnedByMe": ["LFFFUR+LFFFUH", "LFFFUZ"] }
```

### Combining conditions

- `activeRunways` and the sector conditions are alternatives: any one of them is enough to draw
  the feature.
- `sectorOwnedByMe` and `sectorOwnedByOthers` used together must both hold.
- `unactiveRunway` on its own draws the feature while none of its runways is active. Alongside
  any other condition it only removes the feature: the others decide, and the feature is hidden
  as soon as one of the listed runways becomes active.

## Full Example

```json
{
  "type": "FeatureCollection",
  "name": "LFPG ILS 27",
  "version": "1.0.0",
  "zoomin": 7,
  "features": [
    {
      "type": "Feature",
      "properties": {
        "z-index": 3,
        "lineStyle": { "color": [101, 129, 101], "width": 1, "dashArray": [3, 4] },
        "activation": {
          "activeRunways": { "LFPG": { "arr": ["27R"] } },
          "unactiveRunway": { "LFPG": { "arr": ["26L"] } }
        }
      },
      "geometry": {
        "type": "LineString",
        "coordinates": [[2.35, 49.02], [2.75, 49.02]]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "zoomin": 9,
        "pointStyle": { "type": "vor_dme", "color": [110, 119, 103] },
        "textStyle": { "text": "PGS", "fontSize": 11, "fontFamily": "Arial", "color": [110, 119, 103] }
      },
      "geometry": {
        "type": "MultiPoint",
        "coordinates": [[2.5478, 49.0125]]
      }
    }
  ]
}
```

## Notes

- Every subdirectory of `maps/` is watched: saving a map file reloads it and reports
  `Maps reloaded`, without restarting EuroScope.
- A map only appears in the menu once it is listed in [Manifest](Manifest).
- Features outside the visible area are skipped automatically, so a large map costs nothing while
  it is off screen.
