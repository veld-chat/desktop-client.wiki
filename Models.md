## Message
| Name | Type | Description
| --- | --- | --- |
| content? | string | Message content |
| embed?   | Embed  | Embed |

Note: either content or embed need to be supplied.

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