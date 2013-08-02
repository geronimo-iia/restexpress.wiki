![Thread Pool I/O Flow](https://github.com/RestExpress/RestExpress/raw/master/docs/IOFlow.png)

## Tuning a RestExpress Service
The front-end thread pool, which handles input and output from/to the socket stream should be roughly 2x the number of cores, assuming a hyper-threading architecture.  The back-end or executor thread pool should be roughly the size of your MongoDB connection pool.  That means if you have 3 MongoDB servers and 500 connections configured per server, you should have approximately 1500+ executor thread-pool size.

How many MongoDB connections do you have configured for your app?  That's the connection number you're looking for.  If you're using the MongoDB defaults, you probably want to bump that number up--since it's either 10 or 100 depending on which MongoDB driver you're using.

###What should be the executor thread count for a service which does not use Mongo?

It depends... :-)  Does it do blocking operations?  Is it its own service suite (in its own JVM)?

However many executor threads you allow in the pool is how many simultaneous blocking operations the services can support.

Assuming the service suite is in its own JVM, then the memory size is kinda the limiting factor on how big the pool size can be.  I would make it arbitrarily large...

My own opinion is, that the MongoDB connection pools should be large-ish depending on the size of the service suite server boxes (say 1000 per back-end MongoDB server).  That would put the executor thread pools for the service suite to 3000 or so.

We just need to make the executor thread pools big until we know when we get a diminishing return on throughput, where adding more threads doesn't give us more throughput.  I don't know what that number is yet.  But depending on memory size, a JVM can handle a "bunch" of threads.  I wouldn't hesitate to give it 3000 threads, as it doesn't allocate them unless it needs them anyway.  If the service falls over, we can lower that number, but presently, the server procs are barely being utilized--limited instead by I/O.