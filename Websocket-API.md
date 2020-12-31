# v0

Receive events
| Opcode | Type | Description |
| --- | --- | --- |
|channel:create | Channel | channel was created, or user joined channel
|channel:delete | Channel | channel was deleted, or current user was removed
|user:join | MemberEvent | member joins the channel
|user:leave | MemberEvent | member leaves the channel 
|message:create | [Message](https://github.com/velddev/node-chat-server/wiki/Models#message) | message creations event
|sys-error | string | error, ratelimit, etc.
|user:typing | [User](https://github.com/velddev/node-chat-server/wiki/Models#user) | user starts typing
|ready | Ready | you joined the room
|sys-commands | string[] |get all current registered commands (only serverside now)

Send events
| Opcode | Type | Description |
| --- | --- | --- |
|usr-msg | MessageCreate | message creations event
|usr-typ | [User](https://github.com/velddev/node-chat-server/wiki/Models#user) | user starts typing
|login | LoginPayload | you joined the room

# V1

## WebSocket protocol
The new WebSocket protocol no longer allows any send events with the exception of the initial authorization call.

Now that events are going through a WebSocket, data is contained in a payload rather than a single object.

```ts
{
  t: number,
  d: T
}
```

## Send Event(s)
| OP | Opcode name | Data Type | Description | 
| --- | --- | --- | --- |
| 0 | Authorize | AuthArgs | Arguments to log you in |

## Receive Events
| OP | Opcode name | Data Type | Description | 
| --- | --- | --- | --- |
| 1 | Ready | ReadyArgs | Ready payload which returns your user data |
| 2 | Message Create | Message | Message create |
| 3 | Message Update| Message | |
| 4 | Message Delete | Snowflake | |