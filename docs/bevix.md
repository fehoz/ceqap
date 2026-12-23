# bevix

bevix checks GitHub Actions matrices for `include` entries that do not match any existing combination and silently add new jobs.

## Why
An `include` with a typo in a key value does not modify the intended job. It creates an extra job instead, often with missing settings. People then wonder why one leg runs twice and another never gets the flag.

## Install
```sh
cargo install bevix
```

## Usage
```sh
bevix .github/workflows/test.yml
bevix .github/workflows/
```
```rust
let findings = bevix::matrix_includes(".github/workflows")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
A non-zero exit from bevix means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `bevix .github/workflows/test.yml` on a project that has the mistake:
```
test.yml:22  include {os: ubuntu-lastest, coverage: true} matches no base combination; it adds a new job
```

## Options
| Flag | What it does |
|---|---|
| `--expand` | print the full list of expanded jobs |
| `--exclude-check` | also flag excludes that remove nothing |
| `--format json` | machine-readable output |

## In CI
bevix works well as one step among other linters, because it checks a single thing and says exactly where. bevix needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
bevix:
  stage: test
  script:
    - bevix .github/workflows/test.yml
```

## Configuration
Defaults can live in a `.bevix.toml` file at the repository root, which bevix reads before parsing flags.
```toml
expand = true
exclude_check = true
```

## Limits
Matrices built with `fromJSON` at run time cannot be expanded. Only static values are checked.
