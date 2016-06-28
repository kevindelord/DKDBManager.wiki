You can configure how the manager will react on execution.

Add the following **optional** lines before calling the `setup` function:

### [setVerbose:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Classes/DKDBManager.html#//api/name/setVerbose:)

Set a Boolean value indicating whether the manager is set as verbose or not.

	DKDBManager.setVerbose(true)

### [setAllowUpdate:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Classes/DKDBManager.html#//api/name/setAllowUpdate:)

Set a Boolean value indicating whether the manager allows updates or not.

	DKDBManager.setAllowUpdate(true)

### [setResetStoredEntities:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Classes/DKDBManager.html#//api/name/setResetStoredEntities:)

Set a Boolean value indicating whether the manager will reset all stored entities or not.
Instead of removing your app from the simulator just activate this flag and the local DB will be brand new when your app starts.

	DKDBManager.setResetStoredEntities(false)

### [setNeedForcedUpdate:](http://cocoadocs.org/docsets/DKDBManager/0.7.0/Classes/DKDBManager.html#//api/name/setNeedForcedUpdate:)

Set a Boolean value indicating whether the manager will force the update of the entities or not.

    DKDBManager.setNeedForcedUpdate(false)