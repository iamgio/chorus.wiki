You can choose either to allow the user to translate strings manually via configurations, or to implement translation schemes, similar to the ones used internally.

It's required to override value of `translationMap` to a string-map map like this:

```js
function onLoad() {
    translationMap = {
        'messages.hello': {
            en: 'Hello in English',
            it: 'Ciao in italiano',
            de: 'Hallo auf Deutsch'
        },
        'other': {
            ...
        }
    }
}
```

As you can see, the values of `translationMap` are other maps built by language tag on the left and translation on the right. Current supported languages are English (`en`), Italian (`it`) and German (`de`).

**NOTE!** If a sub-map misses of a language tag, it will take the English value.

Then, you can access translations anywhere by using `translate(key)`:
```js
print(translate('messages.hello'))
```