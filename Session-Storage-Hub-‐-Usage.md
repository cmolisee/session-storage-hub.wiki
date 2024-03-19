### View Session Storage Items

![Session Storage Hub Extension View](https://github.com/cmolisee/session-storage-hub/blob/main/public/icon-32.png)

* **Options**: Will navigate to the options page where you can select a theme of your choosing (the theme demonstrated in this image is 'bespin').

* **Select All**: This will select all keys in session storage (i.e. it will toggle the checkmark icon next to each item in the left hand column).

* **Unselect All**: This will unselect all keys in session storage (i.e. it will toggle the 'X' icon next to each item in the left hand column).

* **Copy**: This will copy all "selected" items (i.e. all items with checkmark icon in the left hand column).

* **Paste**: This will paste any items that were previously copied to the current tabs session storage.

  * _This will override/replace any items that have the same name_.

* **Utilities**:

  * **Fill**: This will completely fill all session storage memory with data.

    * _This will cause some slowness and may take a moment for the extension to update with populated values_.

    * _The key for each item will have the following convention '@utility-fill-<number>'_.

    * _The content of each generated item will is an '@' character (there is no significance here)_.

  * **Clear**: This will completely delete all session storage data by calling `sessionStorage.clear()`.

    * _There is no way to undo this besides reloading the tab for the pages default session storage data_.

  * **Clean**: This will remove all items from session storage with a key that begins with '@utility-fill-'.
