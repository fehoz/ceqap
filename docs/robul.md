# robul

robul checks `.env` files for lines the common dotenv parsers disagree on, such as spaces around `=` or unquoted `#`.

## Why
`PASSWORD=abc#123` is read as `abc` by some loaders and `abc#123` by others. Spaces around the equals sign break Docker's `--env-file` but work in Python. These problems move silently between local runs and containers.

## Install
```sh
python -m pip install --user robul
```

## Usage
```sh
robul .env
robul --target docker .env.production
```
```python
from pathlib import Path
from robul import ambiguous_lines

problems = list(ambiguous_lines(Path(".env")))
print(len(problems), "problems")
```
When robul detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `robul .env` meets this mistake, the report reads:
```
.env:8  PASSWORD=abc#123 is cut at "#" by docker --env-file; quote the value
```

## Options
| Flag | What it does |
|---|---|
| `--target NAME` | apply docker, python-dotenv or node dotenv rules |
| `--all-targets` | report any line where the targets disagree |
| `--json` | machine-readable output |

## In CI
robul needs no network access and no running services, which makes it safe for locked-down build agents. A first run of robul on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
robul:
  stage: test
  script:
    - robul .env
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.robul]`, so local runs and CI use the same settings.
```toml
[tool.robul]
target = "docker"
all_targets = true
json = true
```

## Limits
Values are never printed in full, only their first two characters. Variable expansion syntax is checked, not evaluated.
