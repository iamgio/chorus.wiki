Chorus' API makes it easy to create Spigot-like configurations. Just call the `createConfig` and pass the content as a JavaScript map:

```js
function onLoad() {
    createConfig({
        'key1': 'value',
        'key2': {
            'int': 1,
            'string': 'abc'
        }
    })
}
```

Will generate the following:

```yml
key1: value
key2:
  int: 1
  string: abc
```

If the config already exists, `createConfig` will just load it.

If you want to **load an external YAML file**, call `loadConfig(file)`, where `file` is either a relative path starting from add-on's folder or a `File` instance.

After that, it is possible to get the config instance by calling `getConfig()`, which gives access to the following methods:   
`get(key)` - value as object   
`getInt(key)` - value as integer   
`getBoolean(key)` - value as boolean   
`getList(key)` - value as object list   
`getMap(key)` - value as string-to-object map   
`getKeys()` - set of keys   
`set(key, value)` - sets value and saves   
`setWithoutSaving(key, value)` - sets value and does not save   
`store()` - saves and reloads the configuration   
`reload()` - reloads the configuration   

# Interacting from settings

In just one function, Chorus will be able to add your configuration to the settings window.   
It's needed to call `allowSettings(true)` right after `createConfig`. This will take every key (except those starting with an underscore) and will automatically generate its own setting section.  
Note that nested YAML keys are not supported.

Example:   
```yml
string_example: Hello
number_example: 10
boolean_example: true
list_example:
- a
- b
- c
_this_is_not_included: abc
```

![Result](https://i.imgur.com/toPS6e3.png)