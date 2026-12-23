# zetoz

zetoz checks Content-Security-Policy headers for unsafe directives like `unsafe-inline` and wildcard sources.

## Why
A CSP with `script-src 'unsafe-inline' *` blocks almost nothing. Teams add these to silence console errors and forget them. The check explains each weak directive.

## Install
```sh
go install github.com/zetoz-dev/zetoz/cmd/zetoz@latest
```

## Usage
```sh
zetoz --header "script-src 'self' 'unsafe-inline'"
zetoz --url https://staging.example.test/
```
```go
findings, err := zetoz.WeakCsp("https://staging.example.test/")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps zetoz easy to wire into scripts. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `zetoz --header "script-src 'self' 'unsafe-inline'"` on a tree with this mistake prints a line like:
```
script-src includes 'unsafe-inline' without a nonce or hash; inline scripts are not restricted
```

## Options
| Flag | What it does |
|---|---|
| `--header TEXT` | check a policy string directly |
| `--url URL` | fetch the policy from a page |
| `--json` | output findings as JSON |

## In CI
Most teams run zetoz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Running zetoz in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: zetoz
  run: zetoz --header "script-src 'self' 'unsafe-inline'"
```

## Configuration
Defaults can live in a `.zetoz.toml` file at the repository root, which zetoz reads before parsing flags.
```toml
header = "script-src 'self' 'unsafe-inline'"
url = "https://staging.example.test/"
json = true
```

## Limits
It does not test whether the site works under a stricter policy.
