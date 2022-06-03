## Create custom dynamic functions to perform HTTP requests

The `PoeticInvoker` allows you to define a custom behaviour when invoking a method that is not declared in `HttpPoet`. You can use it to transform specific calls into HTTP requests.

## OpenApiSpecPoeticInvoker
This poetic invoker allows to use OpenAPI operationId as method to perform a call. It will parse a given OpenAPI spec, finds all operations and then validate your requests (telling you which parameter is missing, what type the data should be, etc...) and execute them.


Note that yo'll need to include the `com.atlassian.oai:swagger-request-validator-core` dependency yourself because hyperpoet doesn't import it by default/

```groovy
poet.invoker = OpenApiSpecPoeticInvoker.fromSpec(new File("myspec.yaml"))
```

Then you can perform HTTP request by using operation ids

```groovy
poet.getTodos()

def todo = poet.getTodo(1)

poet.modifyTodo(1, body: [title: 'new title'])
```
path parameter(s) must by provided as argument(s) of the method. You can still provide other [method call parameters](https://github.com/tambapps/hyperpoet/wiki/Poet-configuration) if you want.

You can also list the available operations and access one with the below example:
```groovy
poet.getTodos()

def todo = poet.getTodo(1)

def operationNames = poet.invoker.listOperations()

println poet.invoker.getOperation(operationNames[0])
```


## OperationPoeticInvoker
This Poetic Invoker converts a method's name into an HTTP method and endpoint, allowing it to perform HTTP requests.

### Method guessing

it guesses the HTTP method, with the beginning of the method's name. it convert the method prefix as follows:

- get -> GET
- modify, patch -> PATCH
- put -> PUT
- create, post -> POST
- delete -> DELETE

### Endpoint guessing

The endpoint is basically what follows the method, lower-cased

### Path parameter (optional)
if an argument is provided (other than the regular [named parameters](https://github.com/tambapps/hyperpoet/wiki/Poet-configuration)), it will be part of the path. Only one path parameter is handled

### Examples

#### POST /foo

```groovy
// the Operation Invoker adds an 's' if there isn't one already (usually post operations happens in the endpoint in plural)
poet.createFoo(body: [bar: 'bar'])
// or
poet.createFoos(body: [bar: 'bar'])
// or
poet.postFoo(body: [bar: 'bar'])
```

#### GET /foos

```groovy
poet.getFoos()
```

#### GET /foo/{id}

```groovy
poet.getFoo(id)
```

#### PATCH /foo/{id}

```groovy
poet.patchFoo(id, body: [bar: 'bar'])
// or
poet.modifyFoo(id, body: [bar: 'bar'])
```

#### PUT /foo/{id}

```groovy
poet.putFoo(id, body: [bar: 'bar'])
```


#### DELETE /foo/{id}

```groovy
poet.deleteFoo(id)
```
