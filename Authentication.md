This library provides a header auth utilities.

There are for now two kind of auth

- **BasicAuth(username, password)** : [Basic authentication](https://developer.mozilla.org/fr/docs/Web/HTTP/Authentication)
- **JwtAuth(jwtToken)** : [JWT authentication](https://jwt.io/introduction)


You can provide auth to a poet, so that every request will be authenticated

```groovy
// basic auth
poet.putHeader(Headers.basicAuth("user", "password"))
// jwt
poet.putHeader(Headers.jwt(myToken))

```
