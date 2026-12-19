# Tonmoy: exam and practice problems

Made by asifulmamun between February 2021 and December 2022.

| File | Language | What it does |
|---|---|---|
| `Tonmoy-Assembly-0-10-even-odd-problem.asm` | 8086 assembly | Reads a digit and prints E (even) or O (odd) |
| `tictactoe.java` | Java | Two-player console tic-tac-toe |
| `Tonmoy_vhehicle_info_with_array_program.c` | C | Reads vehicle ID, wheels and colour, then prints them |
| `stack.cpp` | C++ | Stack class with push, pop and isEmpty |
| `stack` | binary | Compiled Linux build of `stack.cpp` (not source) |
| `pillow_image.py` | Python | Splits an image into R, G, B and swaps the channels |
| `phpArray.php` | PHP | Nested array of students' marks, printed two ways |
| `userDefinedFunctionFindLargestThreeNumber.php` | PHP | Prints the largest of three numbers |

## Run

Open a terminal in this folder first: `cd Tonmoy-School-Friend-KPMHS-CSE`.

### C
1. `gcc Tonmoy_vhehicle_info_with_array_program.c -o vehicle`
2. `./vehicle`, then type the ID, number of wheels and a colour.

### C++
1. `g++ stack.cpp -o stack_demo` (needs GCC because of `bits/stdc++.h`)
2. `./stack_demo`

### Java
1. `javac tictactoe.java`
2. `java tictactoe`, then enter row and column numbers (1 to 3) for each move.

### PHP
1. `php phpArray.php`
2. `php userDefinedFunctionFindLargestThreeNumber.php`

### Python (Pillow)
1. `pip install pillow`
2. Put an image named `red-roses.jpg` in this folder (it is git-ignored, so it is not in the repo).
3. Best run in Jupyter or Google Colab, where the bare `img`, `r`, `g`, `b` lines display the images. In a plain script, add `.show()` to them.

### 8086 assembly
1. Replace `\'` with `'` and `\"` with `"` in the file (the quotes were escaped by mistake).
2. Open it in emu8086 and click Emulate, or assemble with MASM/TASM inside DOSBox.
3. Type a digit from 0 to 9; it prints E or O.
