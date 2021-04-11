Here is an example to configure the client to use JSON


```groovy
client = new GetpackClient(url: "https://jsonplaceholder.typicode.com", 
  contentType: ContentType.JSON, acceptContentType: ContentType.JSON)
def todo = client.get("/todos/1")
println(todo)

client.post("/posts", body: [title: 'foo', body: 'bar', userId: 1])
```