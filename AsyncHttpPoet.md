AsyncHttpPoet allows you to perform request in background threads (from an executor with a fixed number of threads). To perform an asynchronous request, you'll need to submit a callback Closure handling the response AND the response body.

```groovy
client = new AsyncHttpPoet(url: "https://jsonplaceholder.typicode.com",
      contentType: ContentType.JSON, acceptContentType: ContentType.JSON)

client.getAsync("/todos/1") { response, todo ->
      handleTodo(todo)
    }
``` 