# Server
First you have to instantiate an object of _**Server**_ class.

next you have to define routes for your server to handle the requests. each route has a method, path and a request handler. each request handler is an object of a class you define to handle the requests. this class should inherit from the _**RequestHandler**_ class and should implement the callback function which receives a _**Request**_ object and returns a _**Response**_ object.
after defining all routes, call the run method to start running the server. note that this method is blocking and it should be the last line of your program normal execution.
        
**Note**: Use _**Google Chrome**_ as client.