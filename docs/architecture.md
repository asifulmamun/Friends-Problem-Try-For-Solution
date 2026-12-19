# Architecture

There is no application architecture. The repo is a flat collection of independent exercises.

```
repo root
├── one folder per friend (independent, no shared code)
│   ├── source files, each a standalone program or page
│   └── README.md (what it is, how to run)
├── docs/       analysis, structure, tasks, plans, logs
├── skills/     agent skill for tasks and logs
├── AGENTS.md   agent instructions (CLAUDE.md links here)
└── README.md   overview and links
```

## Runtimes used

| Runtime | Files | Entry point |
|---|---|---|
| Browser | `.html` | Open the file |
| PHP CLI or a local web server | `.php` | `php file.php` |
| Python 3 (+ Pillow for one file) | `.py` | `python3 file.py` |
| GCC / G++ | `.c`, `.cpp` | Compile, then run the binary |
| JDK | `.java` | `javac` then `java` |
| 8086 DOS assembler (emu8086, or MASM/TASM in DOSBox) | `.asm` | Assemble and run in the emulator |

## Data and I/O

- Console programs read from standard input and write to standard output.
- PHP files echo HTML fragments (`<br>`, `<pre>`), so they read best through a web server, but they also run in the CLI.
- No database, network API or config files. The only network use is the hotlinked images in `Choton-Debnath-Pharma-Dhaka/index.html`.
