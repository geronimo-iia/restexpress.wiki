# The Field
Compared against NodeJS (version ), Tomcat (version ), Vert.x (version ).  Utilized a custom tuned version of HttPerf per the directions at: 

## The Machines
**Server:** Virtual w/ 2 cores and ?? memory  
**Client:** Single core Pentium 4 with 512MB memory

## NodeJS
Server code:

	var cluster = require('cluster');
	var http = require('http'), url = require('url');
	var numCPUs = require('os').cpus().length;
	
	if (cluster.isMaster) {
	  // Fork workers.
	  for (var i = 0; i < numCPUs; i++) {
		cluster.fork();
	  }
	
	  cluster.on('death', function(worker) {
		console.log('worker ' + worker.pid + ' died');
	  });
	} else {
		http.createServer(function(request, response) {
			response.writeHead(200, {"Content-Type":"text/xml"});
			var urlObj = url.parse(request.url, true);
			var value = urlObj.query["value"];
			if (value == ''){
				response.end("<http_test><error>no value specified</error></http_test>");
			} else {
				response.end("<http_test><value>" + value + "</value></http_test>");
			}
		}).listen(8080);
	}

## Tomcat
Server code:
