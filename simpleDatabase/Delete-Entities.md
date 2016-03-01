## How to DELETE entities

To **delete** an entity use [- deleteEntityWithReason:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteEntityWithReason:). It will delete the current entity, log the reason (if logging is enabled) and forward the delete process to the child entities using the function [- deleteChildEntities](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteChildEntities) (see _How to deal with child entities_).

	aBook.deleteEntityWithReason("removed by user")

If you want to be more radical and remove all entities for the current class you can use [+ deleteAllEntities](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteAllEntities) or [+ deleteAllEntitiesForClass:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/deleteAllEntitiesForClass:).

	Book.deleteAllEntities()

	// - OR -

	DKDBManager.deleteAllEntitiesForClass(Book)

**Attention**, if you call [+ deleteAllEntities](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/deleteAllEntities) on the DKDBManager all entities for all classes will be deleted.

	DKDBManager.deleteAllEntities()


### Delete Child Entities

The CRUD process or a specific user action might needs to **delete an entity**.
In most cases the child entities need to be removed as well.

This _cascade removal_ allows the developer to remove a complete structure of entities in just one single line:

	// Delete a book and all its pages and other child entities
	aBook.deleteWithReason("user does not want it anymore") 

To make sure the `pages` of this deleted `book` are also deleted implement the [- deleteChildEntities](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteChildEntities) function.

	// remove all children of the current object
    public override func deleteChildEntities() {
        // super call
        super.deleteChildEntities()

		// Forward the delete process to every child.
        for page in (self.pages as? Set<Page> ?? []) {
			page.deleteEntityWithReason("parent book removed")
		}
	}
