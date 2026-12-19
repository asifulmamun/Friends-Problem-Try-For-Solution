# 2026-12-19: Repo analysis and docs

> Do not read unless needed. This is a work log; open it only when the logs index or a task points here.

## What was done

- Read every file and the full git history (14 commits, 2020-11-22 to 2022-12-06).
- Compiled or linted each program to note what runs as-is.
- Added documentation only. No program file was changed.

## Files added

- `README.md` (rewritten from a 2-line stub), `AGENTS.md`, `CLAUDE.md`
- `skills/task-log-manage/SKILL.md`
- `docs/project-analysis.md`, `docs/architecture.md`, `docs/structure.md`
- `docs/logs/index.md`, this log, `docs/tasks/index.md`, `docs/plans/.gitkeep`
- `README.md` in each of the five project folders

## Result

| Program | Check | Result |
|---|---|---|
| `Tonmoy_vhehicle_info_with_array_program.c` | `gcc` | Builds and runs |
| `stack.cpp` | `g++` | Builds and runs |
| `tictactoe.java` | `javac` | Compiles |
| `phpArray.php`, `userDefinedFunctionFindLargestThreeNumber.php` | `php -l`, run | OK |
| `munna_bottle_problem_green_university.php` | `php -l` | Parse error at line 30 (empty `if()`) |
| `list-or-file-rw-etc.py` | `py_compile` | Compiles; logic reads the file name, not the file |
| `pillow_image.py` | read | Needs Pillow and `red-roses.jpg`, which is git-ignored |
| `Tonmoy-Assembly-0-10-even-odd-problem.asm` | read | Quotes are backslash-escaped, so MASM/TASM will reject it as-is |

## Open issues

- A compiled Linux binary `Tonmoy-School-Friend-KPMHS-CSE/stack` is committed.
- `Choton-Debnath-Pharma-Dhaka/index.html` hotlinks background images from a third-party CDN.
- No secrets or credentials were found.
