This article is about the AutoKeepAlive Module in the PriveAPI Package.

The AutoKeepAlive class is used by the PriveAPIInstance class if the autoKeepAlive it is set to True, which by default is.
What it does is keep sending to the server the keepAliveMsg to the server in intervals of 2 seconds.
It is not meant to be used outside of PriveAPIInstance.

### Constructor
The Constructor takes 2 arguments:
* serverSocket: socket.socket (Socket to the server)
* keepAliveMsg: str (Message made to send keepAlive)