Start by cloning the Client and Server repositories from Github:

**Client:** https://github.com/JuhaVuorenalho/HangBroClient.git

**Server:** https://github.com/TES3030/Miniproject-Server.git

In order the run the program, the Windows command prompt must be used. The program can be run either locally or with separate computers. In this example the steps are described the way a developer could try it.


**Running the server and client:**


**1.** Open two separate command prompts by typing "**_cmd_**" to the Windows Search bar

**2.** In the command prompt, navigate to the bin folder inside the folder where you have cloned the Github project by using command "_**cd ...\User\HangBro\bin**_"

**3.** Start the Server by typing"_**java Server**_"

![](http://i65.tinypic.com/11wdi7o.png)

The Server returns the user's IP address, which is needed by the client to connect to the server. The Server is listening for any incoming sockets

**4.** In the second command prompt repeat the step 2., then start the client by typing "_**java Client**_"

![](http://i64.tinypic.com/r2uu5c.png)

**5.** In the Client prompt, type "_**connect**_" to connect to the server.

![](http://i67.tinypic.com/2h72iw4.png)

**6.** Type the IP address that you received in the Server's command prompt.

![](http://i63.tinypic.com/fbjr50.png)

The server prints out the IP of each connected client.

![](http://i64.tinypic.com/29w4dis.png)

**7.** Enter a user name. Once entered, you will enter the loung and all the clients in the lounge will be displayed.

![](http://i67.tinypic.com/ddgj2b.png)

The lounge.

![](http://i67.tinypic.com/5akef6.png)

The Server prints out the connected Clients' IP address and username.

![](http://i68.tinypic.com/2lmrw9c.png)

The server keeps listening for the start command to start the game and also exit command to exit.

![](http://i66.tinypic.com/s3272b.png)

**8.** Start the game by typing "_**start**_" when all the players have joined.

![](http://i66.tinypic.com/20pxxfb.png)

**9.** Enter a letter.

![](http://i66.tinypic.com/fp1gu1.png)

If the guess is incorrect, the player lives get's deducted.

If the number of lives reaches 0, the game ends and the player is returned to the game lounge.

![](http://i65.tinypic.com/sxdloi.png)



