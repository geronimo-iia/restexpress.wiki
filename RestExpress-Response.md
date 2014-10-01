RestExpress supports:
* [JSEND-style](https://raw.github.com/geronimo-iia/RestExpress/master/restexpress-common/src/main/java/org/restexpress/domain/response/JsendResult.java)
* raw response 
* a formated [error result](https://raw.github.com/geronimo-iia/RestExpress/master/restexpress-common/src/main/java/org/restexpress/domain/response/ErrorResult.java)

Meaning that it can wrap responses so AJAX clients can always process the responses easily.  
Or it can simply marshal the service return value directly into JSON or XML.

JSend is a specification that lays down some rules for how JSON responses from web servers should be formatted.
This specification should only be used in JSON format. 
For more information on JSEND-style responses, see: http://labs.omniti.com/labs/jsend

