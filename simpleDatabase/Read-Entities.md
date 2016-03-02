## READ or fetch entities with MagicalRecord

To **read** the entities in the default context you need to fetch them using `NSPredicate` and [Magical Record](https://github.com/magicalpanda/MagicalRecord).

The [official documentation](https://github.com/magicalpanda/MagicalRecord/wiki/Fetching-Entities) shows how to use predicates, sorting attributes, etc.

Here is an example showing how to fetch an array of entities depending on their attributes:

	class func entityForDestination(destination: String) -> [Plane] {
		let predicate = NSPredicate(format: "destination == %@" destination)
		let entities = Plane.MR_findAllSortedBy(Plane.sortingAttributeName(), ascending: true, withPredicate: predicate)
		return (entities as? [Plane] ?? [])
	}

Note that the call to `Plane.sortingAttributeName()` returns the default sorting attribute [previously set](https://github.com/kevindelord/DKDBManager/wiki/Models-Configuration).
Instead, you could also provide a specific sorting attribute value (example: "order").

## Within a specific context

Whenever you are inside a different `NSManagedObjectContext than the default one, you need to **fetch the entities _from_ this context**.

To do so make sure to simply specify the current context to Magical Record:

	class func entityForDestination(destination: String, inContext savingContext: NSManagedObjectContext) -> [Plane] {
		let predicate = NSPredicate(format: "destination == \(destination)")
		let entities = Plane.MR_findAllSortedBy(Plane.sortingAttributeName(), ascending: true, withPredicate: predicate, inContext: savingContext)
		return (entities as? [Plane] ?? [])
	}

If you try to fetch from the default context, it will either not work or have side effects.

## Using saving context

As [explained earlier](https://github.com/kevindelord/DKDBManager/wiki/Using-Contexts), when you want to create or update entities, you need a new saving context.

You cannot use an entity fetched from the default context into the new one. You need to fetch it again from the current context using `entityInContext`

	let mySuperPlane = Plane.MR_findFirst()

	DKDBManager.saveWithBlock { (savingContext: NSManagedObjectContext) in
		// Executed on background thread
		// Fetch the `plane` entity from the new (saving) context
		let localPlane = mySuperPlane.entityInContext(savingContext)
		localPlane?.origin = "Tokyo"
		localPlane?.destination = "London"
	}

But sometimes, within those contexts you also need to retrieve some information. In this case use the [functions](https://github.com/magicalpanda/MagicalRecord/wiki/Fetching-Entities) from Magical Record.

	DKDBManager.saveWithBlock { (savingContext: NSManagedObjectContext) in
		// Executed on background thread
		// Fetch all `planes` going to Paris in the new (saving) context.
		let planesToParis = Plane.entityForDestination("Paris", inContext: savingContext)

		// Fetch all `planes` coming from London in the new (saving) context.
		let predicate = NSPredicate(format: "origin == %@", "London")
		let planesFromLondon = Plane.MR_findAllWithPredicate(predicate, inContext: savingContext)
	}