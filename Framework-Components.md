![RestExpress Framework Components](https://github.com/RestExpress/RestExpress/raw/master/docs/RestExpressFrameworkComponents.png)

RestExpress Components
----------------------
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
