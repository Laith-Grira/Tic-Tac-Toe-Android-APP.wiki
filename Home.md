**Welcome to Tic-Tac-Toe Android App wiki!**

> This assignment is about a mobile app, which is a TicTacToe game 3x3.
> Since we did a fully java code of TicTacToe game in my previous ITI 1121 class, I got the idea of making this game in a mobile app.
> This game has a 3x3 board, two human player X and O, and it includes a score board in the top to see the winner

**User Stories:**
> * Clicking on any cell to choose your move
> * The score of the board can be viewed at the very top of the app
> * Player who scores more wins the game
> * Player X always starts first
> * The game is draw if all 9 cells are full with no winner

**Instructions:**
> To play this game, all you have to do is to choose an empty cell, player X always starts, and to win the game you have to get 3 of her marks in a row (up, down, across, or diagonally), and if 9 cells are full, it is a draw, and you always view the score on the board at the top.

**System architecture:**
> * This system doesn't have any framework or patterns that have been used.
> * The class diagram can be found in the brightspace file.

**Tests:**
> * When we first launch the game, the score of both player X and O should be zero.
> * If the player X clicks on any empty cell, the text of the cell becomes "X", same thing for O, which should display "O".
> * If any player clicks on a used cell, his move should not count and he must choose another empty cell.
> * The first player who manages to get get 3 marks in a row (up, down, across, or diagonally), he wins the round, his name should be displayed, and his score increments by +1 in the score board.
> * If all the 9 cells are full and there is no winner, a message "Draw!" should be displayed and the score remains the same.