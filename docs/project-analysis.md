# Project analysis

## Summary

`Friends-Problem-Try-For-Solution` ("Friends Solve Friends Problem") is a personal archive of small programs that Al Mamun (GitHub `asifulmamun`) wrote between November 2020 and December 2022 to help friends with university assignments, exam questions and practice tasks. There is no shared application, build system or dependency between folders.

## History (from git)

| Date | Commit | Change |
|---|---|---|
| 2020-11-22 | 6a985b1 | Repo created with a 2-line README |
| 2020-11-22 | 2bb0523 | Munna: bottle problem (PHP) |
| 2020-12-10 | ef3cee3 | Monowar: HTML table problem |
| 2021-02-25 | 43f4c0c | Tonmoy: 8086 assembly even/odd |
| 2021-05-23 | d6fe08c | Tonmoy: tic-tac-toe (Java) |
| 2021-05-26 | a6bd9b2, 29a6be9 | Tonmoy: vehicle info (C), renamed |
| 2021-07-29 | a3b32db | Junaki: word problem (Python); files moved into per-friend folders |
| 2021-08-30 | afec3d6 | Tonmoy: stack ADT (C++) and compiled binary |
| 2022-03-05 | 88c991f | Choton: tabbed hero section (HTML/CSS/JS) |
| 2022-10-05 | 37b3a41 | Tonmoy: Pillow image demo (Python) |
| 2022-12-06 | aad6e2e, 3982859 | Tonmoy: PHP array and largest-of-three |

All commits are by `asifulmamun` (some made through the GitHub web UI under the name "Al Mamun").

## Per-folder findings

### Choton-Debnath-Pharma-Dhaka
- `index.html`: a hero block with three tabs (drive, eat, ride) and Bengali text. Clicking a tab shows its panel and swaps the background image. Pure HTML/CSS/vanilla JS, no build.
- Background images are hotlinked from a third-party CDN, so the page needs internet and may break if those URLs change.

### Junaki-apu-cse-senior-bhairab
- `list-or-file-rw-etc.py`: two attempts, (1) print unique words, (2) count word frequency.
- Commit message says "not solved". The `open()` calls are commented out, so the script loops over the typed file name instead of the file's contents.

### Monowar-Mohammad-Salehin-CSE-NCB-Friend
- `monowar_mohammad_salehin-table_problem.html`: an empty bordered table that reproduces a layout using `rowspan` and `colspan`.

### Munna-Colose-Friend-CSE
- `munna_bottle_problem_green_university.php`: the "return 3 empty bottles, get 1 full" problem for 10 bottles. Unfinished: line 30 has an empty `if()`, so PHP stops with a parse error. Much of the logic is commented out.

### Tonmoy-School-Friend-KPMHS-CSE
- `Tonmoy-Assembly-0-10-even-odd-problem.asm`: 8086 DOS program that reads a digit and prints E or O. Quotes in the file are backslash-escaped (`\'`), which MASM/TASM/emu8086 will not accept; remove the backslashes to assemble.
- `tictactoe.java`: two-player console tic-tac-toe. Compiles with `javac`.
- `Tonmoy_vhehicle_info_with_array_program.c`: reads vehicle ID, wheels and colour and prints them. Builds with `gcc`.
- `stack.cpp`: fixed-size stack class with push, pop and isEmpty. Builds with `g++` (uses `bits/stdc++.h`, so GCC only).
- `stack`: a compiled Linux x86-64 binary of `stack.cpp`, committed by mistake.
- `pillow_image.py`: exported from a Google Colab notebook. Splits an image into R, G, B and swaps channels. Needs Pillow and `red-roses.jpg`, which is listed in the folder's `.gitignore` and not in the repo. Bare expressions like `img` only display in a notebook.
- `phpArray.php`: nested associative array of marks, printed with `foreach` and `print_r`.
- `userDefinedFunctionFindLargestThreeNumber.php`: function that prints the largest of three numbers.

## Security and hygiene

- No passwords, API keys, tokens or `.env` files found.
- One committed binary (`stack`). No other generated files.
- Friends' names appear in folder and file names; this was already public.
