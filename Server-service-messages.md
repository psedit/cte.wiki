The CTE server employs various micro services for functions like file i/o, client management, etc. These services communicate communicate by way of messages through the MessageBus service.

## Basic structure
Each message has the following basic structure:

```
{
    "type": <message type>,
    "uuid": <message uuid>,
    "sender": <sender service>,
    "pref_dest": <preferred receiving service>,
    "content": <message payload>
}
```

## Message list
The list below details the specific fields of the `content` field for each message type

### `cursor-move`
```
{
    "user": <client username>,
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
    "request_address"
}
```
