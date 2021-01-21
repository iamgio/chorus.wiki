When a tab is opened, the `onTabOpen(tab)` event is called.   
Once we have the tab instance, we can access its name (`tab.name`), [editor area](https://github.com/iAmGio/chorus/wiki/Editor-area) (`tab.area`) and [file](https://github.com/iAmGio/chorus/wiki/Working-with-files) (`tab.file`).  

Note that `file` is a [ChorusFile](https://github.com/iAmGio/chorus/blob/master/src/main/java/org/chorusmc/chorus/file/ChorusFile.kt), and not a regular Java `File`.

Outside of the event, tabs are accessible by calling `getTabs()`. The current/active tab is returned by `getActiveTab()`.   
The tab can be closed by calling `tab.close()`.