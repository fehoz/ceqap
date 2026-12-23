# dogis

dogis is a linter that detects Python `requirements.txt` files with packages that are not imported anywhere.

## Why
Unused requirements slow installs and grow the attack surface. They pile up after refactors. The check maps import names to package names and lists the leftovers.

## Install
```sh
pipx install dogis
```

## Usage
```sh
dogis requirements.txt --src src/
dogis --mapping extra-map.toml requirements/base.txt
```
```python
from pathlib import Path
from dogis import unused_requirements

problems = list(unused_requirements(Path("requirements.txt")))
print(len(problems), "problems")
```
dogis exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `dogis requirements.txt --src src/` meets this mistake, the report reads:
```
requirements.txt:14  package "python-dateutil" is never imported under src/
```

## Options
| Flag | What it does |
|---|---|
| `--src DIR` | code to scan for imports |
| `--mapping FILE` | extra package-to-module name mappings |
| `--json` | output findings as JSON |

## In CI
dogis needs no network access and no running services, which makes it safe for locked-down build agents. Point dogis at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: dogis
  run: dogis requirements.txt --src src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.dogis]`, so local runs and CI use the same settings.
```toml
[tool.dogis]
src = "src/"
mapping = "extra-map.toml"
json = true
```

## Limits
Plugins loaded through entry points look unused. Add them to an allow list.
