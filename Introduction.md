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


## ✘ Limitations in the game and the program
### 1. The game
**In chess:**
- Castling could not be implemented
- En passant could not be implemented
- Promoting a pawn could not be implemented
- Automatic checkmate is not detected; it goes through manual verification

**In checkers:**
- It does not detect when a player runs out of moves; it has to go through manual verification
- It does not allow multiple pieces to be captured per turn.

### 2. The program
The program must stay within the following limits in order to function correctly: 

- The pieces must stay inside the boundaries of the board at all times. The program will not allow a piece to have a destination cell that is not within the range of a-h column, 1-8 row.
- The pieces are only allowed to move according to their valid movement patterns. For example, a Rook can move forward, backwards and to the sides but not diagonally.  The program will not allow a piece to move to a destination cell that falls out of its designated path. 
- Both Chess and Checkers must abide by the gameplay rules that traditionally belong to them. 
- In Chess the program can detect when the next move could lead to a checkmate and will ask the user if the checkmate takes place or not. If the user. replies No the game will continue until the same condition presents itself and the user answers Yes. This will allow the program to finalize the game.

## ★ Prerequisites

- Know how to use chess notation.
- Know the basic movements of the pieces in both chess and checkers.

---
[Return to Home](Home)  |  [Continue to Installation](Installation)