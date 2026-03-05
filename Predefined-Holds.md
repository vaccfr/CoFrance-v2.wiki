# Predefined Holds Schema

Schema file: `.github/schema/predefined_holds.schema.json`<br>
Target file: `predefined_holds.json`

## Purpose

Defines predefined holds with their vertical limits, grouped by scope (Callsign prefix), then by hold name.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI used by validators/editors. |
| `version` | `string` | Yes | Config version in semantic format `X.Y.Z`. |
| `<group_key>` | `object` | No | Dynamic container for a set of holds (for example `LFEE_`, `LFMM_`). |

## Group Object (`<group_key>`)

Every property inside a group is a hold identifier.

| Property | Type | Required | Function |
|---|---|---|---|
| `<hold_name>` | `object` | No | Defines altitude limits for one hold. |

## Hold Object (`<hold_name>`)

| Property | Type | Required | Function |
|---|---|---|---|
| `upperfl` | `number` | Yes | Upper **flight level** bound for the hold. |
| `lowerfl` | `number` | Yes | Lower **flight level** bound for the hold. |

No additional fields are allowed inside a hold object.

## Validation Rules

- `version` must match `^\d+\.\d+\.\d+$`.
- Both `upperfl` and `lowerfl` are mandatory for each hold.
- Extra fields in hold objects are rejected.

## Small JSON Example

```json
{
	"$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/predefined_holds.schema.json",
	"version": "1.0.0",
	"PAR_": {
		"LORNI": {
			"upperfl": 170,
			"lowerfl": 70
		}
	}
}
```
