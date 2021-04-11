# Getpack

Getpack is a Groovy-friendly library written in Java 8. It is backed by OkHttp and was inspired from
[httpbuilder](https://github.com/jgritman/httpbuilder) library. 

The main goal of this library is to be able to perform http requests with as little code as possible.

For that, the client automatically decode the response given its `Content-Type` header. You can also add/modify custom request body encoders/response body decoders.
