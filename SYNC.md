# Manual sync

The last commit of each repository that the manual reflects. The
`/update-manual` skill (OnLabs.org coordination folder) reads the commits
after these, updates the manual, and then updates this table.

| Repository | Commit    | Date       | Note                                     |
|------------|-----------|------------|------------------------------------------|
| texl       | `c530b5e` | 2026-11-13 | Texl 0.10.0: whole-tag syntax errors, "recursion too deep", stricter `numb.from`, `math.max`/`min`, `time.from_string` |
| stilo      | `2404216` | 2026-12-21 | Stilo 0.12.1–0.13.0: `stilo.toml`, references by name and `stilo refs`, `stilo build` (html, pdf, texlz), `stilo changes`/`clone`/`remote` and the History and Conflicts panels, editing `.texlz` files, `stilo edit`, `stilo release`/`publish`/`login`, menu bar, tabs, text files, package icon, phone layout |
