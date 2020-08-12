## Embed
| Name          | Type        | Description
| ---           | ---         | --- |
| author?       | EmbedAuthor | author icon and value
| title?        | string      | title text
| description?  | string      | description text
| color?        | number      | color hex as a number
| footer?       | string      | footer text
| imageUrl?     | URI         | tiny image on the right top corner
| thumbnailUrl? | URI         | large image on the bottom

Note: at least one value needs to be set for it to render anything.

### EmbedAuthor
| Name          | Type        | Description
| ---           | ---         | --- |
| value         | string      | author text
| iconUrl?      | string      | icon URL

## Message
| Name     | Type   | Description
| ---      | ---    | --- |
| content? | string | Message content |
| embed?   | Embed  | Embed |
| mentions | snowflake[] | list of users mentioned by this message
| user     | User   | author of the message

### MessageCreateArgs
| Name     | Type   | Description
| ---      | ---    | --- |
| content? | string | Message content |
| embed?   | Embed  | Embed |

Note: either content or embed need to be supplied.

## Ready
| Name          | Type        | Description
| ---           | ---         | --- |
| user          | User        | current logged in user
| members       | User[]      | all users in the room right now
| token         | Token       | your token, or a brand new token if you're a new account

### LoginPayload
| Name          | Type        | Description
| ---           | ---         | --- |
| token         | Token       | token of the account you want to log into, explicitly set it to `null` if you want to create a new account.
| bot?          | boolean¹     | flag whether the user should log in as a bot.

¹ If a user with this token is already connected, this flag will be ignored.

## User
| Name          | Type        | Description
| ---           | ---         | --- |
| id            | snowflake   | unique id of the user¹
| avatarUrl?    | URI         | avatar URL
| name          | string      | username, defaults to anon-{id}
| bot           | boolean     | value whether user is a bot

¹ Pre-documented, right now it sends a `string` with the socket ID