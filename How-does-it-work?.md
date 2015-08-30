The API is mostly based around the Model-View-Controller design pattern. Spring adds some layers of abstraction in between. This section will explain the main flow of information. The API has a RESTful design, which basically means all operations are done using standard GET, POST, PUT, PATCH and DELETE requests. 

## Controller
The controller is responsible for handling all user requests. Annotated with `@RestController`, Spring recognizes Controller classes and indexes all methods that have requested a mapping. 

Such a mapping method is easily defined by the '@RequestMapping' annotation. It requires two parameters. 
The 'value' parameter specifies the path, while the 'method' parameter specifies which type of HttpRequest should be handled. 

Let's say I want a list of all users in the database. In the UserRestController class, I can create a method with the '@RequestMapping(value = "/users", method = HttpRequest.GET)'. This means that all GET requests on the /users url will be handled by this method. 

The Controller is simply a class that sends the requests to their right destination. It is not supposed to contain any logic i.e. it should not actually do something with the data from the request but passing it on. Everything else is handled by a Service, which we will discuss next

## Service
The servicelayer is an extra layer which is responsible for actually dealing with the request. It turns a request object (DTO: Data Transfer Object) into a domain object, or a model. 