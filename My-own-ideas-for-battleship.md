# Home
Welcome to the Battleship wiki!

This game design document describes the details of a 2D war-themed guessing game, which involves ships placed in a grid and guessing the positions of the ships opponent's grid.

# Team and Title details
**Team members**
* Daskhina Venuli Karunaratne 101040696 
* Hei Tung Wong 101664795 
* Pranav Gupta 101335790 


**Title of the game** <br>
Battleship

# Overview of the gameplay
Battleship is a war-themed guessing game for two players with opponents trying to guess the location of the other's various ships. <br>
Before the game begins, each player secretly arranges their ships on their 10x10 grid. 

There will be two players, one will be a user, the other will be a computer or another user.

After the ships have been placed, the game begins and each player will take turns to guess a square in the opponent's grid.
Particularly in the game, the users will get only one turn to find one of the ships. So the results can turn up to be a user finds the ship and search for another without losing the turn or another result can be the user doesn't find the ship and taps on the empty grid losing their turn.

When a player guesses all squares which a ship has been placed in the opponent's grid that particular ship is sunk. Likewise, when all of a player's ships are sunk, the game is over and the opponent wins.

* visual style: 2D, not a strong image-based game
* audio style: a single tone for every move
# Game screen and flow
intro screen
(Swinburne splash screen)

main menu
(new game)
(high-score)
(credits)

in-game
(place our own ship) <---- player1 
(player 2 one the left---one top of the P1 base) (player 1 one the right----one top of the P2 base)
(time limit for each move)

high-score
(the one who destroyed all the ships, wins the game)

closing credits
(our team name and details)

# User Interface
### Start Screen
![](https://github.com/pranavgeorge/Battleship/blob/master/IMG_1201.JPG)
This is the page that the user will enter his name or leave it as anonymous and enter the game.

### Arranging Ships
![](https://github.com/pranavgeorge/Battleship/blob/master/IMG_1202.JPG)
In this page, the user will use to set up the game. Each player will be initially given four different ships with four different grid size. The user will then place the ships in the grid according to their choice. There will be instructions below the page for the movement and the placing of ships.

### Game main
![](https://github.com/pranavgeorge/Battleship/blob/master/IMG_1203.JPG)
This page has two grids; one with the grid for the computer and the other grid for the player. Below the page, there will be an option to leave the game or view the credits.

### Scores
![](https://github.com/pranavgeorge/Battleship/blob/master/IMG_1204.JPG)
The final screen will show the game score once the player has completed the game. The player has the choice to replay the game by clicking "play again" or exit the game.
# Gameplay
1. Player will be able to see a 10x10 grid at the beginning 
2. Player need to place their ships on the grid, according to the grid size of the ships
3. There's an option for the player to reset the ships location in case they need to make changes
4. There's a OK button for player to confirm their ships location and carry on to the main game-play
5. When the game starts, players will see two 10x10 grid on the screen
6. Player 1 base on the left, with Player 2 playing on it, vice-versa
7. Player needs to find the location of ships on the opponent's grid
8. Player takes turn
9. When a player marks an empty square the grid turns into a cross and the player loses their turn
10. When it is your opponent's turn to fire shots at you, each time one of your ships receives a hit the opponent will have an extra turn.
11. Repeat steps 9-10 until one player guesses all the ships of the opponent, the game finish
# Assets
images:
*** Logo of the game, company (SwinGame)
*** Buttons
*** background image
*** Ships 
*** a cross (to display an empty location)


Sounds:
*** hit sound
*** missed sound (empty)
*** background music
