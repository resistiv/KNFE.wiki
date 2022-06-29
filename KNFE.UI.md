**KNFE.UI** is a frontend for the KNFE.Core file-handling library.

KNFE.UI was created in WinForms to provide a basic UI for interacting with KNFE.Core, meant for more casual users. It relies on KNFE.Core & KNFE.Helper, and runs with little overhead (little-to-no CPU usage, minor memory usage for the tree node wrapper that is used).

---

The basic UI has a file tree and description box for file fields.

To open a file, go to [File] -> [Open File], and select a file from the open file dialog.
![Opening a file](/images/ui_openfile.gif)

To populate the description box with file-specific fields, a user can click on an object in the tree.
![Viewing file fields](/images/ui_fields.gif)

Files can be extracted individually, from internal folders, or from the overall format by right-clicking on the respective tree object and clicking [Extract] from the context menu.
![Extracting a file](/images/ui_extract.gif)

To close a file, go to [File] -> [Close File]. The current file will also be closed if a new file is opened or if the application is closed.
![Closing a file](/images/ui_closefile.gif)