Here's a description of central classes

# Server
Server runs the ServerThread and adds a new thread every time a new client connects.

### main
Creates a socket and displays the IP of the server. Then the server keeps listening for clients and connects them in the while loop.
```java
ServerSocket serverSocket = new ServerSocket(3000);
System.out.println("IP address: " + Inet4Address.getLocalHost().getHostAddress());

while(true) {...}
```

# ServerThread
Let's the client connect with a unique nickname, and has a nested do while loop where the inner is the game, and the outer is the game lounge.

### run
Overwrites the run function from Thread and contains the nested do while loop for the game and gamelounge.

#### do while gameLoungeRunning
Here the gamelounge code is located. If this loop terminates, the client disconnects.

#### do while areClientsReady
This is the actual game. A switch statement detects entered letters, sets numberOfLives and calls clientWon or clientLoss depending on the case.

#### finally
If the client is disconnecting remove the nickname and "out" from the list

### clientWon
Lets the client know they won, calls gamereset and sets the wordIsGuessed to false to reset the game

### clientLost
Lets the client know they suck and calls gamereset

### gameReset
Comes up with a new word
Resets lives 
Returns to gamelounge

### printWord
Prints the encrypted word with asterix at the unkown places and letters at the known places.

### enteredLetter
The function returns an integer based on input from the user to inform the server whether the input was correct, not correct or already existing. Furthermore the function outputs info to the clients to inform them about gameplay.

### inEnteredLetters
Checks if the character is contained in the word, used in printWord

### findEmptyPosition
returns the first empty spot of a char array, used in enteredLetter

# GameLounge
Where all chat handling occurs.

### clientInfo
Prints the information about the game lounge to the client

### checkForWord
Checks if the input matches any of the commands if it doesn't fit any command it prints the word in the chat 

### clientJoins
Adds the connecting client to the list of clients, displays connecting clients as well as all clients in the lobby