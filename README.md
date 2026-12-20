# Mastermind in Assembly

Mastermind game written in assembly.

The computer picks a secret key and the player tries to guess it. After each guess the program prints the number of red pegs (right value in the right position) and white pegs (a value that also appears in the key). The game awards points and asks whether to play another round.

The code is MIPS32 assembly. It uses system calls such as `42` (random integer in a range), `12` (read character) and `9` (allocate memory), which are provided by the MARS simulator, so it is intended to run in a MIPS simulator of that kind. The on-screen messages are in Portuguese.

## Versions

The repository holds two versions of the game:

### `ProjetoAC-fase 1.asm`

- Fixed rules: a key of 4 digits, each from 1 to 6, and a board of 10 attempts.
- The secret key is generated at random at the start of each game.
- Input is validated: digits outside 1 to 6 are rejected.
- The board is printed after each attempt.
- Scoring: 12 points for a win; on a loss, 3 points per red peg of the last attempt.
- After each game the player presses `e` to quit or any other key to play again.

### `ProjetoAC-fase 2.asm`

- Configurable game: the player enters the number of columns (key length) and rows (attempts), and then the "alphabet" of allowed values (distinct integers).
- Memory for the board and keys is allocated dynamically (syscall 9).
- Guesses are validated against the alphabet.
- Scoring: 3 points per column for a win; on a loss, 3 points per red peg; no correct pegs costs 3 points, never going below 0.
- The game key is printed at the start of every attempt, which makes this version easy to inspect but also reveals the answer.

## Running

1. Open a `.asm` file in a MIPS simulator that supports the syscalls above (for example MARS).
2. Assemble it and run it. Input and output use the simulator's console.

No build step or external dependencies are needed.

## Project layout

```
ProjetoAC-fase 1.asm   First version: fixed 4-digit key, 10 attempts
ProjetoAC-fase 2.asm   Second version: configurable size and alphabet, dynamic memory
```

## Authors

- Gil Silva
- João Silva
