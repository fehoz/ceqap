# bepuk

bepuk checks AsyncAPI documents for channels whose messages reference missing schemas.

## Why
Event-driven teams publish AsyncAPI files as contracts. A broken schema reference makes generated docs empty and code generators fail. The check resolves every reference.

## Install
```sh
npm install -g bepuk
```

## Usage
```sh
bepuk asyncapi.yaml
bepuk specs/
```
```typescript
import { missingSchemas } from "bepuk";

for (const f of await missingSchemas("asyncapi.yaml")) {
  console.warn(f.rule, f.location, f.message);
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps bepuk easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
A run of `bepuk asyncapi.yaml` that catches the mistake shows:
```
asyncapi.yaml: channel order.created message payload $ref "#/components/schemas/OrderCreated" not found
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--version VER` | assume 2.x or 3.x layout |
| `--external` | allow external file refs |

## In CI
Running bepuk in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Most teams run bepuk as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: bepuk
  run: bepuk asyncapi.yaml
```

## Configuration
Defaults can live in a `.bepukrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "json": true,
  "external": true
}
```

## Limits
Remote refs are fetched only with --external.
