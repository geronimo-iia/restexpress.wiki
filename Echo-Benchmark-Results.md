Below are some charts comparing results of the four environments.  The numbers were acquired by using **HttPerf** over various settings of the --rate= parameter, with settings ranging from 100 to 2,000.

Here's an example request with rate set to 375:  
_httperf --timeout=5 --client=0/1 --server=10.180.211.162 --port=8080 --uri=/?value=benchmarks **--rate=375** --send-buffer=4096 --recv-buffer=16384 --num-conns=5000 --num-calls=10_

The test configuration can be seen [here](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Configuration).

## Request Rate (req/s)
The number of requests per second handled by the server.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-requestrate.png>
## Connection Time (ms)
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-connectiontime.png>
## Reply Time (ms)
The number of milliseconds it took the server to reply.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-replytime.png>
## Connection Rate (conn/s)
The number of connections handled by the server.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-connectionrate.png>
## Network I/O (KB/s)
The amount of network traffic (per second) during the test.
<img src=https://s3.amazonaws.com/cdn.restexpress.com/img/benchmarks/20120628/restexpress-benchmarks-netio.png>