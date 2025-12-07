# System overview ♙
This is a console-based game implemented in Java where the user can decide to play either chess or checkers. It allows two users to play using algebraic notation for input to choose which pieces are moved and where. 

## ☆ Objetives
The purpose of the program is to allow two players to have a full game of their choice taking turns to write commands on the console. If the users decide to play Chess, they will be presented with a functioning Chessboard and will have to follow the rules of Chess. This means that all the pieces will have their own legal movements and the players will have alternating turns to move their pieces as they wish until one of the players checkmate the other. 

If the users decide to play Checkers, the corresponding board will be displayed with all of its pieces in place and the players will be free to play using the consoles following the rules of Checkers alternating turns.

## ♯ Main Features
Both games will be played on a chessboard consisting of a grid with the traditional black and white squares.

|<img width="370" height="244" alt="image" src="https://github.com/user-attachments/assets/d2e1508a-5eff-4ba4-91cf-3f334c73ae48" />|
|--|

The board acts as a grid where the vertical columns correspond to the letters a - h. The horizontal rows are numbered 1 - 8. In this way, each square has a specific coordinate, like g5. It allows two users to play using algebraic notation for input to choose which pieces are moved and where.

|<img width="370" height="344" alt="image" src="https://github.com/user-attachments/assets/51ebe9f5-6571-4069-b1ad-bf40ce903d6a" />|
|--|

The game mechanics will vary depending on which of the two games the users decide to play:
1. **Chess**
> If the users decide to play Chess, the black and white board will display the black and white pieces that correspond to the game: Pawn, Queen, King, Bishop, Knight and Rook. The players take turns moving their pieces using algebraic notation (g5 to g6 for example) until the King is captured. This will trigger the condition for winning/losing in the game, and the program will finish.

2. **Checkers**
> If the users decide to play Checkers, the black and white board will display the pieces that correspond to the game. That is, Men, at least until it acquires the status of King or Dame. The players take turns moving their pieces in the same algebraic notation, except that unlike Chess where the game ends once the King is captured, in Checkers the winner is the person that has captured the greatest amount of the enemy pieces. However, a stalemate or draw can also happen if both players have an equal amount of enemy pieces and cannot force a win.


## ✘ Limitations
## ★ Prerequisites

---
[Return to Home](Home)  |  [Continue to Installation](Installation)