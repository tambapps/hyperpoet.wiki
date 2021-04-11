# Getpack

Getpack is a Groovy-friendly library written in Java 8. It is backed by OkHttp and was inspired from
[httpbuilder](https://github.com/jgritman/httpbuilder) library. 

The main goal of this library is to be able to perform http requests with as little code as possible.

For that, several functionalities ware implemented such as

- **Automatic request body composing** : 
The client automatically compose the request's body (if any) given its `Content-Type`. You can also add/modify custom composers.

- **Automatic response body parsing** :
The client automatically parse the response's data given its `Content-Type` header. You can also add/modify custom parsers.

