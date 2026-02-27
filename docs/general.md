# Book 
| Name | Data type | Constrains | Notes | 
| --- | --- | --- | --- |
| title | string | Required, Max length 100 | |
| author | string | Required, Max length 100 | |
| isbn | string | Required, Length: 10 or Length 13 | |
| publisher | string | Max length 100 |
| publishDate | DateOnly | | |
| edition | string | | |
| language | string | | |
| rating | integer | 1 to 5 | |
| mediaType | MediaType | | |

# MediaType
MediaType is a enum "HARDCOVER" | "PAPERBACK" | "AUDIOBOOK" | "EBOOK"