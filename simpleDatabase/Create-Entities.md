This part explains how to create and configure a single local database that doesn’t need to be updated from an API.
In this case there is no need for deprecated entities or automatic updates.

As explained earlier, you first need the data inside a NSDictionary object.
This data will get parsed and the library will apply a CRUD logic on it.

In each extended class, implement the following methods:

### Create a new entry

	DKDBManager.saveWithBlock { (savingContext: NSManagedObjectContext) in

		let plane = Plane.createEntityInContext(savingContext)
		plane.destination = "Paris"
	}
