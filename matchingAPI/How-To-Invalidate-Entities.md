### Invalid model entities

The DKDBManager allows you to define whether an entity is invalid or not.

During the CRUD process an entity is tested to verify its validity. If [- invalidReason](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalid) returns nil, no `invalidReason` has been found. Otherwise the reason will automatically be used and logged by the function [- deleteEntityWithReason:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteEntityWithReason:).

The function [- invalidReason](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalid) must be implemented inside a NSManagedObject subclass.

Here is an example of implementation:

	public override func invalidReason() -> String! {
		// Check the super class first.
		if let invalidReason = super.invalidReason() {
			return invalidReason
		}

		// Then verify the current required attributes.
		if (self.image == nil) {
			return "missing full screen image URL"	
		}
		if (self.pages.count == 0) {
			return "invalid relation with: Page - no entities found"
		}
		return nil
	}

If this function has been implemented, you can also manually delete invalid entities: [- deleteIfInvalid](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalid)

	aBook.deleteIfInvalid()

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
