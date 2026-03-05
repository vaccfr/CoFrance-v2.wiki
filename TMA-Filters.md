# TMA Filters Schema

Schema file: `.github/schema/tma_filters.schema.json`
Target file: `maps/tma_filters.geojson`

## Purpose

Defines TMA filter zones as a `FeatureCollection` with altitude constraints and optional airport filters.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `type` | `string` | Yes | Must be `FeatureCollection`. |
| `name` | `string` | No | Dataset name. |
| `version` | `string` | Yes | Semantic version `X.Y.Z`. |
| `crs` | `object` | No | CRS metadata object. |
| `features` | `array[Feature]` | Yes | TMA filter features. |

## Feature Object (`features[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `Feature`. |
| `properties` | `object` | Yes | Filter metadata and altitude bounds. |
| `geometry` | `object` | Yes | Multipoint geometry defining filter points. |

### Feature `properties`

| Property | Type | Required | Function |
|---|---|---|---|
| `name` | `string` | Yes | Filter identifier/name. |
| `upper_altitude` | `number` | Yes | Upper altitude bound. |
| `lower_altitude` | `number` | Yes | Lower altitude bound. |
| `floor_altitude` | `number` | No | Optional floor altitude. |
| `destination_airports` | `array[string]` | No | Destination airport filters (`^[A-Z*]{4}$`). |
| `origin_airports` | `array[string]` | No | Origin airport filters (`^[A-Z*]{4}$`). |

No additional fields are allowed inside `properties`.

### Geometry

- `geometry.type` must be `MultiPoint`.
- `geometry.coordinates` is an array of `[lon, lat]` numeric pairs.

## Validation Rules

- Root requires `type` and `features`.
- Each feature requires `type`, `properties`, `geometry`.
- `version` pattern: `^\d+\.\d+\.\d+$`.

## Small JSON Example

```json
{
        "$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/tma_filters.schema.json",
	"type": "FeatureCollection",
	"version": "1.0.0",
	"features": [
		{
			"type": "Feature",
			"properties": {
				"name": "TMA_NORTH",
				"upper_altitude": 195,
				"lower_altitude": 55,
				"destination_airports": ["LFPG"]
			},
			"geometry": {
				"type": "MultiPoint",
				"coordinates": [[2.1, 49.0], [2.3, 49.1], [2.2, 48.9]]
			}
		}
	]
}
```
