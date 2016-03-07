Welcome to the cxf-async-ws wiki!

A sample Hello World asynchronous web service project that pass user account string and return with greeting on that string. The service is using simple POJO (Plain Old Java Object) bean Greeting.

The asynchronous model allows the client thread to continue after making a two-way invocation without being blocked while awaiting a response from the server. Once the response is available, it is delivered to the client application asynchronously

For this there are two alternative approaches:

1) Callback: client application implements the javax.xml.ws.AsyncHandler interface to accept notification of the response availability
2) Polling: client application periodically polls a javax.xml.ws.Response instance to check if the response is available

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