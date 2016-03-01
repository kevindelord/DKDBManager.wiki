## Tips

- Add more custom functions inside the helper files. All logic related to a class model should/could be inside this file. It helps a lot to structure the code. 

- Try to keep all Magical Record functions into the model files.

- Subclass the DKDBManager and use this new class to add more DB related functions. It keeps the `AppDelegate` cleaner.

## External Links

- https://github.com/magicalpanda/MagicalRecord/wiki
- https://github.com/magicalpanda/MagicalRecord/wiki/Working-with-Managed-Object-Contexts