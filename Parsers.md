Parsers allow you to convert response's data into an object.


You can find all the default parsers in the `Parsers` class. The client holds parsers by ContentType (the chosen parser will depend on the ContentType of the response). You can consult, edit/ovrride default parsers like in this example

```groovy
client.parsers[ContentType.HTML] = { ResponseBody body -> Jsoup.parse(body.string()) }

client.parsers[new ContentType("image/jpeg")] = myImageParser
```