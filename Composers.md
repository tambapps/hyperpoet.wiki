Composers allow you to convert data into a request body.

You can find all the default composers in the `Composers` class. The client holds composers by ContentType (the chosen composer will depend on the ContentType of the request). You can consult, edit/ovrride default composers like in this example

```groovy
client.composers[ContentType.HTML] = String.&valueOf

client.composers[new ContentType("image/jpeg")] = myCustomComposer
```