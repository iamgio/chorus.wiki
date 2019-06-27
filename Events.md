There are some functions called by the program which can be called _events_.

They are: (list will expand)

`onLoad()`: called once the add-on is loaded   
`onInit()`: called once Chorus is fully initialized   
`onClose()`: called once Chorus is closed   
`onDropMenuOpen(type, menu)`: called when a drop-menu is opened. `type` is a string which refers to a unique identifier of the menu. `menu` is the menu itself.   
