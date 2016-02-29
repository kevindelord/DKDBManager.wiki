### Models Configuration

The model configuration is done like in any other CoreData project.

1. Create and configure your model entities inside one `.xcdatamodel` or `.xcdatamodeld`.
2. Generate the NSManagedObject subclasses as you are used to.

Since Xcode 7.2, two files are generated for each class, one with the attributes, one for the additional functionalities.

_Example in Swift_: Plane.swift` and `Plane+CoreDataProperties.swift`

Plane+CoreDataProperties.swift

    extension Plane {

        @NSManaged var destination: String?
        @NSManaged var origin: String?
        @NSManaged var passengers: Passenger?

    }

Plane.swift

    class Plane: NSManagedObject {

        // Insert code here to add functionality to your managed object subclass

    }

__Warning__: If the generated classes are written in Obj-C remember to import the `.h` files in the bridge-header file or `.pch`.