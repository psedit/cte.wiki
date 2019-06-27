## Filesystem basics
The _Filesystem_ service handles all file operations on the server. This is a broad array of features, of which a overview can be found below. In essence, it allows the clients to access the files stored on the server, edit them, and save their changes. Additionally, it broadcasts all relevant client actions to the other clients on the server.

#### A short list of features

* The current working directory can be requested, with which clients can select the available files;
* Clients can (and are required to) join specific files to gain access to its contents and functions;
* Cursor locations are stored and broadcasted to users;
* Clients can request locks in files, and
* Clients can update the file content in their locks;
* Clients can add, remove or rename files;
* Clients can download all files on the server;
* Clients can upload files to the server.

### Class structure
Almost all actions which the filesystem does are message handling operations. We discuss the syntax in depth in the [[Pyro and services basics|Pyro and Services breakdown]].

The `Filesystem` class main component is the `files` dictionary, in which each key, a file path, refers to a `ServerFile` class, the representation of the file in memory. File paths are relative to the root directory `file_root` (for more information on setting this directory up see [[the installation guide|Installation Guide]]), and always refer to an actual file on disk.

All message handling



## ServerFile

Here, the clients currently present within the file are being

## Locks
Locks are stored within the ServerFile, and thus in the piece table.

_todo_

## Cursor Lists
The cursor list is stored within the ServerFile class

_todo_