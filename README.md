# juhim

Need author summary for Git repositories without pulling in a framework? juhim does that one job in plain Python.

juhim: compact git utility for author summary (python)


## Links

- [Releases](https://github.com/fehoz/juhim/releases) and [wiki](https://github.com/fehoz/juhim/wiki)

## Usage

```sh
python -m juhim input.git
```

Or from code:

```python
from main import run

status = run(["--strict", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: branch names can contain slashes, which look like paths, and tags can be lightweight or annotated, with different metadata.

## Install

```sh
pip install git+https://github.com/fehoz/juhim
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Default branch names vary between main, master and others.
- Shallow clones hide history that age checks depend on.
- Merged branches are not always deleted on the remote.
- Commit dates and author dates differ after a rebase.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed ref; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Branch names can contain slashes, which look like paths. Tags can be lightweight or annotated, with different metadata. Default branch names vary between main, master and others. Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote. Commit dates and author dates differ after a rebase.

## Example report

```
juhim: ref 1: ok - branch names can contain slashes, which look like paths
juhim: ref 2: warn - tags can be lightweight or annotated, with different metadat
juhim: ref 3: fix - default branch names vary between main, master and others
juhim: ref 4: warn - shallow clones hide history that age checks depend on
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
