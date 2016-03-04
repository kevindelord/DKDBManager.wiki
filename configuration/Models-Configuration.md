The model configuration is done like in any other CoreData project.

1. Create and configure your model entities inside one `.xcdatamodel` or `.xcdatamodeld`.
2. Generate the NSManagedObject subclasses as you are used to.

Since Xcode 7.2, two files are generated for each class, one for the attributes, one for the additional functionalities.

_Example in Swift_: `Plane.swift` and `Plane+CoreDataProperties.swift`

**Plane+CoreDataProperties.swift**

    extension Plane {

        @NSManaged var destination: String?
        @NSManaged var origin: String?
        @NSManaged var passengers: Passenger?

    }

**Plane.swift**

    class Plane: NSManagedObject {

        // Insert code here to add functionality to your managed object subclass

    }

__Warning__

If the generated classes are written in Obj-C remember to import the `.h` files in the bridge-header file or `.pch`.

### Optional

Add the following optional functions into the model class:

#### [description](https://developer.apple.com/library/prerelease/ios/documentation/Cocoa/Reference/Foundation/Classes/NSObject_Class/index.html#//apple_ref/occ/clm/NSObject/description)

Override to improve how the receiving entity is described/logged.

	override var description : String {
        return "{  origin: \(self.origin), destination: \(self.destination) }"
    }

#### [sortingAttributeName](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/sortingAttributeName)

Override to specify a default order for the [+ all](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/all) and [+ count](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/count) functions.

    override class func sortingAttributeName() -> String? {
        return "origin"
    }

#### [verbose](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Categories/NSManagedObject+DKDBManager.html#//api/name/verbose)

Override to toggle the log for the receiving class.

If this value returns `true` and if the `DKDBManager.verbose == true` then the manager will automatically print the entities for this class during the CRUD process. The number of objects and their _(overriden)_ description will also be logged. 

    override class func verbose() -> Bool {
		return true
    }

Another very handy feature, even the activity around this class model will be printed:

*Updating Plane { origin: "Berlin", destination: "Paris }*
