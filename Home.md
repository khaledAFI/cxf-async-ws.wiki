Welcome to the cxf-async-ws wiki!

A sample Hello World asynchronous web service project that pass user account string and return with greeting on that string. The service is using simple POJO bean Greeting.

The main purpose of the asynchronous model is a non-blocking client-server invocation. this model allows the client thread to continue after invoking web service. 

For this there are two alternative approaches:

1/ Polling approach - in this case, to invoke the remote operation, you call a special method that has no output parameters, but returns a javax.xml.ws.Response instance. The Response object (which inherits from the javax.util.concurrency.Future interface) can be polled to check whether or not a response message has arrived.
2/ Callback approach - in this case, to invoke the remote operation, you call another special method that takes a reference to a callback object (of javax.xml.ws.AsyncHandler type) as one of its parameters. Whenever the response message arrives at the client, the CXF runtime calls back on the AsyncHandler object to give it the contents of the response message.

Limitations of the async. CXF proposal
● Current proposal on Apache side for asynchronous transport
seems to present some limitations:
● One thread per request
– scalability?
● Memory-based mechanism
– recovery after crash?
● No transaction support
– message sending/receiving

Reference -> http://cxf.apache.org/docs/developing-a-consumer.html