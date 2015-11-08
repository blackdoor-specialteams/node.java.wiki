## Hello world
Starts a server that will respond to any GET request on port 8080 with the path /person/<somename>.
```java
Node node = new Node();
node.get("^/person/(?<name>\\w+)$", (request, response) -> {
    response.setBody("Hello " + request.getPathParam("name") + '!';
    response.end();
  });
node.run(8080);
```
Test with `$ curl -XGET 'localhost:8080/person/jimmy'`