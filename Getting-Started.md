## AppDelegate using DKDBManager

First you need to setup the CoreData stack by using the [setup](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/setup) function.

A good practice will be to call this method at the beginning of the `application:application didFinishLaunchingWithOptions:launchOptions` method of your `AppDelegate`.

The database filename will be generating using the app’s bundle identifier.

You could also subclass the DKDBManager and wrap the following in a dedicated class. 

	func application(application: UIApplication, didFinishLaunchingWithOptions launchOptions: [NSObject: AnyObject]?) -> Bool {

		var didResetDB = DKDBManager.setup()
                // Starting at this point your database is ready to use.
	        // You can now create any object you want.

        return true
	}

	func applicationWillTerminate(application: UIApplication) {
		DKDBManager.cleanUp()
	}

See also:
- [setupDatabaseWithName:](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/setupDatabaseWithName:)
- [setupDatabaseWithName:didResetDatabase:](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/setupDatabaseWithName:didResetDatabase:)