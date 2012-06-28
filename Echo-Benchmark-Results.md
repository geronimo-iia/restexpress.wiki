Below are some charts comparing results of the four environments.  The numbers were acquired by using **HttPerf** over various settings of the --rate= parameter, with settings ranging from 100 to 2,000.

Here's an example request with rate set to 375:  
_httperf --timeout=5 --client=0/1 --server=10.180.211.162 --port=8080 --uri=/?value=benchmarks **--rate=375** --send-buffer=4096 --recv-buffer=16384 --num-conns=5000 --num-calls=10_

The test configuration can be seen [here](https://github.com/RestExpress/RestExpress/wiki/Echo-Benchmark-Configuration).

## Request Rate (req/s)
## Reply Time (s)
## Connection Rate (conn/s)
## CPU Time (s)
The number of seconds that user processes utilized the processor during the test.
## CPU Usage (%)
The percentage of CPU utilized by user processes during the test.