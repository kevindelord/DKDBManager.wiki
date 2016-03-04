The DKDBManager allows you to define whether an entity is invalid or not.

### [invalidReason](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/invalidReason)

Override this function to verify the validity of an entity; default returns nil.

During the CRUD process an entity is tested to verify its validity. If returned nil, no `invalidReason` has been found. Otherwise the reason will automatically be used and logged by the function [deleteEntityWithReason:inContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteEntityWithReason:inContext:).

Depending on the app and its architecture some entities could become invalid when something important has been removed or updated. This function is called to verify that.

The super function should be called.

Here is an example of implementation for a `Baggage`:

	override func invalidReason() -> String? {
		// Check the super class first.
		if let invalidReason = super.invalidReason() {
			return invalidReason
		}

		// Then verify the current required attributes.
		guard let weight = self.weight as? Int where (weight > 0) else {
			return "Invalid weight"
		}

		// valid baggage.
		return nil
	}

### [deleteIfInvalidInContext:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/deleteIfInvalidInContext:)

Check and delete the current entity if invalid within a given context.

This function verifies the validity of the current entity with the function `invalidReason`.

	aBook.deleteIfInvalidInContext(savingContext)

You might need to manually call this method when [removing locally deprecated entities](https://github.com/kevindelord/DKDBManager/wiki/How-To-Deal-With-Deprecated-Entities#deleteIfInvalidInContext).