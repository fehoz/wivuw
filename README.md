# wivuw

This repository holds wivuw, a dependency-free Python helper that makes commit lint on Git repositories predictable.

wivuw: compact git utility for commit lint (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about commit lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/wivuw/releases) and [wiki](https://github.com/fehoz/wivuw/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/wivuw
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wivuw input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: tags can be lightweight or annotated, with different metadata, and commit dates and author dates differ after a rebase.

## Edge cases it handles

- Default branch names vary between main, master and others.
- Merged branches are not always deleted on the remote.
- Branch names can contain slashes, which look like paths.
- Shallow clones hide history that age checks depend on.

## FAQ

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Tags can be lightweight or annotated, with different metadata. Commit dates and author dates differ after a rebase. Default branch names vary between main, master and others. Merged branches are not always deleted on the remote. Branch names can contain slashes, which look like paths. Shallow clones hide history that age checks depend on.

## Example report

```
wivuw: ref 1: ok - tags can be lightweight or annotated, with different metadat
wivuw: ref 2: ok - commit dates and author dates differ after a rebase
wivuw: ref 3: warn - default branch names vary between main, master and others
wivuw: ref 4: ok - merged branches are not always deleted on the remote
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
