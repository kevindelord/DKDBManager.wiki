This part explains how to create and configure a single local database that doesn’t need to be updated from an API.
In this case there is no need for deprecated entities or automatic updates.

As explained earlier, you first need the data inside a NSDictionary object.
This data will get parsed and the library will apply a CRUD logic on it.

In each extended class, implement the following methods:

### Create a new entry

	DKDBManager.saveWithBlock { (savingContext: NSManagedObjectContext) in

		let plane = Plane.createEntityInContext(savingContext)
		plane.destination = "Paris"
	}

### Optional

[- description](https://developer.apple.com/library/prerelease/ios/documentation/Cocoa/Reference/Foundation/Classes/NSObject_Class/index.html#//apple_ref/occ/clm/NSObject/description) to improve how the receiving entity is described/logged.

	override var description: String {
        get {
            return "{  name: \(self.name), order: \(self.order) }"
        }
    }

[+ sortingAttributeName](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/sortingAttributeName) to specify a default order for the [+ all](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/all) and and [+ count](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/count) functions.

    override public class func sortingAttributeName() -> String! {
        return "order"
    }

[+ verbose](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/verbose) to toggle the log for the receiving class.

If this value returns `true` and if the `DKDBManager.verbose == true` then the manager will automatically print the entities for this class during the CRUD process. The number of objects and their _(overriden)_ description will also be logged. Another very handy feature, even the activity around this class model will be printed: *Updating Book { name: LOTR, order: 1 }*

    override public class func verbose() -> Bool {
		return true
    }
