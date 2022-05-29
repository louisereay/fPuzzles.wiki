This adds a collection of constraints devised by Pallando into f-Puzzles. They will be available to add to puzzles in setting mode and conflict highlighting will be applied in solving mode.

## Clock Lines
Each adjacent digit must differ from its neighbours by 2, wrapping from the grid size to 1. So [gridsize] can be next to [gridsize] - 2 or 2.

## Chinese Whisper Lines
Each adjacent digit must differ by either 0 or 1 from its neighbours.

## Weak Palindrome Lines
Digits that are the same distance from the ends of the line must match both in their odd/even parity and high/low parity. So 1 could match to 1 or 3 in a traditional 9x9 sudoku.

## Antipalindrome lines
Digits that are the same distance from the ends of the line must sum to [gridsize] + 1. So in a 9x9 Sudoku, corresponding digits must sum to 10.

## Sweeper Cells
There are 9 variants of the sweeper cell implemented, each with a different set of matching digits. The number in the sweeper cell is the total number of matching cells in the 3x3 grid centred on the sweeper cell. Sweeper Cells are flaggable, when the flag is enabled, the centre square will not be counted.

1. Doubles - 1,2,4,8,16
1. Evens - 2,4,6,8,10,12,14,16
1. Fibonacci - 1,2,3,5,8,13
1. Highs - The top half of the number set, including any middle digit (eg. 5,6,7,8,9)
1. Lows - The low half of the number set, excluding any middle digit
1. Odds - 1,3,5,7,9,11,13,15
1. Primes - 2,3,5,7,13
1. Squares - 1,4,9,16
1. Triangles - 1,3,6,10,15

## Sum Dot
A Sum Dot can be placed between two cells. The number in the dot represents the sum of the digits surrounding it. Sum Dot is flaggable. When flagged, the appearance of the dot will be blueish rather than brownish and the number will represent the remainder when the sum is divided by the grid size (if 0, then the grid size is used instead).

Installation link: https://github.com/louisereay/fPuzzles/raw/main/Fpuzzles-PallandoConstraints.user.js