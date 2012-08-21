**Q.** My service is simply returning a string in the body, but the response shows up as a quoted string. What gives?

**A.** RestExpress, by default, will serialize the response body into JSON format--which is why you're seeing the quotes be added.  To eliminate serialization for that route, simply add the .noSerialization() option to the route DSL.  For example:

    server.uri("/example/route", controller)
        .action("returnString", HttpMethod.GET)
        .noSerialization();

**Q.** Why doesn't RestExpress support multi-part file uploads?

**A.** RestExpress is built on Netty, which at present doesn't auto-magically support muli-part uploads in its HTTP codec.  However, RestExpress users have had success with creating a controller that processes the request body (via request.getBody()) ChannelBuffer and parses the results as a multi-part upload.