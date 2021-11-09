Parsers allow you to convert response's data into an object. A parser is basically a function that takes a `okhttp3.ResponseBody` and returns any kind of Object


You can find all the default parsers in the `Parsers` class. The poet holds parsers by ContentType (the chosen parser will depend on the ContentType of the response). You can consult, edit/ovrride default parsers like in this example

```groovy
poet.parsers[ContentType.HTML] = { ResponseBody body -> Jsoup.parse(body.string()) }

v.parsers[new ContentType("image/jpeg")] = myImageParser

// or for a specific call
poet.get('/something', parser: customParser)
```