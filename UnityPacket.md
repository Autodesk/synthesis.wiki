## *DEPRECATED*

* **Start()** - Initializes the server and client threads for WPI communication.
    * It first starts the threads without a bind function.
    * A temporary boolean, which tells the server when to bind on the second iteration, is then set (to true).

* **Stop()** - Joins threads and cleans sockets.

* **ServerInternal()** - Receives UDP packets from the WPI library.
    * It first creates a new UDP client, then binds to the localhost on a specified port.
    * It uses a fixed networking buffer, to receive and store raw UDP packets.

* **ClientInternal()** - Sends UDP packets to the WPI library on the localhost.

* **GetLastPacket()** - Takes the raw UDP packets stores in ServerInternal(), and writes it to a structure in Unity.

* **WritePacket()** - Sends the client networking buffer by reference to InputStatePacket.write().