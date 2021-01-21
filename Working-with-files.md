Since Chorus supports SFTP and FTP, along with local filesystem, it required a sort of abstraction when it came to working with files.  
That's why both `area.file` and `tab.file` return a [ChorusFile](https://github.com/iAmGio/chorus/blob/master/src/main/java/org/chorusmc/chorus/file/ChorusFile.kt) instance.

TODO