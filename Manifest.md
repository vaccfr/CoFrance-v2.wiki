# Manifest Schema

Schema file: `.github/schema/manifest.schema.json`<br>
Target file: `maps/manifest.json`

## Purpose

Defines a versioned manifest where each dynamic key maps to an array of relative configuration file paths.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `version` | `string` | Yes | Manifest version in semantic format `X.Y.Z`. |
| `<folder>` | `array[string]` | No | Folder containing maps geojson. |

## Dynamic Array Item (`<manifest_group>[]`)

| Field | Type | Function |
|---|---|---|
| item | `string` | map geojson file name`). |

## Validation Rules

- `version` is required.
- `version` pattern: `^\d+\.\d+\.\d+$`.
- Any additional root key must be an array of strings.

## Small JSON Example

```json
{
	"$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/manifest.schema.json",
	"version": "1.0.0",
	"LFFF": [
		"LFPG Config EL",
		"LFPG Config WL"
	]
}
```
