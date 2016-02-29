### Configuration

You can configure how the manager will react on execution.

Add the following **optional** lines before calling the `setup` function:

[+ verbose](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/verbose) to toggle the log.

	DKDBManager.setVerbose(true)

[+ allowUpdate](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/allowUpdate) to allow the manager to update the entities during the CRUD process.

	DKDBManager.setAllowUpdate(true)

[+ resetStoredEntities](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/resetStoredEntities) to completely reset the database on startup.
Instead of removing your app from the simulator just activate this flag and the local DB will be brand new when your app starts.

	DKDBManager.setResetStoredEntities(false)

[+ needForcedUpdate](http://cocoadocs.org/docsets/DKDBManager/0.6.2/Classes/DKDBManager.html#//api/name/needForcedUpdate) to force the manager to update the entities during the CRUD process.

    DKDBManager.setNeedForcedUpdate(false)