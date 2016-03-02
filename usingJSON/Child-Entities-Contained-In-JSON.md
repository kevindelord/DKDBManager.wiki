## How to deal with child entities contained in JSON

The recommended logic about child entities is to directly add their information in their parent's data.
Meaning, the NSDictionary object used to create a parent entity should also contains the information to create the child entities.

With such structure, the DKDBManager implements a _cascade process_ to create, update, save and delete child entities.

The function [updateWithDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/updateWithDictionary:inContext:) should be used to forward the CRUD process to the child classes.

	override func updateWithDictionary(dictionary: [NSObject : AnyObject]?, inContext savingContext: NSManagedObjectContext) {
		super.updateWithDictionary(dictionary, inContext: savingContext)
		// Update attributes
		self.origin 		= GET_STRING(dictionary, "origin")
		self.destination 	= GET_STRING(dictionary, "destination")

		// Create child entities
		let passengersInfo = GET_ARRAY(dictionary, "Passengers")
		let passengers = Passengers.createPassengersFromArray(array, inContext: savingContext)
		self.mutableSetValueForKey("passengers").addObjectsFromArray(passengers)
	}

If you need to give extra values to the child entities, add them into the dictionary you use to create them. Update accordingly the [updateWithDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/updateWithDictionary:inContext:) function of the child model class.
