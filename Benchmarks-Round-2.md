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

This script was used on the client to run HttPerf repeatably to generate the output files:
#! /bin/bash
#
cat /dev/null > $4
ulimit -n 65535

    for i in {2000..6000..25}
    do
    	httperf --timeout=5 --client=0/1 --server=$1 --port=$2 --uri=$3 --rate=$i --num-conns=5000 --num-calls=10 >> $4

    	portCount=`netstat -tna | grep $2 | wc -l`
    	echo "Current Port Count:" $portCount
	
    	if [ "$portCount" -ge "20000" ]; then
    		echo "Pausing 3 minutes for connections to bleed off..."
    		sleep 3m
    	fi
    done

Note the values in the 'for' loop (2000 - 6000).  Since these machines are considerably beefier than the [previous test environment](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Configuration), we had to generate considerably more load, since 40,0000 req/s didn't show any deterioration in performance, response times, etc.