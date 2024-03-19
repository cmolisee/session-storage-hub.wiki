### View Session Storage Items

![Session Storage Hub Extension View](/)

**Options**: Will navigate to the options page where you can select a theme of your choosing (the theme demonstrated in this image is 'bespin').

**Select All**: This will select all keys in session storage (i.e. it will toggle the checkmark icon next to each item in the left hand column).

**Unselect All**: This will unselect all keys in session storage (i.e. it will toggle the 'X' icon next to each item in the left hand column).

**Copy**: This will copy all "selected" items (i.e. all items with checkmark icon in the left hand column).

**Paste**: This will paste any items that were previously copied to the current tabs session storage.

&emsp; _This will override/replace any items that have the same name_.

&emsp; **Utilities**:

&emsp;&emsp; **Fill**: This will completely fill all session storage memory with data.

&emsp;&emsp;&emsp; _This will cause some slowness and may take a moment for the extension to update with populated values_.

&emsp;&emsp;&emsp; _The key for each item will have the following convention '@utility-fill-<number>'_.

&emsp;&emsp;&emsp; _The content of each generated item will is an '@' character (there is no significance here)_.

&emsp;&emsp; **Clear**: This will completely delete all session storage data by calling `sessionStorage.clear()`.

&emsp;&emsp;&emsp; _There is no way to undo this besides reloading the tab for the pages default session storage data_.

&emsp;&emsp; **Clean**: This will remove all items from session storage with a key that begins with '@utility-fill-'.
