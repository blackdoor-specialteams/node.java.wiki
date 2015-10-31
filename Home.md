# node.java
## What
node.java is a fully async HTTP server similar to node.js, but in java. You could use node.java to create a RESTfull API, host static content or make a website.
## Why
Traditional web servers like Apache give a thread to each connection they handle, this results in a high performing server since blocking or slow operations in one connection do not affect the others. Unfortunately, this becomes an issue with very large numbers of connections as the OS has trouble scheduling work between all the threads (esp due to O(n^2) algorithms in the kernel). Async web servers like NGINX and node.js aim to solve this by minimizing the number of threads used.  
node.js has increased in popularity recently, but is still unsuitable for servers doing any notable amount of computation. Since code running in its event loop is javascript and single threaded, long running non-io work in node.js will completely block all other connections.  
node.java intends to offer the ability to do intensive computation with the scalability of an async server in a portable and highly performant language.
## How
node.java uses two major async paradigms: 
* [Futures](https://en.wikipedia.org/wiki/Futures_and_promises)
* [Callbacks](https://en.wikipedia.org/wiki/Callback_(computer_programming))  

For processing, node.java uses "nCores" different threads, this way all available processing power is efficiently utilized and long running computations don't prevent other connections from doing work. For reading incoming HTTP requests and writing outgoing responses there are two dedicated thread pools to keep response times quick. node.java also provides a number of async methods for file io, database access, and network calls. Finally, an interface for asynchronously performing any other arbitrary blocking operations is also provided, powered by a work-stealing scheduler.