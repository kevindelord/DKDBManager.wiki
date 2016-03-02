## How to CREATE entities from JSON

To **create** new entities from a JSON you need to have your data inside a NSDictionary object.

And then use one of the following functions:

[NSManagedObjectContext.createEntityFromDictionary:inContext:completion:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/createEntityFromDictionary:completion:)

[NSManagedObjectContext.createEntityFromDictionary:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/createEntityFromDictionary:)

If you have multiple entities inside one array use:

[NSManagedObjectContext.createEntitiesFromArray:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/createEntitiesFromArray:)

To **update** or **save as not deprecated** just call the same function with the same dictionary.
The most important values are the ones required by the function [primaryPredicateWithDictionary:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/primaryPredicateWithDictionary:) to actually let the manager finds the entities again. This function should create and return a `NSPredicate` object that match only one database entity.
The values not used to create the primary predicate could be missing or changed, the valid entity will still be found correctly.

	let bookInfo = ["name":"LOTR", "order":1]
	Book.createEntityFromDictionary(entityInfo) { (newBook, state) -> Void in
		//
		// The CRUDed entity is referenced in the `newBook`.
		// Its actual state is described as follow:
	    switch state {
	    case .Create:	// The book has been created, it's all fresh new.
	    case .Update:	// The book has been updated, its attributes changed.
	    case .Save:		// The book has been saved, nothing happened.
	    case .Delete:	// The book has been removed.
	    }
	}
