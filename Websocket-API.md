Receive events
| Opcode | Type | Description |
| --- | --- | --- |
|usr-msg | [Message](https://github.com/velddev/node-chat-server/wiki/Models#message) | message creations event
|sys-join | [User](https://github.com/velddev/node-chat-server/wiki/Models#user) | user join event
|sys-leave | [User](https://github.com/velddev/node-chat-server/wiki/Models#user) | user leave event
|sys-error | string | error, ratelimit, etc.
|usr-typ | [User](https://github.com/velddev/node-chat-server/wiki/Models#user) | user starts typing
|ready | Ready | you joined the room
|sys-commands | string[] |get all current registered commands (only serverside now)

Send events
| Opcode | Type | Description |
| --- | --- | --- |
|usr-msg | MessageCreate | message creations event
|usr-typ | [User](https://github.com/velddev/node-chat-server/wiki/Models#user) | user starts typing
|login | LoginPayload | you joined the room
