Receive events
| Opcode | Type | Description |
| --- | --- | --- |
|usr-msg | [Message](https://github.com/velddev/node-chat-server/wiki/Models#message) | message creations event
|sys-join | User | user join event
|sys-leave | User | user leave event
|sys-error | string | error, ratelimit, etc.
|usr-typ | User | user starts typing
|ready | Ready | you joined the room
|sys-commands | string[] |get all current registered commands (only serverside now)

Send events
| Opcode | Type | Description |
| --- | --- | --- |
|usr-msg | MessageCreate | message creations event
|usr-typ | User | user starts typing
|login | LoginPayload | you joined the room
