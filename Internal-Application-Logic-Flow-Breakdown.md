# Cases
## From the direction of the developer
1. Developer creates a `Node` object
 * `Node` class contains:
    * all the information needed to create a server.
    * methods to start one or more servers from that node.
    * methods to add more information to the node
* Developer calls `route(HttpVerb, String, BiConsumer<HttpRequest, HttpResponse>)` (or one of it's convenience methods)
  * the first parameter is the http method (GET, PUT, POST, etc.)
  * the second parameter is a regex for the http request path (eg. /users/jim)
  * the last parameter is a first order function which should be run when a client calls a path with the given method which matches the given regex
  * once `.route` is called:
    1. a `Route` object is created for this new route
    2. the parameters are added as data members to the route
    3. the route is added to the `Router` which the `Node` instance maintains internally (`Router`s are 1-to-1 with `Node`s)
* Developer calls `run(int)`
 * the node creates a `Server` instance which will listen on the port passed to `.run`
 * the node configures the `Server` with the `Router`
 * the node starts the `Server` (by calling a method in the `Server` instance)

## From the direction of the client
1. client establishes a TCP connection on the listening port and sends a http request
* the running `RequestLoop` accepts the connection and hands the socket off to a queue
* a `RequestLoop` worker removes the socket from the queue and reads the incoming data into a `HttpRequest` object and then schedules the following work on the event loop:
 1. obtain the `Route` for the request from the `Router` (from the `Server` which created the `RequestLoop`)
 * schedule the `Route`s code to run on the event loop

# Classes

## Node
Primarily a configuration class. Internally maintains a `Router` and has methods to create and add `Route`s to it. Builds `Server`s that can be run to do server stuff.
## Router
It's main role is to map http methods and paths to `Route`s. That's really it.
## Route
Just a 3 tuple to keep a regex, a method and a first order function all in one place, and to provide ways to work with the tuple in other data structures (provide comparison, equals, etc.)
## Server
An implementation of `Runnable` which can start or stop a `RequestLoop` (and in effect start or stop the server).
## RequestLoop
Accepts socket connections, parses http requests and uses a `Router` to trigger execution of some arbitrary code defined by the developer.