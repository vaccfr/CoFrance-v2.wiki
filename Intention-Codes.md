# Intention Codes Schema

Schema file: `.github/schema/intention_codes.schema.json` <br>
Target file: `intention_codes.json`

## Purpose

Defines intention-code groups, including arrival airport lists and custom code mappings to either waypoints or destinations.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `version` | `string` | Yes | Config version in semantic format `X.Y.Z`. |
| `<callsign_prefix>` | `object` | No | Callsign prefix. |

## Group Object (`< callsign_prefix>`)

| Property | Type | Required | Function |
|---|---|---|---|
| `arrivals` | `array[string]` | No | List of ICAO arrival airport codes (`^[A-Z]{4}$`). |
| `customCodes` | `object` | No | Map of custom code names to code rules. |

## `customCodes` Item (`<custom_code_name>`)

Each custom code object must match exactly one of the following structures.

### Waypoint-based code

| Property | Type | Required | Function |
|---|---|---|---|
| `waypoint` | `array[string]` | Yes | Route waypoints for the code; each item must be 3 or 5 uppercase letters (`^(?:[A-Z]{3}|[A-Z]{5})$`). |

### Destination-based code

| Property | Type | Required | Function |
|---|---|---|---|
| `destination` | `array[string]` | Yes | Destination airport list; each item must be a 4-letter ICAO code (`^[A-Z]{4}$`). |

A custom code cannot contain both `waypoint` and `destination`.

## Validation Rules

- `version` pattern: `^\d+\.\d+\.\d+$`.
- Group keys are dynamic (`additionalProperties`).
- `customCodes.<name>` must satisfy a `oneOf`: waypoint-based or destination-based.
- In each `oneOf` branch, additional fields are not allowed.

## Small JSON Example

```json
{
	"$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/manifest.schema.json",
	"version": "1.0.0",
	"LFXX_": {
		"arrivals": ["LFPG", "LFPO"],
		"customCodes": {
			"LOR": {
				"waypoint": ["LORNI"]
			},
			"CDG": {
				"destination": ["LFPG"]
			}
		}
	}
}
```
