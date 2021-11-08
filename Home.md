# Welcome to the SudokuGame wiki!


## Board Generation:
Generating boards from scratch is a slow process that results in boards of an unknown difficulty. My game uses valid boards as seeds that have one solution and have a known difficulty. These "seed" boards are randomised by rotating and flipping the board, shuffling rows and columns where valid, and randomising numbers (ex: all 3's become 6's). Every seed board can create millions of valid boards with this method.

## Solving:
The game uses a backtracking algorithm to solve the puzzles that are generated. It assigns a value to a square on the board, checks if that value is valid in that position, then moves on to the next square. If it reaches a position that there are no valid values for, it discards the assignments that 