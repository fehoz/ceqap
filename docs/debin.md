# debin

debin is a validator that detects Makefile recipes indented with spaces instead of tabs.

## Why
Make requires a tab before each recipe line and fails with "missing separator" otherwise. Editors that convert tabs cause it. The check points at each bad line.

## Install
```sh
go install github.com/debin-dev/debin/cmd/debin@latest
```

## Usage
```sh
debin Makefile
debin --fix mk/*.mk
```
```go
findings, err := debin.SpaceRecipes("Makefile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
debin exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `debin Makefile` meets this mistake, the report reads:
```
Makefile:23  recipe line starts with spaces; make needs a tab
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | replace leading spaces with a tab |
| `--json` | output findings as JSON |
| `--recipeprefix` | honour .RECIPEPREFIX settings |

## In CI
debin needs no network access and no running services, which makes it safe for locked-down build agents. Running debin in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
debin:
  stage: test
  script:
    - debin Makefile
```

## Configuration
Defaults can live in a `.debin.toml` file at the repository root, which debin reads before parsing flags.
```toml
fix = true
json = true
recipeprefix = true
```

## Limits
Included makefiles are checked when given as arguments.
