# assignment_on_turnitin
# Spring Boot Code Review: Common Mistakes and Fixes
 
A reference of common Spring Boot / Spring Data / JDBC mistakes, why they fail, and how to fix them.
 
## Contents
 
1. [Application entry point](#1-application-entry-point)
2. [Stereotype annotations](#2-stereotype-annotations)
3. [Field injection in constructors](#3-field-injection-in-constructors)
4. [Ambiguous beans](#4-ambiguous-beans)
5. [IoC violation in configuration](#5-ioc-violation-in-configuration)
6. [JPA entity and repository](#6-jpa-entity-and-repository)
7. [Plain JDBC](#7-plain-jdbc)
8. [JdbcTemplate](#8-jdbctemplate)
9. [REST controller](#9-rest-controller)
10. [HTTP semantics and error handling](#10-http-semantics-and-error-handling)
---
 
## 1. Application entry point
 
**Problems**
 
- Missing `@SpringBootApplication`, which combines `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`.
- Missing imports for `SpringApplication` and `SpringBootApplication`.
- `args` is not passed into `SpringApplication.run`.
**Fix**
 
```java
package com.example.demo;
 
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
 
@SpringBootApplication
public class Main {
 
    public static void main(String[] args) {
        SpringApplication.run(Main.class, args);
    }
}
```
 
`@SpringBootApplication` adds all required annotations in one. You can still split configuration into multiple `@Configuration` classes if needed.
 
---
 
## 2. Stereotype annotations
 
**Problem:** `OrderRepository` has no stereotype annotation, so it is not registered as a bean. Injection fails with `UnsatisfiedDependencyException` or `NoSuchBeanDefinitionException`. `OrderService` is a service and should be annotated `@Service`.
 
**Fix**
 
```java
@Service
public class OrderService {
 
    private final OrderRepository orderRepository;
 
    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }
 
    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}
 
@Repository
public class OrderRepository {
 
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```
 
---
 
## 3. Field injection in constructors
 
**Problem:** Spring creates the object first and injects `@Autowired` fields afterwards. Using the field inside the constructor throws a `NullPointerException`.
 
**Fix 1: constructor injection**
 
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
 
**Fix 2: lifecycle callback**
 
```java
@Service
public class PaymentService {
 
    @Autowired
    private PaymentGateway gateway;
 
    @PostConstruct
    public void init() {
        gateway.init();
    }
}
```
 
Constructor injection is preferred: dependencies are explicit, final, and easy to test.
 
---
 
## 4. Ambiguous beans
 
**Problem:** `NoUniqueBeanDefinitionException`. Two beans of type `Notifier` exist (`emailNotifier`, `smsNotifier`) and Spring cannot decide which one to inject.
 
**Fix 1: `@Primary`**
 
```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```
 
**Fix 2: `@Qualifier`**
 
```java
public AlertService(@Qualifier("emailNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```
 
**Other options**
 
- Inject `List<Notifier>` (or `Map<String, Notifier>`) to receive all implementations.
- Name the constructor parameter after the bean (`emailNotifier`); this works as a fallback but is fragile.
---
 
## 5. IoC violation in configuration
 
**Problem:** Calling `new AppConfig().dataSource()` bypasses the container. You get a plain object, not the Spring singleton:
 
- A brand new `HikariDataSource` (connection pool) on every call.
- No CGLIB proxying, no lifecycle callbacks (init/destroy), no dependency injection.
**Fix:** let Spring inject the bean.
 
```java
@Service
public class ReportService {
 
    private final DataSource ds;
 
    public ReportService(final DataSource ds) {
        this.ds = ds;
    }
 
    public void run() {
        // use ds
    }
}
```
 
---
 
## 6. JPA entity and repository
 
### Entity
 
**Problems**
 
- Missing `@Id` (and `@GeneratedValue`) causes Hibernate's "No identifier specified for entity" error.
- Missing semicolon after `private String email`.
- No getters and setters, which are needed for data access and serialization.
- Missing no-arg constructor (must be `public` or `protected`).
- Add `@Table` if the table name differs from the entity name.
**Fix**
 
```java
@Entity
@Table(name = "students")
public class Student {
 
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
 
    private String name;
    private int age;
 
    @Column(name = "email")
    private String email;
 
    protected Student() {}   // required by JPA
 
    // getters & setters
}
```
 
### Repository
 
**Problems**
 
- A repository must be an **interface** that **extends** `JpaRepository`; it does not implement anything. Spring Data generates the implementation.
- A finder method must accept one parameter per property in its name. `findByNameAndAge` needs both `name` and `age`.
- The entity must actually have an `age` property.
**Fix**
 
```java
public interface StudentRepository extends JpaRepository<Student, Long> {
 
    List<Student> findByNameAndAge(String name, int age);
}
```
 
---
 
## 7. Plain JDBC
 
**Problems**
 
- Concatenating `city` into the query is vulnerable to **SQL injection**.
- Connection, statement and result set must always be closed.
**Fix:** use `PreparedStatement` and try-with-resources.
 
```java
private static final String SELECT_NAMES_QUERY =
        "SELECT name FROM users WHERE city = ?";
 
public List<String> getNames(String city) throws SQLException {
    List<String> names = new ArrayList<>();
 
    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(SELECT_NAMES_QUERY)) {
 
        ps.setString(1, city);   // bind first parameter
 
        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```
 
---
 
## 8. JdbcTemplate
 
**Notes**
 
- For a list of single-column values, use `queryForList(sql, String.class, args...)` or `query(...)` with `SingleColumnRowMapper`.
- For exactly one result, use `queryForObject`. For a count, use `SELECT COUNT(*) ...` with `queryForObject(..., Integer.class, ...)`.
- Always pass values as bind parameters (`?`), never concatenate.
- For named parameters, use `NamedParameterJdbcTemplate` with `MapSqlParameterSource`.
**Examples**
 
```java
// List of names
List<String> names = jdbcTemplate.query(
        "SELECT name FROM users WHERE city = ?",
        new SingleColumnRowMapper<>(String.class),
        city);
 
// Equivalent, shorter
List<String> names2 = jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?",
        String.class,
        city);
```
 
`queryForList(sql, Class<T>, args...)` returns a `List<T>` where each element is the single column of one row.
 
Docs: <https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html>
 
---
 
## 9. REST controller
 
**Problems**
 
- Using `@Controller` instead of `@RestController`: Spring treats the returned `User` as a view name, giving a `TemplateResolutionException` or a 404.
- `getUser()` lacks `@PathVariable`, so `id` is not bound from the URL and ends up `null` (hence the 404 for `/5`).
- `create()` lacks `@RequestBody`: a JSON payload is not deserialized into the object, so the `User` stays empty (Spring falls back to form binding).
- Return proper status codes (e.g. `201 Created` on creation).
**Fix**
 
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
 
    private final UserService userService;
 
    public UserController(UserService userService) {
        this.userService = userService;
    }
 
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
 
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```
 
---
 
## 10. HTTP semantics and error handling
 
- `GET` for a missing resource should return **404**.
- `DELETE` should return **204 No Content** on success and **404** if the resource does not exist.
```java
@GetMapping("/{id}")
public Product get(@PathVariable Long id) {
    return repo.findById(id)
            .orElseThrow(() -> new ResponseStatusException(
                    HttpStatus.NOT_FOUND, "Product not found"));
}
 
@DeleteMapping("/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    if (!repo.existsById(id)) {
        return ResponseEntity.notFound().build();
    }
    repo.deleteById(id);
    return ResponseEntity.noContent().build();
}
```
 
---
 
## Quick checklist
 
- [ ] `@SpringBootApplication` on the main class, `args` passed to `run`
- [ ] Every bean has a stereotype (`@Component`, `@Service`, `@Repository`, `@RestController`)
- [ ] Constructor injection; no use of injected fields inside constructors
- [ ] `@Primary` or `@Qualifier` where several beans share a type
- [ ] Never instantiate `@Configuration` classes with `new`; inject beans
- [ ] JPA entities have `@Id`, a no-arg constructor, getters/setters
- [ ] Repositories are interfaces extending `JpaRepository`
- [ ] JDBC uses `PreparedStatement` and try-with-resources
- [ ] Controllers use `@RestController`, `@PathVariable`, `@RequestBody`
- [ ] Correct HTTP status codes (200/201/204/404)
 
