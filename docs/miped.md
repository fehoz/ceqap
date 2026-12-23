# miped

miped checks translation files for strings longer than a ratio of the source, which break fixed-width UI.

## Why
German and Finnish strings can be twice as long as English. Buttons and table headers then overflow or get cut off. The check flags translations far longer than the source.

## Install
```sh
python -m pip install --user miped
```

## Usage
```sh
miped locales/
miped --ratio 1.6 --keys "button.*" locales/
```
```python
import miped

report = miped.long_translations("locales")
if report.findings:
    raise SystemExit(report.summary())
```
miped exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Running `miped locales/` on a tree with this mistake prints a line like:
```
locales/de.json "button.save_changes": 41 chars vs 12 in en (3.4x)
```

## Options
| Flag | What it does |
|---|---|
| `--ratio N` | flag translations longer than N times the source |
| `--keys GLOB` | only check matching keys |
| `--json` | output findings as JSON |

## In CI
miped works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run miped as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
miped:
  stage: test
  script:
    - miped locales/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.miped]`, so local runs and CI use the same settings.
```toml
[tool.miped]
ratio = "1.6"
keys = "button.*"
json = true
```

## Limits
Length in characters is only a rough guide to rendered width.
