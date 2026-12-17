# tikad

Lint-style entry map checks for archives, implemented in Python with zero dependencies.

Entry map checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/tikad/releases) and [wiki](https://github.com/tahuq/tikad/wiki)

## Quick start

```sh
python -m tikad sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: entries with ../ in the name can write outside the target directory (zip slip); and separately, the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/tahuq/tikad
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).
- Timestamps in zip have two-second resolution and no time zone.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken entrys; they are listed instead.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[WARN] tikad entry=1 entries with ../ in the name can write outside the target di
[OK] tikad entry=2 the central directory at the end of a zip is the authoritati
[OK] tikad entry=3 tar stores Unix permissions and owners that zip usually does
[OK] tikad entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] tikad entry=5 a small archive can expand to a huge size (decompression bom
[OK] tikad entry=6 timestamps in zip have two-second resolution and no time zon
[OK] tikad entry=7 entries with ../ in the name can write outside the target di
[WARN] tikad entry=8 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
