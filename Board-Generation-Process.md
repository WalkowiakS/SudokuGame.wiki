# Example of Board Generation

## Original Board
This is an example board to show how the positions are changed during the generation process.
![](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/Original.png)

## Randomize Numbers
The program creates a dictionary where all the keys are numbers in the board and the values are a random number in that range. For example, in a normal 9x9 board, the keys would be the numbers 1-9 and their corresponding values would be a random number from that same list. This dictionary is used to replace all the numbers in the board (ex: all 3's are changed to 5's).
![](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/RandNums.png)

## Rotation
The next step is to rotate the board a random amount. This can be 0 degrees (no rotation), 90 degrees, 180, and 270. All rotations are clockwise. This image demonstrates a 90 degree rotation.
![](https://github.com/WalkowiakS/SudokuGame/blob/media/WikiImages/Rotate90.png)