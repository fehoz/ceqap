# ceqap

Need seq audit for SQL statements without pulling in a framework? ceqap does that one job in plain Python.

ceqap: compact sql utility for seq audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about seq audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/ceqap/releases) and [wiki](https://github.com/fehoz/ceqap/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: comments can hide parts of a statement from naive splitters, and a trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/ceqap
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ceqap input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 4 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =.

## Example report

```
ceqap: statement 1: ok - comments can hide parts of a statement from naive splitters
ceqap: statement 2: fix - a trailing semicolon is optional in some clients and require
ceqap: statement 3: ok - string literals may contain semicolons
ceqap: statement 4: ok - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Related docs

- https://raw.githubusercontent.com/gomyx/covog/main/docs/tavex.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/sopir.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/b21_50.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/b21_46.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/fisam.md
- https://raw.githubusercontent.com/gomyx/ropar/main/USAGE.md
- https://raw.githubusercontent.com/gomyx/muzez/main/DESIGN.md
- https://raw.githubusercontent.com/gomyx/terib/main/DESIGN.md

## Docs files

- https://raw.githubusercontent.com/gomyx/covog/main/docs/sirif.md
- https://raw.githubusercontent.com/gomyx/covog/main/docs/fumat.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/gekob.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/bupaf.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/sasax.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/bukez.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/limin.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/dobet.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/kekev.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/rafus.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/leriz.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/losuz.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/kiker.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/gadal.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/magap.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/tulug.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/zodax.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/sires.md
- https://raw.githubusercontent.com/fehoz/ceqap/main/docs/zitus.md
