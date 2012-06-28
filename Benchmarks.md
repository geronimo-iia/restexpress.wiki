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

	package ppackage;
	
	import java.io.IOException;
	
	import javax.servlet.ServletException;
	import javax.servlet.http.HttpServlet;
	import javax.servlet.http.HttpServletRequest;
	import javax.servlet.http.HttpServletResponse;
	
	/**
	 * Servlet implementation class EchoServlet
	 */
	public class EchoServlet
	extends HttpServlet 
	{
		private static final long serialVersionUID = 1L;
		
		/**
		 * @see HttpServlet#HttpServlet()
		 */
		public EchoServlet() 
		{
			super();
		}
	
		
		/**
		 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
		 * 
		 * to get here use something like this
		 * http://localhost:8080/RegularEchoServlet/EchoServlet?echo=Hello
		 */
		protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException 
		{
			response.setStatus(200);
			response.addHeader("Content-Type", "text/xml");
			String echo = request.getParameter("echo");
					
			if (echo == null)
			{
				response.getOutputStream().print("<http_test><error>no value specified</error></http_test>");
			}
			else
			{
				response.getOutputStream().print(String.format("<http_test><value>%s</value></http_test>", echo));			
			}
		}
	}

## Vert.x
Server code:

