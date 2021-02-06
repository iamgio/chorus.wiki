# Scraping

Chorus uses [JSoup](https://jsoup.org/) to handle HTTP requests and parse web content. From JavaScript, a connection can be established by calling `connect(url, data)`, where:
* `url` is a string which refers to the target URL.
* `data` is an optional map which contains connection parameters.

To define a user-agent, override `userAgent`'s value before the request.

Once a connection has been established, it's possible to launch a GET request via `.get()` or POST via `.post()`. Both return a `Document` instance.

By having an `Element` (`Document` is a sub-class), JSoup allows to start scraping by using methods like `getElementById`, `getElementsByClass`, `select` and so on.

> **Chorus is not responsible for any wrong use of the scraping system.**


Example which fetches the latest posts from the [Spigot](https://spigotmc.org/) forums (GET):
```js
userAgent = 'Mozilla/5.0';
try {
    const document = connect('https://www.spigotmc.org/forums/').get();
    const latestPosts = document.getElementsByClass('profilePostList').first();
    const latestPost = latestPosts.getElementsByClass('threadListItem').first();
    const authorName = latestPost.attr('data-author');
    const title = latestPost.getElementsByClass('title').text();
    alert('Latest post: ' + title + ' by ' + authorName);
} catch (err) {
    error('An error occurred');
}
```

Note that `connect` runs the task synchronously. Therefore you may want to execute it asynchronously via `runAsync(action)`.

# Open web pages

A web page can be opened with the user's favorite browser by calling:
```js
chorus.getHostServices().showDocument(url);
```

# JSON

Chorus has also its own JSON parser. You just need to call the `json(json)` function, where the parameter can be either a JSON string or an URL. It will return a JSONObject from the JSONSimple library.