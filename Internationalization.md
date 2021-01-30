# Translation schemes

You can choose to either allow the user to translate strings manually via [configurations](https://github.com/iAmGio/chorus/wiki/Configuration), or implement translation schemes, similar to the ones used internally.

It's required to override the value of `translationMap` to a string-map map like this:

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
print(translate('messages.hello'));
```

# Translations from web

Chorus has a built-in [library](https://github.com/iAmGio/chorus/blob/master/src/main/resources/js/translator.js) to translate text via [reverso.net](http://reverso.net).   

You can translate text by calling `translateFromWeb(from, to, text)`. Example:
```js
translateFromWeb('ita', 'eng', 'Ciao a tutti, grazie per aver usato Chorus!');
```
Result:   
`Hello everyone, thank you for using Chorus!`

**NOTE!** It's suggested to fetch translations asynchronously via `runAsync(action)`.

Note that this feature should **not** be overused and that Reverso's script may change at any time.