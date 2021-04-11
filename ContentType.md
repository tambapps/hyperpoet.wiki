This library is based on ContentTypes to automatize composing/parsing. You can find the class `ContentType` holding the value of its corresponding header.


When composing a request body, the client will find a composer for the `ContentType` provided (if none were provided, it will fallback on a default composer that will just use the toString() value of the body object) and use it to compose the request body.

When composing a response data, the client will find a parser for the given `ContentType` header of the response (if none were found, it will fallback on a default parser that will just the text of the response as a String) and use it to parse the response data.


Of course, you can set and update composers/parser, as seen in [Composers](Composers) and [Parsers](Parsers) sections.