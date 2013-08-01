RESTExpress is a very efficient, small "micro-framework" to library to create very performant, scalable RESTful services in Java.  Written using the fabulous [Netty](http://netty.io) framework from Trustin Lee, RESTExpress uses non-blocking I/O to service requests while leveraging Executors to service back-end (possibly blocking) operations.

Read more about the RestExpress:
* [Request/Response Life-Cycle]()
* [Thread Pool and I/O Flow]()
* [Framework Components]()

![Request/Response Life-Cycle](https://raw.github.com/RestExpress/RestExpress/master/docs/RestExpressRequestResponseLifeCycle.png)
or [Download the PDF version](https://raw.github.com/RestExpress/RestExpress/master/docs/RestExpressRequestResponseLifeCycle.pdf)

![Thread Pool I/O Flow](https://github.com/RestExpress/RestExpress/raw/master/docs/IOFlow.png)

![RestExpress Framework Components](https://github.com/RestExpress/RestExpress/raw/master/docs/RestExpressFrameworkComponents.png)

Other Useful Components
-----------------------
Because RESTExpress is designed to be small and lightweight, there are other pieces to the system of micro-frameworks.  They are as follows:
* [AtomExpress](https://github.com/RestExpress/AtomExpress) - A simple domain-model library for creation of Atom, RSS and Activity Streams.
* [DateAdapterJ](https://github.com/tfredrich/DateAdapterJ) - Convert Java Dates to/from String instances, supporting ISO 8601 date and time format.
* [Domain-Eventing](https://github.com/tfredrich/Domain-Eventing) - Small, lightweight Java library to enable Domain Events (per Eric Evans, DDD) using an internal queue and asynchronous processing within a single JVM. Also supports asynchronous eventing across multiple JVMs using HazelCast.
* [HTMLExpress](https://github.com/RestExpress/HtmlExpress) - A templating engine for RESTExpress using FreeMarker. Under construction.
* [HyperExpress](https://github.com/RestExpress/HyperExpress) - A library supporting the creation of Link objects for Hypermedia linking.
* [OAuthExpress](https://github.com/RestExpress/OAuthExpress) - A basic OAuth client for RESTExpress services supporting login using OAuth2 providers. Under construction.
* [PluginExpress](https://github.com/RestExpress/PluginExpress) - A library/registry of plugins for RESTExpress.
* [RepoExpress](https://github.com/RestExpress/RepoExpress) - This small, flexible micro-framework is a stand-alone Repository Pattern implementation (see Eric Evans, Domain-Driven Design, book).  It has implementations for MongoDB, Redis, Voldemort and Cassandra.  This library can be used outside of RESTExpress.
* [RESTExpress-Common](https://github.com/RestExpress/RestExpress-Common) - A little library of interfaces common across some of the RESTExpress sub-projects.  Especially, RESTExpress and RepoExpress.
* [RestExpress-Scaffold](https://github.com/RestExpress/RestExpress-Scaffold) - This is a full-on kickstart application that supports full CRUD (create, read, update, and delete) operations using MongoDB as the persistence store.
* [Syntaxe](https://github.com/RestExpress/Syntaxe) - The domain validation micro-framework.  Supports annotation-based validations as well as custom logic for both syntactic and semantic validations.  Can be easily used outside of RESTExpress.

[Frequently-Asked Questions](https://github.com/RestExpress/RestExpress/wiki/Frequently-Asked-Questions)

View RestExpress benchmark results [here](https://github.com/RestExpress/RestExpress/wiki/Benchmarks).

[RestExpress Benchmarks Round 2 vs. Tomcat](https://github.com/RestExpress/RestExpress/wiki/Benchmarks-Round-2)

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