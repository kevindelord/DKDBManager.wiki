## Database matching an API

For many projects it is required to match a database hosted in a server and accessible through an API.
In most cases it delivers a big JSON data containing all informations about the entities.
Use the CRUD process to create and update your local models based on that data.

A good practice is to receive all this within a "cascade" structure.
Here is an example of data structure with `books` containing `pages` containing `images`:

	{
		"books" : [
			{
				"name":"LOTR",
				"order":1,
				"pages": [
					{
						"text": "abcde",
						"images": [
							...
						]
					}
				]
			},
			{
				"name":"The Hobbit",
				"order":2
				"pages" : [ ... ]
			}
		]
	}

But what about entities that do not exist anymore in the API? What about badly updated entities that become invalid? What about unchanged values and useless update processes?

The DKDBManager helps you deal with those cases just by implementing a few additional functions.


- saveEntityAsNotDeprecated
- invalidReason
- shouldUpdateEntityWithDictionary:inContext:
