# Amazon Mini: Spring Boot microservices on AWS ECS Fargate (ECR, CloudFormation, RDS PostgreSQL)

A tiny online shop built as **three small Java Spring Boot services**. Users register and log in (they get a **JWT**), anyone can browse **10 pre-loaded products**, and a logged-in user can fill **their own cart**. Everything runs as containers on **Amazon ECS (Fargate)**, the images live in **ECR**, the data lives in **RDS PostgreSQL**, and **CloudFormation** builds the whole thing inside **your own VPC** (2 public subnets, 2 private subnets).

```
                              Internet
                                 |
                                 v
        +------------------------+------------------ VPC 10.0.0.0/16 -------------------------+
        |  PUBLIC subnets 10.0.0.0/24 and 10.0.1.0/24 (route: 0.0.0.0/0 -> Internet Gateway)   |
        |      Application Load Balancer  (port 80)          NAT gateway                       |
        |        /api/auth/*      -> auth service  :8081           ^                           |
        |        /api/products/*  -> product service :8082         | outgoing only             |
        |        /api/cart/*      -> cart service  :8083           | (pull images, AWS APIs)   |
        |                                                          |                           |
        |  PRIVATE subnets 10.0.10.0/24 and 10.0.11.0/24 (route: 0.0.0.0/0 -> NAT gateway)     |
        |      +----------------+   +------------------+   +----------------+                 |
        |      | auth service   |   | product service  |<--| cart service   |                 |
        |      | (ECS Fargate)  |   | (ECS Fargate)    |   | (ECS Fargate)  |                 |
        |      +-------+--------+   +--------+---------+   +--------+-------+                 |
        |              |   product.amazonmini.local (private DNS)   |                          |
        |              +------------------+-+-----------------------+                          |
        |                                 v                                                    |
        |                     RDS PostgreSQL (port 5432, no public address)                    |
        |                     schemas: auth | catalog | cart                                   |
        +--------------------------------------------------------------------------------------+
              Secrets Manager: JWT_SECRET, database password        ECR: the three images
```

| Service | Port | Does what | Needs a token? |
|---|---|---|---|
| **auth-service** | 8081 | `POST /api/auth/register`, `POST /api/auth/login` (returns the JWT), `GET /api/auth/me` | only `/me` |
| **product-service** | 8082 | `GET /api/products` (optional `?category=Books`), `GET /api/products/{id}` | no |
| **cart-service** | 8083 | `GET /api/cart`, `POST /api/cart/items`, `PUT /api/cart/items/{productId}`, `DELETE /api/cart/items/{productId}`, `DELETE /api/cart` | **yes** |

| Piece | What it does |
|---|---|
| **Custom VPC, 2 public + 2 private subnets** | Only the load balancer and the NAT gateway sit in the public subnets. The containers and the database sit in the private subnets and have **no public IP**. |
| **Internet gateway / NAT gateway** | The internet gateway is the VPC's door to the internet. The NAT gateway lets the private containers make **outgoing** calls (pulling their images from ECR). Nothing can start a connection **in** through it. |
| **Application Load Balancer** | The single public address. It looks at the URL path and forwards to the right service. |
| **ECS Fargate** | Runs your containers without you managing any servers. One ECS "service" per microservice keeps the wanted number of copies (tasks) running and replaces broken ones. |
| **ECR** | Private store for the three Docker images. |
| **RDS PostgreSQL** | One managed database server in the private subnets. Each service owns **its own schema** (`auth`, `catalog`, `cart`) and only sees its own tables. |
| **Secrets Manager** | CloudFormation generates the JWT signing key and the database password. ECS injects them into the containers as environment variables when they start. They are never in git, in the images or in the templates. |
| **Cloud Map (private DNS)** | Gives the product service the private name `product.amazonmini.local`, so the cart service can call it from inside the VPC. |
| **Flyway** | Each service creates its own tables when it starts. The product service's second migration inserts the **10 starter products**. |

> **Cost warning.** The NAT gateway, the load balancer, the RDS database and the three Fargate tasks are billed **every hour**, even when nobody uses the shop. Expect very roughly **100 to 150 US dollars a month** if you leave it running (a rough estimate: prices differ by region, so check current pricing). **Delete both stacks when you are done experimenting** (section 11).

> **What was tested while writing this guide.**
> - **Tested:**
>   - The SQL migrations run on a real PostgreSQL, one schema per service as Flyway does it. The catalog ends up with exactly 10 products.
>   - Both CloudFormation templates pass `cfn-lint`.
>   - `deploy.sh` was run against stand-ins for `aws` and `docker` and builds the right commands.
>   - `smoke-test.sh` was run against a stand-in server that follows the API in the table above.
> - **Checked, but not compiled:** the Java code. My environment could not download libraries from Maven Central, so **I could not run `mvn package`, start any service or build the Docker images**. `javac` found no syntax errors, and every call between the guide's own classes resolves. Library details (class names, method signatures) are written from my knowledge of Spring Boot 3.5, jjwt 0.12 and Flyway. If the first `mvn package` stops with an error, it will name the file and line; it is most likely a small typo or version detail, so paste it to me and I will fix it.
> - **Not tested at all:** anything on AWS (no account was available), including ECS, the load balancer and the RDS connection. These parts follow AWS's documentation as I know it. Console wording changes, so verify against current docs if something does not match.
>
> **Version note.** The guide uses **Spring Boot 3.5.16**, the last release of the 3.5 line. Open-source support for 3.5 ended on 30 June 2026 and Spring Boot 4.x is the current line, but 4.x reorganised its starters and auto-configuration, so I kept to the version whose APIs I know well. Treat the move to 4.x as a separate upgrade (see "What to add next").

**Contents:** 1 Before you start · 2 Project structure · 3 How the pieces fit · 4 Auth service · 5 Product service · 6 Cart service · 7 Run it on your laptop · 8 Docker images · 9 The CloudFormation templates · 10 Deploy · 11 Test, operate and delete · 12 Troubleshooting · 13 What to add next

---

## 1. Before you start

| Need | Notes |
|---|---|
| **Java 21 JDK** and **Maven 3.9+** | `java -version` and `mvn -v`. |
| **Docker** | Runs the local database and builds the images. |
| **AWS CLI v2** | Run `aws configure` (or `aws sso login`). Your AWS user must be allowed to create VPCs, IAM roles, ECR repositories, RDS databases, Secrets Manager secrets, load balancers and ECS services. An administrator user is simplest for learning. |
| An AWS account | Everything in section 9 onwards costs money while it runs. |

Pick a region and keep using it. Mumbai is shown here:

```bash
export AWS_REGION=ap-south-1
```

---

## 2. Project structure

Create a folder `amazon-mini/` (a single git repository) with this layout. Each service is a separate Maven project with its own database schema and its own image.

```
amazon-mini/
├── .gitignore
├── auth-service/
│   ├── pom.xml
│   ├── Dockerfile
│   ├── .dockerignore
│   └── src/main/
│       ├── java/com/amazonmini/auth/
│       │   ├── AuthServiceApplication.java
│       │   ├── AuthController.java
│       │   ├── JwtService.java
│       │   ├── User.java
│       │   ├── UserRepository.java
│       │   ├── Dtos.java
│       │   └── ApiExceptionHandler.java
│       └── resources/
│           ├── application.yml
│           ├── application-local.yml
│           └── db/migration/V1__create_users.sql
├── product-service/
│   ├── pom.xml, Dockerfile, .dockerignore
│   └── src/main/
│       ├── java/com/amazonmini/product/
│       │   ├── ProductServiceApplication.java, Product.java, ProductRepository.java
│       │   ├── ProductController.java, ApiExceptionHandler.java
│       └── resources/
│           ├── application.yml, application-local.yml
│           └── db/migration/V1__create_products.sql, V2__seed_products.sql
├── cart-service/
│   ├── pom.xml, Dockerfile, .dockerignore
│   └── src/main/
│       ├── java/com/amazonmini/cart/
│       │   ├── CartServiceApplication.java, CartController.java, CartService.java
│       │   ├── CartItem.java, CartItemRepository.java, Dtos.java
│       │   ├── ProductClient.java, JwtVerifier.java, JwtAuthFilter.java
│       │   └── ApiExceptionHandler.java
│       └── resources/
│           ├── application.yml, application-local.yml
│           └── db/migration/V1__create_cart_items.sql
├── deploy/
│   ├── ecr.yaml
│   ├── amazon-mini.yaml
│   └── deploy.sh
└── scripts/
    └── smoke-test.sh
```

`.gitignore`:

```text
target/
.idea/
.vscode/
*.iml
.DS_Store
```

---

## 3. How the pieces fit

**Login and the token.** `POST /api/auth/login` checks the password (stored as a BCrypt hash) and returns a **JWT**: a small signed text that says "this is user 7, role USER, valid for 60 minutes". The client sends it on every later request as `Authorization: Bearer <token>`. The **cart service never calls the auth service**: it checks the token's signature itself, using the same secret (`JWT_SECRET`). A forged or expired token is rejected with `401`, and the user id used for the cart always comes from the verified token, never from the request body, so nobody can read someone else's cart.

**One database server, three schemas.** All three services connect to the same RDS server (cheaper than three), but each uses its **own schema**: `auth.users`, `catalog.products`, `cart.cart_items`. A service sets `default_schema` to its own and Flyway creates the schema and the tables. The services never read each other's tables: the cart service asks the product service over HTTP for a product's name, price and stock. (Using one shared database user is a simplification; section 13 mentions separate users.)

**Flyway and the 10 products.** `db/migration/V1__...sql` files create tables, `V2__seed_products.sql` inserts the 10 products. Flyway remembers which files it has run, so each runs **once**, when the database is new, and restarts never duplicate the products.

**Why a price copy in the cart.** The cart stores the product's name and price **at the moment it was added**. It is simple and fast, but a price change later does not update carts that already hold the product. Adding the item again refreshes the copy.

**Service to service.** The cart service calls `http://product.amazonmini.local:8082/api/products/{id}` (a private DNS name that only exists inside the VPC). Locally it calls `http://localhost:8082`.

**Errors** always look like `{"error": "..."}`.

---

## 4. Auth service

**`auth-service/pom.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.16</version>
    <relativePath/>
  </parent>

  <groupId>com.amazonmini</groupId>
  <artifactId>auth-service</artifactId>
  <version>1.0.0</version>
  <name>auth-service</name>

  <properties>
    <java.version>21</java.version>
    <jjwt.version>0.12.6</jjwt.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-core</artifactId>
    </dependency>
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-database-postgresql</artifactId>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-api</artifactId>
      <version>${jjwt.version}</version>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-impl</artifactId>
      <version>${jjwt.version}</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-jackson</artifactId>
      <version>${jjwt.version}</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.springframework.security</groupId>
      <artifactId>spring-security-crypto</artifactId>
    </dependency>
  </dependencies>

  <build>
    <finalName>app</finalName>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

**`auth-service/src/main/resources/application.yml`**

```yaml
server:
  port: 8081

spring:
  application:
    name: auth-service
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME:amazonmini}?sslmode=${DB_SSLMODE:require}
    username: ${DB_USER:amazonmini}
    password: ${DB_PASSWORD}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: none            # Flyway owns the tables
    properties:
      hibernate:
        default_schema: auth    # this service only sees its own schema
  flyway:
    schemas: auth               # Flyway creates the schema and its tables

management:
  endpoints:
    web:
      exposure:
        include: health

app:
  jwt:
    secret: ${JWT_SECRET}       # no default on purpose: the service refuses to start without it
    minutes: ${JWT_MINUTES:60}
```

**`auth-service/src/main/resources/application-local.yml`**

```yaml
# Used only on your laptop: SPRING_PROFILES_ACTIVE=local
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/amazonmini
    username: amazonmini
    password: amazonmini

app:
  jwt:
    secret: local-dev-secret-local-dev-secret-0123456789
```

**`auth-service/src/main/resources/db/migration/V1__create_users.sql`**

```sql
CREATE TABLE users (
    id            BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    username      VARCHAR(50)  NOT NULL UNIQUE,
    password_hash VARCHAR(100) NOT NULL,
    role          VARCHAR(20)  NOT NULL DEFAULT 'USER',
    created_at    TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**`auth-service/src/main/java/com/amazonmini/auth/AuthServiceApplication.java`**

```java
package com.amazonmini.auth;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@SpringBootApplication
public class AuthServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(AuthServiceApplication.class, args);
    }

    // Passwords are stored as BCrypt hashes, never as plain text.
    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

**`auth-service/src/main/java/com/amazonmini/auth/User.java`**

```java
package com.amazonmini.auth;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String username;

    private String passwordHash;

    private String role;

    protected User() {
        // required by JPA
    }

    public User(String username, String passwordHash, String role) {
        this.username = username;
        this.passwordHash = passwordHash;
        this.role = role;
    }

    public Long getId() {
        return id;
    }

    public String getUsername() {
        return username;
    }

    public String getPasswordHash() {
        return passwordHash;
    }

    public String getRole() {
        return role;
    }
}
```

**`auth-service/src/main/java/com/amazonmini/auth/UserRepository.java`**

```java
package com.amazonmini.auth;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByUsername(String username);

    boolean existsByUsername(String username);
}
```

**`auth-service/src/main/java/com/amazonmini/auth/Dtos.java`**

```java
package com.amazonmini.auth;

import com.fasterxml.jackson.annotation.JsonProperty;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

public final class Dtos {

    private Dtos() {
    }

    public record RegisterRequest(
            @NotBlank @Size(min = 3, max = 30) @Pattern(regexp = "^[A-Za-z0-9_.-]+$", message = "may only contain letters, digits, _ . -") String username,
            @NotBlank @Size(min = 8, max = 64) String password) {
    }

    public record LoginRequest(@NotBlank String username, @NotBlank String password) {
    }

    public record UserResponse(Long id, String username, String role) {
    }

    public record TokenResponse(
            @JsonProperty("access_token") String accessToken,
            @JsonProperty("token_type") String tokenType,
            @JsonProperty("expires_in") long expiresIn) {
    }
}
```

**`auth-service/src/main/java/com/amazonmini/auth/JwtService.java`**

```java
package com.amazonmini.auth;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.util.Date;
import javax.crypto.SecretKey;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

/** Creates and checks the JWTs. The cart service has a twin of the "parse" half. */
@Service
public class JwtService {

    static final String ISSUER = "amazon-mini-auth";

    private final SecretKey key;
    private final long expiresInSeconds;

    public JwtService(@Value("${app.jwt.secret}") String secret, @Value("${app.jwt.minutes}") long minutes) {
        byte[] bytes = secret.getBytes(StandardCharsets.UTF_8);
        if (bytes.length < 32) {
            throw new IllegalStateException("JWT_SECRET must be at least 32 characters long");
        }
        this.key = Keys.hmacShaKeyFor(bytes);
        this.expiresInSeconds = minutes * 60;
    }

    public String createToken(User user) {
        Instant now = Instant.now();
        return Jwts.builder()
                .issuer(ISSUER)
                .subject(String.valueOf(user.getId()))
                .claim("username", user.getUsername())
                .claim("role", user.getRole())
                .issuedAt(Date.from(now))
                .expiration(Date.from(now.plusSeconds(expiresInSeconds)))
                .signWith(key, Jwts.SIG.HS256)
                .compact();
    }

    /** Throws io.jsonwebtoken.JwtException if the token is forged, expired or malformed. */
    public Claims parse(String token) {
        return Jwts.parser()
                .verifyWith(key)
                .requireIssuer(ISSUER)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    public long getExpiresInSeconds() {
        return expiresInSeconds;
    }
}
```

**`auth-service/src/main/java/com/amazonmini/auth/AuthController.java`**

```java
package com.amazonmini.auth;

import com.amazonmini.auth.Dtos.LoginRequest;
import com.amazonmini.auth.Dtos.RegisterRequest;
import com.amazonmini.auth.Dtos.TokenResponse;
import com.amazonmini.auth.Dtos.UserResponse;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final UserRepository users;
    private final PasswordEncoder encoder;
    private final JwtService jwt;

    public AuthController(UserRepository users, PasswordEncoder encoder, JwtService jwt) {
        this.users = users;
        this.encoder = encoder;
        this.jwt = jwt;
    }

    @PostMapping("/register")
    @ResponseStatus(HttpStatus.CREATED)
    public UserResponse register(@Valid @RequestBody RegisterRequest request) {
        if (users.existsByUsername(request.username())) {
            throw new ResponseStatusException(HttpStatus.CONFLICT, "Username already taken");
        }
        User saved = users.save(new User(request.username(), encoder.encode(request.password()), "USER"));
        return new UserResponse(saved.getId(), saved.getUsername(), saved.getRole());
    }

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest request) {
        // The same message for "no such user" and "wrong password", so nobody can probe for usernames.
        User user = users.findByUsername(request.username())
                .filter(u -> encoder.matches(request.password(), u.getPasswordHash()))
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid username or password"));
        return new TokenResponse(jwt.createToken(user), "Bearer", jwt.getExpiresInSeconds());
    }

    @GetMapping("/me")
    public UserResponse me(@RequestHeader(value = "Authorization", required = false) String authorization) {
        Claims claims = readClaims(authorization);
        User user = users.findById(Long.parseLong(claims.getSubject()))
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "User no longer exists"));
        return new UserResponse(user.getId(), user.getUsername(), user.getRole());
    }

    private Claims readClaims(String authorization) {
        if (authorization == null || !authorization.startsWith("Bearer ")) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Missing bearer token");
        }
        try {
            return jwt.parse(authorization.substring("Bearer ".length()).trim());
        } catch (JwtException | IllegalArgumentException e) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid or expired token");
        }
    }
}
```

**`auth-service/src/main/java/com/amazonmini/auth/ApiExceptionHandler.java`**

```java
package com.amazonmini.auth;

import java.util.Map;
import java.util.stream.Collectors;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.server.ResponseStatusException;

/** Every error leaves the service as {"error": "..."}. */
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(ResponseStatusException.class)
    ResponseEntity<Map<String, String>> status(ResponseStatusException e) {
        String reason = e.getReason() == null ? "Error" : e.getReason();
        return ResponseEntity.status(e.getStatusCode()).body(Map.of("error", reason));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<Map<String, String>> invalid(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + " " + f.getDefaultMessage())
                .collect(Collectors.joining("; "));
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Map.of("error", message));
    }

    @ExceptionHandler(HttpMessageNotReadableException.class)
    ResponseEntity<Map<String, String>> unreadable(HttpMessageNotReadableException e) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Map.of("error", "Malformed JSON body"));
    }

    // Two people registering the same username at the same instant: the database unique rule wins.
    @ExceptionHandler(DataIntegrityViolationException.class)
    ResponseEntity<Map<String, String>> conflict(DataIntegrityViolationException e) {
        return ResponseEntity.status(HttpStatus.CONFLICT).body(Map.of("error", "Username already taken"));
    }
}
```

**What to notice**

- `pom.xml` : `spring-boot-starter-web` (the REST server), `data-jpa` (talk to the database), `validation` (check request bodies), `actuator` (the `/actuator/health` page the load balancer uses), `flyway` (create the tables), `jjwt` (make and check JWTs) and `spring-security-crypto` (**only** the BCrypt password hasher, not the whole login framework). `<finalName>app</finalName>` makes the jar `target/app.jar`, which the Dockerfile uses.
- `application.yml` : the database address, user and password come from **environment variables** (`DB_HOST`, `DB_PASSWORD`, ...). `JWT_SECRET` has **no default**: if it is missing, the service refuses to start instead of silently using a weak key. `ddl-auto: none` because Flyway, not Hibernate, owns the tables. `sslmode=require` makes the connection to RDS encrypted.
- `application-local.yml` : only loaded with `SPRING_PROFILES_ACTIVE=local`; it points at the Postgres on your laptop and gives a throwaway dev secret.
- `JwtService` : `createToken` signs the token (HS256) with the secret; `parse` checks the signature, the expiry and the issuer. The secret must be at least 32 characters.
- `AuthController.login` : returns the same `401` message for "no such user" and "wrong password", so nobody can use the login to find out which usernames exist.

---

## 5. Product service

**`product-service/pom.xml`** : the same as the auth service's, without the three `jjwt` dependencies and without `spring-security-crypto` (this service has no tokens and no passwords)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.16</version>
    <relativePath/>
  </parent>

  <groupId>com.amazonmini</groupId>
  <artifactId>product-service</artifactId>
  <version>1.0.0</version>
  <name>product-service</name>

  <properties>
    <java.version>21</java.version>
    <jjwt.version>0.12.6</jjwt.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-core</artifactId>
    </dependency>
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-database-postgresql</artifactId>
    </dependency>
  </dependencies>

  <build>
    <finalName>app</finalName>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

**`product-service/src/main/resources/application.yml`**

```yaml
server:
  port: 8082

spring:
  application:
    name: product-service
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME:amazonmini}?sslmode=${DB_SSLMODE:require}
    username: ${DB_USER:amazonmini}
    password: ${DB_PASSWORD}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: none            # Flyway owns the tables
    properties:
      hibernate:
        default_schema: catalog # this service only sees its own schema
  flyway:
    schemas: catalog            # Flyway creates the schema, the table and the 10 products

management:
  endpoints:
    web:
      exposure:
        include: health
```

**`product-service/src/main/resources/application-local.yml`**

```yaml
# Used only on your laptop: SPRING_PROFILES_ACTIVE=local
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/amazonmini
    username: amazonmini
    password: amazonmini
```

**`product-service/src/main/resources/db/migration/V1__create_products.sql`**

```sql
CREATE TABLE products (
    id          BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name        VARCHAR(120)  NOT NULL,
    description VARCHAR(500)  NOT NULL,
    price       NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    category    VARCHAR(40)   NOT NULL,
    stock       INTEGER       NOT NULL DEFAULT 0 CHECK (stock >= 0)
);

CREATE INDEX idx_products_category ON products (category);
```

**`product-service/src/main/resources/db/migration/V2__seed_products.sql`** : the 10 pre-loaded products

```sql
-- The 10 starter products. Flyway runs this file exactly once, when the database is new.
INSERT INTO products (name, description, price, category, stock) VALUES
('Wireless Headphones',            'Over-ear Bluetooth headphones with 30 hours of battery life.',        89.99, 'Electronics', 60),
('Mechanical Keyboard',            'Compact 75 percent keyboard with tactile switches and USB-C.',          74.50, 'Electronics', 45),
('20000 mAh Power Bank',           'Fast-charging power bank with two USB-C ports and one USB-A port.',     29.99, 'Electronics', 120),
('Stainless Steel Water Bottle',   'Insulated 1 litre bottle. Keeps drinks cold for 24 hours.',             18.00, 'Home',        200),
('Ceramic Coffee Mug Set',         'Set of four 350 ml mugs, dishwasher and microwave safe.',               24.50, 'Home',        80),
('LED Desk Lamp',                  'Dimmable desk lamp with three colour temperatures and a USB port.',     32.75, 'Home',        70),
('Learning Java: A Beginner Guide','Paperback introduction to Java with exercises in every chapter.',       27.00, 'Books',       90),
('Cloud Computing Handbook',       'Paperback guide to servers, networks, storage and deployments.',        34.90, 'Books',       55),
('Running Shoes',                  'Lightweight road running shoes with a cushioned sole.',                 64.99, 'Sports',      100),
('Yoga Mat 6 mm',                  'Non-slip 6 mm mat with a carrying strap.',                              21.25, 'Sports',      150);
```

**`product-service/src/main/java/com/amazonmini/product/ProductServiceApplication.java`**

```java
package com.amazonmini.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(ProductServiceApplication.class, args);
    }
}
```

**`product-service/src/main/java/com/amazonmini/product/Product.java`**

```java
package com.amazonmini.product;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import java.math.BigDecimal;

@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String description;

    private BigDecimal price;

    private String category;

    private Integer stock;

    protected Product() {
        // required by JPA
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDescription() {
        return description;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public String getCategory() {
        return category;
    }

    public Integer getStock() {
        return stock;
    }
}
```

**`product-service/src/main/java/com/amazonmini/product/ProductRepository.java`**

```java
package com.amazonmini.product;

import java.util.List;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository extends JpaRepository<Product, Long> {

    List<Product> findByCategoryIgnoreCaseOrderByIdAsc(String category);
}
```

**`product-service/src/main/java/com/amazonmini/product/ProductController.java`**

```java
package com.amazonmini.product;

import java.util.List;
import org.springframework.data.domain.Sort;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository products;

    public ProductController(ProductRepository products) {
        this.products = products;
    }

    /** GET /api/products or GET /api/products?category=Books */
    @GetMapping
    public List<Product> list(@RequestParam(required = false) String category) {
        if (category == null || category.isBlank()) {
            return products.findAll(Sort.by("id"));
        }
        return products.findByCategoryIgnoreCaseOrderByIdAsc(category.trim());
    }

    @GetMapping("/{id}")
    public Product get(@PathVariable Long id) {
        return products.findById(id)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));
    }
}
```

**`product-service/src/main/java/com/amazonmini/product/ApiExceptionHandler.java`**

```java
package com.amazonmini.product;

import java.util.Map;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.server.ResponseStatusException;

/** Every error leaves the service as {"error": "..."}. */
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(ResponseStatusException.class)
    ResponseEntity<Map<String, String>> status(ResponseStatusException e) {
        String reason = e.getReason() == null ? "Error" : e.getReason();
        return ResponseEntity.status(e.getStatusCode()).body(Map.of("error", reason));
    }

    // /api/products/abc
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    ResponseEntity<Map<String, String>> badId(MethodArgumentTypeMismatchException e) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Map.of("error", "Invalid " + e.getName()));
    }
}
```

**What to notice**

- `V2__seed_products.sql` is the pre-loaded catalog: 10 products in 4 categories (Electronics, Home, Books, Sports). To change the starter data later, **add a new file** (`V3__...sql`); never edit a migration that has already run.
- There is no login on the product service: anyone can browse. Adding, editing and deleting products (the admin page you want later) will be new endpoints that check the `role` claim in the JWT (section 13).

---

## 6. Cart service

**`cart-service/pom.xml`** : the same as the auth service's, without `spring-security-crypto` (the cart service checks tokens but never hashes passwords)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.16</version>
    <relativePath/>
  </parent>

  <groupId>com.amazonmini</groupId>
  <artifactId>cart-service</artifactId>
  <version>1.0.0</version>
  <name>cart-service</name>

  <properties>
    <java.version>21</java.version>
    <jjwt.version>0.12.6</jjwt.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-core</artifactId>
    </dependency>
    <dependency>
      <groupId>org.flywaydb</groupId>
      <artifactId>flyway-database-postgresql</artifactId>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-api</artifactId>
      <version>${jjwt.version}</version>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-impl</artifactId>
      <version>${jjwt.version}</version>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>io.jsonwebtoken</groupId>
      <artifactId>jjwt-jackson</artifactId>
      <version>${jjwt.version}</version>
      <scope>runtime</scope>
    </dependency>
  </dependencies>

  <build>
    <finalName>app</finalName>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

**`cart-service/src/main/resources/application.yml`**

```yaml
server:
  port: 8083

spring:
  application:
    name: cart-service
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME:amazonmini}?sslmode=${DB_SSLMODE:require}
    username: ${DB_USER:amazonmini}
    password: ${DB_PASSWORD}
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: none            # Flyway owns the tables
    properties:
      hibernate:
        default_schema: cart    # this service only sees its own schema
  flyway:
    schemas: cart               # Flyway creates the schema and its tables
  http:
    client:
      connect-timeout: 2s       # calls to the product service
      read-timeout: 3s

management:
  endpoints:
    web:
      exposure:
        include: health

app:
  jwt:
    secret: ${JWT_SECRET}       # must be the same value the auth service uses
  product-service-url: ${PRODUCT_SERVICE_URL:http://localhost:8082}
```

**`cart-service/src/main/resources/application-local.yml`**

```yaml
# Used only on your laptop: SPRING_PROFILES_ACTIVE=local
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/amazonmini
    username: amazonmini
    password: amazonmini

app:
  jwt:
    secret: local-dev-secret-local-dev-secret-0123456789
```

**`cart-service/src/main/resources/db/migration/V1__create_cart_items.sql`**

```sql
CREATE TABLE cart_items (
    id           BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id      BIGINT        NOT NULL,
    product_id   BIGINT        NOT NULL,
    product_name VARCHAR(120)  NOT NULL,
    unit_price   NUMERIC(10,2) NOT NULL,
    quantity     INTEGER       NOT NULL CHECK (quantity > 0),
    UNIQUE (user_id, product_id)
);
```

**`cart-service/src/main/java/com/amazonmini/cart/CartServiceApplication.java`**

```java
package com.amazonmini.cart;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CartServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(CartServiceApplication.class, args);
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/CartItem.java`**

```java
package com.amazonmini.cart;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import java.math.BigDecimal;

@Entity
@Table(name = "cart_items")
public class CartItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long userId;

    private Long productId;

    // A copy of the product's name and price at the moment it was added to the cart.
    private String productName;

    private BigDecimal unitPrice;

    private Integer quantity;

    protected CartItem() {
        // required by JPA
    }

    public CartItem(Long userId, Long productId, String productName, BigDecimal unitPrice, Integer quantity) {
        this.userId = userId;
        this.productId = productId;
        this.productName = productName;
        this.unitPrice = unitPrice;
        this.quantity = quantity;
    }

    public Long getId() {
        return id;
    }

    public Long getUserId() {
        return userId;
    }

    public Long getProductId() {
        return productId;
    }

    public String getProductName() {
        return productName;
    }

    public BigDecimal getUnitPrice() {
        return unitPrice;
    }

    public Integer getQuantity() {
        return quantity;
    }

    public void setProductName(String productName) {
        this.productName = productName;
    }

    public void setUnitPrice(BigDecimal unitPrice) {
        this.unitPrice = unitPrice;
    }

    public void setQuantity(Integer quantity) {
        this.quantity = quantity;
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/CartItemRepository.java`**

```java
package com.amazonmini.cart;

import java.util.List;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;

public interface CartItemRepository extends JpaRepository<CartItem, Long> {

    List<CartItem> findByUserIdOrderByIdAsc(Long userId);

    Optional<CartItem> findByUserIdAndProductId(Long userId, Long productId);

    long deleteByUserIdAndProductId(Long userId, Long productId);

    void deleteByUserId(Long userId);
}
```

**`cart-service/src/main/java/com/amazonmini/cart/Dtos.java`**

```java
package com.amazonmini.cart;

import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import java.math.BigDecimal;
import java.util.List;

public final class Dtos {

    private Dtos() {
    }

    public record AddItemRequest(
            @NotNull Long productId,
            @NotNull @Min(1) @Max(99) Integer quantity) {
    }

    public record QuantityRequest(@NotNull @Min(1) @Max(99) Integer quantity) {
    }

    public record CartLine(Long productId, String name, BigDecimal unitPrice, int quantity, BigDecimal lineTotal) {
    }

    public record CartResponse(List<CartLine> items, int itemCount, BigDecimal total) {
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/ProductClient.java`** : the only place the cart service talks to another service

```java
package com.amazonmini.cart;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import java.math.BigDecimal;
import java.util.Optional;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.RestClientException;
import org.springframework.web.server.ResponseStatusException;

/** Asks the product service about a product. This is the only place the cart service talks to another service. */
@Component
public class ProductClient {

    @JsonIgnoreProperties(ignoreUnknown = true)
    public record ProductInfo(Long id, String name, BigDecimal price, Integer stock) {
    }

    private final RestClient client;

    public ProductClient(@Value("${app.product-service-url}") String baseUrl, RestClient.Builder builder) {
        this.client = builder.baseUrl(baseUrl).build();
    }

    public Optional<ProductInfo> find(Long productId) {
        try {
            return Optional.ofNullable(
                    client.get().uri("/api/products/{id}", productId).retrieve().body(ProductInfo.class));
        } catch (HttpClientErrorException.NotFound e) {
            return Optional.empty();
        } catch (RestClientException e) {
            throw new ResponseStatusException(HttpStatus.BAD_GATEWAY, "Product service is not available");
        }
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/JwtVerifier.java`**

```java
package com.amazonmini.cart;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import java.nio.charset.StandardCharsets;
import javax.crypto.SecretKey;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

/** Checks a token made by the auth service. It can verify tokens but has no code to create them. */
@Component
public class JwtVerifier {

    private static final String ISSUER = "amazon-mini-auth";

    private final SecretKey key;

    public JwtVerifier(@Value("${app.jwt.secret}") String secret) {
        byte[] bytes = secret.getBytes(StandardCharsets.UTF_8);
        if (bytes.length < 32) {
            throw new IllegalStateException("JWT_SECRET must be at least 32 characters long");
        }
        this.key = Keys.hmacShaKeyFor(bytes);
    }

    /** Throws io.jsonwebtoken.JwtException if the token is forged, expired or malformed. */
    public Claims parse(String token) {
        return Jwts.parser()
                .verifyWith(key)
                .requireIssuer(ISSUER)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/JwtAuthFilter.java`**

```java
package com.amazonmini.cart;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

/**
 * Guards everything under /api/cart. A valid token puts the user's id on the request
 * (as the "userId" attribute); anything else gets a 401 before the controller runs.
 */
@Component
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtVerifier verifier;

    public JwtAuthFilter(JwtVerifier verifier) {
        this.verifier = verifier;
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return !request.getRequestURI().startsWith("/api/cart");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String header = request.getHeader("Authorization");
        if (header == null || !header.startsWith("Bearer ")) {
            reject(response, "Missing bearer token");
            return;
        }
        try {
            Claims claims = verifier.parse(header.substring("Bearer ".length()).trim());
            request.setAttribute("userId", Long.parseLong(claims.getSubject()));
        } catch (JwtException | IllegalArgumentException e) {
            reject(response, "Invalid or expired token");
            return;
        }
        chain.doFilter(request, response);
    }

    private void reject(HttpServletResponse response, String message) throws IOException {
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.setContentType("application/json");
        response.getWriter().write("{\"error\":\"" + message + "\"}");
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/CartService.java`**

```java
package com.amazonmini.cart;

import com.amazonmini.cart.Dtos.CartLine;
import com.amazonmini.cart.Dtos.CartResponse;
import com.amazonmini.cart.ProductClient.ProductInfo;
import java.math.BigDecimal;
import java.util.List;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;

@Service
public class CartService {

    private final CartItemRepository items;
    private final ProductClient products;

    public CartService(CartItemRepository items, ProductClient products) {
        this.items = items;
        this.products = products;
    }

    @Transactional(readOnly = true)
    public CartResponse getCart(Long userId) {
        return toResponse(items.findByUserIdOrderByIdAsc(userId));
    }

    @Transactional
    public CartResponse addItem(Long userId, Long productId, int quantity) {
        ProductInfo product = products.find(productId)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));
        CartItem item = items.findByUserIdAndProductId(userId, productId).orElse(null);
        int newQuantity = (item == null ? 0 : item.getQuantity()) + quantity;
        checkStock(product, newQuantity);
        if (item == null) {
            item = new CartItem(userId, productId, product.name(), product.price(), newQuantity);
        } else {
            item.setProductName(product.name());
            item.setUnitPrice(product.price());
            item.setQuantity(newQuantity);
        }
        items.save(item);
        return getCart(userId);
    }

    @Transactional
    public CartResponse setQuantity(Long userId, Long productId, int quantity) {
        CartItem item = items.findByUserIdAndProductId(userId, productId)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Item is not in your cart"));
        ProductInfo product = products.find(productId)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found"));
        checkStock(product, quantity);
        item.setQuantity(quantity);
        items.save(item);
        return getCart(userId);
    }

    @Transactional
    public CartResponse removeItem(Long userId, Long productId) {
        if (items.deleteByUserIdAndProductId(userId, productId) == 0) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Item is not in your cart");
        }
        return getCart(userId);
    }

    @Transactional
    public void clear(Long userId) {
        items.deleteByUserId(userId);
    }

    private void checkStock(ProductInfo product, int wanted) {
        if (product.stock() != null && wanted > product.stock()) {
            throw new ResponseStatusException(HttpStatus.CONFLICT, "Only " + product.stock() + " in stock");
        }
    }

    private CartResponse toResponse(List<CartItem> rows) {
        List<CartLine> lines = rows.stream()
                .map(i -> new CartLine(
                        i.getProductId(),
                        i.getProductName(),
                        i.getUnitPrice(),
                        i.getQuantity(),
                        i.getUnitPrice().multiply(BigDecimal.valueOf(i.getQuantity()))))
                .toList();
        BigDecimal total = lines.stream().map(CartLine::lineTotal).reduce(BigDecimal.ZERO, BigDecimal::add);
        int count = lines.stream().mapToInt(CartLine::quantity).sum();
        return new CartResponse(lines, count, total);
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/CartController.java`**

```java
package com.amazonmini.cart;

import com.amazonmini.cart.Dtos.AddItemRequest;
import com.amazonmini.cart.Dtos.CartResponse;
import com.amazonmini.cart.Dtos.QuantityRequest;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestAttribute;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

/** The user id comes from the verified token (see JwtAuthFilter), never from the request body. */
@RestController
@RequestMapping("/api/cart")
public class CartController {

    private final CartService cart;

    public CartController(CartService cart) {
        this.cart = cart;
    }

    @GetMapping
    public CartResponse get(@RequestAttribute("userId") Long userId) {
        return cart.getCart(userId);
    }

    @PostMapping("/items")
    public CartResponse add(@RequestAttribute("userId") Long userId, @Valid @RequestBody AddItemRequest request) {
        return cart.addItem(userId, request.productId(), request.quantity());
    }

    @PutMapping("/items/{productId}")
    public CartResponse setQuantity(
            @RequestAttribute("userId") Long userId,
            @PathVariable Long productId,
            @Valid @RequestBody QuantityRequest request) {
        return cart.setQuantity(userId, productId, request.quantity());
    }

    @DeleteMapping("/items/{productId}")
    public CartResponse remove(@RequestAttribute("userId") Long userId, @PathVariable Long productId) {
        return cart.removeItem(userId, productId);
    }

    @DeleteMapping
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void clear(@RequestAttribute("userId") Long userId) {
        cart.clear(userId);
    }
}
```

**`cart-service/src/main/java/com/amazonmini/cart/ApiExceptionHandler.java`**

```java
package com.amazonmini.cart;

import java.util.Map;
import java.util.stream.Collectors;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.server.ResponseStatusException;

/** Every error leaves the service as {"error": "..."}. */
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(ResponseStatusException.class)
    ResponseEntity<Map<String, String>> status(ResponseStatusException e) {
        String reason = e.getReason() == null ? "Error" : e.getReason();
        return ResponseEntity.status(e.getStatusCode()).body(Map.of("error", reason));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<Map<String, String>> invalid(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + " " + f.getDefaultMessage())
                .collect(Collectors.joining("; "));
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Map.of("error", message));
    }

    @ExceptionHandler(HttpMessageNotReadableException.class)
    ResponseEntity<Map<String, String>> unreadable(HttpMessageNotReadableException e) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Map.of("error", "Malformed JSON body"));
    }

    // /api/cart/items/abc
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    ResponseEntity<Map<String, String>> badId(MethodArgumentTypeMismatchException e) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(Map.of("error", "Invalid " + e.getName()));
    }
}
```

**What to notice**

- `JwtAuthFilter` runs before the controller for every `/api/cart...` URL. It either puts the user id on the request or answers `401`. The health page (`/actuator/health`) is not under `/api/cart`, so the load balancer can reach it without a token.
- `CartService.addItem` first asks the product service whether the product exists (`404` if not) and how many are in stock (`409` if you ask for more), then adds to the quantity if the product is already in the cart.
- If the product service is down, `ProductClient` turns the failure into a clean `502 {"error": "Product service is not available"}`. The `connect-timeout` and `read-timeout` in `application.yml` stop the cart from waiting forever.
- A response looks like `{"items":[{"productId":1,"name":"Wireless Headphones","unitPrice":89.99,"quantity":2,"lineTotal":179.98}],"itemCount":2,"total":179.98}`.

---

## 7. Run it on your laptop

**1. Start PostgreSQL** (the user, password and database name match `application-local.yml`):

```bash
docker run -d --name amazonmini-db -p 5432:5432 \
  -e POSTGRES_USER=amazonmini -e POSTGRES_PASSWORD=amazonmini -e POSTGRES_DB=amazonmini \
  postgres:16
```

**2. Check that each service compiles** (the first run downloads the libraries):

```bash
for s in auth product cart; do (cd ${s}-service && mvn -q package -DskipTests); done
```

**3. Start the three services**, each in its own terminal, from the `amazon-mini` folder:

```bash
cd auth-service    && SPRING_PROFILES_ACTIVE=local mvn spring-boot:run     # terminal 1, port 8081
cd product-service && SPRING_PROFILES_ACTIVE=local mvn spring-boot:run     # terminal 2, port 8082
cd cart-service    && SPRING_PROFILES_ACTIVE=local mvn spring-boot:run     # terminal 3, port 8083
```

On the first start each service logs that Flyway created its schema and ran its migrations.

**4. Run the smoke test** (a fourth terminal). It reads the catalog, registers a user, logs in, fills the cart, tries a product that does not exist, and empties the cart:

**`scripts/smoke-test.sh`**

```bash
#!/usr/bin/env bash
# End-to-end check of the three services: products, register, login, cart.
#
#   bash scripts/smoke-test.sh                       local run (ports 8081, 8082, 8083)
#   bash scripts/smoke-test.sh http://ALB-ADDRESS    AWS (everything is behind the load balancer)
set -euo pipefail

BASE="${1:-}"
if [ -n "$BASE" ]; then
  AUTH="$BASE"; PRODUCTS="$BASE"; CART="$BASE"
else
  AUTH=http://localhost:8081; PRODUCTS=http://localhost:8082; CART=http://localhost:8083
fi

NAME="shopper$(date +%s)"
PASS="correct-horse-battery"
JSON="Content-Type: application/json"

step() { echo; echo "== $1"; }
fail() { echo "FAILED: $1" >&2; exit 1; }
code() { curl -s -o /dev/null -w "%{http_code}" "$@"; }   # prints only the HTTP status code

step "1. The catalog has 10 products"
COUNT=$(curl -fsS "$PRODUCTS/api/products" | grep -o '"id"' | wc -l | tr -d ' ')
[ "$COUNT" = "10" ] || fail "expected 10 products, got $COUNT"
echo "10 products"

step "2. The cart refuses a request without a token"
[ "$(code "$CART/api/cart")" = "401" ] || fail "expected 401 from /api/cart without a token"
echo "401, as it should be"

step "3. Register $NAME"
[ "$(code -X POST "$AUTH/api/auth/register" -H "$JSON" -d "{\"username\":\"$NAME\",\"password\":\"$PASS\"}")" = "201" ] \
  || fail "register did not return 201"
echo "registered"

step "4. Log in and keep the token"
LOGIN=$(curl -fsS -X POST "$AUTH/api/auth/login" -H "$JSON" -d "{\"username\":\"$NAME\",\"password\":\"$PASS\"}")
TOKEN=$(echo "$LOGIN" | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')
[ -n "$TOKEN" ] || fail "no access_token in: $LOGIN"
AUTHZ="Authorization: Bearer $TOKEN"
echo "got a token (${#TOKEN} characters)"

step "5. Add 2 x product 1 and 1 x product 4 to the cart"
curl -fsS -X POST "$CART/api/cart/items" -H "$AUTHZ" -H "$JSON" -d '{"productId":1,"quantity":2}' > /dev/null
curl -fsS -X POST "$CART/api/cart/items" -H "$AUTHZ" -H "$JSON" -d '{"productId":4,"quantity":1}' > /dev/null
CARTJSON=$(curl -fsS "$CART/api/cart" -H "$AUTHZ")
echo "$CARTJSON"
echo "$CARTJSON" | grep -q '"itemCount":3'  || fail "expected itemCount 3"
echo "$CARTJSON" | grep -q '"total":197.98' || fail "expected total 197.98 (2 x 89.99 + 18.00)"

step "6. A product that does not exist is a 404"
[ "$(code -X POST "$CART/api/cart/items" -H "$AUTHZ" -H "$JSON" -d '{"productId":9999,"quantity":1}')" = "404" ] \
  || fail "expected 404 for an unknown product"
echo "404, as it should be"

step "7. Remove product 4, then empty the cart"
curl -fsS -X DELETE "$CART/api/cart/items/4" -H "$AUTHZ" > /dev/null
[ "$(code -X DELETE "$CART/api/cart" -H "$AUTHZ")" = "204" ] || fail "expected 204 when emptying the cart"
curl -fsS "$CART/api/cart" -H "$AUTHZ" | grep -q '"itemCount":0' || fail "cart should be empty"
echo "cart is empty"

echo
echo "All checks passed."
```

```bash
bash scripts/smoke-test.sh          # ends with "All checks passed."
```

**5. Or try it by hand:**

```bash
curl http://localhost:8082/api/products                 # all 10 products
curl "http://localhost:8082/api/products?category=Books"

curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" \
  -d '{"username":"ada","password":"correct-horse-battery"}'

TOKEN=$(curl -s -X POST http://localhost:8081/api/auth/login -H "Content-Type: application/json" \
  -d '{"username":"ada","password":"correct-horse-battery"}' | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')

curl -X POST http://localhost:8083/api/cart/items -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -d '{"productId":1,"quantity":2}'
curl http://localhost:8083/api/cart -H "Authorization: Bearer $TOKEN"
```

To look inside the database: `docker exec -it amazonmini-db psql -U amazonmini -c "select id, name, price from catalog.products"`. When you are finished: `docker rm -f amazonmini-db`.

---

## 8. Docker images

Every service gets the same Dockerfile apart from the port. It has **two stages**: the first compiles the code with Maven, the second copies only the finished jar into a small Java runtime image, so the final image has no build tools. The container runs as a normal user (not root) and the JVM is told to use at most 70 percent of the container's memory.

**`auth-service/Dockerfile`**

```dockerfile
# ---- build stage: compile with Maven ----
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /build
COPY pom.xml .
COPY src ./src
RUN mvn -B -q package -DskipTests

# ---- run stage: only a Java runtime and the finished jar ----
FROM eclipse-temurin:21-jre
RUN useradd --system --uid 10001 app
WORKDIR /app
COPY --from=build /build/target/app.jar app.jar
USER app
EXPOSE 8081
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=70", "-jar", "app.jar"]
```

Create the other two from it, and add the same `.dockerignore` to each service folder:

```bash
sed 's/8081/8082/' auth-service/Dockerfile > product-service/Dockerfile
sed 's/8081/8083/' auth-service/Dockerfile > cart-service/Dockerfile
cp auth-service/.dockerignore product-service/.dockerignore
cp auth-service/.dockerignore cart-service/.dockerignore
```

`.dockerignore` (keeps `target/` and editor files out of the image build):

```text
target/
.git/
*.iml
.idea/
.vscode/
```

(`deploy.sh` builds the images for you in section 10. Build with `--platform linux/amd64`: a Mac with an Apple chip would otherwise build ARM images, which the x86 Fargate tasks cannot run. You do not need to build them by hand.)

---

## 9. The CloudFormation templates

There are **two** templates because ECS cannot start a service before its image exists, and the image needs a repository to be pushed to:

1. `ecr.yaml` : the three image repositories. Deployed first.
2. `amazon-mini.yaml` : everything else. It takes the three image addresses as parameters.

### 9.1 `deploy/ecr.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Amazon Mini - the three image repositories (ECR). Deploy this first, then push the images.

Resources:
  AuthRepository:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: amazon-mini/auth-service
      EmptyOnDelete: true            # deleting the stack also deletes the images
      ImageScanningConfiguration: { ScanOnPush: true }
      LifecyclePolicy:
        LifecyclePolicyText: '{"rules":[{"rulePriority":1,"description":"Keep the last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}'

  ProductRepository:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: amazon-mini/product-service
      EmptyOnDelete: true
      ImageScanningConfiguration: { ScanOnPush: true }
      LifecyclePolicy:
        LifecyclePolicyText: '{"rules":[{"rulePriority":1,"description":"Keep the last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}'

  CartRepository:
    Type: AWS::ECR::Repository
    Properties:
      RepositoryName: amazon-mini/cart-service
      EmptyOnDelete: true
      ImageScanningConfiguration: { ScanOnPush: true }
      LifecyclePolicy:
        LifecyclePolicyText: '{"rules":[{"rulePriority":1,"description":"Keep the last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}'

Outputs:
  AuthRepositoryUri:
    Value: !GetAtt AuthRepository.RepositoryUri
  ProductRepositoryUri:
    Value: !GetAtt ProductRepository.RepositoryUri
  CartRepositoryUri:
    Value: !GetAtt CartRepository.RepositoryUri
```

`EmptyOnDelete: true` lets CloudFormation delete a repository that still holds images. The lifecycle rule keeps only the last 10 images per repository, so old ones do not pile up.

### 9.2 `deploy/amazon-mini.yaml`

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Amazon Mini - VPC, RDS PostgreSQL, load balancer and three ECS Fargate services (auth, product, cart)

Parameters:
  AuthImage:
    Type: String
    Description: Full image address with tag, for example 123456789012.dkr.ecr.ap-south-1.amazonaws.com/amazon-mini/auth-service:20261230-101500
  ProductImage:
    Type: String
    Description: Full image address with tag for the product service
  CartImage:
    Type: String
    Description: Full image address with tag for the cart service
  DesiredCount:
    Type: Number
    Default: 1
    MinValue: 1
    MaxValue: 4
    Description: How many copies (tasks) of each service to run
  DbInstanceClass:
    Type: String
    Default: db.t4g.micro
    Description: Size of the RDS database

Resources:
  # ------------------------------------------------------------------ network
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags: [{ Key: Name, Value: amazon-mini-vpc }]

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags: [{ Key: Name, Value: amazon-mini-igw }]

  InternetGatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref Vpc
      InternetGatewayId: !Ref InternetGateway

  # Two public subnets: the load balancer and the NAT gateway live here
  PublicSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.0.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: amazon-mini-public-a }]

  PublicSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.1.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: amazon-mini-public-b }]

  # Two private subnets: the containers and the database live here (no public IP)
  PrivateSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.10.0/24
      AvailabilityZone: !Select [0, !GetAZs ""]
      Tags: [{ Key: Name, Value: amazon-mini-private-a }]

  PrivateSubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.11.0/24
      AvailabilityZone: !Select [1, !GetAZs ""]
      Tags: [{ Key: Name, Value: amazon-mini-private-b }]

  # Public route table: everything that is not inside the VPC goes to the internet gateway
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: amazon-mini-public-rt }]

  PublicDefaultRoute:
    Type: AWS::EC2::Route
    DependsOn: InternetGatewayAttachment
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  PublicSubnetARouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnetA
      RouteTableId: !Ref PublicRouteTable

  PublicSubnetBRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnetB
      RouteTableId: !Ref PublicRouteTable

  # NAT gateway: sits in a public subnet. The containers use it to pull their images from ECR.
  NatEip:
    Type: AWS::EC2::EIP
    DependsOn: InternetGatewayAttachment
    Properties:
      Domain: vpc
      Tags: [{ Key: Name, Value: amazon-mini-nat-ip }]

  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      AllocationId: !GetAtt NatEip.AllocationId
      SubnetId: !Ref PublicSubnetA
      Tags: [{ Key: Name, Value: amazon-mini-nat }]

  # Private route table: everything that is not inside the VPC goes to the NAT gateway
  PrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: amazon-mini-private-rt }]

  PrivateDefaultRoute:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PrivateRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      NatGatewayId: !Ref NatGateway

  PrivateSubnetARouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnetA
      RouteTableId: !Ref PrivateRouteTable

  PrivateSubnetBRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PrivateSubnetB
      RouteTableId: !Ref PrivateRouteTable

  # ----------------------------------------------------------------- firewalls
  # 1. The load balancer accepts web traffic from anywhere
  LoadBalancerSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Web traffic to the load balancer
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0 }
      Tags: [{ Key: Name, Value: amazon-mini-alb-sg }]

  # 2. The containers accept traffic only from the load balancer (and from each other, see below)
  ServiceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: The three services (ports 8081 to 8083)
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 8081, ToPort: 8083, SourceSecurityGroupId: !Ref LoadBalancerSecurityGroup }
      Tags: [{ Key: Name, Value: amazon-mini-service-sg }]

  # The cart service calls the product service directly, so the containers may talk to each other
  ServiceToServiceIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      GroupId: !Ref ServiceSecurityGroup
      IpProtocol: tcp
      FromPort: 8081
      ToPort: 8083
      SourceSecurityGroupId: !Ref ServiceSecurityGroup

  # 3. The database accepts connections only from the containers
  DatabaseSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: PostgreSQL from the services only
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 5432, ToPort: 5432, SourceSecurityGroupId: !Ref ServiceSecurityGroup }
      Tags: [{ Key: Name, Value: amazon-mini-db-sg }]

  # ------------------------------------------------------------------ secrets
  JwtSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Key that signs the JWTs (generated, nobody ever sees it)
      GenerateSecretString:
        PasswordLength: 64
        ExcludePunctuation: true

  DbPassword:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: Password of the RDS database user (generated, nobody ever sees it)
      GenerateSecretString:
        PasswordLength: 32
        ExcludePunctuation: true

  # ----------------------------------------------------------------- database
  DbSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Private subnets for the Amazon Mini database
      SubnetIds: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]

  Database:
    Type: AWS::RDS::DBInstance
    # A learning stack: deleting the stack deletes the data. For real data use Snapshot here.
    DeletionPolicy: Delete
    Properties:
      Engine: postgres
      EngineVersion: "16"
      DBInstanceClass: !Ref DbInstanceClass
      AllocatedStorage: "20"
      StorageType: gp3
      StorageEncrypted: true
      DBName: amazonmini
      MasterUsername: amazonmini
      MasterUserPassword: !Sub "{{resolve:secretsmanager:${DbPassword}:SecretString}}"
      DBSubnetGroupName: !Ref DbSubnetGroup
      VPCSecurityGroups: [!Ref DatabaseSecurityGroup]
      PubliclyAccessible: false
      MultiAZ: false
      BackupRetentionPeriod: 1
      Tags: [{ Key: Name, Value: amazon-mini-db }]

  # ------------------------------------------------------------ load balancer
  LoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Name: amazon-mini-alb
      Type: application
      Scheme: internet-facing
      Subnets: [!Ref PublicSubnetA, !Ref PublicSubnetB]
      SecurityGroups: [!Ref LoadBalancerSecurityGroup]

  # Anything that matches no rule below gets a 404
  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref LoadBalancer
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: fixed-response
          FixedResponseConfig:
            StatusCode: "404"
            ContentType: application/json
            MessageBody: '{"error":"Not found"}'

  AuthTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: amazon-mini-auth
      VpcId: !Ref Vpc
      TargetType: ip
      Protocol: HTTP
      Port: 8081
      HealthCheckPath: /actuator/health
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 5
      TargetGroupAttributes:
        - { Key: deregistration_delay.timeout_seconds, Value: "30" }

  ProductTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: amazon-mini-product
      VpcId: !Ref Vpc
      TargetType: ip
      Protocol: HTTP
      Port: 8082
      HealthCheckPath: /actuator/health
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 5
      TargetGroupAttributes:
        - { Key: deregistration_delay.timeout_seconds, Value: "30" }

  CartTargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      Name: amazon-mini-cart
      VpcId: !Ref Vpc
      TargetType: ip
      Protocol: HTTP
      Port: 8083
      HealthCheckPath: /actuator/health
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 5
      TargetGroupAttributes:
        - { Key: deregistration_delay.timeout_seconds, Value: "30" }

  # The routing table of the whole shop: which URL goes to which service
  AuthRule:
    Type: AWS::ElasticLoadBalancingV2::ListenerRule
    Properties:
      ListenerArn: !Ref Listener
      Priority: 10
      Conditions:
        - Field: path-pattern
          PathPatternConfig: { Values: ["/api/auth/*"] }
      Actions:
        - { Type: forward, TargetGroupArn: !Ref AuthTargetGroup }

  ProductRule:
    Type: AWS::ElasticLoadBalancingV2::ListenerRule
    Properties:
      ListenerArn: !Ref Listener
      Priority: 20
      Conditions:
        - Field: path-pattern
          PathPatternConfig: { Values: ["/api/products", "/api/products/*"] }
      Actions:
        - { Type: forward, TargetGroupArn: !Ref ProductTargetGroup }

  CartRule:
    Type: AWS::ElasticLoadBalancingV2::ListenerRule
    Properties:
      ListenerArn: !Ref Listener
      Priority: 30
      Conditions:
        - Field: path-pattern
          PathPatternConfig: { Values: ["/api/cart", "/api/cart/*"] }
      Actions:
        - { Type: forward, TargetGroupArn: !Ref CartTargetGroup }

  # ------------------------------------------- private DNS: product.amazonmini.local
  PrivateNamespace:
    Type: AWS::ServiceDiscovery::PrivateDnsNamespace
    Properties:
      Name: amazonmini.local
      Vpc: !Ref Vpc

  ProductDiscovery:
    Type: AWS::ServiceDiscovery::Service
    Properties:
      Name: product
      NamespaceId: !GetAtt PrivateNamespace.Id
      DnsConfig:
        RoutingPolicy: MULTIVALUE
        DnsRecords:
          - { Type: A, TTL: 10 }
      HealthCheckCustomConfig:
        FailureThreshold: 1

  # --------------------------------------------------------------------- ecs
  Cluster:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: amazon-mini

  AuthLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/amazon-mini/auth
      RetentionInDays: 7

  ProductLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/amazon-mini/product
      RetentionInDays: 7

  CartLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/amazon-mini/cart
      RetentionInDays: 7

  # The role ECS uses to START a container: pull the image, write logs, read the two secrets
  ExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal: { Service: ecs-tasks.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
      Policies:
        - PolicyName: read-app-secrets
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: secretsmanager:GetSecretValue
                Resource:
                  - !Ref JwtSecret
                  - !Ref DbPassword

  # ------------------------------------------------------------ the three services
  AuthTaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: amazon-mini-auth
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: "512"
      Memory: "1024"
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      RuntimePlatform: { OperatingSystemFamily: LINUX, CpuArchitecture: X86_64 }
      ContainerDefinitions:
        - Name: auth
          Image: !Ref AuthImage
          Essential: true
          PortMappings:
            - ContainerPort: 8081
          Environment:
            - { Name: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
            - { Name: DB_NAME, Value: amazonmini }
            - { Name: DB_USER, Value: amazonmini }
          Secrets:
            - { Name: DB_PASSWORD, ValueFrom: !Ref DbPassword }
            - { Name: JWT_SECRET, ValueFrom: !Ref JwtSecret }
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref AuthLogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: auth

  AuthService:
    Type: AWS::ECS::Service
    # The load balancer rule must exist before the service, and the NAT route is needed to pull the image
    DependsOn: [Listener, AuthRule, PrivateDefaultRoute, PrivateSubnetARouteTableAssociation, PrivateSubnetBRouteTableAssociation]
    Properties:
      ServiceName: amazon-mini-auth
      Cluster: !Ref Cluster
      LaunchType: FARGATE
      TaskDefinition: !Ref AuthTaskDefinition
      DesiredCount: !Ref DesiredCount
      HealthCheckGracePeriodSeconds: 180
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200
        DeploymentCircuitBreaker: { Enable: true, Rollback: true }
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]
          SecurityGroups: [!Ref ServiceSecurityGroup]
      LoadBalancers:
        - ContainerName: auth
          ContainerPort: 8081
          TargetGroupArn: !Ref AuthTargetGroup

  ProductTaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: amazon-mini-product
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: "512"
      Memory: "1024"
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      RuntimePlatform: { OperatingSystemFamily: LINUX, CpuArchitecture: X86_64 }
      ContainerDefinitions:
        - Name: product
          Image: !Ref ProductImage
          Essential: true
          PortMappings:
            - ContainerPort: 8082
          Environment:
            - { Name: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
            - { Name: DB_NAME, Value: amazonmini }
            - { Name: DB_USER, Value: amazonmini }
          Secrets:
            - { Name: DB_PASSWORD, ValueFrom: !Ref DbPassword }
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref ProductLogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: product

  ProductService:
    Type: AWS::ECS::Service
    # The load balancer rule must exist before the service, and the NAT route is needed to pull the image
    DependsOn: [Listener, ProductRule, PrivateDefaultRoute, PrivateSubnetARouteTableAssociation, PrivateSubnetBRouteTableAssociation]
    Properties:
      ServiceName: amazon-mini-product
      Cluster: !Ref Cluster
      LaunchType: FARGATE
      TaskDefinition: !Ref ProductTaskDefinition
      DesiredCount: !Ref DesiredCount
      HealthCheckGracePeriodSeconds: 180
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200
        DeploymentCircuitBreaker: { Enable: true, Rollback: true }
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]
          SecurityGroups: [!Ref ServiceSecurityGroup]
      LoadBalancers:
        - ContainerName: product
          ContainerPort: 8082
          TargetGroupArn: !Ref ProductTargetGroup
      ServiceRegistries:
        - RegistryArn: !GetAtt ProductDiscovery.Arn

  CartTaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: amazon-mini-cart
      RequiresCompatibilities: [FARGATE]
      NetworkMode: awsvpc
      Cpu: "512"
      Memory: "1024"
      ExecutionRoleArn: !GetAtt ExecutionRole.Arn
      RuntimePlatform: { OperatingSystemFamily: LINUX, CpuArchitecture: X86_64 }
      ContainerDefinitions:
        - Name: cart
          Image: !Ref CartImage
          Essential: true
          PortMappings:
            - ContainerPort: 8083
          Environment:
            - { Name: DB_HOST, Value: !GetAtt Database.Endpoint.Address }
            - { Name: DB_NAME, Value: amazonmini }
            - { Name: DB_USER, Value: amazonmini }
            - { Name: PRODUCT_SERVICE_URL, Value: "http://product.amazonmini.local:8082" }
          Secrets:
            - { Name: DB_PASSWORD, ValueFrom: !Ref DbPassword }
            - { Name: JWT_SECRET, ValueFrom: !Ref JwtSecret }
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref CartLogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: cart

  CartService:
    Type: AWS::ECS::Service
    # The load balancer rule must exist before the service, and the NAT route is needed to pull the image
    DependsOn: [Listener, CartRule, PrivateDefaultRoute, PrivateSubnetARouteTableAssociation, PrivateSubnetBRouteTableAssociation]
    Properties:
      ServiceName: amazon-mini-cart
      Cluster: !Ref Cluster
      LaunchType: FARGATE
      TaskDefinition: !Ref CartTaskDefinition
      DesiredCount: !Ref DesiredCount
      HealthCheckGracePeriodSeconds: 180
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200
        DeploymentCircuitBreaker: { Enable: true, Rollback: true }
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: DISABLED
          Subnets: [!Ref PrivateSubnetA, !Ref PrivateSubnetB]
          SecurityGroups: [!Ref ServiceSecurityGroup]
      LoadBalancers:
        - ContainerName: cart
          ContainerPort: 8083
          TargetGroupArn: !Ref CartTargetGroup

Outputs:
  ApiUrl:
    Description: The address of your shop API (HTTP; see "What to add next" for HTTPS)
    Value: !Sub "http://${LoadBalancer.DNSName}"
  DatabaseEndpoint:
    Description: Address of the RDS database (reachable only from inside the VPC)
    Value: !GetAtt Database.Endpoint.Address
  ClusterName:
    Value: !Ref Cluster
```

**How to read it**

| Part of the template | What it creates |
|---|---|
| `Vpc`, `InternetGateway`, `InternetGatewayAttachment` | The network and its door to the internet. |
| `PublicSubnetA/B`, `PrivateSubnetA/B` | The four subnets over two availability zones (`!Select [0, !GetAZs ""]` means "the first zone in this region"). |
| `PublicRouteTable` + route + two associations | Public subnets send internet traffic to the internet gateway. |
| `NatEip`, `NatGateway` | The NAT gateway with a fixed public IP, in a public subnet. |
| `PrivateRouteTable` + route + two associations | Private subnets send internet traffic to the NAT gateway. |
| `LoadBalancerSecurityGroup`, `ServiceSecurityGroup`, `DatabaseSecurityGroup` | Three firewalls chained together: the internet may reach only the load balancer (port 80); only the load balancer may reach the containers (8081 to 8083); only the containers may reach the database (5432). The containers may also reach each other (`ServiceToServiceIngress`), which the cart service needs to call the product service. |
| `JwtSecret`, `DbPassword` | Secrets that **CloudFormation generates**. You never see or type them. |
| `DbSubnetGroup`, `Database` | The RDS PostgreSQL 16 server: 20 GB, encrypted, one zone, no public address. Its password is read from the `DbPassword` secret. |
| `LoadBalancer`, `Listener` | The public entry point on port 80. A request that matches no rule gets `404 {"error":"Not found"}`. |
| `*TargetGroup` | Each service's list of healthy containers. The health check calls `/actuator/health` on the container. |
| `AuthRule`, `ProductRule`, `CartRule` | The routing table: `/api/auth/*` to auth, `/api/products*` to product, `/api/cart*` to cart. |
| `PrivateNamespace`, `ProductDiscovery` | The private DNS name `product.amazonmini.local`. |
| `Cluster`, `*LogGroup` | The ECS cluster, and where each service's logs go (CloudWatch, kept 7 days). |
| `ExecutionRole` | The role ECS uses to **start** a container: pull the image, write logs, read the two secrets. The containers themselves have no AWS permissions at all. |
| `*TaskDefinition` | The recipe for one container: image, CPU and memory (0.5 vCPU, 1 GB), port, environment variables (plain) and secrets (read from Secrets Manager at start). |
| `*Service` | Keeps `DesiredCount` copies running in the private subnets and registers them with the load balancer. |

Things worth understanding:

1. **How a request travels.** Browser, then the load balancer (public subnet), then a container in a private subnet, then the database. The containers have no public IP and their firewall only admits the load balancer.
2. **Why the NAT gateway.** Fargate containers in a private subnet must reach ECR to download their image, and Secrets Manager to read secrets. The NAT gateway gives them that outgoing path. (VPC endpoints are a cheaper alternative, see section 13.)
3. **How the database wiring works.** `DB_HOST` is the database's address (`!GetAtt Database.Endpoint.Address`) and is a plain environment variable. `DB_PASSWORD` and `JWT_SECRET` are **secrets**: the task definition only holds their ARNs, and ECS fetches the values when it starts the container. This is exactly what `application.yml` reads.
4. **Safe deployments.** A new version starts **before** the old one stops (`MinimumHealthyPercent: 100`, `MaximumPercent: 200`). The **circuit breaker** (`DeploymentCircuitBreaker`) rolls back automatically if the new containers keep failing, instead of leaving CloudFormation waiting for hours.
5. **`DependsOn` on the services.** A service must wait for its load balancer rule (otherwise ECS refuses to create it) and for the NAT route (otherwise the first container cannot pull its image).

> **Simplifications to know about.** (1) **One** NAT gateway, in zone A: if that zone fails the containers lose their outgoing path. (2) `MultiAZ: false`: one database server in one zone. (3) HTTP only; section 13 lists what HTTPS needs. (4) The three services share one database user and one execution role. (5) The database has `DeletionPolicy: Delete`, so deleting the stack deletes the data. That suits a learning project; use `Snapshot` for real data.

---

## 10. Deploy

Save this as **`deploy/deploy.sh`**. It does the three steps in order: create the repositories, build and push the images, create the application stack.

```bash
#!/usr/bin/env bash
# Deploy Amazon Mini in three steps:
#   1. create the image repositories (ECR)
#   2. build the three Docker images and push them
#   3. create or update the application stack (network, database, load balancer, ECS)
#
# Run from the repository root:  bash deploy/deploy.sh
set -euo pipefail

: "${AWS_REGION:?set AWS_REGION, e.g. ap-south-1}"
export AWS_DEFAULT_REGION="$AWS_REGION"

ECR_STACK="${ECR_STACK:-amazon-mini-ecr}"
APP_STACK="${APP_STACK:-amazon-mini}"
TAG="${TAG:-$(date +%Y%m%d-%H%M%S)}"          # every deploy gets its own image tag

echo "==> 1/3 Image repositories (stack ${ECR_STACK})"
aws cloudformation deploy \
  --stack-name "$ECR_STACK" \
  --template-file deploy/ecr.yaml \
  --no-fail-on-empty-changeset

repo_uri() {
  aws cloudformation describe-stacks --stack-name "$ECR_STACK" \
    --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text
}
AUTH_REPO="$(repo_uri AuthRepositoryUri)"
PRODUCT_REPO="$(repo_uri ProductRepositoryUri)"
CART_REPO="$(repo_uri CartRepositoryUri)"
REGISTRY="${AUTH_REPO%%/*}"                    # 123456789012.dkr.ecr.ap-south-1.amazonaws.com

echo "==> 2/3 Build and push the images (tag ${TAG})"
aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"

build_and_push() {   # build_and_push <folder> <repository address>
  # --platform linux/amd64: the Fargate tasks are x86. Without it, a Mac with an Apple chip builds ARM images.
  docker build --platform linux/amd64 -t "$2:${TAG}" "$1"
  docker push "$2:${TAG}"
}
build_and_push auth-service    "$AUTH_REPO"
build_and_push product-service "$PRODUCT_REPO"
build_and_push cart-service    "$CART_REPO"

echo "==> 3/3 Application stack (stack ${APP_STACK}); the first run takes 15 to 25 minutes"
aws cloudformation deploy \
  --stack-name "$APP_STACK" \
  --template-file deploy/amazon-mini.yaml \
  --capabilities CAPABILITY_IAM \
  --no-fail-on-empty-changeset \
  --parameter-overrides \
    "AuthImage=${AUTH_REPO}:${TAG}" \
    "ProductImage=${PRODUCT_REPO}:${TAG}" \
    "CartImage=${CART_REPO}:${TAG}" \
    "DesiredCount=${DESIRED_COUNT:-1}"

echo "==> Outputs"
aws cloudformation describe-stacks --stack-name "$APP_STACK" \
  --query "Stacks[0].Outputs[].[OutputKey,OutputValue]" --output table
```

Run it from the `amazon-mini` folder, with Docker running:

```bash
export AWS_REGION=ap-south-1
bash deploy/deploy.sh
```

**The first run takes 15 to 25 minutes**, mostly because of the database (5 to 10 minutes) and the first time the services start. You can watch **CloudFormation → Stacks → amazon-mini → Events**.

When it ends, the script prints a table:

| Output | Meaning |
|---|---|
| `ApiUrl` | Your shop's address: `http://amazon-mini-alb-....elb.amazonaws.com` |
| `DatabaseEndpoint` | The RDS address. It only works from **inside** the VPC, so you cannot connect from your laptop. That is the point. |
| `ClusterName` | `amazon-mini`, for the `aws ecs` commands below. |

---

## 11. Test, operate and delete

**Test the live shop** with the same smoke test, giving it the `ApiUrl`:

```bash
API=$(aws cloudformation describe-stacks --stack-name amazon-mini \
  --query "Stacks[0].Outputs[?OutputKey=='ApiUrl'].OutputValue" --output text)

curl $API/api/products
bash scripts/smoke-test.sh $API       # ends with "All checks passed."
```

A successful register, login and cart proves the whole chain: load balancer, three services, the secrets, the database, the private DNS call from cart to product.

**Look at the services**

```bash
aws ecs describe-services --cluster amazon-mini \
  --services amazon-mini-auth amazon-mini-product amazon-mini-cart \
  --query "services[].[serviceName,runningCount,desiredCount,deployments[0].rolloutState]" --output table

aws logs tail /ecs/amazon-mini/cart --follow --since 10m       # also /ecs/amazon-mini/auth and /product
```

**Update the code.** Change the code and run `bash deploy/deploy.sh` again. It builds all three images with a new tag and updates the stack; ECS starts the new containers, waits until they are healthy, then stops the old ones. If the new version cannot start, the circuit breaker rolls back to the old one.

**Run more copies.** `DESIRED_COUNT=2 bash deploy/deploy.sh` runs two copies of each service, spread over both zones.

**Restart a service** without changing anything: `aws ecs update-service --cluster amazon-mini --service amazon-mini-auth --force-new-deployment`.

**Change the JWT secret.** Containers read secrets only when they **start**:

```bash
SECRET=$(aws secretsmanager list-secrets --query "SecretList[?contains(Name,'JwtSecret')].ARN | [0]" --output text)
printf %s "A-NEW-RANDOM-VALUE-AT-LEAST-32-CHARACTERS-LONG" | aws secretsmanager put-secret-value --secret-id "$SECRET" --secret-string file:///dev/stdin
for s in auth cart; do aws ecs update-service --cluster amazon-mini --service amazon-mini-$s --force-new-deployment > /dev/null; done
```

Restart **both** auth and cart (they must always share the same secret), and every user has to log in again. Do **not** change the database password by hand: the database would keep the old one.

**Delete everything** (the application stack first, then the repositories):

```bash
aws cloudformation delete-stack --stack-name amazon-mini
aws cloudformation wait stack-delete-complete --stack-name amazon-mini

aws cloudformation delete-stack --stack-name amazon-mini-ecr
aws cloudformation wait stack-delete-complete --stack-name amazon-mini-ecr
```

This removes the services, the load balancer, the NAT gateway, the database **and its data**, the VPC, the logs and the images. Secrets Manager keeps the two deleted secrets for a recovery period before removing them; that is harmless and free of charge once deleted. If a delete gets stuck, look at **CloudFormation → Events** for the resource: a leftover network interface from the load balancer is the usual cause, and running the delete again after a few minutes normally succeeds.

---

## 12. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `mvn package` fails with a compile error | The message names the file and line. Check the file against section 4, 5 or 6 first (a missing import or a typo). |
| A service will not start locally: `Connection refused` / `UnknownHostException` | PostgreSQL is not running, or you forgot `SPRING_PROFILES_ACTIVE=local` (without it the service looks for `DB_HOST`). |
| `Could not resolve placeholder 'JWT_SECRET'` | The profile is missing locally; on AWS the secret did not reach the container (see the `ResourceInitializationError` row). |
| `JWT_SECRET must be at least 32 characters long` | You changed the secret to something short. |
| `Port 8081 was already in use` | Another copy is still running. Stop it, or find it with `lsof -i :8081`. |
| `exec format error` in the logs on AWS | The image was built for ARM. Use `deploy.sh`, which builds with `--platform linux/amd64`. |
| ECS event: `CannotPullContainerError` | The image address or tag is wrong, or the private subnets have no route to the NAT gateway (check the private route table and that the NAT gateway is **Available**). |
| ECS event: `ResourceInitializationError: unable to pull secrets` | Same causes as above (no path to Secrets Manager), or the `ExecutionRole` cannot read the secrets. |
| Tasks start, then stop after a minute or two | Read the logs (`aws logs tail /ecs/amazon-mini/auth --since 15m`). Usual causes: a database connection error (check `DatabaseSecurityGroup` allows port 5432 from `ServiceSecurityGroup`), `password authentication failed` (the secret was changed by hand), or a Java startup error. |
| Target group shows `unhealthy` | The container is still starting (the grace period is 3 minutes), or `/actuator/health` returns `503` because the database is unreachable. |
| The service never becomes stable and the deployment rolls back | The circuit breaker saw the new tasks fail. Read the service events: `aws ecs describe-services --cluster amazon-mini --services amazon-mini-auth --query "services[0].events[:8]"`, then the logs. |
| `{"error":"Not found"}` from the load balancer | The URL matches no rule. The paths are `/api/auth/...`, `/api/products...` and `/api/cart...` (note `products`, plural). |
| `502`/`503` from the load balancer | No healthy container yet (wait a few minutes after a deploy) or all of them are failing (read the logs). |
| `401` from the cart right after login | The token expired (60 minutes), or auth and cart hold different `JWT_SECRET` values (restart both after changing the secret). |
| `502 {"error":"Product service is not available"}` from the cart | The product service is down, or the cart cannot resolve or reach `product.amazonmini.local:8082`. Check that the product service is running and that `ServiceToServiceIngress` exists. |
| `409 Username already taken` | That username exists. Pick another. |
| `409 Only N in stock` | You asked for more than the product's stock. |
| Stack stuck on `Database` for about 10 minutes | Normal: RDS takes 5 to 10 minutes. |
| Rerunning after a failed **first** create says `ROLLBACK_COMPLETE` | A stack that failed on creation cannot be updated. Delete it (section 11) and run `deploy.sh` again. |
| `docker login` / `docker push` fails | Check Docker is running and `AWS_REGION` is set. The login token lasts 12 hours. |

---

## 13. What to add next

- **The admin page.** The JWT already carries the user's `role` (`USER` today). Add `POST`, `PUT` and `DELETE` endpoints to the product service that read the token (copy `JwtVerifier` and `JwtAuthFilter` from the cart service) and refuse anyone whose `role` is not `ADMIN`. To make an admin, change the role of one row in `auth.users` once (`update auth.users set role = 'ADMIN' where username = '...'`); a new migration can create the first admin, or the auth service can get an admin-only endpoint for it. The admin page itself can be a React app calling the same API.
- **Checkout and orders.** A fourth service (`order-service`, its own schema) that turns the cart into an order and empties the cart. Reduce stock in the product service when an order is placed.
- **HTTPS.** Request a certificate for your domain in ACM, add a port-443 listener to the load balancer with the same three rules, allow port 443 in `LoadBalancerSecurityGroup`, and point your domain at the load balancer. A browser frontend on an `https://` site needs this.
- **A frontend.** The API is ready for a React app; allow its origin with CORS in the three services (or serve everything from one domain through the load balancer).
- **Private connectivity without a NAT gateway.** VPC endpoints for ECR (`ecr.api`, `ecr.dkr`), S3, CloudWatch Logs and Secrets Manager remove the NAT gateway's hourly cost and keep that traffic inside AWS.
- **One database user per service** (each limited to its own schema), and a **Multi-AZ** database.
- **Autoscaling** the ECS services on CPU (`AWS::ApplicationAutoScaling::ScalableTarget` and a target-tracking policy).
- **Tests.** JUnit tests for the services with Testcontainers (a real PostgreSQL in Docker).
- **CI/CD.** A GitHub Actions workflow that builds, pushes and runs `aws cloudformation deploy`, using GitHub's OIDC login to AWS instead of stored keys.
- **Moving to Spring Boot 4.x.** Follow the official 4.0 migration guide; plan for changed starter names and auto-configuration, and re-run the whole test flow.