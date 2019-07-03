When a tab is opened, the `onTabOpen(tab)` event is called.   
Once we have the tab instance, we can access, for example, its name (`tab.name`), or the **editor area** (`tab.area`) (we will talk about areas in the next page).

Outside of the event, tabs are accessible by calling `getTabs()`. The current/active tab is returned by `getActiveTab()`.   
The tab can be closed by calling `tab.close()`.