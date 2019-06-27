## Filesystem basics
The _Filesystem_ service handles all file operations on the server. This is a broad array of features, of which a overview can be found below. In essence, it allows the clients to access the files stored on the server, edit them, and save their changes. Additionally, it broadcasts all relevant client actions to the other clients on the server.

#### A short list of features

* The current working directory can be requested, with which clients can select the available files present on disk, in the root folder of the server;
* Clients can (and are required to) join specific files to gain access to its contents and functions. This is necessary for the server to be able to managing memory usage, as well as to know where users are currently active;
* The server handles file managements through seperate `ServerFile` classes, which contains:
  * A list of clients that have joined the file, and their cursor locations;
  * The piece table representation of the file, see also [[the page on this subject|File content structures]];
* When clients move their cursor, the server broadcasts their cursor changes to all clients in the same file.
* Clients can request locks in files, and
* Clients can update the file content in their locks, and the changes are broadcasted to all other clients in the file;
* Clients can add, remove or rename files;
* Clients can download all files on the server;
* Clients can upload files to the server.

### Class structure
Almost all actions which the filesystem does are message handling operations: it receives messages from the client, acts appropriately, and possibly replies to the client or broadcasts a message to a selection of clients.
All actual file editing functionallity is comes from its member classes. Only file adding/renaming/removal, directory tree requests and requests for downloading the entire project are computed within Filesystem itself.
We discuss the required syntax for message handling functions in [[Pyro and services basics|Pyro and Services breakdown]].

The `Filesystem` class main component is the `files` dictionary, in which each key, a file path, refers to a `ServerFile` class, the representation of the file in memory. File paths are relative to the root directory `file_root` (for more information on setting this directory up see [[the installation guide|Installation Guide]]), and always refer to an actual file on disk. Files on disk do not need to be represented in the `files` dict however, and are loaded and removed from memory dynamically as the clients _join_ and _leave_ files.


## ServerFile

The `ServerFile` class is basically a wrapper for the _piece table_. The piece table we use is a modified version of the classic piece table used in many file editors, which we describe [[here|File content structures]].
The `ServerFile` class is, however, an useful abstraction, as it links the piece table to an actual file on disk which allows for saving and reloading. Additionally, it stores the  clients which are present within the file as well as their cursor positions.

## Locks
Locks are stored within the piece table of every `ServerFile`. Details can be found in [[the corresonding page|File content structures]]. On the filesystem level, locks need to be retrieved and

When clients leave a file, all their locks are removed

_todo_

## Cursor Lists
The cursor list is stored within the ServerFile class

_todo_