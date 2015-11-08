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

## Benchmark
The benchmark from the benchmark page on the wiki
```java
new Node().get("^/fib/(?<n>\\d+)$", (request, response) -> {
	// sleep for some time to simulate an arbitrary blocking operation
	int sleep = Integer.valueOf(request.getQueryParam("sleep"));
	Future sleepFuture = BlockingLoop.submits(() -> {
		Thread.sleep(sleep);
		return null;
	});

	// do a ridiculous amount of computing
	List<Long> fibs = new LinkedList<>();
	IntStream.range(0, Integer.parseInt(request.getPathParam("n")))
		.forEach(i -> fibs.add(fibN(i)));

	// write results of computation to disk
	BlockingLoop.submits(() -> {
		File f = new File(UUID.randomUUID().toString());
		f.createNewFile();
		StringBuilder sb = new StringBuilder();
		try (PrintStream os = new PrintStream(
			new BufferedOutputStream(
				new FileOutputStream(f)))) {
				fibs.forEach(l -> {
					os.println(l);
					sb.append(l).append('\n');
				});
		}
		sleepFuture.get();
		return sb.toString();
	}, result -> {
		//everything worked, return result to client
		response.setBody(result);
		response.end();
	}, throwable -> {
		// something failed, return 500
		// we shouldn't actually need to do this, server should do it for us
		response.setStatusCode(500);
		response.setStatusMessage("Internal Server Error");
		response.setBody(throwable.toString());
		response.end();
	});
})
.run(8080);
```