## Pyro
The server makes use of a service architecture built upon Pyro. For more information, see [Pyro4's website](https://pythonhosted.org/Pyro4/).
Our reasons for choosing a Pyro-based system can be found [[here|Motivation and Limitations]].

Pyro allows function calls to be made between separate python processes. We mainly use Pyro to forward messages from the [[websocket|The Websocket Service]], which receives them from the connected clients, to a collection of services running on the server. These services are designed to handle a specific sub-collection of tasks, e.g. the [[filesystem service|The Filesystem Service]] which handles all file operations.

Pyro uses decorators to declare its visibility to other processes:
```
@Pyro4.expose
@Pyro4.behavior(instance_mode="single")
class Filesystem(Service):
    ...
```
Most Pyro functionality, however, is abstracted to the `Service` class, which we describe in a section below.

## The Service class
The `Service` class provides the basic functionality for communication, and therefore all services must inherit it as a parent class.

The class starts itself as a Pyro service, hooks into the message bus and can wrap messages so that the message bus can send them on to other services. Additionally, it allows message handlers to wait for a response to a request message they've sent. The way messages work is described in more detail in the [[client-server message list|Server Client messages]] and the documentation about the message bus (see below).

## Message bus
The `MessageBus` service is a special service responsible for relaying messages between other services. For more information on its implementation, see [[this page|Message Bus]].

## Message handling
Users of the service class can simply register functions to handle messages using the `message_type` decorator. The message bus simply calls the `handle_message` function on services, which demultiplexes the messages to the registered message handlers.

A complete list of message types can be found in [[this section|Server Client messages]]


## An overview of the services
Currently, the services include:
* [[Websocket|The Websocket Service]] - This services is the connection of the server with the clients. It forwards messages from both directions to the corresponding receivers.
* [[Filesystem|The Filesystem Service]] - Contains all file-based logic, and therefore most interactions of the client with the server are computed in here.
* Logger - Used by other services to log results, errors and warnings to standard out and a specified log file.