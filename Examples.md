## Hello world
Starts a server that will respond to any GET request on port 8080 with "hello world".
```java
Node node = new Node();
node.get("^.*", (request, response) -> {
    response.setBody("hello world");
    response.end();
  });
node.run(8080);
```