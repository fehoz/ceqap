# bilam

bilam is a validator that detects Terraform variables with a `default` that does not pass their own `validation` block.

## Why
A default that fails validation is only noticed when someone relies on it. The error then looks like a user mistake, not a module bug. Evaluating defaults against conditions catches it in the module itself.

## Install
```sh
go install github.com/bilam-dev/bilam/cmd/bilam@latest
```

## Usage
```sh
bilam modules/vpc
bilam --recursive modules/
```
```go
findings, err := bilam.BadDefaults("modules/vpc")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
bilam returns 1 whenever it detects problems, so shell pipelines can stop on its findings. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Here is one finding from `bilam modules/vpc` on a project that has the mistake:
```
variables.tf:21  default "10.0.0.0/8" for var.cidr fails validation: must be a /16 or smaller
```

## Options
| Flag | What it does |
|---|---|
| `--recursive` | check nested modules |
| `--json` | output findings as JSON |
| `--functions` | allow common functions such as cidrhost in conditions |

## In CI
Because it only parses the files, bilam gives the same answer on a laptop and on a build server. bilam works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
bilam:
  stage: test
  script:
    - bilam modules/vpc
```

## Configuration
Defaults can live in a `.bilam.toml` file at the repository root, which bilam reads before parsing flags.
```toml
recursive = true
json = true
functions = true
```

## Limits
Only built-in functions with no side effects are evaluated. Conditions that refer to other variables are skipped.
