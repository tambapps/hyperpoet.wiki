This library provides a `Auth` interface allowing you to authenticate yourself in your requests.

There are for now two implementations

- **BasicAuth(username, password)** : [Basic authentication](https://developer.mozilla.org/fr/docs/Web/HTTP/Authentication)
- **JwtAuth(jwtToken)** : [JWT authentication](https://jwt.io/introduction)


You can provide auth to a poet, so that every request will be authenticated

```groovy
poet.auth = new BasicAuth("me@gmail.com", "admin")
```

Or you can override/set it on a request

```groovy
poet.get("/todos/1", auth: new JwtAuth(jwtToken))
```