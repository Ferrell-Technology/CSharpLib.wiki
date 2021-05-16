Class `OSInfo` gets information about the operating system.  Usage is easy; first create an instance:

`using CSharpLib.Computer;`

`OSInfo info = new OSInfo();`

Then, simply get one of the available properties from the instance.  For example, if you want to get the system's boot directory, do it like this:

`string bootDir = info.BootDirectory;`

That's it! If you want a different property or want to see the list of properties, use Visual Studio autofill to see the properties.