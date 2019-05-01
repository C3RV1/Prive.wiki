This article is about the PriveAPIInstance class of the PriveAPI Module in the PriveAPI Package.

The PriveAPIInstance class is used to implement the client side of Prive. It needs the AutoKeepAlive class from the same module (PriveAPI.PriveAPI). The error codes of the functions are listed in PriveAPI.PriveAPI_ErrorCodes.py

It has the following components:
* Constructor
* createUser
* login
* deleteUser
* updateKeys
* logout
* close
* keepAlive

### Constructor
The constructor takes 5 arguments:
* serverIP: str
* serverPublicKeyFile: str (optional, default is serverPublicKey.pk)
* serverPort: int (optional, default is 4373)
* autoKeepAlive: bool (optional, default is True)
* keySize: int (optional, default is 4096)

It sets up the PriveInstance instance.

### createUser
The createUser functions takes 2 arguments:
* userName: str
* password: str

It creates a new user named <userName> and with <password> as password.

Returns the error code.

### login
The login function takes 2 arguments:
* userName: str
* password: str

Logs in the instance as <userName> using <password> as password.

Returns a tuple. The first element is the error code and if the account is locked the second element is the time until the account is unlocked.

### deleteUser
The deleteUser function doesn't take any arguments.

Deletes the user you are logged in to.

Returns the error code.

### updateKeys
The updateKeys function doesn't take any arguments.

Generates a new pair of RSA Keys and updates them on the Prive Server.

Returns the error code.

### logout
The logout function doesn't take any arguments.

If you are logged in, it logs you out of the account.

Returns the error code.

### close
The close function doesn't take any arguments.

It closes the conection between the server and the PriveAPIInstance.

Returns the error code.

### keepAlive
The keepAlive function doesn't take any arguments.

It sends a keepAlive message to the server. If the server doesn't receive a keepAlive message from the client in some amount of time (specified in the config.py server file), the timeout will expire and the server will close the connection with the client.

Returns the error code.