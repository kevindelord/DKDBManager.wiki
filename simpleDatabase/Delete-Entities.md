## How to delete one entity

As [explained earlier](https://github.com/kevindelord/DKDBManager/wiki/Using-Contexts), when you want to create, update or delete entities, you need a saving context.

To **delete** an entity use [- deleteEntityWithReason:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteEntityWithReason:inContext:). It will delete the current entity, log the reason (if logging is enabled).

The first parameter explains why the entity is getting removed from the local database.

	aPlane.deleteEntityWithReason("flight cancelled", inContext: savingContext)

## How to delete all entities

If you want to be more radical and remove all entities for the current class you can use [+ deleteAllEntitiesInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/deleteAllEntitiesInContext:) or [+ deleteAllEntitiesForClass:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/deleteAllEntitiesForClass:inContext:).

	Plane.deleteAllEntities(savingContext)

Or

	DKDBManager.deleteAllEntitiesForClass(Plane, inContext: savingContext)

**Attention**, if you call [DKDBManager.deleteAllEntitiesInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/deleteAllEntitiesInContext:) all entities for all classes will be deleted.

	DKDBManager.deleteAllEntitiesInContext(savingContext)


## Delete child entities or external assets

The CRUD process or a specific user action might needs to **delete an entity**.

In most cases, if a parent entity is removed, the child entities need to be removed as well.

Following this concept of _cascade removal_, the developer can easily remove a complete structure of entities.

**For example:**

To make sure the `passengers` of one deleted `plane` are also removed, override the `deleteEntityWithReason:inContext:` function.

The expected behavior is to remove any data stored on the disk (like image assets) **and** to forward the destruction process to its child entities.

	override func deleteEntityWithReason(reason: String?, inContext savingContext: NSManagedObjectContext) {

	    // Remove extra assets
	    AssetManager.removeCachedImage(self.anImageStoreOnTheDevice)

	    // Forward the destruction process and its reason to every child entities.
	    for passenger in self.passengers {
	        passenger.deleteEntityWithReason("parent plane cancelled", inContext: savingContext)
	    }

	    // Call the super function
	    super.deleteEntityWithReason(reason, inContext: savingContext)
	}

The super function should be called after removing child and local entitities.
