To **CRUD** new entities from a JSON you need to have your data inside a NSDictionary object.

If your models are correctly configured, the functions [primaryPredicateWithDictionary:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Categories/NSManagedObject+DKDBManager.html#//api/name/primaryPredicateWithDictionary:) and [updateWithDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Categories/NSManagedObject+DKDBManager.html#//api/name/updateWithDictionary:inContext:) will be called. The manager will either create a new entity or update an existing one.

And then use one of the following functions:

### [crudEntityWithDictionary:inContext:completion:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Categories/NSManagedObject+DKDBManager.html#//api/name/crudEntityWithDictionary:inContext:completion:)

	let planeJSON = ["origin":"Paris", "destination":"London"]
	Plane.crudEntityWithDictionary(planeJSON, inContext: savingContext, completion: { (newPlane: AnyObject?, state: DKDBManagedObjectState) in

		// The CRUDed entity is referenced in the `newPlane`.
		// Its actual state is described as follow:
		switch state {
		case .Create:	// The plane has been created, it's all fresh new.
		case .Update:	// The plane has been updated, its attributes changed.
		case .Save:		// The plane has been saved, nothing happened.
		case .Delete:	// The plane has been removed.
		}
	})

To learn more about deleting entities, please see this [page](https://github.com/kevindelord/DKDBManager/wiki/Delete-Entities)

### [crudEntityWithDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Categories/NSManagedObject+DKDBManager.html#//api/name/crudEntityWithDictionary:inContext:)

If you do not need the completion block and if you assume that the entity will not be deleted, you can use:

	let planeJSON = ["origin":"Paris", "destination":"London"]
	let plane = Plane.crudEntityWithDictionary(planeJSON, inContext: savingContext)

If the entity has been deleted, the returned value is `nil`.

### [crudEntitiesWithArray:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Categories/NSManagedObject+DKDBManager.html#//api/name/crudEntitiesWithArray:inContext:)

If you have multiple entities inside one array use:

	let planesJSON = [["origin":"Paris", "destination":"London"], ["origin":"Tokyo", "destination":"Sydney"]]
	let planes = Plane.crudEntitiesWithArray(planesJSON, inContext: savingContext)
