#Integration Tests for REST Controllers
To test the entire chain from making a HTTP Request to retrieving it from the database, you can write integration tests. The idea is described here: http://www.javabeat.net/spring-boot-testing/

It comes down to the following:

1. Create your class with these annotations:
```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = Application.class)
@WebIntegrationTest
public class RestControllerTest {

public static final ObjectMapper OBJECT_MAPPER = new ObjectMapper();

@Autowired
private UserRepository userRepository;

private RestTemplate restTemplate = new TestRestTemplate();
```

2. Build your RequestBody:
```java
Map<String, Object> requestBody = new HashMap<String, Object>();
requestBody.put("username", "testUser1");
requestBody.put("email", "testuser@mail.com");
requestBody.put("password", "testPassword");
```
3. Set the HttpHeaders. Don't forget authenitication! You can get the string from IntelliJ's REST Client (this one is for user: user and password: password
```java
HttpHeaders requestHeaders = new HttpHeaders();
requestHeaders.setContentType(MediaType.APPLICATION_JSON);
requestHeaders.add("Authorization", "Basic dXNlcjpwYXNzd29yZA==");
```

4. Make the request
```java
        //Creating http entity object with request body and headers
        HttpEntity<String> httpEntity =
                new HttpEntity<String>(OBJECT_MAPPER.writeValueAsString(requestBody), requestHeaders);

        //Invoking the API
        Map<String, Object> apiResponse =
                restTemplate.postForObject("http://localhost:8080/users", httpEntity, Map.class, Collections.EMPTY_MAP);
```

5. Test your response using common Unittest assertions!