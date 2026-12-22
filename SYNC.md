# Manual sync

The last commit of each repository that the manual reflects. The
`/update-manual` skill (OnLabs.org coordination folder) reads the commits
after these, updates the manual, and then updates this table.

| Repository | Commit    | Date       | Note                                     |
|------------|-----------|------------|------------------------------------------|
| texl       | `c530b5e` | 2026-11-13 | Texl 0.10.0: whole-tag syntax errors, "recursion too deep", stricter `numb.from`, `math.max`/`min`, `time.from_string` |
| stilo      | `fa07608` | 2026-12-22 | Stilo 0.14.0: references by owner and name, the latest release with `stilo refs add <owner>/<name>`, a folder as packages forge and `stilo forge`; web pages, PDF, `stilo publish` and `stilo pack` removed |
