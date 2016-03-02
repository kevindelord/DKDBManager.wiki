## How to CREATE entities from JSON

To **create** new entities from a JSON you need to have your data inside a NSDictionary object.

If your models are correctly configured, the functions [primaryPredicateWithDictionary:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/primaryPredicateWithDictionary:) and [updateWithDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/updateWithDictionary:inContext:) will be called. The manager will either create a new entity or update an existing one.

And then use one of the following functions:

- [NSManagedObject.createEntityFromDictionary:inContext:completion:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/createEntityFromDictionary:inContext:completion:)

	let planeJSON = ["origin":"Paris", "destination":"London"]
	Plane.createEntityFromDictionary(planeJSON, inContext: savingContext, completion: { (newPlane: AnyObject?, state: DKDBManagedObjectState) in

		// The CRUDed entity is referenced in the `newPlane`.
		// Its actual state is described as follow:
		switch state {
		case .Create:	// The plane has been created, it's all fresh new.
		case .Update:	// The plane has been updated, its attributes changed.
		case .Save:		// The plane has been saved, nothing happened.
		case .Delete:	// The plane has been removed.
		}
	})

To learn more about the `.Save` and `.Delete` states, please see this [page](TODO)

- [NSManagedObject.createEntityFromDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/createEntityFromDictionary:inContext:)

	let planeJSON = ["origin":"Paris", "destination":"London"]
	let plane = Plane.createEntityFromDictionary(planeJSON, inContext: savingContext)

If you have multiple entities inside one array use:

- [NSManagedObject.createEntitiesFromArray:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/createEntitiesFromArray:inContext:)

	let planesJSON = [["origin":"Paris", "destination":"London"], ["origin":"Tokyo", "destination":"Sydney"]]
	let planes = Plane.createEntitiesFromArray(planesJSON, inContext: savingContext)
