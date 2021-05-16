## Class CSharpLib.Windows.Win32:
This class contains several general methods with the operating system.  The current ones are listed below:

* `GetCurrentProcesses()` - Returns a string array of the computer's current processes.
* `GetProcesses()` - Returns a dictionary where the keys are the device's current processes and their corresponding values are their IDs.
* `GetUsers()` - Returns a string array of the computer's registered users.
* `GetLogicalDrives()` - Returns a string array of connected drives.
#### Added in version 2.4.5:
* `IsRunning(int processId)` - Checks whether a process, by ID, is running and returns true or false.
* `IsRunning(string processName)` - Checks whether a process, by name, is running and returns true or false.
* `KillProcess(int processId)` - Terminates the specified process and all its children from the processes' ID.
* `KillProcess(string processName)` - Terminates the specified process using its name (without extension).
#### Added in version 3.0.0:
* `RegisterControlPanelProgram(string appName, string publisher, string installLocation, string displayicon, string displayVersion, string uninstallString)` - Registers an application with the device's 'Add and Remove Programs' list in Control Panel.
* `RemoveControlPanelProgram(string applicationName)` - Removes an application from the 'Add and Remove Programs' list in Control Panel.
* `SetWindowPosition(Process process, Position position)` - Sets the window position of an application that is not already running (window dimensions are set when application is opened).
* `MoveWindow(string processName, Position position)` - Repositions an actively running application's window.
* `IsFileInUse(FileInfo file)` - Checks whether a file is in use (locked).
* `IsFileInUse(string file)` - Checks whether a file is in use (locked).
* `GetAppFromExtension(string file)` - Returns the application associated with the specified files' extension.

## Class CSharpLib.Windows.GUI:
This class contains methods for the Graphical User Interface (GUI) in Windows.

* `SetDesktopWallpaper(string image)` - Sets the desktop wallpaper with the specified image.
#### Added in version 2.4.5:
* `CloseApp(string processName)` - Closes a graphical Windows application.

## Class CSharpLib.Windows.Clock:
This class contains properties for accessing the computer's clock.  This class is not static, so first create an instance:

`using CSharpLib.Windows;`

`Clock c = new Clock();`

Now you can access the current properties about the clock, listed below:

* `Year` - The current year.
* `Month` - The current month.
* `Day` - The current day.
* `Hour` - The current hour.
* `Minute` - The current minute at the moment the class instance is created.
* `Millisecond` - The current millisecond at the moment the class instance is created.
* `Second` - The current second at the moment the class instance is created.
* `DayofWeek` - The current day of the week.
* `Period` - The current period (AM/PM).

## Class CSharpLib.Windows.CMD:
Contains methods for the Windows command prompt, or CMD.

* `GetConsoleColor(ConsoleArea area)` - Returns the current color of the specified console area.
* `SetConsoleColor(ConsoleArea area, ConsoleColor color)` - Sets the specified console area with the given console color and clears the console.
* `ResetConsoleColors()` - Resets the console's foreground and background colors to their original colors.
* `NewLine(int numberofLines)` - Enters the specified number of newlines in the console.
#### Added in version 2.5.6:
* `DisplayImageinConsole()` - Displays an image in a console application.

## Class CSharpLib.Windows.FTPClient:
Contains methods for interaction with an FTP server.

* `TestConnection()` - Checks whether a FTP server is online, and returns true or false.
* `FileExists()` - Checks whether the specified file exists on the server, and returns true for false.
* `DeleteFile()` Deletes the specified file from the server.
* `DownloadFile()` - Downloads he specified file from a given FTP server.
* `UploadFile()` - Uploads the specified local file to an FTP server.
* `ReadTextFile()` - Reads the specified text file on the server without downloading it, and returns the contents.
* `ReadBinaryFile()` - Reads the specified non-text (binary) file and returns ts contents as a byte array.