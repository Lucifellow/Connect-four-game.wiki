Welcome to the Connect-four-game wiki!

PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
PURPOSE:
A two-player connection game in which the players take turns dropping Red or Yellow
discs from the top into a seven-column, six-row vertically suspended grid. The player who first
finishes a pattern of same colors horizontally, vertically, or diagonally wins the game.
CLASSES:
There is only one class, called ConnectFour, and it contains main, createpattern,
printpattern, redPlayer, YellowPlayer and checkWinner methods.
INPUT FORMAT:
The users will be prompted for inputs as follows:
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
Select an empty column (0-6) to drop a Red disk into:
OR
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
Select an empty column (0-6) to drop a Yellow disk into:
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
In response to the first prompt about the column for Red disk, Users are required to enter
only the columns ranging from 0 to 6. Any non-integer or value other than 0 to 6 will be discarded
and user will be asked to enter the value again. For example:
4
In response to the first prompt about the column for Yellow disk, Users are required to
enter only the columns ranging from 0 to 6. Any non-integer or value other than 0 to 6 will be
discarded and user will be asked to enter the value again. For example:
2
OUTPUT FORMAT:
The output will validate user input value for acceptable columns. If the input is correct then
the red or Yellow disks represented as “R” or “Y” respectively will be displayed on their position
in the columns. Whichever player will get horizontal or vertical or diagonal same colored 4 disks
will win the game and Congratulations message will be displayed and the program will exit. For
Example:
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
Select an empty column (0-6) to drop a Red disk into:
4
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | |R| | |
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
Select an empty column (0-6) to drop a Yellow disk into:
hjh
Sorry, you have entered an invalid column number.
Select an empty column (0-6) to drop a Yellow disk into:
6
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | |R| |Y|
Select an empty column (0-6) to drop a Red disk into:
55
Sorry, you have entered an invalid column number.
Select an empty column (0-6) to drop a red disk into:
3
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | |R|R| |Y|
Select an empty column (0-6) to drop a Yellow disk into:
45
Sorry, you have entered an invalid column number.
Select an empty column (0-6) to drop a Yellow disk into:
5
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | |R|R|Y|Y|
Select an empty column (0-6) to drop a Red disk into:
2
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | |R|R|R|Y|Y|
Select an empty column (0-6) to drop a Yellow disk into:
5
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | |Y| |
| | |R|R|R|Y|Y|
Select an empty column (0-6) to drop a Red disk into:
1
| | | | | | | |
| | | | | | | |
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
| | | | | | | |
| | | | | | | |
| | | | | |Y| |
| |R|R|R|R|Y|Y|
Congratulations, the red player won.
>Exit code: 0 Time: 1316
LIMITATIONS:
This is a 7-column game and will only accept values from 0 to 6. All other values
will be discarded.
IMPROVEMENTS:
The program can be improved by adding a functionality for draw in case no body
wins.
BUGS:
No known bugs.
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
TOP DOWN DESIGN:
ConnectFour
createPattern
redPlayer
yellowPlayer checkWinner
displayPattern
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
ALGORITHM:
--Inputs- -
* column – The column where red or yellow user want to add their disk.
--Variables --
* pattern: Pattern of the grid of columns of the game
* found: To check if the winner is found
* count: To count which player’s turn it is.
-- Steps --
1. pattern createPattern()
2. Print pattern
3. found true
4. count0
5. while found=true
5.1 if count/2=0
Red Player’s turn
5.3 else
Yellow Player’s turn
5.4 countcount+1
5.5 print pattern
5.6 If checkWinner(pattern) is not equal to empty and checkWinner(pattern)=”R”
Print Red player won.
5.7 Else if checkWinner(pattern)=”Y”
Print Yellow player won
5.8 Else foundfalse
PROGRAM NAME: CountFour
AUTHOR: Hrishikesh Vyas-100271549, Carlos Cabello- 100262333, Students of CPSC 1150
-- Outputs - -
* pattern- pattern of grid of the game
* red or yellow player’s position of disk in the grid
* Winner between red or yellow
ACKNOWLEDGEMENTS:
This program was written as a requirement for CPSC 1150 at Langara College for Assignment-9.
The code used for printing the odd number of columns was inspired from this Math website:
http://mathworld.wolfram.com/OddNumber.html
The code was improved and developed with the help of these reference websites and forums:
http://stackoverflow.com/questions/32770321/connect-4-check-for-a-win-algorithm
http://www.javaproblems.com/2013/01/creating-connect-four-game-in-java.html
http://codereview.stackexchange.com/questions/100917/connect-four-game-in-java

