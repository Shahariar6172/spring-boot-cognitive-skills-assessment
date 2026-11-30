GitHub Repo: https://github.com/Shahariar6172/spring-boot-cognitive-skills-assessment
 
# Spring Boot Cognitive Skills Assessment: Solutions
 
Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API
 
---
 
## Q1. Framework Basics (Main Class)
 
**Errors**
- Missing `@SpringBootApplication`, so component scan and auto-configuration do not run.
- Missing import for `SpringApplication`.
**Fix**
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
 
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```
 
---
 
## Q2. Annotation: Stereotypes
 
**Problem**
- `OrderService` uses `@Repository`, which is the wrong layer.
- `OrderRepository` has no stereotype, so Spring does not create a bean for it. Injection fails with `NoSuchBeanDefinitionException`.
**Fix**
```java
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;
    // ...
}
 
@Repository
public class OrderRepository { ... }
```
 
---
 
## Q3. Dependency Injection
 
**Error**
- `NullPointerException` at startup, wrapped in `BeanInstantiationException`. Field injection runs after the constructor, so `gateway` is `null` when `init()` is called.
**Fix 1: Constructor injection**
```java
@Service
public class PaymentService {
    private final PaymentGateway gateway;
 
    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```
 
**Fix 2: Lifecycle callback**
Keep `@Autowired` on the field and move `init()` into a `@PostConstruct` method.
 
---
 
## Q4. Dependency Injection: Ambiguity
 
**Exception**
- `NoUniqueBeanDefinitionException`: expected a single bean of type `Notifier`, but found two (`emailNotifier`, `smsNotifier`).
**Fix 1: Mark a default**
```java
@Primary
@Component
public class EmailNotifier implements Notifier { ... }
```
 
**Fix 2: Qualifier**
```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) { ... }
```
 
---
 
## Q5. IoC: Bean Configuration
 
**Violation**
- `new AppConfig().dataSource()` creates the object manually, so the container does not manage it. Each call makes a new, unmanaged `HikariDataSource` with no singleton scope and no lifecycle handling. IoC means the container supplies dependencies, not the class.
**Fix**
```java
@Service
public class ReportService {
    private final DataSource ds;
 
    public ReportService(DataSource ds) {
        this.ds = ds;
    }
 
    public void run() {
        // use ds
    }
}
```
 
---
 
## Q6. JPA: Entity Mapping
 
**Errors**
1. Missing semicolon after `private String email` (line 138).
2. Missing `@Id` on `id`. JPA fails with "No identifier specified for entity".
3. Missing `@GeneratedValue`, so there is no key generation strategy.
**Fix**
```java
@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
 
    private String name;
 
    @Column(name = "email")
    private String email;
 
    public Student() {}
    // getters and setters
}
```
 
---
 
## Q7. JPA: Repository
 
**Errors**
- `JpaRepository` is an interface, so it must be declared with `interface`, not `class ... extends`.
- `JpaRepository` needs two type parameters: the entity and the ID type.
- `findByNameAndAge` has two properties but only one parameter.
**Fix**
```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    List<Student> findByNameAndAge(String name, Integer age);
}
```
 
---
 
## Q8. JDBC
 
**Problem 1: Security**
SQL injection. Input such as `' OR '1'='1` changes the query. Use a parameter (`?`) instead.
 
**Problem 2: Resource management**
`Connection`, `Statement`, and `ResultSet` are never closed, which causes leaks.
 
**Fix**
```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setString(1, city);
        try (ResultSet rs = ps.executeQuery()) {
            List<String> names = new ArrayList<>();
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
            return names;
        }
    }
}
```
 
**Spring alternative**
```java
jdbcTemplate.queryForList("SELECT name FROM users WHERE city = ?", String.class, city);
```
 
---
 
## Q9. REST API: Controller
 
**Errors**
1. `@Controller` returns a view name, not JSON. Use `@RestController`.
2. `getUser(Long id)` has no `@PathVariable`, so `{id}` is not reliably bound.
3. `create(User user)` has no `@RequestBody`, so the JSON body is ignored.
**Fix**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    @Autowired
    private UserService userService;
 
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
 
    @PostMapping
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```
 
---
 
## Q10. REST API: HTTP Semantics and Error Handling
 
**Problems**
1. `findById(id).get()` throws `NoSuchElementException` when the product is missing, which returns HTTP 500. It should return 404.
2. `@PostMapping("/delete/{id}")` puts a verb in the URL and uses the wrong method. Use `DELETE /api/products/{id}`.
3. Delete returns 200 with a string body. A successful delete should return 204 No Content.
**Fix**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    @Autowired
    private ProductRepository repo;
 
    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return repo.findById(id)
                   .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));
    }
 
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
 
