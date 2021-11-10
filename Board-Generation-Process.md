# Example of Board Generation

## Original Board
This is an example board to show how the positions are changed during the generation process. All of the examples start with this original board. In real board generation, each step builds upon the transformed board from the previous step.
![Original board](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/Original.png)


## Randomize Numbers
The program creates a dictionary where all the keys are numbers in the board and the values are a random number in that range. For example, in a normal 9x9 board, the keys would be the numbers 1-9 and their corresponding values would be a random number from that same list. This dictionary is used to replace all the numbers in the board (ex: all 3's are changed to 5's).
![Random number example](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/RandNums.png)


## Rotation
The next step is to rotate the board a random amount. This can be 0 degrees (no rotation), 90 degrees, 180, and 270. All rotations are clockwise. This image demonstrates a 90 degree rotation:
![90 degree rotation](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/Rotate90.png)


## Flipping
The flipping step also has 4 different possibilities. The board can be flipped horizontally, vertically, both, or no flip.
Horizontal flip:
![Horizontal flip](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/FlipHorizontal.png)

Vertical flip:
![Vertical flip](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/FlipVertical.png)


## Shuffling
The final step in the process in shuffling the rows and columns. Each row/column can only be shuffled within their own block to maintain the integrity of the board. For example, on a 9x9 board rows 1-3 are shuffled with each other, rows 4-6 are shuffled with each other, etc.
Row shuffling example:
![Shuffle rows](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/ShuffleRows.png)