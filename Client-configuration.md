The Getpack client is backed by an `OkHttpClient`. You can provide one from one of the GetpackClient constructors.


## Base url
The base url can be an url or an empty string, but it CANNOT be null. If it is an empty string, every request you make will have to provide a full URL, not just a path. In general, every url or endpoint referenced in requests will be appended to the base url.


## Default headers
You can set default headers, headers that will be used in all requests (except if overridden) like in the following example
```groovy
client.headers["Content-Encoding"] = "UTF-8"
client.removeHeader("Content-Encoding")
```


## Content Type
You can set the content type used by default for request bodies like in the following example
```groovy
client.contentType = ContentType.XML
```


## Composers
You can handle composers as seen [here](Composers)


## Parsers
You can handle parsers as seen [here](Parsers)


## Auth
You can handle auth as seen [here](Authentication)


## Error response handler
You can customize the default error response handler, used when retrieving directly an object content. By default, it will throw a `ErrorResponseException` if the response wasn't successful
```groovy
client.errorResponseHandler = { Response r -> 
  println(r.code())
  return null
}
```

## On Pre/Post Execute
This library provides `onPreExecute(Request)` and `onPostExecute(Request, Response)` closure that will be called respectively just before the request is executed and just before the response is handled. By default these are null but it can be useful to set them, for example for logging purposes

```groovy
client.onPreExecute = {
  println "Will perform request $it"
}

client.onPostExecute = { Request request, Response response ->
  println "Will handle response $response"
}

client.get("/wiki/Groovy_(langage)")
```