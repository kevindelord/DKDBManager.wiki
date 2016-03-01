- Magical record link

https://github.com/magicalpanda/MagicalRecord/wiki/Working-with-Managed-Object-Contexts

## How to SAVE the current context

When you are doing modifications on the DB entites, you still need to **save the current context into the persistent store** (aka the sqlite file).

To do so use one of the following methods:

[DKDBManager.save()](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/save)

[DKDBManager.saveToPersistentStoreAndWait()](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/saveToPersistentStoreAndWait)

[DKDBManager.saveToPersistentStoreWithCompletion(void ( ^ ) ( BOOL success , NSError *error ))](http://cocoadocs.org/docsets/DKDBManager/0.5.2/Classes/DKDBManager.html#//api/name/saveToPersistentStoreWithCompletion:)

Those calls need to be done after creating, deleting or updating entities.
Saving to the persistent store is not an easy task, please try to conserve the CPU usage and call those functions only when necessary.