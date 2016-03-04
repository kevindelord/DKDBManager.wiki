### Locally deprecated entities

A **locally deprecated entity** is a NSManaged object not saved as `not deprecated` in the DKDBManager.

An object not saved as not deprecated is:

- An object where the CRUD process *didn't go through* (isn't sent by the API anymore?).

- An object marked as invalid (see **Invalid model entities** section).

- An object where a manual [- saveEntityAsNotDeprecated](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/saveEntityAsNotDeprecated) did not occur.

- An object where the CRUD process has a state that equals to `.Delete`

### Remove deprecated methods

To remove the deprecated entities call the function [+ removeDeprecatedEntities](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/removeDeprecatedEntities) after the CRUD process (when refreshing the local database from an API) and before `saving` the current context to the persistent store.

	// CRUD process
	DKDBManager.createEntityFromDictionary(data)

	// Remove all deprecated entities (not set as 'not deprecated')
	DKDBManager.removeDeprecatedEntities()

	// Save the current context to the persistent store
	DKDBManager.saveToPersistentStoreWithCompletion() { /* Do something */}

### Invalid entities after clean up

Depending on the app and its architecture some entities could get invalid when something important has been removed or updated.
Or some could also become invalid after `removing the deprecated entities`.
If this is the case you have to check the deprecated entities manually.

To do so use the function [- deleteIfInvalid](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalid) on your model objects.

	class func checkAllDeprecatedEntities() {
        //
        // Check validity of ALL books and remove the invalid ones.
        if let books = self.all() as? [Book] {
            for book in books {
                book.deleteIfInvalid()
            }
        }
    }

### Save as not deprecated when nothing changed

If an entity did not change in the backend but is still sent through the API, your local database needs to save it as not deprecated.
But, as explained previously, if nothing changed the _cascading update process_ will stop on the first entity and not forward the process to its children.
By doing so they won't get updated nor saved as not deprecated.

When the [+ removeDeprecatedEntities](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/removeDeprecatedEntities) occurs those unsaved entities will be removed.

To avoid such problems, implement the function [- saveEntityAsNotDeprecated](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/saveEntityAsNotDeprecated) inside your NSManagedObject subclasses. It will be called on the first valid parent model object and will be forwarded to every child.

For more information, see the **How to deal with child entities** section.

### Child entities deprecation

When a parent entity got **saved as not deprecated** (manually or through the CRUD process) the [- updateWithDictionary:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/updateWithDictionary:) function is not called and no CRUD logic reaches the child entities.

To complete the _cascading process_ to save the child entities, each model class should implement the [- saveEntityAsNotDeprecated](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/saveEntityAsNotDeprecated) method and forward it to its children.

	public override func saveEntityAsNotDeprecated() {
		// Method to save/store the current object AND all its child relations as not deprecated.
		super.saveEntityAsNotDeprecated()

		// Forward the process
		for page in (self.pages as? Set<Page> ?? []) {
			page.saveEntityAsNotDeprecated()
		}
	}

For more information about **deprecated entities** please read the **Database matching an API** section.

