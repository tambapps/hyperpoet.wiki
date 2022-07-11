HttpHaiku allows you to perform quickly one-shot requests, without having the need to instantiate an HttpPoet. You can still use the same parameters you would use when using a Poem

## Examples

### Get an url

```groovy
def todos = HttpHaiku.get("$API_URL/todos", [author: 'someone@gmail.com'])
```

### Post data
```groovy
HttpHaiku.post("$API_URL/todos", contentType: ContentType.JSON, body: newPost)

```