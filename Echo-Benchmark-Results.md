**Update:** [Additional benchmarks](https://github.com/RestExpress/RestExpress/wiki/Benchmarks-Round-2) comparing Tomcat configured with the APR connector vs. RestExpress 0.8.0 are [published here](https://github.com/RestExpress/RestExpress/wiki/Benchmarks-Round-2).

Below are some charts comparing results of the four environments.  The numbers were acquired by using **HttPerf** over various settings of the --rate= parameter, with settings ranging from 100 to 2,000.

Here's an example request with rate set to 375:  
_httperf --timeout=5 --client=0/1 --server=10.180.211.162 --port=8080 --uri=/?value=benchmarks **--rate=375** --send-buffer=4096 --recv-buffer=16384 --num-conns=5000 --num-calls=10_

The test configuration and sample source code can be found [here](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Configuration).

## Request Rate (req/s)
The rate at which HTTP requests were issued to the server.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-requestrate.png>
## Connection Time (ms)
The average time it took to establish a TCP connection.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-connectiontime.png>
## Reply Time (ms)
How long (in milliseconds) it took for the server to respond to the request.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-replytime.png>
## Connection Rate (conn/s)
The number of connections per second issued by the test (and conversely, handled by the server).
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-connectionrate.png>
## Network I/O (KB/s)
The average amount of network traffic (in kilobytes per second) during the test.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-netio.png>