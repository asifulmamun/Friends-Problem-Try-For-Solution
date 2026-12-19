# Junaki: unique words and word count

Made by asifulmamun in July 2021. Marked "not solved" in the commit message.

`list-or-file-rw-etc.py` has two parts:

1. Asks for a file name and prints the unique words.
2. Asks for a file name again and prints how many times each word appears.

The `open()` calls are commented out, so as written it works on the typed text itself, not on a file's contents.

## Run

1. Install Python 3.
2. Run `python3 list-or-file-rw-etc.py`.
3. Type some text (or a file name) at each prompt and press Enter.

To read a real file, uncomment the `open(...)` lines and loop over the opened file.
