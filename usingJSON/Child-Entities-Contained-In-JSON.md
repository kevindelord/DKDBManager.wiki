## How to deal with child entities

The recommended logic about child entities is to directly add their information in their parent's data.
Meaning, the NSDictionary object used to create a parent entity should also contains the information to create the child entities.

With such structure, the DKDBManager implements a _cascade process_ to create, update, save and delete child entities.

Some other functions must be implemented.

### Create and Update

The function [- updateWithDictionary:](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Categories/NSManagedObject+DKDBManager.html#//api/name/updateWithDictionary:) should be used to forward the CRUD process to the child classes.

	override public func updateWithDictionary(dictionary: [NSObject : AnyObject]!) {
		// Update attributes
		self.name 		= GET_STRING(dictionary, "name")
		self.order 		= GET_NUMBER(dictionary, "order")

		// CRUD child entities
        let array = OBJECT(dictionary, "pages")
        Page.createPagesFromArray(array, book: self)
    }

The relation between a `Book` and a `Page` is a `one-to-many` as a book has many pages and a page has just one book.
The custom function `createPagesFromArray` inserts in the dictionary the parent book entity.

	extension Page {
		class func createPagesFromArray(array: AnyObject?, book: Book?) {
			// CRUD pages
			for dict in (array as? [[NSObject : AnyObject]] ?? [[:]])  {
				var copy = dict
				// Insert the parent book object
				copy["book"] = book
				Page.createEntityFromDictionary(copy) { (entity: AnyObject? , state: DKDBManagedObjectState) -> Void in
					if (entity != nil && book != nil) {
					    switch state {
					    // Remove the page from the parent's 'pages' NSSet.
					    case .Delete:           book?.removePagesObject(entity as? Page)
					    // Add the page into the parent's 'pages' NSSet.
					    case .Create:           book?.addPagesObject(entity as? Page)
					    case .Save, .Update:    break // Do nothing.
					    }
					}
				}
			}
		}
	}

**Warning:** The methods `removePagesObject` and `addPagesObject` exist only if you generated your model classes in _Obj-C_.
If you did it in _Swift_ you need to manually add small functions do `add` and `remove` child entities. 

    func addPage(page: Page) {
        var bookSet = self.mutableSetValueForKey("pages")
        bookSet.addObject(page)
        self.pages = bookSet
    }

The CRUD process will then call the following function to update the `Page` entity. Use this one to set the parent book object.

	override public func updateWithDictionary(dictionary: [NSObject : AnyObject]!) {
		// Super update
		super.updateWithDictionary(dictionary)

		// Setup parent Book
		self.book 		= OBJECT(dictionary, "book") as? Book

		// Update attributes
		self.text 		= GET_STRING(dictionary, "text")
	}
