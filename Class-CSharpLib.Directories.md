Contains methods for directory manipulation. The current methods are listed below:

* `RenameDirectory(string path, string newName)` - Renames a directory.
* `CopyDirectory(string sourceFolder, string outputFolder)` - Copies a directory and all its contents to a new location.

#### Added in version 3.0.0:
* `IsADirectory(string path)` - Checks if the path is a directory.
* `FormatBytes(this DirectoryInfo info)` - Returns a formatted string representing the size, up to TB, of the directory defined in the DirectoryInfo instance (i.e. 10 KB).
* `RemoveAttribute(this DirectoryInfo info, FileAttributes attributeToRemove)` - Removes an attribute from the directory defined in the DirectoryInfo instance.
* `SetAttribute(this DirectoryInfo info, FileAttributes attributeToAdd)` - Adds an attribute to the directory defined in the DirectoryInfo instance.
* `GetDirectorySizeOnDisk(this DirectoryInfo directory)` - Gets the size, in bytes, of the directory on disk.