This article is about the PriveAPIInstance class of the PriveAPI Module in the PriveAPI Package.

The PriveAPIInstance class is used to implement the client side of Prive. It needs the AutoKeepAlive class from the same file (PriveAPI.py). The error codes of the functions are listed in PriveAPI_ErrorCodes.py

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

### login
The login function takes 2 arguments:
* userName: str
* password: str

Logs in the instance as <userName> using <password> as password.
