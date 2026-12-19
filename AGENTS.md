# AGENTS.md

Main instruction file for AI coding agents working in this repository. `CLAUDE.md` only points here.

## What this repo is

A personal collection of small programs written by Al Mamun (GitHub `asifulmamun`) to help friends with university and exam problems, 2020 to 2022. It is not one application. Each top-level folder holds the work done for one friend and is independent of the others.

| Folder | Language | Content |
|---|---|---|
| `Choton-Debnath-Pharma-Dhaka/` | HTML, CSS, JS | Tabbed hero section (Bengali text) |
| `Junaki-apu-cse-senior-bhairab/` | Python | Unique words and word count (marked "not solved") |
| `Monowar-Mohammad-Salehin-CSE-NCB-Friend/` | HTML | Table with rowspan and colspan |
| `Munna-Colose-Friend-CSE/` | PHP | Empty-bottle exchange problem (unfinished) |
| `Tonmoy-School-Friend-KPMHS-CSE/` | C, C++, Java, PHP, Python, 8086 assembly | Several exam and practice problems |

Details: [docs/project-analysis.md](docs/project-analysis.md), [docs/architecture.md](docs/architecture.md), [docs/structure.md](docs/structure.md).

## Rules

- Keep each folder self-contained. No shared code, no build system, no dependencies between folders.
- Do not rewrite or "fix" the original solutions unless a task asks for it. They are kept as they were submitted.
- New work for a new person or problem goes in its own folder with a `README.md` and a link from the root `README.md`.
- Do not commit compiled binaries (for example `Tonmoy-School-Friend-KPMHS-CSE/stack`) or large media files.
- Write code comments and docs in English.
- Commit identity: name `asifulmamun`, email `asifulmamun@gmail.com`.

## Docs, tasks and logs

- All plans, tasks and logs live under `docs/`.
  - `docs/plans/` for plans.
  - `docs/tasks/index.md` lists tasks; one file per task.
  - `docs/logs/index.md` lists finished work; one log file per piece of work.
- Logs and the logs index start with a "do not read" header. Open a log only when the index or a task points to it, to save tokens.
- Use the skill in [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md) when starting, updating or finishing a task.

## Running things

See the root [README.md](README.md) and the `README.md` inside each folder for step-by-step run instructions.
