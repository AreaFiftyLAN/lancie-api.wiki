The API is mostly based around the Model-View-Controller design pattern. Spring adds some layers of abstraction in between. This section will explain the main flow of information. The API has a RESTful design, which basically means all operations are done using standard GET, POST, PUT, PATCH and DELETE requests.

This page describes everything that's involved when a user registers for our website. When the user presses "Submit" on the registration form in the front-end, a request is sent to the API.

All accepted mappings have to be defined in a Controller. If there's a controller that registered a request, Spring forwards the request to that Controller. The controller that's responsible for our User registration is the UserRestController, located here: https://github.com/AreaFiftyLAN/lancie-api/blob/master/src/main/java/ch/wisv/areafiftylan/users/controller/UserRestController.java

Let's take a closer look
```java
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
```java
14    @RequestMapping(method = RequestMethod.POST)
15    public ResponseEntity<?> add(HttpServletRequest request, @Validated @RequestBody UserDTO input) {
          (...)
25    }
```
As you can see, line 14 contains another `@RequestMapping` annotation. In this case, no value is assigned, but as the class is mapped to "/users", this mapping inherits that. This means that a `POST` request to "/users" is handled by this Controller method.

Moving on to the method signature in line 15. The return object `ResponseEntity<?>` represents the JSON object we're returning to the frontend. The `?`means it can contain an object that will be converted to JSON. More on this later. This method is named `add`, but this doesn't really matter as the RequestMapping takes care of the calling. The method has 2 parameters. Spring allows for some binding of these parameters, somewhat similar to the `@Autowired` annotation. The first parameter is the "raw" http request, which we need later on to put the correct URL in the registration mail. 
The second parameter is a lot more common. It's annotated by `@Validated` and `@RequestBody`. `@Validated` means that the constraints present in the `UserDTO` class are enforced and thrown an exception when violated. `@RequestBody` means that the requestbody will be mapped on the `UserDTO` class. We will now go into more detail on this `UserDTO` class.

The [UserDTO](https://github.com/AreaFiftyLAN/lancie-api/blob/master/src/main/java/ch/wisv/areafiftylan/users/model/UserDTO.java) stands for Data Transfer Object. It's a Java representation of the incoming data. In our case, the front-end sends a JSON requestbody. All the fields in this JSON are also present in the DTO, allowing easy handling in our Java classes. 

```java
1 public class UserDTO {
2 
3     @NotEmpty
4     @Getter
5     private String username = "";
6 
7     @NotEmpty
8     @Getter
9     private String password = "";
10
11    @Getter
12    private Long orderId;
}
```

It's a very simple class containing 3 annotated fields. The `@Getter` annotation is a Lombok annotation, which will automatically generates a getter for this field. The two `@NotEmpty` annotations are constraints, meaning this field can not be empty. Because we have a `@Validated` annotation in our Controller, an empty field here will cause an exception. The `orderId` field is present here in case the User registers after creating an Order, so we can link the Order to the newly registered User. 

Back to our method
```java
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

The first line of our method (16) is a call to the UserService. We use Services for all our logic. The Controller is only responsible for Request handling and optional security/authorization (more on that later)