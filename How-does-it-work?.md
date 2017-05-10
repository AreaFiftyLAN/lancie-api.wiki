The API is mostly based around the Model-View-Controller design pattern. Spring adds some layers of abstraction in between. This section will explain the main flow of information. The API has a RESTful design, which basically means all operations are done using standard GET, POST, PUT, PATCH and DELETE requests.

This page describes everything that's involved when a user registers for our website. When the user presses "Submit" on the registration form in the front-end, a request is sent to the API.

All accepted mappings have to be defined in a Controller. If there's a controller that registered a request, Spring forwards the request to that Controller. The controller that's responsible for our User registration is the UserRestController, located here: https://github.com/AreaFiftyLAN/lancie-api/blob/master/src/main/java/ch/wisv/areafiftylan/users/controller/UserRestController.java

Let's take a closer look
```
1 @RestController
2 @RequestMapping("/users")
3 public class UserRestController {
4 
5     private final UserService userService;
6 
7     private final SeatService seatService;
8 
9     @Autowired
10    UserRestController(UserService userService, SeatService seatService) {
11        this.userService = userService;
12        this.seatService = seatService;
13    }
```

Line 1 marks this class as a RestController. Spring will scan this class for mappings and registers them. Line 2 defines the mapping for this Controller. All mappings defined in this controller will be relative to the controller mapping. We'll come back to this later. This Controller doesn't perform any logic, that's delegated to a Service. Those services only have to be instatiated once, with we leave up to Spring. The `@Autowired` annotation takes care of binding the right service instances, similar to a Singleton design pattern. This is Spring magic, fully understanding how this works is out of scope. 

Let's find the method responsible for user registration.
```
14    @RequestMapping(method = RequestMethod.POST)
15    public ResponseEntity<?> add(HttpServletRequest request, @Validated @RequestBody UserDTO input) {
16        User save = userService.create(input, request);
17
18        // Create headers to set the location of the created User object.
19        HttpHeaders httpHeaders = new HttpHeaders();
20        httpHeaders.setLocation(
21                ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(save.getId()).toUri());
22
23        return createResponseEntity(HttpStatus.CREATED, httpHeaders,
24                "User successfully created at " + httpHeaders.getLocation(), save);
25    }
```
As you can see, line 14 contains another `@RequestMapping` annotation. In this case, no value is assigned, but as the class is mapped to "/users", this mapping inherits that. This means that a `POST` request to "/users" is handled by this Controller method.

Moving on to the method signature in line 15. The return object `ResponseEntity<?>` represents the JSON object we're returning to the frontend. The `?`means it can contain an object that will be converted to JSON. More on this later. This method is named `add`, but this doesn't really matter as the RequestMapping takes care of the calling. The method has 2 parameters. Spring allows for some binding of these parameters, somewhat similar to the `@Autowired` annotation.

## Controller
The controller is responsible for handling all user requests. Annotated with `@RestController`, Spring recognizes Controller classes and indexes all methods that have requested a mapping. 

Such a mapping method is easily defined by the `@RequestMapping` annotation. It requires two parameters. 
The `value` parameter specifies the path, while the `method` parameter specifies which type of HttpRequest should be handled. 

Let's say I want a list of all users in the database. In the UserRestController class, I can create a method with the `@RequestMapping(value = "/users", method = HttpRequest.GET)`. This means that all GET requests on the /users url will be handled by this method. 

The Controller is simply a class that sends the requests to their right destination. It is not supposed to contain any logic i.e. it should not actually do something with the data from the request but passing it on. Everything else is handled by a Service, which we will discuss next

## Service
The servicelayer is an extra layer which is responsible for actually dealing with the request. It turns a request object (DTO: Data Transfer Object) into a domain object, or a model. 