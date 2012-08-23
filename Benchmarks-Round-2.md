The question was raised regarding the [previously-published benchmarks](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Results) as to why the NIO HTTP connector for Tomcat was used, suggesting that the APR connector is faster since it's native, compiled code. Fair enough--good job making me sweat, Tomcat experts! Now to setup a new test environment, this time on physical boxes (instead of virtuals like last time).

BTW, a **special thanks to [Pearson eCollege](http://www.ecollege.com/)** for providing the hardware, time and support for these tests, and for supporting the RestExpress project--RestExpress is in production at eCollege for many of their high-usage, high-availability RESTful services.

Server
======
* 4-Proc Xeon E5620 2.40GHz, 24GB RAM
* Tomcat 6.0.35, configured with the APR connector.  [Configuration directions here](http://tomcat.apache.org/tomcat-6.0-doc/apr.html).
* Java jdk 1.6.0_33
* RestExpress 0.8.0

Client
======
* 4-Proc Xeon E5620 2.40GHz, 24GB RAM
* HttPerf 0.9.0, again configured and compiled according to [these directions](http://gom-jabbar.org/articles/2009/02/04/httperf-and-file-descriptors).

This script was used on the client to run HttPerf repeatably to generate the output files:

    #! /bin/bash
    #
    cat /dev/null > $4
    ulimit -n 65535
    
    for i in {5000..10000..100}
    do
    	httperf --timeout=5 --client=0/1 --server=$1 --port=$2 --uri=$3 --rate=$i --num-conns=5000 --num-calls=10 >> $4
    
    	portCount=`netstat -tna | grep $2 | wc -l`
    	echo "Current Port Count:" $portCount
	
    	if [ "$portCount" -ge "20000" ]; then
    		echo "Pausing 3 minutes for connections to bleed off..."
    		sleep 3m
    	fi
    done

Note the values in the 'for' loop (5000 - 10,000).  Since these machines are considerably beefier than the [previous test environment](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Configuration), we had to generate considerably more load, since 40,0000 req/s didn't show any deterioration in performance, response times, etc.  Additionally, because each run of HttPerf consumes 5000 connections/ports, and for whatever reason we didn't seem to get more than 30,000 ports or so available at a time, the script waits three minutes for connections to bleed off once a more-than 20,000 connections are in use (most likely in TIME_WAIT state) for the server port under test. I know there's a way to fix this with server config, but figured 30,000 was decent enough for these tests.  However, it caused some JVM warm-up issues or GC pauses for RestExpress, as near as I can guess.  Note the spikes in the charts below.

Results
=======
As illustrated above, HttPerf was run repeatedly, making 50,000 requests per test run.  The delta was the HttPerf --rate= parameter where the rate was incremented by 100 for each run.  The results are charted below.

Conclusion
==========
Are you a "big iron guy" looking for an excuse to continue using the container?  There you go!  Configure Tomcat to use the APR connector and your container is fast.  However, if you're looking for ease of scalability, flexibility, simplicity (e.g. no container), increased development speed (for CRUD RESTful services), clarity of code, automatic marshaling (for JSON and XML from your domain objects/DTOs), easier multi-node rolling deployments in an always-up environment, RestExpress is still in the mix performance-wise.  And it's still my choice--duh!

BTW, you Netty experts may be able to help me tune RestExpress to be even "more faster."  Drop me a line.