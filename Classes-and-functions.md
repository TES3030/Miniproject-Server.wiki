Here's a description of central classes

## Server
Server runs the ServerThread and adds a new thread every time a new client connects.

### main
Creates a socket and displays the IP of the server. Then the server keeps listening for clients and connects them in the while loop.
```java
            ServerSocket serverSocket = new ServerSocket(3000);
            System.out.println("IP address: " + Inet4Address.getLocalHost().getHostAddress());

            while(true) {...}
```

## ServerThread
Let's the client connect with a unique nickname, and has a nested do while loop where the inner is the game, and the outer is the game lounge.

## GameLounge
Where all chat handling occurs.