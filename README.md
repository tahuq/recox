# recox

Use recox when you want fallback chain on locale identifiers to fail loudly in CI instead of quietly in production.

Fallback chain checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/recox
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m recox sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: fallback chains decide what a user sees when a translation is missing; and separately, script subtags like zh-Hant matter more than region for Chinese.

## Checks

- Number formatting swaps comma and period between locales.
- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.

## Common questions

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese. Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[WARN] recox locale=1 fallback chains decide what a user sees when a translation i
[OK] recox locale=2 script subtags like zh-Hant matter more than region for Chin
[OK] recox locale=3 number formatting swaps comma and period between locales
[OK] recox locale=4 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
