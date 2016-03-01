## Tips

- Add more custom functions inside the helper files. All logic related to a class model should/could be inside this file. It helps a lot to structure the code. 

- Subclass the DKDBManager and use this new class to add more DB related functions. It keeps the `AppDelegate` cleaner.

- Generate the model classes in Obj-C. You will have no trouble with `optional` variables. Plus, the `NSSet` objects for `to-many`-relationships in the DB will have additional functions.

## External Links

- https://github.com/magicalpanda/MagicalRecord/wiki
