### Setup
The GameServer class holds most of the interaction in the game. It starts by creating a thread for each Socket, and within each thread it listens for a client/connection.
- When a Socket is connected a Player object is initialized and put in the respective thread.
- Each Player object is in turn put into "LinkedList<Player> players". This way, each individual player and their unique streamwriter/reader can be accessed by referencing a node in the list ("activePlayerNode.Value.streamWriter.WriteLine" for the active player).
- nextNode and prevNode are created to represent the next and previous node in the list in relation to the active user. If the next node is null (if the list has ended), then nextNode = the first node (player 3 guesses player 1's number) and if the previous node is null, then prevNode = the last node (player 1 guesses player 3's number).
- If there are less than 3 clients connected, "continue;" will skip the game code. When exactly 3 clients are connected, the game begins.


### Gameplay
- During the gameplay each client takes turn of choosing the target (the next or previous player) and guesses their number from 0 to 9. After the server asks a client to choose a target, it evaluates if the client chose previous or the next player and according to that it calls a function which allows to guess a number of that player or to change current players secret number (the number for the other players to guess). This guess is stored as an int and compared to the secretNumber field of the next player (if (nextNode.Value.secretNumber == guess)).
- If guess is equal to chosen players number, server returns "It's a hit!" and disconnects the next player, so they are out of the game. If not equal, server returns that the number is either lower or higher than the guess.
- If the player chooses to change his/hers secret number by typing in 1000, the player can type in the new secret number and they skip the turn to guess. This option is available only once per game.
- Then the turn passes to the next node (next player) in the list
- Game goes on as long as there is more than 1 player in the game, thus when only one player is left, that player wins.