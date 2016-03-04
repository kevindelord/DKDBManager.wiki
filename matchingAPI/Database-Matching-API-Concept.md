## Database matching an API

For many projects it is required to match a database hosted on a server and accessible through an API.
In most cases it delivers a big JSON data containing all informations about the entities.

The CRUD process of the DKDBManager helps you to create and update your local models based on that data.

### Cascading structure

A good practice is to receive all data within a "cascading" structure.
Here is an example of data structure with `planes` containing `passengers` having `baggages`:

	{
		"planes" : [
			{
				"origin":"Paris",
				"destination":"London",
				"passengers": [
					{
						"Name": "John",
						"Baggages": [
							{
								"weight": 20
							}
						]
					}
				]
			},
			{
				"origin":"Berlin",
				"destination":"Los Angeles",
				"passengers" : [ ... ]
			}
		]
	}


Once you got this JSON object in your code, use the _CRUD_ process on the `Plane` class:

	Plane.createEntityFromDictionary(dictionary, inContext: savingContext)

 If the function `updateWithDictionary:InContext:` forwards correctly the CRUD process to its child entities (as explained [here](https://github.com/kevindelord/DKDBManager/wiki/Child-Entities-Contained-In-JSON)), the plane, its passengers and their baggages will be created.

### Non-existing entries

But what about the entities that do not exist anymore in the API?

For example, one day you received information about a plane, but the day after you do not? Your local database will have a zombie entry that it does not know it should be removed.

* [Learn how to dealing with deprecated entities](https://github.com/kevindelord/DKDBManager/wiki/How-To-Deal-With-Deprecated-Entities)

### Invalid entries

What about badly updated entities that became invalid (do not match your requirements anymore)?

For example, a plane that does not have an origin is invalid. It should be removed from the local database.

* [Learn how to invalidate entities](https://github.com/kevindelord/DKDBManager/wiki/How-To-Invalidate-Entities)

### Useless update

What about unchanged values and useless update processes?

For example, thanks to a `last_update` field you know that nothing change on a specifc entry.
It is quite useless to start the CRUD process on this entity and its child. 

* [See how to avoid useless update processes](https://github.com/kevindelord/DKDBManager/wiki/Avoiding-Useless-Update-Processes)
