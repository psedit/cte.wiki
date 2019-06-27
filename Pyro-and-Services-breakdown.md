## Pyro
The server makes use of service architecture build upon Pyro4. For more information, see [Pyro4's website](https://pythonhosted.org/Pyro4/).

Pyro allows function calls to be made between separate python processes.

## The Service class
The service class provides the basic functionality

Currently, the services are:
* [[Websocket|The Websocket Service]] - This services is the connection of the server with the clients. It forwards messages from both directions to the corresponding receivers. 
* [[Filesystem|The Filesystem Service]] - Contains all file-based logic, and therefore most interactions of the client with the server are computed in here.
* Logger - Used by other services to log results, errors and warnings to standard out and a specified log file.