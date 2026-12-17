# zutoz

zutoz checks text strings for indent trace problems and prints a short, stable report you can diff in CI.

zutoz: compact text utility for indent trace (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about indent trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zutoz/releases) and [wiki](https://github.com/fehoz/zutoz/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/fehoz/zutoz
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zutoz input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts.

## Example report

```
zutoz: string 1: ok - grapheme clusters, not code points, are what users see as ch
zutoz: string 2: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
zutoz: string 3: fix - a similarity ratio needs a stated denominator to be comparab
zutoz: string 4: warn - the longest common subsequence is quadratic in time without 
zutoz: string 5: fix - whitespace includes more than space and tab in Unicode
zutoz: string 6: fix - case folding is not the same as lowercasing for some scripts
zutoz: string 7: warn - grapheme clusters, not code points, are what users see as ch
zutoz: string 8: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
zutoz: string 9: fix - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
