# Sector Levels Schema

Schema file: `.github/schema/sector_levels.schema.json`<br>
Target file: `maps/sector_levels.geojson`

## Purpose

Defines sector level labels position, style and their vertical ownership layers in a `FeatureCollection`.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `FeatureCollection`. |
| `name` | `string` | No | Dataset name. |
| `version` | `string` | Yes | Semantic version `X.Y.Z`. |
| `crs` | `object` | No | Coordinate reference system metadata. |
| `features` | `array[Feature]` | Yes | Sector level point features. |

## Feature Object (`features[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `Feature`. |
| `properties` | `object` | Yes | Sector naming and layer stack data. |
| `geometry` | `object` | Yes | Point geometry for label/location. |

### Feature `properties`

| Property | Type | Required | Function |
|---|---|---|---|
| `size` | `number` | No | Optional display size/weight. |
| `name` | `string` | Yes | Sector or sector-group name. |
| `combine` | `array[string]` | No | Optional combine/merge references. |
| `layers` | `array[layer]` | Yes | Vertical layer definitions. |

### Layer Object (`properties.layers[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `upperAlt` | `number` | Yes | Upper altitude of this layer. |
| `lowerAlt` | `number` | Yes | Lower altitude of this layer. |
| `ownership` | `string` | Yes | Owning sector/controller id (`^[A-Z0-9-_]+$`). |
| `prefixCallsign` | `string` | No | Optional callsign prefix to match in order to display label. |
| `darkLabel` | `boolean` | No | Optional label color hint. |
| `combine` | `array[string]` | No | Optional combine references for this layer to hide label if same bound as combined label. |

No additional fields are allowed in each layer object.

### Geometry

`geometry.type` must be `Point` with two numeric coordinates.

## Validation Rules

- Root requires `type` and `features`.
- Feature-level `properties` requires `name` and `layers`.
- Layer-level required: `upperAlt`, `lowerAlt`, `ownership`.

## Small JSON Example

```json
{
	"type": "FeatureCollection",
	"version": "1.0.0",
	"features": [
		{
			"type": "Feature",
			"properties": {
				"name": "LSE1",
				"layers": [
					{
						"upperAlt": 355,
						"lowerAlt": 245,
						"ownership": "LFBB_CTR"
					}
				]
			},
			"geometry": {
				"type": "Point",
				"coordinates": [1.3, 43.6]
			}
		}
	]
}
```
