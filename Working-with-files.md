Since Chorus supports SFTP and FTP, along with local filesystem, it required a sort of abstraction when it came to working with files.  
That's why both `area.file` and `tab.file` return a [ChorusFile](https://github.com/iAmGio/chorus/blob/master/src/main/java/org/chorusmc/chorus/file/ChorusFile.kt) instance.

`ChorusFile` sub-classes inherit the following properties and methods:  
* `getName()`: name (including extension) of the file;
* `getAbsolutePath()`: complete absolute path of the file;
* `getParentName()`: name of the folder the file is in;
* `getText()`: content of the file;
* `getUpdatedFile()`: a nullable instance of `ChorusFile` that points to the same file with updated content (in case its changes weren't handled by Chorus);
* `getType()`: a string that defines the way the file is handled (`local`, `SFTP`, `FTP`);
* `isLocal()`: whether the file is local;
* `isSFTP()`: whether the file is handled via SFTP;
* `isFTP()`: whether the file is handled via FTP;
* `save()`: saves the file and returns whether the operation was successful. It is preferred to call `saveFile()` on an `EditorArea` instance instead, as it will send a notification in case any error occurs;
* `close()`: closes connection to the server (does nothing if the file is local). Should not be called.