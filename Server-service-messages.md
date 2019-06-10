The CTE server employs various macroservices for functions like file i/o, client management, etc. These services communicate communicate by way of messages through the MessageBus service.

## Basic structure
Each message has the following basic structure:

```
{
    "type": <message type>,
    "uuid": <message uuid>,
    "sender": <sender service or sender client address>,
    "pref_dest": <preferred receiving service>,
    "content": <message payload>
}
```

## Message list
The list below details the specific fields of the `content` field for each message type and a short description.

### General messages

#### `broadcast`
Sends a message to all listed clients.
```
{
    "address_list": <addresses to broadcast to> 
    "msg": <payload message>
}
```

#### `net-send`
```
{
    "address_list": <address(es) to which response is sent>,
    "msg": <message to be sent to client>
}
```

#### `file-join`
Tells the server that the specified client joins the file, after which it becomes 
eligible for `file-content-request` and `cursor-move` messages. Clients are expected 
to join multiple files, corresponding to which files are opened (in tabs for example) 
in their editor.
```
{
    "address": <address which joins the file> 
    "file_path": <file to join>
}
```

#### `file-leave`
Leaves the file, undoing the `file-join` message.
Clients should always leave the file when closing the file/tab on the client side, 
such that unused files can be removed from server RAM.
```
{
    "address": <address which leaves the file> 
    "file_path": <file to leave>
}
```

#### File I/O

#### `file-list-request`
Messages for requesting a list of the available files in the server (send by 
client) and the corresponding response (send by the server). 
```
{
    "address": <address of the client which requested the directory tree>
}
```

#### `file-list-response`
```
{
    "address": <address to send the directory tree to>
    "dir_tree": <directory tree of the server files"
}
```

#### `file-list-broadcast`
Broadcast variant of the above messages. Used by the server when the file 
list is updated.
```
{
    "dir_tree": <directory tree of the server files"
}
```

#### `file-content-request`
Requests a block of the specified file. If `end` is -1, returns until the last 
line. Only send this message if the client has joined the file in question using 
the `file-join` message.
```
{
    "file_path": <requested file path>,
    "start": <first requested row>,
    "end": <last requested row>,
    "address": <address of the client which requested the file>
}
```

#### `file-content-response`
Sends back the requested file data to the client. Send by the server only.
```
{
    "address": <address to which response is sent>,
    "file_content": <contents of the file>
}
```


### Cursor movement

#### `cursor-move`
Moves the client's cursor to the specified location within the file.
```
{
    "address": <address of moving client>
    "file_path: <relative path of the file>
    "row": <cursor position row>,
    "column": <cursor position column>
}
```

#### `cursor-move-broadcast`
Broadcast of the new cursor position of the specified client.
```
{
    "address": <address of moving client>
    "file_path: <relative path of the file>
    "row": <cursor position row>,
    "column": <cursor position column>
}
```


### File locks

#### `file-request-lock`
```
{
    To be determined
}
```
