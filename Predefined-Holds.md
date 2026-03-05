# Predefined Holds Configuration

This page documents the `predefined_holds.json`, associated schema: `.github/schema/predefined_holds.schema.json`.

## Purpose

`predefined_holds.json` defines predefined holds per station and their altitude limits.

## Root Object

The root of the file is a JSON object.

### Standard Properties

| Property | Type | Required | Function |
|---|---|---|---|
| `$schema` | `string` | Yes | Optional schema URI used by editors/CI to validate the file against the JSON schema. |
| `version` | `string` | Yes | Configuration version in semantic format `X.Y.Z` (for example `1.0.3`). |

### Dynamic Properties (Level 1)

- Type: `object`
- Function: container/group for holds (example keys in current data: `PAR_`, `LFEE_`, `LFMM_`, `LFBO_`).

### Dynamic Properties (Level 2)

Inside each Level 1 group, any key is allowed and represents a specific hold.

- Type: `object`
- Function: defines the holds and its altitude limits for one hold.
- Required properties:
  - `upperfl` (`number`): upper altitude limit for the hold.
  - `lowerfl` (`number`): lower altitude limit for the hold.
- `additionalProperties: false` at this level, so no extra fields are allowed in a hold definition.

## Validation Rules

- The file must be a JSON object.
- `version` must match the regex `^\d+\.\d+\.\d+$`.
- Every hold object must contain both:
  - `upperfl` in Flight Level
  - `lowerfl` in Flight Level
- No additional keys are allowed inside a hold object besides `upperfl` and `lowerfl`.

## Effective Data Shape

```json
{
  "$schema": "string (optional)",
  "version": "X.Y.Z (optional)",
  "<group_key>": {
    "<hold_key>": {
      "upperfl": 0,
      "lowerfl": 0
    }
  }
}
```

## Example

```json
{
  "$schema": "https://raw.githubusercontent.com/alexisBalzano/CoFrance-config-files/main/.github/schema/predefined_holds.schema.json",
  "version": "1.0.3",
  "PAR_": {
    "LORNI": {
      "upperfl": 140,
      "lowerfl": 70
    },
    "MOPAR": {
      "upperfl": 120,
      "lowerfl": 80
    }
  }
}
```