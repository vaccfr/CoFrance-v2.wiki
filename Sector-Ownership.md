# Sector Ownership Schema

Schema file: `.github/schema/sector_ownership.schema.json`<br>
Target file: `maps/sector_ownership.json`

## Purpose

Defines sector ownership mapping: each sector key maps to one or more sorted owner identifiers.

## Root Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Schema URI for validation. |
| `version` | `string` | Yes | File version in semantic format `X.Y.Z`. |
| `<SECTOR_KEY>` | `array[string]` | No | Dynamic sector ownership list for a sector key matching `^[A-Z0-9-]+$`. |

## Dynamic Sector Property (`<SECTOR_KEY>`)

| Rule | Value |
|---|---|
| Key pattern | `^[A-Z0-9-]+$` |
| Value type | Array of owner ids |
| Minimum items | `1` |
| Item pattern | `^[A-Z0-9_]+$` |

Function: links each sector code to one or more controller/ownership identifiers.

## Validation Rules

- Root `additionalProperties: false`.
- Only `version`, `$schema`, and key names matching sector pattern are allowed.
- `version` pattern: `^\d+\.\d+\.\d+$`.

## Small JSON Example

```json
{
	"$schema": "https://example.com/sector_ownership.schema.json",
	"version": "1.0.0",
	"S1": ["LFBB_UN_CTR", "LFBB_CTR"],
	"LFML-TMA": ["LFML_APP", "LFMM_CTR"]
}
```
