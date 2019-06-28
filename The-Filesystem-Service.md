## Filesystem basics
The _Filesystem_ service handles all file operations on the server. This is a broad array of features, of which a overview can be found below. In essence, it allows the clients to access the files stored on the server, edit them, and save their changes. Additionally, it broadcasts all relevant client actions to the other clients on the server.

#### A comprehensive list of features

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
The `ServerFile` class is, however, an useful abstraction, as it links the piece table to an actual file on disk which allows for saving and reloading. Additionally, it stores the  clients which are present within the file as well as their cursor positions. Clients are identified their username, which is always unique.

## Cursor Lists

The cursor list is stored within the ServerFile class as a list of an user identifier (their username) together with a piece UUID in which they are located, an offset within this piece and the column. If the piece table updates, e.g. if a lock is added, the piece UUID's might change. Since we know that during these operations the file represented by the piece table is constant, we reposition the cursors by converting the positions to absolute row numbers and back after the table has updated. Cursor changes are always broadcast to the other clients, such that they can render the user's position as they move around.

## Locks
Locking on the other hand is done within the piece table itself. When an user request a (valid) lock, a new piece is overlayed over the appropriate pieces within the table, and the username of the user is stored as the `owner` field of this piece. The updated table is thereafter broadcasted to the other clients, who can infer from the `owner` field of the piece that it is locked.

The piece table has additional functionality to make sure the table is fragmentised as little as possible. It has functions to merge all adjacent unlocked pieces together and knit their contents into a single block (`merge_unlocked_pieces`), to merge the pieces adjacent to a locked pieces if they have the same owner (`_merge_neighbours_same_owner`) and to remove all unused blocks in the block list of the piece table (`clear_unused_blocks`). The last of these functions is the only one called from filesystem, as block changes are broadcasted individually to the clients.

Unlocking is as simple as setting the `owner` field to the emtpy string `""`, which indicates it has no owner. `merge_unlocked_pieces` is called in the unlock function of the piece table. When clients leave a file, all their locks are removed. When a client disconnects, the clients is also made to leave every file, and their locks are removed as well.