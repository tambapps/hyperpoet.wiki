Additional parameters allow you customize a request or override already set parameters

Here is the list of additional parameters that you can provide when performing a request.


- **headers**: a `Map<String,String>` of headers that will be added to the request, in addition of your [default headers](TODO)
- **body**: the body of the request. It can be any kind of data, as long as a [composer](Composer) handling this kind of data exists.
- **contentType**: the [ContentType](Content-type) of the body of the request. It will help the client choose the right composer to compose the request body, and will also set the `Content-Type` header of the request
- **acceptContentType**: the [ContentType](Content-type) accepted by this request. This will simply set the `Accept` header of the request to the given ContentType