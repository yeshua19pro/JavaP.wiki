# How to Play — Commands Reference

Once you initiate the program, you will be greeted by a menu that allows you to choose whether you want to play 1. Checkers or 2. Chess. Choose the number that corresponds to the game you wish to play. Then the program will then deploy the board and pieces that are consistent with the chosen game. It will then ask you to enter the number cell where the piece you wish to move is located using algebraic notation. 

> For example, in Chess, if you enter a1 you will have chosen a Rook. 

| <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/f99ac89f-dffd-4ed1-9f86-2e351d755e09" /> |
| ------- |

> Next, the program will ask you to enter the cell number where you want the piece to go. Following the Rook example, since this piece is only allowed to move forward, backwards, and to the sides, the cell you chose must be either on the same column in regards to the letter, or on the same row in regards to the row in regards to the number.

| <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/3e478831-949c-4d86-8723-7a648c8f7295" /> |
| ------- |

> 

Then the turn will alternate and the other player will be given the chance to choose and move one of their own pieces.

The game will continue to alternate turns in this way until the conditions for either win/lose or draw are met. These will vary depending on the chosen game. In Chess that would mean that the King is captured, while its equivalent in Checkers would be the player with the largest amount of captured pieces.

It is possible in both Chess and Checkers that neither player can force a win and so the game would end in a draw.

---

## 1. **Chees** 
In this game there are six different types of pieces that each have their own movement patterns for a total of 16 pieces per side:

<details>
  <summary><strong>Information</strong></summary>

###  Rules implemented

|**Queen** |**King**  |
| ------ | ----------------------------------------- |
|<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/463dcc98-d82e-4e39-ae65-3a4b53f8042b" /> |<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/cb8b702c-af4e-416c-ada7-771fb9698ec4" /> |
|Moves any number of squares diagonally, horizontally and vertically ‎ ‎ ‎ ‎ ‎ ‎ | Moves one square in any direction |
|**2 Knights** |**2 Rooks** |
|<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/e570fa8d-e33f-4e23-aac7-9ed5b94960a2" /> | <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/c8f7a6d4-496d-471d-9cbf-a92c3dd0fb63" /> |
|Moves in an L-shape, 2 squares in a straight direction, one perpendicular to that | Moves any number of squares horizontally or vertically |
|**2 Bishops** |**8 Pawns** |
|<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/9a41b78d-4a93-4345-93a0-ba7dd5609f2d" /> | <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/b310a65a-1ae7-4fde-98e8-b9c4a347b15e" />|
|Moves any number of squares diagonally‎ ‎ ‎ ‎ ‎ ‎ |Moves one square forward except for its first move when it can move to squares forward. |
||However to capture an enemy piece it must move diagonally one square forward. |

In Chess White always goes first. For the first move the only available pieces to be moved are Pawns or Knights because the rest of the pieces aren’t allowed to jump over existing pieces. After the White’s move it’s Black’s turn, and they have the same conditions for their first move. The game continues in this fashion with the individual pieces following their allowed movement patterns until the King is captured. This move is called Checkmate. The program will detect when there is the possibility of  a Checkmate move and will ask the user if the move happened and the King has been captured. If the user answers No, the game will continue until this condition is met again. But if the user says Yes, the game will end.


###  Game Example

- Enter the number cell: 
`d2`
- Enter the number cell you wish to move the piece:
`d3`
- Enter the number cell: 
`g8`
- Enter the number cell you wish to move the piece:
`f6`

| <img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/f6d3edb4-3485-4336-aced-ff106deee832" /> |
| ------- |

</details>

---

##  2. **Checkers**
In this game all the pieces are placed on the dark squares of the first three rows and start with the same diagonal - forward movement pattern. 

<details>
  <summary><strong>Information</strong></summary>

###  Rules implemented
Traditionally Black moves first but in this program White moves first advancing their piece in the next available vacant square and then Black does the same.

| <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/17490668-58dd-4b1c-b03b-8be0bbd8db20" /> |
| ------- |

> This continues alternating turns until a piece is met with an enemy piece which can be captured and removed by jumping over it if the next square behind the opposing piece (diagonally) is empty. Multiple jumps are allowed if there are enough available vacant spots to allow it.

| <img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/df844041-8b21-40ce-b21b-988fdd3f2f0c" /> |
| ------- |

> The game continues alternating turns until all the pieces are captured. Whoever captures the largest amount of enemy pieces wins.

###  Game Example

- Enter the number cell: 
`b6`
- Enter the number cell you wish to move the piece:
`a5` 
- Enter the number cell: 
`g3`
- Enter the number cell you wish to move the piece:
`f4`

|<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/004f0939-8923-479c-aac4-144e5fb24777" /> |
| ------- |

</details>

---

---
[Return to Installation](Installation)  | [Continue to Troubleshooting](Troubleshooting)