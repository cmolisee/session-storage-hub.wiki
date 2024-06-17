### View Session Storage Items

![Extension Screenshot](https://github.com/cmolisee/session-storage-hub/blob/main/public/screenshot.png)

* **Options**: Will navigate to the options page where you can select a theme of your choosing (the theme demonstrated in this image is 'bespin').

* **Select All**: This will select all keys in session storage (i.e. it will toggle the checkmark icon next to each item in the left hand column).

* **Unselect All**: This will unselect all keys in session storage (i.e. it will toggle the 'X' icon next to each item in the left hand column).

* **Copy**: This will copy all "selected" items (i.e. all items with checkmark icon in the left hand column).

* **Paste**: This will paste any items that were previously copied to the current tabs session storage.

  * _This will override/replace any items that have the same name_.

* **Add**: This will create a new entry in session storage

  * _The key will default to a time hash at the time of creation_.

  * _The value will default to an empty object (i.e. `{}`)_.
  
  * **HOW TO EDIT/CHANGE THE KEY:**

    * _Double-Click_ on the key to _EDIT_.

    * Press _Enter_ or click elsewhere in the extension window to save.

* **Delete**: This will generate a prompt with checkboxes for the user to select 1 or more entries to delete.

  * _Caution: you cannot undo this_.

* **Fill**: This will completely fill all session storage memory with data.

  * _This will cause some slowness and may take a moment for the extension to update with populated values_.

  * _The key for each item will have the following convention '@utility-fill-<number>'_.

  * _The content of each generated item will is an '@' character (there is no significance here)_.

* **Clear**: This will completely delete all session storage data by calling `sessionStorage.clear()`.

  * _There is no way to undo this besides reloading the tab for the pages default session storage data_.

* **Clean**: This will remove all items from session storage with a key that begins with '@utility-fill-'.

### The Editor

The right hand column that displays the contents of each session storage item is a full-fledged json-editor. Some useful features of this editor is as follows:

* **Text Search**: Press `CMD + F` or `CTRL + F` in the editor to search and/or replace text.
* **Select Next Instance**: Highlight the target text and press `CMD + D` or `CTRL + D` to multi-select the next instance of that text.
* **Undo**: Press `CMD + Z` or `CTRL + Z`
* For a list of other default key mappings see [here](https://codemirror.net/docs/ref/#commands.defaultKeymap)

**To save changes you must click the 'Submit Edits' button on the bottom-left. Otherwise content changes will not persist**
