# Map GeoJSON Schema

Schema file: `.github/schema/map.schema.json`<br>
Target files: generic GeoJSON map files under `maps/`

## Purpose

Provides a generic `FeatureCollection` schema for map layers with flexible feature properties and common GeoJSON geometry types.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `type` | `string` | Yes | Must be `FeatureCollection`. |
| `name` | `string` | No | Human-readable map/layer name. |
| `version` | `string` | Yes | Semantic version `X.Y.Z`. |
| `crs` | `object` | No | Coordinate reference system definition. |
| `features` | `array[Feature]` | Yes | List of GeoJSON features. |

## `crs` Object

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | CRS descriptor type. |
| `properties` | `object` | Yes | CRS attributes, including name. |
| `properties.name` | `string` | Yes | CRS name value. |

## Feature Object (`features[]`)

| Property | Type | Required | Function |
|---|---|---|---|
| `type` | `string` | Yes | Must be `Feature`. |
| `properties` | `object` | Yes | Metadata for the feature. |
| `geometry` | `object` | Yes | GeoJSON geometry payload. |

### Feature `properties` keys

| Property | Type | Required | Function |
|---|---|---|---|
| `uuid` | `string` | No | Feature unique identifier. |
| `type` | `string` | No | Domain type/category marker. |
| `name` | `string` | No | Human-readable feature name. |

Additional feature properties are allowed.

## Supported Geometry Types

- `Point`
- `MultiPoint`
- `LineString`
- `MultiLineString`
- `Polygon`
- `MultiPolygon`

Each geometry requires `type` and `coordinates` with numeric coordinate arrays constrained per GeoJSON shape.

## Validation Rules

- Root requires `type` and `features`.
- Root allows extra fields (`additionalProperties: true`).
- Feature object itself is strict (`additionalProperties: false`).
- Geometry is validated through `oneOf` across six supported geometry definitions.

## Small JSON Example

```json
{
	"type": "FeatureCollection",
	"name": "Sample Layer",
	"version": "1.0.0",
	"features": [
		{
			"type": "Feature",
			"properties": {
				"uuid": "f001",
				"name": "Reference Point"
			},
			"geometry": {
				"type": "Point",
				"coordinates": [2.35, 48.85]
			}
		}
	]
}
```
