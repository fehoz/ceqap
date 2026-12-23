# rerug

rerug checks git branches for names that break common tooling, such as spaces, `..`, trailing dots or uppercase in projects that ban it.

## Why
Branch names end up in URLs, Docker tags and folder names. A name like `feature/Fix..login` works in git but breaks the deploy preview. The check applies your naming rules on push.

## Install
```sh
pipx install rerug
```

## Usage
```sh
rerug --remote origin
rerug --pattern "^(feat|fix|chore)/[a-z0-9-]+$"
```
```python
from pathlib import Path
from rerug import bad_branch_names

problems = list(bad_branch_names(Path(".")))
print(len(problems), "problems")
```
rerug returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `rerug --remote origin` reports:
```
origin/Feature/Login_Page: uppercase and underscore not allowed by pattern
```

## Options
| Flag | What it does |
|---|---|
| `--pattern RE` | regex every branch must match |
| `--remote NAME` | check branches on this remote |
| `--json` | output findings as JSON |

## In CI
Running rerug in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. rerug needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: rerug
  run: rerug --remote origin
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.rerug]`, so local runs and CI use the same settings.
```toml
[tool.rerug]
pattern = "^(feat|fix|chore)/[a-z0-9-]+$"
remote = "origin"
json = true
```

## Limits
It does not rename anything. Protected branches like main are skipped by default.
