RESTExpress is a very efficient, small "micro-framework" to library to create very performant, scalable RESTful services in Java.  Written using the fabulous [Netty](http://netty.io) framework from Trustin Lee, RESTExpress uses non-blocking I/O to service requests while leveraging Executors to service back-end (possibly blocking) operations.

An extremely Lightweight, Fast, REST Engine and API for Java.  
Supports JSON and XML serialization automagically as well as ISO 8601 date formats.  
A thin wrapper on Netty IO HTTP handling, RestExpress lets you create performant, stand-alone REST web services rapidly.  
RestExpress supports the best practices proposed in the [Best Practice document](http://www.restapitutorial.com).

Born to be simple, only three things are required to wire up a service:

1. The main class which utilizes the RestExpress DSL to create a server instance.
2. A RouteDeclaration extender (much like routes.rb in a Rails app), which uses a DSL for the
   declaration of supported URLs and HTTP methods of the service(s) in its defineRoutes() method.
3. Service implementation(s), which is/are a simple POJO--no interface or super class
   implementation.


RestExpress is based on those framework:
* Netty
* Guava
* Jackson Json and Xml
* Joda
* SLF4j
* Mvel

And, with optional Plugins:
* Xstream
* Gson

See also few presentation:
* [TechStack_Bootcamp_2013.pdf](https://github.com/geronimo-iia/RestExpress/tree/master/docs/presentations/TechStack_Bootcamp_2013.pdf)
* [TechSummit_2012_Instant_REST_Services.pdf](https://github.com/geronimo-iia/RestExpress/tree/master/docs/presentations/TechSummit_2012_Instant_REST_Services.pdf)


Read more about the RestExpress:
* [Request/Response Life-Cycle](https://github.com/geronimo-iia/RestExpress/wiki/Request-Response-Life-Cycle)
* [Thread Pool and I/O Flow](https://github.com/geronimo-iia/RestExpress/wiki/Thread-Pool-and-I-O-Flow)
* [Framework Components](https://github.com/geronimo-iia/RestExpress/wiki/Framework-Components)
* [Frequently-Asked Questions](https://github.com/geronimo-iia/RestExpress/wiki/Frequently-Asked-Questions)

View RestExpress benchmark results [here](https://github.com/geronimo-iia/RestExpress/wiki/Benchmarks).

[RestExpress Benchmarks Round 2 vs. Tomcat](https://github.com/geronimo-iia/RestExpress/wiki/Benchmarks-Round-2)

For a more interactive Q&A please see the [Google code forum for RestExpress](https://groups.google.com/d/forum/restexpress).

<iframe id="forum_embed"
  src="javascript:void(0)"
  scrolling="no"
  frameborder="0"
  width="900"
  height="700">
</iframe>
<script type="text/javascript">
  document.getElementById('forum_embed').src =
     'https://groups.google.com/forum/embed/?place=forum/restexpress'
     + '&showsearch=true&showpopout=true&showtabs=false'
     + '&parenturl=' + encodeURIComponent(window.location.href);
</script>