At every app start, the CoreData stack needs to be initialised.

### [setup](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/setup)

Setup, and reset if needed, the datamodel using an auto migrating system.

A good practice will be to call this method at the beginning of the `application:application didFinishLaunchingWithOptions:launchOptions` method of your `AppDelegate`.

The database filename will be generated from the app bundle identifier.

	func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {
		DKDBManager.setup()

		return true
	}

### [cleanUp](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/cleanUp)

Function to clean up the CoreData stack, the defaults contexts and error handlers.

	func applicationWillTerminate(application: UIApplication) {
		DKDBManager.cleanUp()
	}

#### See also

- [setupDatabaseWithName:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/setupDatabaseWithName:)
- [setupDatabaseWithName:didResetDatabase:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/setupDatabaseWithName:didResetDatabase:)

You could also subclass the DKDBManager and wrap the functions in a dedicated class.
