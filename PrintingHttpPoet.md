The `PrintingHttpPoet` is an useful tool to use along with [groovysh](https://groovy-lang.org/groovysh.html).

Tt prints request and response data while performing the request.

It can be useful for demos, or simply for yourself, to ensure that you are making the request you wanted, and to inspect the received response.


![PrintingHttpPoet](https://github.com/tambapps/hyperpoet/blob/main/examples/printinghttppoet.png?raw=true)

## Printers
Printers are Closure that prints request/response data, as you can see in the above screenshot. They are stored by [Content Type](https://github.com/tambapps/hyperpoet/wiki/ContentType). 
By default, there is only a printer for JSON, but you can define for other content types yourself:

```groovy
client.printers[ContentType.HTML] = { bytes -> prettyPrint(new String(bytes) }
```

As you can see, a Printer accepts bytes

## Skip printing for specific call
If you don't want to print request and/or response data, there's method arguments for that:

```groovy
// doesn't print response body
client.get("/posts", printResponseBody: false)
// doesn't print request body
client.post("/posts", body: [title: 'foo', body: 'bar', userId: 1], printRequestBody: false)
// or if you don't want to print anything at all, even the endpoint
client.get("/posts", print: false)
```
