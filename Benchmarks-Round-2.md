The question was raised regarding my previous benchmarks as to why the NIO HTTP connector for Tomcat was used, suggesting that the APR connector is faster since it's native. Fair enough. Now to setup a new test environment, this time on physical boxes (instead of virtuals).

Server
======
* 4-Proc Xeon E5620 2,40GHz, 24GB RAM
* Tomcat 6.0.35
* Java jdk 1.6.0_33
* RestExpress 0.8.0

Client
======
* 4-Proc Xeon E5620 2,40GHz, 24GB RAM
* HttPerf 0.9.0, again configured and compiled according to [these directions](http://gom-jabbar.org/articles/2009/02/04/httperf-and-file-descriptors).
