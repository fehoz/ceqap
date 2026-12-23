# votok

votok audits React lists for elements rendered without a `key` or with the array index as key.

## Why
Index keys make React reuse the wrong component when items are inserted or removed. Inputs then show the wrong values and animations jump. Stable IDs fix the problem.

## Install
```sh
pnpm add -D votok
```

## Usage
```sh
votok src/
votok --allow-static src/
```
```javascript
import { badKeys } from "votok";

const report = await badKeys("src");
process.exitCode = report.findings.length ? 1 : 0;
```
A non-zero exit from votok means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `votok src/` on a project that has the mistake:
```
src/views/Todo.tsx:47  items.map((t, i) => <Row key={i} .../>) uses index as key
```

## Options
| Flag | What it does |
|---|---|
| `--allow-static` | accept index keys for lists that never reorder |
| `--json` | output findings as JSON |
| `--quiet` | only print counts |

## In CI
Running votok in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Point votok at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
votok:
  stage: test
  script:
    - votok src/
```

## Configuration
Defaults can live in a `.votokrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "allow_static": true,
  "json": true,
  "quiet": true
}
```

## Limits
It cannot tell whether a list is static. Use comments or --allow-static for those.
