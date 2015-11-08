## Hello world
Starts a server that will respond to any GET request on port 8080 with the path /name/<somename>.
```java
Node node = new Node();
node.get("^/name/(?<name>\\w+)$", (request, response) -> {
    response.setBody("Hello " + request.getPathParam("name") + '!';
    response.end();
  });
node.run(8080);
```