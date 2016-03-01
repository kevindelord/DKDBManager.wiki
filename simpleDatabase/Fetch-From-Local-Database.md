- Magical record explanation
- within a context refetch everything
- without use the default one
- 


## How to READ entities
### With MagicalRecord !

To **read** the entities in the current context you need to fetch them using a `NSPredicate` and `Magical Record`.

Using the various methods of [Magical Record](https://github.com/magicalpanda/MagicalRecord) can seriously help you on your everyday development.
Here is the [official documentation](https://github.com/magicalpanda/MagicalRecord/blob/master/Docs/Fetching-Entities.md).

Here is an example showing how to fetch an array of entities depending on their name:

	class func entityForName(name: String) -> [Book] {
		var predicate = NSPredicate(format: "name == \(name)")
		var entities = Book.MR_findAllSortedBy(Book.sortingAttributeName(), ascending: true, withPredicate: predicate)
		return (entities as? [Book] ?? [])
	}

Note that the call to Book.sortingAttributeName() returns the default sorting attribute previously set.
Instead, you could also provide a specific sorting attribute name (e.g.: "order").