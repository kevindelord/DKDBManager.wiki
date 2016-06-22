A **locally deprecated entity** is a NSManaged object not saved as `not deprecated` in the DKDBManager.

An object not saved as not deprecated is:

- An object where the CRUD process *didn't go through* (isn't sent by the API anymore?).

- An object marked as invalid (see [Invalid model entities](https://github.com/kevindelord/DKDBManager/wiki/How-To-Invalidate-Entities) section).

- An object not marked as _not deprecated_ in the DKDBManager.

- An object where the CRUD process has a state that equals to `.Delete`

### [removeDeprecatedEntitiesInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.5/Classes/DKDBManager.html#//api/name/removeDeprecatedEntitiesInContext:)

Remove all deprecated entities for every model class within a specific context.

Call this function **within the same saving context** than the one that executed the CRUD process (e.g refreshing the local database from an API).

	DKDBManager.saveWithBlock { (savingContext: NSManagedObjectContext) in

		// CRUD process
		Plane.createEntityFromDictionary(data, inContext:savingContext)

		// Remove all deprecated entities (not set as 'not deprecated')
		DKDBManager.removeDeprecatedEntitiesInContext(savingContext)
	}

#### Important

This logic compares the _NSManagedObjectID_ of the entities before and after the CRUD process. But as the value of all _ObjectID_ changes when saving to the persistent store, the stored identifiers are invalid outside of the saving context they were created in.

Be careful when using this function, it could add some nasty side effects.

See also:

- [removeDeprecatedEntitiesInContext:forClass:](http://cocoadocs.org/docsets/DKDBManager/0.6.5/Classes/DKDBManager.html#//api/name/removeDeprecatedEntitiesInContext:forClass:)

### [deleteIfInvalidInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.5/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalidInContext:)

Depending on the app and its architecture some entities could get invalid when something important has been removed or updated.
Moreover, some could also become _invalid_ after `removing the deprecated entities`.

In such case, you have to check and remove the deprecated entities manually using [deleteIfInvalidInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.5/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalidInContext:).

	class func checkAllDeprecatedEntities(inContext savingContext: NSManagedObjectContext) {

        // Check validity of all planes and remove the invalid ones.
        if let planes = self.allInContext(savingContext) as? [Plane] {
            for plane in planes {
                plane.deleteIfInvalidInContext(savingContext)
            }
        }
    }


### [saveEntityAsNotDeprecated](http://cocoadocs.org/docsets/DKDBManager/0.6.5/Categories/NSManagedObject+DKDBManager.html#//api/name/saveEntityAsNotDeprecated)

Override this function to store the current object and all its child relations as not deprecated.

If an entity did not change in the backend but is still sent through the API, your local database needs to save it as not deprecated.
But, as explained [previously](https://github.com/kevindelord/DKDBManager/wiki/Avoiding-Useless-Update-Processes#regarding-child-entities), if nothing changed the _cascading update process_ will stop on the first entity and not forward it the process to its children.

By doing so, the CRUD logic will not reach them and they will not get updated nor saved as not deprecated.

Problem: when the [removeDeprecatedEntitiesInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.5/Classes/DKDBManager.html#//api/name/removeDeprecatedEntitiesInContext:) occurs those unsaved entities will be removed.

To avoid such problems, override this function, call the `super` function and forward the process to every child entities.

	override func saveEntityAsNotDeprecated() {
		// Call the super function to store the identifier of current object as 'not deprecated'.
		super.saveEntityAsNotDeprecated()

		// Forward the process to the 'child' entities of the current object.
		for passenger in self.allPassengers {
			(passenger as? Passenger)?.saveEntityAsNotDeprecated()
		}
	}

**Remark:** If a model class does not have any child relations it is not required to override this function.