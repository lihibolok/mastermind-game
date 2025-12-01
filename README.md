# MasterMind Game

This is a simple command-line implementation of the classic **MasterMind** game in Python.

The computer picks a secret 4-digit number (all digits different), and you try to guess it.

After each guess you get:

- `*` — digit correct **and** in the correct position  
- `+` — digit correct but in the **wrong** position  

Example:

Secret: `2153` (hidden)  
Guess: `2715` → `*++`  

One digit is correct and in the right place (`*`),  
two digits are correct but in the wrong place (`++`).

## Extra feature

The game saves your results to a file called `scores.txt`.

- At the start, it reads and shows previous games (file handling: `open(..., "r")`).
- After you win, it asks for your name and appends your result (file handling: `open(..., "a")`).

## How to run

```bash
python mastermind.py
(or python3 mastermind.py depending on your system)