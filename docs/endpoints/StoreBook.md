# Store Book
This operation will store a book within the book management system if it does not already exist.

## StoreBookRequest
### Body

| Name | Data Type | Contraints | Notes |
| --- | --- | --- | --- |
| title | string | Required, Max length 100 | |
| author | string | Required, Max length 100| | 
| mediaType | string | [MediaType](../general.md#MediaType) | backend will always toUpper this field before storing |

## StoreBookResponse
__code__: 201 - created
### body
[Book object](../general.md#Book)


### Errors
- BookNotFoundError - book not found in the library api system

## Notes: 
Using the open library api for book metadata like isbn.
example request: 
```json
https://openlibrary.org/search.json?title=atmosphere&author=Taylor Jenkins Reid
```

example response:
```json
{
	"numFound": 1,
	"start": 0,
	"numFoundExact": true,
	"num_found": 1,
	"documentation_url": "https://openlibrary.org/dev/docs/api/search",
	"q": "",
	"offset": null,
	"docs": [
		{
			"author_key": [
				"OL7290222A"
			],
			"author_name": [
				"Taylor Jenkins Reid"
			],
			"cover_edition_key": "OL57589180M",
			"cover_i": 15098710,
			"ebook_access": "no_ebook",
			"edition_count": 5,
			"first_publish_year": 2025,
			"has_fulltext": false,
			"key": "/works/OL42412330W",
			"language": [
				"eng",
				"dut"
			],
			"public_scan_b": false,
			"title": "Atmosphere"
		}
	]
}
```