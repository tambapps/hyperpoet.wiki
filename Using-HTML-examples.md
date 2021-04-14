Here is an example to configure the client to use HTML with Jsoup

```groovy
client = new HttpPoet(url: "https://fr.wikipedia.org",
    contentType: ContentType.JSON, acceptContentType: ContentType.HTML).with {
  parsers[ContentType.HTML] = { ResponseBody body -> Jsoup.parse(body.string()) }
  it
}

document = client.get("/wiki/Groovy_(langage)")
```