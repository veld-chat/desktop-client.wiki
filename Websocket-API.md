Receive events
| Opcode | Type | Description |
| --- | --- | --- |
|channel:create | Channel | channel was created, or user joined channel
|channel:delete | Channel | channel was deleted, or current user was removed
|member:create | MemberEvent | member joins the channel
|member:delete | MemberEvent | member leaves the channel 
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
