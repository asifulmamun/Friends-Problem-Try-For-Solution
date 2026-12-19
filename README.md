# Friends-Problem-Try-For-Solution

Friends Solve Friends Problem.

A small archive of programs that **Al Mamun ([@asifulmamun](https://github.com/asifulmamun))** wrote to help friends with university assignments, exam questions and practice problems. The work spans **November 2020 to December 2022** (14 commits, all by asifulmamun). Each folder belongs to one friend and is fully independent.

## Projects

| Folder | Language | What it is | Added |
|---|---|---|---|
| [Choton-Debnath-Pharma-Dhaka](Choton-Debnath-Pharma-Dhaka/README.md) | HTML, CSS, JS | Tabbed hero section with Bengali text | Mar 2022 |
| [Junaki-apu-cse-senior-bhairab](Junaki-apu-cse-senior-bhairab/README.md) | Python | Unique words and word count (unfinished) | Jul 2021 |
| [Monowar-Mohammad-Salehin-CSE-NCB-Friend](Monowar-Mohammad-Salehin-CSE-NCB-Friend/README.md) | HTML | Table layout with rowspan/colspan | Dec 2020 |
| [Munna-Colose-Friend-CSE](Munna-Colose-Friend-CSE/README.md) | PHP | Empty-bottle exchange problem (unfinished) | Nov 2020 |
| [Tonmoy-School-Friend-KPMHS-CSE](Tonmoy-School-Friend-KPMHS-CSE/README.md) | C, C++, Java, PHP, Python, 8086 asm | Exam and practice problems | 2021 to 2022 |

## Get the code

```bash
git clone https://github.com/asifulmamun/Friends-Problem-Try-For-Solution.git
cd Friends-Problem-Try-For-Solution
```

## What you need

Install only what the program you want to run needs.

| For | Install |
|---|---|
| `.html` | Any web browser |
| `.php` | PHP 7.4 or newer (`php -v`) |
| `.py` | Python 3 (`python3 --version`); Pillow for `pillow_image.py` |
| `.c`, `.cpp` | GCC / G++ (`gcc --version`) |
| `.java` | JDK 8 or newer (`javac -version`) |
| `.asm` | emu8086, or MASM/TASM inside DOSBox |

## Run a program

1. Open the folder of the project you want, for example `cd Tonmoy-School-Friend-KPMHS-CSE`.
2. Follow the steps in that folder's `README.md`.

Quick reference:

```bash
# HTML: open in a browser
xdg-open Choton-Debnath-Pharma-Dhaka/index.html      # macOS: open, Windows: start

# PHP
php Tonmoy-School-Friend-KPMHS-CSE/phpArray.php

# C / C++
gcc Tonmoy-School-Friend-KPMHS-CSE/Tonmoy_vhehicle_info_with_array_program.c -o vehicle && ./vehicle
g++ Tonmoy-School-Friend-KPMHS-CSE/stack.cpp -o stack_demo && ./stack_demo

# Java
cd Tonmoy-School-Friend-KPMHS-CSE && javac tictactoe.java && java tictactoe
```

## Known issues

- `Munna-Colose-Friend-CSE/munna_bottle_problem_green_university.php` is unfinished and has a PHP parse error.
- `Junaki-apu-cse-senior-bhairab/list-or-file-rw-etc.py` is marked "not solved".
- The assembly file has backslash-escaped quotes that an assembler will reject until removed.
- `Tonmoy-School-Friend-KPMHS-CSE/stack` is a compiled Linux binary committed by mistake.

## Docs

- [AGENTS.md](AGENTS.md): instructions for AI agents ([CLAUDE.md](CLAUDE.md) links to it)
- [docs/project-analysis.md](docs/project-analysis.md): what each file does and its state
- [docs/architecture.md](docs/architecture.md) and [docs/structure.md](docs/structure.md)
- `docs/tasks`, `docs/plans`, `docs/logs`: task and work-log tracking
