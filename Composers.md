Composers allow you to convert data into a request body.

You can find all the default Composers in the `Composers` class. The client holds composers by ContentType (the composer chosen will depend on the ContentType of the request). You can consult, edit/ovrride default composers like in this example

```groovy
client.parsers[ContentType.HTML] = { ResponseBody body -> Jsoup.parse(body.string()) }
```