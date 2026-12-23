# diget

diget checks Jenkinsfiles for `sh` steps that interpolate credentials with Groovy double-quoted strings.

## Why
`sh "curl -u ${TOKEN}"` expands the secret in Groovy before the shell sees it. The value can then leak into the build log and process list. Single quotes let the shell expand it from the environment instead.

## Install
```sh
go install github.com/diget-dev/diget/cmd/diget@latest
```

## Usage
```sh
diget Jenkinsfile
diget --credentials-only jenkins/*.groovy
```
```go
findings, err := diget.GroovyInterpolation("Jenkinsfile")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When diget detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `diget Jenkinsfile` meets this mistake, the report reads:
```
Jenkinsfile:47  sh "...${TOKEN}..." interpolates a credential in Groovy; use single quotes
```

## Options
| Flag | What it does |
|---|---|
| `--credentials-only` | flag only variables bound by withCredentials |
| `--all-vars` | flag every interpolated variable in sh steps |
| `--format json` | machine-readable output |

## In CI
diget needs no network access and no running services, which makes it safe for locked-down build agents. Because it only parses the files, diget gives the same answer on a laptop and on a build server.
```yaml
diget:
  stage: test
  script:
    - diget Jenkinsfile
```

## Configuration
Defaults can live in a `.diget.toml` file at the repository root, which diget reads before parsing flags.
```toml
credentials_only = true
all_vars = true
```

## Limits
Groovy parsing is approximate for complex scripted pipelines. Shared library code is not read.
