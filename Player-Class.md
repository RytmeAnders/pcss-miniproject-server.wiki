#General
When the client logs onto the server through a socket, they are handled as objects of the Player class, inheriting the fields and methods of this class. The class contains a streamwriter and streamreader, so each client has it own writer/reader that the server can write to.

Otherwise, the Player class has three fields, secretNumber, myTurn, and flag.
- secretNumber is the number that that player chooses to be guessed at the beginning of the game.
- When clients log on, the associated Player object is given a number corresponding to the order they log in (first is given a 1 and so forth). This is stored in myTurn.
- On the clients first turn, they myTurn number is displayed. The flag is used to set this body of code to false, so that the message is only displayed once.