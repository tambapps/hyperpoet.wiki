## Create custom dynamic functions to perform HTTP requests

The `PoeticInvoker` allows you to define a custom behaviour when invoking a method that is not declared in `HttpPoet`. You can 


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

The endpoint is basically what follows the method

### Path parameter (optional)
if an argument is provided (other than the regular [named parameters](https://github.com/tambapps/hyperpoet/wiki/Poet-configuration)), it will be part of the path. Only one path parameter is handled

### Examples

#### GET /foos

```groovy
poet.getFoos()
```
