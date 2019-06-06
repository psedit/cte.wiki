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
The list below details the specific fields of the `content` field for each message type

### `broadcast`
```
{
    "msg": <payload message>
}
```

### `cursor-move`
```
{
    "row": <cursor position row>,
    "column": <cursor position column>
}
```

### `cursor-move-broadcast`
```
{
    "row": <cursor position row>,
    "column": <cursor position column>
}
```

### `file-content-request`
```
{
    "file_path": <requested file path>,
    "start": <first requested row>,
    "end": <last requested row>,
    "request_address": <address of the client which requested the file>
}
```

### `file-content-response`
```
{
    "response_address": <address to which response is sent>,
    "file-content": <contents of the file>
}
```

### `net-send`
```
{
    "response_addrs": <address(es) to which response is sent>,
    "msg": <message to be sent to client>
}
```