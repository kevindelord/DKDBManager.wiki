At every app start, the CoreData stack needs to be initialised by using the [setup](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/setup) function.

A good practice will be to call this method at the beginning of the `application:application didFinishLaunchingWithOptions:launchOptions` method of your `AppDelegate`.

The database filename will be generated from the app bundle identifier.

	func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {

		DKDBManager.setup()

		return true
	}

and

	func applicationWillTerminate(application: UIApplication) {
		DKDBManager.cleanUp()
	}

See also:
- [setupDatabaseWithName:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/setupDatabaseWithName:)
- [setupDatabaseWithName:didResetDatabase:](http://cocoadocs.org/docsets/DKDBManager/0.6.3/Classes/DKDBManager.html#//api/name/setupDatabaseWithName:didResetDatabase:)

You could also subclass the DKDBManager and wrap the functions in a dedicated class.
