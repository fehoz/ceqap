# gogin

gogin checks OpenTelemetry collector configs for pipelines that use receivers or exporters that are not defined.

## Why
The collector fails at start-up when a pipeline names a missing component. Defined but unused components are just as confusing. The check validates the service section against the defined parts.

## Install
```sh
python -m pip install --user gogin
```

## Usage
```sh
gogin otel-collector.yaml
gogin configs/
```
```python
from gogin import pipeline_refs

for f in pipeline_refs("otel-collector.yaml"):
    print(f"{f.path}:{f.line} {f.message}")
```
When gogin detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `gogin otel-collector.yaml` that catches the mistake shows:
```
otel-collector.yaml:61  pipeline traces uses exporter "otlp/tempo", which is not defined
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--unused` | report components no pipeline uses |
| `--env` | expand ${env:VAR} with current values |

## In CI
Running gogin in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. A first run of gogin on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: gogin
  run: gogin otel-collector.yaml
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.gogin]`, so local runs and CI use the same settings.
```toml
[tool.gogin]
json = true
unused = true
env = true
```

## Limits
Component-specific settings are not validated.
