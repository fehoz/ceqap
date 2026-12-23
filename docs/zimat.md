# zimat

zimat is a validator that detects OpenAPI path parameters declared in the path but not in the parameters list.

## Why
A path like `/orders/{orderId}` with a parameter named `id` fails validation in strict tools. Generated clients then build wrong URLs. The check compares both sides for every operation.

## Install
```sh
npm install -g zimat
```

## Usage
```sh
zimat openapi.yaml
zimat --bundle api/openapi.yaml
```
```javascript
const { pathParams } = require("zimat");

const findings = await pathParams("openapi.yaml");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps zimat easy to wire into scripts. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
A run of `zimat openapi.yaml` that catches the mistake shows:
```
openapi.yaml: /orders/{orderId} GET declares parameter "id" in path; "orderId" is undeclared
```

## Options
| Flag | What it does |
|---|---|
| `--bundle` | resolve external refs first |
| `--json` | output findings as JSON |
| `--unused` | also flag declared path params not in the path |

## In CI
Because it only parses the files, zimat gives the same answer on a laptop and on a build server. Most teams run zimat as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
zimat:
  stage: test
  script:
    - zimat openapi.yaml
```

## Configuration
Defaults can live in a `.zimatrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "bundle": true,
  "json": true,
  "unused": true
}
```

## Limits
Parameters defined at path level are merged as the spec says.
