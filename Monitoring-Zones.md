# Monitoring Zones Schema

Schema file: `.github/schema/monitoring_zones.schema.json`<br>
Target file: `maps/monitoring_zones.geojson`

## Purpose

Defines monitoring areas as a `FeatureCollection` of polygon or multipolygon features with altitude bounds.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `FeatureCollection`. |
| `name` | `string` | No | Dataset/layer name. |
| `version` | `string` | Yes | Semantic version `X.Y.Z`. |
| `crs` | `object` | No | CRS metadata object. |
| `features` | `array[Feature]` | Yes | Monitoring zone features. |

## `crs` Object

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | CRS descriptor type. |
| `properties` | `object` | Yes | CRS details object. |
| `properties.name` | `string` | Yes | CRS name. |

No extra fields are allowed inside `crs`.

## Feature Object (`features[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `type` | `string` | Yes | Must be `Feature`. |
| `properties` | `object` | Yes | Zone metadata and altitude limits. |
| `geometry` | `object` | Yes | Polygonal geometry of the zone. |

### Feature `properties`

| Property | Type | Required | Function |
|---|---|---|---|
| `name` | `string` | Yes | Monitoring zone identifier/name. |
| `upper_altitude` | `number` | Yes | Upper altitude bound. |
| `lower_altitude` | `number` | Yes | Lower altitude bound. |
| `floor_altitude` | `number` | No | Optional floor altitude value. |

Additional feature property fields are allowed.

## Geometry Types

- `Polygon`
- `MultiPolygon`

Both require numeric `[lon, lat]` pairs (`maxItems: 2`).

## Validation Rules

- Root requires `type` and `features`.
- Feature objects are strict (`additionalProperties: false`).
- Geometry must be `Polygon` or `MultiPolygon`.

## Small JSON Example

```json
{
        "$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/monitoring_zones.schema.json",
	"type": "FeatureCollection",
	"version": "1.0.0",
	"features": [
		{
			"type": "Feature",
			"properties": {
				"name": "ZONE_A",
				"upper_altitude": 195,
				"lower_altitude": 95
			},
			"geometry": {
				"type": "Polygon",
				"coordinates": [
					[[2.0, 48.0], [2.2, 48.0], [2.2, 48.2], [2.0, 48.0]]
				]
			}
		}
	]
}
```
