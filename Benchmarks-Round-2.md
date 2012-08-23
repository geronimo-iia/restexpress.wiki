The question was raised regarding the [previously-published benchmarks](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Results) as to why the NIO HTTP connector for Tomcat was used, suggesting that the APR connector is faster since it's native, compiled code. Fair enough--good job making me sweat, Tomcat experts! Now to setup a new test environment, this time on physical boxes (instead of virtuals like last time).

BTW, a **special thanks to [Pearson eCollege](http://www.ecollege.com/)** for providing the hardware, time and support for these tests, and for supporting the RestExpress project--RestExpress is in production at eCollege for many of their high-usage, high-availability RESTful services.

Server
======
* 4-Proc Xeon E5620 2.40GHz, 24GB RAM (4-core with 4 hyper-threads per core)
* Tomcat 6.0.35, configured with the APR connector.  [Configuration directions here](http://tomcat.apache.org/tomcat-6.0-doc/apr.html).
* Java jdk 1.6.0_33
* RestExpress 0.8.0 (with 64 front-end NIO worker threads--4 per hyper-thread core) and no Executor (back-end) threads.

Client
======
* 4-Proc Xeon E5620 2.40GHz, 24GB RAM
* HttPerf 0.9.0, again configured and compiled according to [these directions](http://gom-jabbar.org/articles/2009/02/04/httperf-and-file-descriptors).

This script was used on the client to run HttPerf repeatably to generate the output files:

    #! /bin/bash
    #
    cat /dev/null > $4
    ulimit -n 65535
    
    for i in {1000..10000..100}
    do
    	httperf --timeout=5 --client=0/1 --server=$1 --port=$2 --uri=$3 --rate=$i --num-conns=5000 --num-calls=100 >> $4
    
    	portCount=`netstat -tna | grep $2 | wc -l`
    	echo "Current Port Count:" $portCount
	
    	if [ "$portCount" -ge "20000" ]; then
    		echo "Pausing 3 minutes for connections to bleed off..."
    		sleep 3m
    	fi
    done

Note the values in the 'for' loop (1,000 - 10,000).  Since these machines are considerably beefier than the [previous test environment](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Configuration), we had to generate considerably more load, since 40,0000 req/s didn't show any deterioration in performance, response times, etc.  Additionally, because each run of HttPerf consumes 5000 connections/ports, and for whatever reason we didn't seem to get more than 30,000 ports or so available at a time, the script waits three minutes for connections to bleed off once a more-than 20,000 connections are in use (most likely in TIME_WAIT state) for the server port under test. I know there's a way to fix this with server config, but figured 30,000 was decent enough for these tests.

On an additional note, eCollege has done a significant amount of research on which JVM garbage collector to utilize for some of their high-availability Java applications.  And historically, the 'ant run' target uses most of those settings for the RestExpress benchmarks.  However, since we didn't take the time to determine appropriate memory settings for the server machine (as noted above, these machines had a LOT of memory) and make sure Tomcat had the same settings, the RestExpress benchmarks were executed with the default JVM settings as follows:

    java -jar dist/echo-0.1.jar

So you'll notice some interesting spiking going on--presumably from GC activity.

Results
=======
As illustrated above, HttPerf was run repeatedly, making 500,000 requests per test run, forcing a fair amount of connection re-use.  The delta was the HttPerf --rate= parameter where the rate was incremented by 100 for each run.  The results are charted below.

It is interesting to note, if only as a sidebar, that running 'top' on the server during test execution showed the RestExpress benchmark utilizing approximately 10% of memory while Tomcat only used 0.5% to 1.5%.  However, Tomcat peaked the CPU reported by Top at 400%--330%, nominally (Top reports each processor as 100% so a 4-proc box can support 400%), while RestExpress hit approximately 5%.  At least anecdotally, that matches my mental model of the weight behind a container--and one of the main reasons RestExpress exists.  Netty, the underlying framework of RestExpress, **uses MUCH less of the processor** than a container.  Small proc, big memory... provides a good RestExpress experience.

Okay.  Here are the charts...
## Request Rate (req/s)
The rate at which HTTP requests were issued to the server.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120823/request_rate.png>
## Connection Time (ms)
The average time it took to establish a TCP connection.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120823/connection_time.png>
## Reply Time (ms)
How long (in milliseconds) it took for the server to respond to the request.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120823/reply_time.png>
## Connection Rate (conn/s)
The number of connections per second issued by the test (and conversely, handled by the server).
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120823/connection_rate.png>
## Network I/O (KB/s)
The average amount of network traffic (in kilobytes per second) during the test.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120823/network_io.png>

Conclusion
==========
These tests relied heavily on connection reuse. And RestExpress is the clear winner there, handling significantly more load (with less processor power, even if anecdotal).  In the previous test runs, when connection reuse wasn't a factor (a lot of requests require a new connection), Tomcat certainly shows more equality, but this use case is much less important in the real world as clients should embrace connection reuse whenever possible.  Tomcat demands more processing horsepower for sure--I would LOVE to track processor resources during test execution and tie them back to the charts somehow, but we didn't take the time to do that--just anecdotal execution of 'top' during tests.

RestExpress proved its "lightweight" claim and performance ability during these tests. If you're looking for a lightweight framework with ease of scalability, flexibility, simplicity (e.g. no container), increased development speed (for CRUD RESTful services), clarity of code, automatic marshaling (for JSON and XML from your domain objects/DTOs), easier multi-node rolling deployments in an always-up environment, RestExpress is a definitely an option.  And it's still my choice--duh!

BTW, you Netty experts may be able to help me tune RestExpress to be even "more faster."  Drop me a line.