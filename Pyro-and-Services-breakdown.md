## Pyro
The server makes use of service architecture build upon Pyro4. For more information, see [Pyro4's website](https://pythonhosted.org/Pyro4/). The reasons we chose for Pyro can be found [[here|Motivation and Limitations]].

Pyro allows function calls to be made between separate python processes. We mainly use Pyro to forward messages from the [[websocket|The Websocket Service]], which receives them from the connected clients, to a collection of services running on the server. These services are designed to handle a specific sub-collection of tasks, e.g. the [[filesystem service|The Filesystem Service]] which handles all file operations.

Pyro uses decorators to declare its visibility to other processes:
```
@Pyro4.expose
@Pyro4.behavior(instance_mode="single")
class Filesystem(Service):
    ...
```
Although most Pyro functionality is abstracted to the `Service` class, which we describe in the next section.

## The Service class
The `Service` class provides the basic functionality for communication, and therefore all services must inherit it as a parent class. 

## Message handling
 [[this section|Server Client messages]]

## An overview of the services
Currently, the services include:
* [[Websocket|The Websocket Service]] - This services is the connection of the server with the clients. It forwards messages from both directions to the corresponding receivers. 
* [[Filesystem|The Filesystem Service]] - Contains all file-based logic, and therefore most interactions of the client with the server are computed in here.
* Logger - Used by other services to log results, errors and warnings to standard out and a specified log file.