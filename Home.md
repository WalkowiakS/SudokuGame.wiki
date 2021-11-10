# Welcome to the SudokuGame wiki!


## Board Generation:
Generating boards from scratch is a slow process that results in boards of an unknown difficulty. My game uses valid boards as seeds that have one solution and have a known difficulty. These "seed" boards are randomised by rotating and flipping the board, shuffling rows and columns where valid, and randomising numbers (ex: all 3's become 6's). Every seed board can create millions of valid boards with this method. (see [Board Generation Process](https://github.com/WalkowiakS/SudokuGame/wiki/Board-Generation-Process) wiki page for examples)

## Solving:
The game uses a backtracking algorithm to solve the puzzles that are generated. It assigns a value to a square on the board, checks if that value is valid in that position, then moves on to the next square. If it reaches a position that there are no valid values for, it discards all the assignments and increments the original position to the next number. I may upgrade it to a more efficient method in the future, but it should always solve the problem before the user which is the main concern at this point.

## Gameplay


## Sudoku Variations
### Original
The game currently supports original sudoku boards in sizes 4x4, 9x9, and 16x16. These boards are available in easy, medium, hard, extreme, and impossible difficulty levels. The impossible difficulty level contains 17 clue puzzles. It is thought that 17 is the minimum number of clues a puzzle can have where it will still have only one unique solution. Research is ongoing to find puzzles with less clues.

### Jigsaw
An update is planned to include jigsaw sudoku. Jigsaw sudoku has the same rules as original sudoku but the blocks are random shapes.