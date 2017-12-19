# [Two Player Tic-Tac-Toe](https://en.wikipedia.org/wiki/Tic-tac-toe)
Also called **noughts and crosses** or **X's and O's**


## Game Rules
You have to place your token, as described later, on a **3*3 square**. Every turn you are allowed to place **only one token on one field of the grid**. The player who succeeds in placing three of their token in a **horizontal, vertical, or diagonal** row wins the game.

The following example game is won by the first player, X:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/Tic-tac-toe-game-1.svg/479px-Tic-tac-toe-game-1.svg.png)

Players soon discover that best play from both parties leads to a **draw**. So, tic-tac-toe is most often played by young children.
Because of the simplicity of tic-tac-toe, it is often used as the branch of **artificial intelligence** that deals with the searching of game trees.

It is straightforward to write a computer program to play tic-tac-toe perfectly, to enumerate the 765 essentially different positions (the state space complexity), or the 26,830 possible games up to rotations and reflections (the game tree complexity) on this space.

## Combinatorics
When considering only the state of the board, and after taking into account board symmetries (i.e. rotations and reflections), there are only 138 terminal board positions. Assuming that X makes the first move every time:

* 91 distinct positions are won by (X)
* 44 distinct positions are won by (O)
* 3 distinct positions are drawn (also known as a cat's game)

## Token
* Cross (X)
* Circle (O)


## Mathematic aspect
Number of possible turns:
* The first player has 9 opportunities to place his token, the second player has 8 opportunities and so on...
* So the number of possible turns in the first five rounds are **9 x 8 x 7 x 6 x 5 = 15120** 

All different patterns of 5 X's and 4 O's:
* It examines how many possibilities there are to fill 9 fields with 5 crosses and 4 circles. For this purpose, the patterns are represented by a nine-digit number in the binary system. The result is: there are 126 different patterns.
* For this the formula applies: n = 9! / (4! * 5!) = 126.

## Extensions
**x*x Grids**
* You are allowed to make your grids as big as you want.
* [more information](https://en.wikipedia.org/wiki/M,n,k-game)


**Reverse rules** 
* The rules are the other way round, so you lose when you place three token in a row.