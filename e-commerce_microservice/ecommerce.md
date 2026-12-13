# Mini E-commerce Microservices: Simple Build Guide

An API gateway, three small APIs, two workers, RabbitMQ, Neon Postgres and a React page.

## 1. The idea in one picture

```text
Browser -> nginx :3000 -> API gateway :8080 -+-> user service    :3001 (Node)
                                             +-> product service :8081 (Spring Boot)
                                             +-> cart service    :5000 (Flask)

Checkout:  cart service --"checkout.done"--> RabbitMQ fanout exchange "checkout.events"
                                              |-> queue node.email     -> Node worker -> mock email
                                              |-> queue java.inventory -> Java worker -> less stock
```

**Login in three steps**

1. You register or log in and get a **token** (JWT).
2. You send it with every request: `Authorization: Bearer <token>`.
3. The gateway and the services check it with the same `JWT_SECRET`.

## 2. The APIs

The path is the **same** at the gateway and in the service. All URLs start at `http://localhost:8080`.

| # | What you do | Method and path | Token? | Service |
|---|---|---|---|---|
| 1 | Register | `POST /api/auth/register` | no | user |
| 2 | Log in | `POST /api/auth/login` | no | user |
| 3 | See products | `GET /api/products` | yes | product |
| 4 | See one product | `GET /api/products/1` | yes | product |
| 5 | Add to cart | `POST /api/cart` | yes | cart |
| 6 | See cart | `GET /api/cart` | yes | cart |
| 7 | Remove from cart | `DELETE /api/cart/1` | yes | cart |
| 8 | Check out | `POST /api/checkout` | yes | cart |
| 9 | Read mock emails | `GET /api/notifications` | yes | user |

### Try them in order

```bash
BASE=http://localhost:8080

# 1. register (use /api/auth/login next time)
curl -s $BASE/api/auth/register -H 'Content-Type: application/json' \
  -d '{"email":"demo@example.com","password":"password123"}'
# -> {"token":"eyJ...","email":"demo@example.com"}

TOKEN='paste-the-token'
AUTH="Authorization: Bearer $TOKEN"

# 3. products
curl -s $BASE/api/products -H "$AUTH"
# -> [{"id":1,"name":"Mechanical Keyboard","price":69.99,"inventory":20, ...}]

# 5. add to cart
curl -s $BASE/api/cart -H "$AUTH" -H 'Content-Type: application/json' -d '{"productId":1,"quantity":2}'
# -> {"message":"Added to cart"}

# 6. view cart
curl -s $BASE/api/cart -H "$AUTH"
# -> [{"productId":1,"quantity":2}]

# 8. check out
curl -s -X POST $BASE/api/checkout -H "$AUTH"
# -> {"orderId":1,"total":"139.98"}

# 9. a few seconds later
curl -s $BASE/api/notifications -H "$AUTH"
# -> [{"orderId":1,"message":"Mock email: your order #1 ($139.98) was received."}]
```

Errors look like `{"error":"..."}`: `400` bad input, `401` please log in, `404` not found, `409` email taken or not enough stock, `502` service down. An unexpected crash returns `500`.

## 3. Project layout

```text
mini-commerce/
├── api-gateway/
│   ├── src/
│   │   └── server.js
│   ├── .dockerignore
│   ├── Dockerfile
│   └── package.json
├── cart-service/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── db/
│   └── init.sql
├── frontend/
│   ├── src/
│   │   ├── api.js
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── index.html
│   ├── nginx.conf
│   ├── package.json
│   └── vite.config.js
├── k8s/
│   ├── api-gateway.yaml
│   ├── cart.yaml
│   ├── frontend.yaml
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── product.yaml
│   ├── rabbitmq.yaml
│   └── user.yaml
├── product-service/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/
│   │       │       └── example/
│   │       │           └── product/
│   │       │               ├── CheckoutEvent.java
│   │       │               ├── InventoryListener.java
│   │       │               ├── JwtFilter.java
│   │       │               ├── Product.java
│   │       │               ├── ProductApplication.java
│   │       │               ├── ProductController.java
│   │       │               ├── ProductRepository.java
│   │       │               └── RabbitConfig.java
│   │       └── resources/
│   │           └── application.yml
│   ├── .dockerignore
│   ├── Dockerfile
│   └── pom.xml
├── scripts/
│   └── smoke-test.sh
├── user-service/
│   ├── src/
│   │   ├── server.js
│   │   └── worker.js
│   ├── .dockerignore
│   ├── Dockerfile
│   └── package.json
├── .env.example
├── .gitignore
└── docker-compose.yml
```

## 4. Settings

You need Docker with Compose, a [Neon](https://neon.tech) database, `openssl`, `curl` and `python3`.

```bash
cp .env.example .env
openssl rand -hex 32   # JWT_SECRET
openssl rand -hex 24   # WORKER_SECRET
openssl rand -hex 16   # RABBITMQ_PASSWORD (also inside RABBITMQ_URL)
```

Use Neon's direct connection string. `JDBC_DATABASE_URL` starts with `jdbc:postgresql://`, has no user or password, and needs only `?sslmode=require`. Do not add quotes around values.

### `.env.example`

```dotenv
# Copy to .env and fill in. No quotes, no spaces around "=".

# Neon (use the DIRECT connection, not the "-pooler" host)
# Used by the Node and Python services
DATABASE_URL=postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require
# Used by Spring Boot (JDBC format, credentials separate)
JDBC_DATABASE_URL=jdbc:postgresql://HOST/DBNAME?sslmode=require
DB_USER=USER
DB_PASSWORD=PASSWORD

# JWT: openssl rand -hex 32
JWT_SECRET=replace-with-64-hex-characters
JWT_ISSUER=mini-commerce-user-service

# Shared secret between the Node worker and the user service: openssl rand -hex 24
WORKER_SECRET=replace-with-48-hex-characters

# RabbitMQ: openssl rand -hex 16  (put the same password in both lines)
RABBITMQ_USER=commerce
RABBITMQ_PASSWORD=replace-with-32-hex-characters
RABBITMQ_URL=amqp://commerce:replace-with-32-hex-characters@rabbitmq:5672
```

### `.gitignore`

```text
.env
node_modules/
target/
.venv/
__pycache__/
dist/
```

## 5. Database

Run this once on a **fresh** database.

### `db/init.sql`

```sql
-- Use a fresh Neon database. Run once: psql "$DATABASE_URL" -f db/init.sql

CREATE TABLE IF NOT EXISTS users (          -- user service
  id            BIGSERIAL PRIMARY KEY,
  email         TEXT NOT NULL UNIQUE,
  password_hash TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS products (       -- product service
  id          BIGSERIAL PRIMARY KEY,
  name        TEXT NOT NULL UNIQUE,
  description TEXT NOT NULL DEFAULT '',
  price       NUMERIC(12,2) NOT NULL,
  inventory   INTEGER NOT NULL CHECK (inventory >= 0)
);

CREATE TABLE IF NOT EXISTS cart_items (     -- cart service
  id         BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  quantity   INTEGER NOT NULL CHECK (quantity > 0),
  UNIQUE (user_id, product_id)
);

CREATE TABLE IF NOT EXISTS orders (         -- cart service
  id         BIGSERIAL PRIMARY KEY,
  user_id    BIGINT NOT NULL,
  items      TEXT NOT NULL,                 -- JSON list of product ids and quantities
  total      NUMERIC(12,2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO products (name, description, price, inventory) VALUES
  ('Mechanical Keyboard', 'Compact demo keyboard', 69.99, 20),
  ('USB-C Hub',           'Six-port USB-C hub',    34.50, 35),
  ('Wireless Mouse',      'Quiet two-button mouse', 19.00, 50)
ON CONFLICT (name) DO NOTHING;
```

## 6. API gateway

It does two things: **check the token**, then **forward the request** with `http-proxy`.

### `api-gateway/src/server.js`

```js
// API gateway: the single entry point. It checks the token and forwards the request.
import express from "express";
import httpProxy from "http-proxy";
import jwt from "jsonwebtoken";

const PORT = process.env.PORT || 8080;
const JWT_SECRET = process.env.JWT_SECRET;
const JWT_ISSUER = process.env.JWT_ISSUER || "mini-commerce-user-service";
const USER_URL = process.env.USER_SERVICE_URL || "http://user-service:3001";
const PRODUCT_URL = process.env.PRODUCT_SERVICE_URL || "http://product-service:8081";
const CART_URL = process.env.CART_SERVICE_URL || "http://cart-service:5000";

const app = express();
const proxy = httpProxy.createProxyServer();
// Do NOT add express.json() here: it would consume the body before it is forwarded.

// Step 1: reject requests without a valid token
function checkToken(req, res, next) {
  const token = (req.headers.authorization || "").replace("Bearer ", "");
  try {
    jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"], issuer: JWT_ISSUER });
    next();
  } catch {
    res.status(401).json({ error: "Please log in" });
  }
}

// Step 2: send the request to a backend service, keeping the same path
function forwardTo(target) {
  return (req, res) => {
    req.url = req.originalUrl; // Express trims the prefix, so put it back
    proxy.web(req, res, { target, proxyTimeout: 15000 }, () => {
      res.status(502).json({ error: "Service unavailable" });
    });
  };
}

app.get("/health", (req, res) => res.json({ ok: true }));

//       path                 token check   destination
app.use("/api/auth",                        forwardTo(USER_URL));
app.use("/api/notifications", checkToken,   forwardTo(USER_URL));
app.use("/api/products",      checkToken,   forwardTo(PRODUCT_URL));
app.use("/api/cart",          checkToken,   forwardTo(CART_URL));
app.use("/api/checkout",      checkToken,   forwardTo(CART_URL));

app.listen(PORT, () => console.log(`api-gateway on ${PORT}`));
```

### `api-gateway/package.json`

```json
{
  "name": "api-gateway",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/server.js" },
  "dependencies": {
    "express": "^4.21.2",
    "http-proxy": "^1.18.1",
    "jsonwebtoken": "^9.0.2"
  }
}
```

### `api-gateway/Dockerfile`

```dockerfile
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm install --omit=dev
COPY src ./src
USER node
EXPOSE 8080
CMD ["node", "src/server.js"]
```

### `api-gateway/.dockerignore`

```text
node_modules
dist
.env
npm-debug.log
```

## 7. User service (Node, raw SQL)

`server.js` has register, login and the mock inbox. `worker.js` takes messages from RabbitMQ and hands them to the inbox. The inbox lives in memory, so it empties on restart.

### `user-service/src/server.js`

```js
// User service: register, login, and the mock email inbox.
import express from "express";
import bcrypt from "bcryptjs";
import jwt from "jsonwebtoken";
import pg from "pg";

const { DATABASE_URL, JWT_SECRET, WORKER_SECRET } = process.env;
const JWT_ISSUER = process.env.JWT_ISSUER || "mini-commerce-user-service";
const PORT = process.env.PORT || 3001;

const db = new pg.Pool({ connectionString: DATABASE_URL });
db.on("error", err => console.error("database:", err.message));

const app = express();
app.use(express.json());

// ---------- helpers ----------
function createToken(user) {
  return jwt.sign({ email: user.email }, JWT_SECRET, {
    subject: String(user.id),
    issuer: JWT_ISSUER,
    expiresIn: "1h"
  });
}

function requireLogin(req, res, next) {
  const token = (req.headers.authorization || "").replace("Bearer ", "");
  try {
    req.user = jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"], issuer: JWT_ISSUER });
    next();
  } catch {
    res.status(401).json({ error: "Please log in" });
  }
}

app.get("/health", (req, res) => res.json({ ok: true }));

// ---------- register ----------
app.post("/api/auth/register", async (req, res) => {
  const email = String(req.body?.email || "").trim().toLowerCase();
  const password = String(req.body?.password || "");
  if (!email.includes("@") || password.length < 8 || Buffer.byteLength(password) > 72) {
    return res.status(400).json({ error: "Enter a valid email and a password of 8 to 72 characters" });
  }
  try {
    const hash = await bcrypt.hash(password, 10);
    const result = await db.query(
      "INSERT INTO users (email, password_hash) VALUES ($1, $2) RETURNING id, email",
      [email, hash]
    );
    const user = result.rows[0];
    res.status(201).json({ token: createToken(user), email: user.email });
  } catch (err) {
    if (err.code === "23505") return res.status(409).json({ error: "Email already registered" });
    console.error(err);
    res.status(500).json({ error: "Something went wrong" });
  }
});

// ---------- login ----------
app.post("/api/auth/login", async (req, res) => {
  const email = String(req.body?.email || "").trim().toLowerCase();
  const password = String(req.body?.password || "");
  try {
    const result = await db.query("SELECT * FROM users WHERE email = $1", [email]);
    const user = result.rows[0];
    if (!user || !(await bcrypt.compare(password, user.password_hash))) {
      return res.status(401).json({ error: "Wrong email or password" });
    }
    res.json({ token: createToken(user), email: user.email });
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: "Something went wrong" });
  }
});

// ---------- mock email inbox (kept in memory) ----------
const inbox = {}; // { userId: [messages] }

// the browser asks for its messages every few seconds
app.get("/api/notifications", requireLogin, (req, res) => {
  res.json(inbox[req.user.sub] || []);
});

// only the Node worker calls this; the gateway does not expose it
app.post("/internal/notify", (req, res) => {
  if (req.headers["x-worker-secret"] !== WORKER_SECRET) return res.sendStatus(401);
  const { orderId, userId, total } = req.body;
  inbox[userId] ??= [];
  inbox[userId].unshift({
    orderId,
    message: `Mock email: your order #${orderId} ($${total}) was received.`
  });
  res.sendStatus(204);
});

app.listen(PORT, () => console.log(`user-service on ${PORT}`));
```

### `user-service/src/worker.js`

```js
// Node worker: listens for checkout.done and "sends" an email.
import amqp from "amqplib";

const { RABBITMQ_URL, WORKER_SECRET } = process.env;
const USER_URL = process.env.USER_SERVICE_URL || "http://user-service:3001";

const connection = await amqp.connect(RABBITMQ_URL);
connection.on("close", () => process.exit(1)); // Docker or Kubernetes restarts us
const channel = await connection.createChannel();

await channel.assertExchange("checkout.events", "fanout", { durable: true });
await channel.assertQueue("node.email", { durable: true });
await channel.bindQueue("node.email", "checkout.events", "");

console.log("node worker waiting for orders");

channel.consume("node.email", async message => {
  try {
    const response = await fetch(`${USER_URL}/internal/notify`, {
      method: "POST",
      headers: { "Content-Type": "application/json", "x-worker-secret": WORKER_SECRET },
      body: message.content
    });
    if (!response.ok) throw new Error(`status ${response.status}`);
    channel.ack(message); // done: remove from queue
  } catch (err) {
    console.error("will retry:", err.message);
    setTimeout(() => channel.nack(message), 3000); // put it back in the queue
  }
});
```

### `user-service/package.json`

```json
{
  "name": "user-service",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "start": "node src/server.js", "worker": "node src/worker.js" },
  "dependencies": {
    "amqplib": "^0.10.9",
    "bcryptjs": "^2.4.3",
    "express": "^4.21.2",
    "jsonwebtoken": "^9.0.2",
    "pg": "^8.13.1"
  }
}
```

### `user-service/Dockerfile`

```dockerfile
FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm install --omit=dev
COPY src ./src
USER node
EXPOSE 3001
CMD ["node", "src/server.js"]
```

### `user-service/.dockerignore`

```text
node_modules
dist
.env
npm-debug.log
```

## 8. Product service (Spring Boot, JPA)

| File | Job |
|---|---|
| `ProductController` | The product APIs |
| `Product`, `ProductRepository` | Database access |
| `JwtFilter` | Checks the token |
| `RabbitConfig` | Sets up the queue |
| `CheckoutEvent`, `InventoryListener` | The Java worker |

### `product-service/src/main/java/com/example/product/ProductController.java`

```java
package com.example.product;

import java.util.List;
import java.util.Map;
import org.springframework.data.domain.Sort;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ProductController {
  private final ProductRepository repository;

  public ProductController(ProductRepository repository) {
    this.repository = repository;
  }

  @GetMapping("/health")
  public Map<String, Boolean> health() {
    return Map.of("ok", true);
  }

  @GetMapping("/api/products")
  public List<Product> list() {
    return repository.findAll(Sort.by("id"));
  }

  @GetMapping("/api/products/{id}")
  public ResponseEntity<Product> get(@PathVariable("id") Long id) {
    return ResponseEntity.of(repository.findById(id));
  }
}
```

### `product-service/src/main/java/com/example/product/Product.java`

```java
package com.example.product;

import jakarta.persistence.Column;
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

  @Column(nullable = false)
  private String name;

  @Column(nullable = false)
  private String description;

  @Column(nullable = false, precision = 12, scale = 2)
  private BigDecimal price;

  @Column(nullable = false)
  private Integer inventory;

  protected Product() {}

  public Long getId() { return id; }
  public String getName() { return name; }
  public String getDescription() { return description; }
  public BigDecimal getPrice() { return price; }
  public Integer getInventory() { return inventory; }
}
```

### `product-service/src/main/java/com/example/product/ProductRepository.java`

```java
package com.example.product;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ProductRepository extends JpaRepository<Product, Long> {

  /** Reduces stock only if enough is left. Returns 1 on success, 0 otherwise. */
  @Modifying
  @Query("update Product p set p.inventory = p.inventory - :quantity "
      + "where p.id = :id and p.inventory >= :quantity")
  int reduceStock(@Param("id") Long id, @Param("quantity") int quantity);
}
```

### `product-service/src/main/java/com/example/product/JwtFilter.java`

```java
package com.example.product;

import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import javax.crypto.SecretKey;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

/** Runs before every request: no valid token, no access. */
@Component
public class JwtFilter extends OncePerRequestFilter {
  private final SecretKey key;
  private final String issuer;

  public JwtFilter(@Value("${app.jwt.secret}") String secret,
                   @Value("${app.jwt.issuer}") String issuer) {
    this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    this.issuer = issuer;
  }

  @Override
  protected boolean shouldNotFilter(HttpServletRequest request) {
    return request.getRequestURI().equals("/health");
  }

  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                  FilterChain chain) throws ServletException, IOException {
    if (!isValid(request.getHeader("Authorization"))) {
      response.setStatus(401);
      response.setContentType("application/json");
      response.getWriter().write("{\"error\":\"Please log in\"}");
      return;
    }
    chain.doFilter(request, response);
  }

  private boolean isValid(String header) {
    if (header == null || !header.startsWith("Bearer ")) {
      return false;
    }
    try {
      Jwts.parser().verifyWith(key).requireIssuer(issuer).build()
          .parseSignedClaims(header.substring(7));
      return true;
    } catch (JwtException | IllegalArgumentException e) {
      return false;
    }
  }
}
```

### `product-service/src/main/java/com/example/product/RabbitConfig.java`

```java
package com.example.product;

import org.springframework.amqp.core.Binding;
import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.FanoutExchange;
import org.springframework.amqp.core.Queue;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/** Creates the exchange and this service's queue, and connects them. */
@Configuration
public class RabbitConfig {
  public static final String QUEUE = "java.inventory";

  @Bean
  FanoutExchange checkoutExchange() {
    return new FanoutExchange("checkout.events");
  }

  @Bean
  Queue inventoryQueue() {
    return new Queue(QUEUE);
  }

  @Bean
  Binding inventoryBinding() {
    return BindingBuilder.bind(inventoryQueue()).to(checkoutExchange());
  }
}
```

### `product-service/src/main/java/com/example/product/CheckoutEvent.java`

```java
package com.example.product;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import java.util.List;

/** The parts of the checkout.done message that this service needs. */
@JsonIgnoreProperties(ignoreUnknown = true)
public record CheckoutEvent(Long orderId, List<Item> items) {

  @JsonIgnoreProperties(ignoreUnknown = true)
  public record Item(Long productId, int quantity) {}
}
```

### `product-service/src/main/java/com/example/product/InventoryListener.java`

```java
package com.example.product;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.IOException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

/** Java worker: listens for checkout.done and updates stock. */
@Component
public class InventoryListener {
  private static final Logger log = LoggerFactory.getLogger(InventoryListener.class);

  private final ProductRepository products;
  private final ObjectMapper json;

  public InventoryListener(ProductRepository products, ObjectMapper json) {
    this.products = products;
    this.json = json;
  }

  @RabbitListener(queues = RabbitConfig.QUEUE)
  @Transactional
  public void onCheckout(Message message) throws IOException {
    CheckoutEvent event = json.readValue(message.getBody(), CheckoutEvent.class);

    for (CheckoutEvent.Item item : event.items()) {
      if (products.reduceStock(item.productId(), item.quantity()) == 0) {
        log.warn("Order {}: not enough stock for product {}", event.orderId(), item.productId());
      }
    }
    log.info("Processed order {}", event.orderId());
  }
}
```

### `product-service/src/main/java/com/example/product/ProductApplication.java`

```java
package com.example.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductApplication {
  public static void main(String[] args) {
    SpringApplication.run(ProductApplication.class, args);
  }
}
```

### `product-service/src/main/resources/application.yml`

```yaml
server:
  port: 8081

spring:
  application:
    name: product-service
  datasource:
    url: ${JDBC_DATABASE_URL}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 5
      connection-timeout: 20000
  jpa:
    hibernate:
      ddl-auto: none        # schema comes from db/init.sql
    open-in-view: false
  rabbitmq:
    addresses: ${RABBITMQ_URL}
    listener:
      simple:
        default-requeue-rejected: false   # a broken message is dropped, not retried forever

app:
  jwt:
    secret: ${JWT_SECRET}
    issuer: ${JWT_ISSUER:mini-commerce-user-service}
```

### `product-service/pom.xml`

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

  <groupId>com.example</groupId>
  <artifactId>product-service</artifactId>
  <version>1.0.0</version>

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
      <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
    <dependency>
      <groupId>org.postgresql</groupId>
      <artifactId>postgresql</artifactId>
      <scope>runtime</scope>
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
    <finalName>product-service</finalName>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

### `product-service/Dockerfile`

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /build/target/product-service.jar app.jar
USER 10001
EXPOSE 8081
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

### `product-service/.dockerignore`

```text
target
.env
```

## 9. Cart service (Flask, dataset)

All of it is in `app.py`. Checkout has four steps: empty the cart, check stock, save the order, publish the event.

### `cart-service/app.py`

```python
# Cart service: manage the cart and check out.
import json
import os
from decimal import Decimal
from functools import wraps

import dataset
import jwt
import pika
import requests
from flask import Flask, abort, g, jsonify, request

JWT_SECRET = os.environ["JWT_SECRET"]
JWT_ISSUER = os.getenv("JWT_ISSUER", "mini-commerce-user-service")
PRODUCT_URL = os.getenv("PRODUCT_SERVICE_URL", "http://product-service:8081")
RABBITMQ_URL = os.environ["RABBITMQ_URL"]

# ensure_schema=False: tables come from db/init.sql
db = dataset.connect(os.environ["DATABASE_URL"], ensure_schema=False,
                     engine_kwargs={"pool_pre_ping": True})
app = Flask(__name__)


# ---------- helpers ----------
@app.errorhandler(400)
@app.errorhandler(404)
@app.errorhandler(409)
def show_error(error):
    return jsonify(error=error.description), error.code


def require_login(view):
    @wraps(view)
    def wrapper(*args, **kwargs):
        token = request.headers.get("Authorization", "").replace("Bearer ", "")
        try:
            claims = jwt.decode(token, JWT_SECRET, algorithms=["HS256"], issuer=JWT_ISSUER)
        except jwt.InvalidTokenError:
            return jsonify(error="Please log in"), 401
        g.user_id = int(claims["sub"])
        return view(*args, **kwargs)
    return wrapper


def get_product(product_id):
    """Ask the product service, passing along the user's token."""
    response = requests.get(
        f"{PRODUCT_URL}/api/products/{product_id}",
        headers={"Authorization": request.headers["Authorization"]},
        timeout=5,
    )
    if response.status_code == 404:
        abort(404, "Product not found")
    response.raise_for_status()
    return response.json()


def send_checkout_event(event):
    """Publish to the fanout exchange: every bound queue gets a copy."""
    connection = pika.BlockingConnection(pika.URLParameters(RABBITMQ_URL))
    channel = connection.channel()
    channel.exchange_declare("checkout.events", exchange_type="fanout", durable=True)
    # create both queues here too, so nothing is lost if a worker has not started yet
    for queue in ("node.email", "java.inventory"):
        channel.queue_declare(queue, durable=True)
        channel.queue_bind(queue, "checkout.events")
    channel.basic_publish("checkout.events", "", json.dumps(event),
                          pika.BasicProperties(delivery_mode=2))
    connection.close()


# ---------- routes ----------
@app.get("/health")
def health():
    return jsonify(ok=True)


@app.get("/api/cart")
@require_login
def view_cart():
    with db:
        rows = db["cart_items"].find(user_id=g.user_id, order_by="product_id")
        items = [{"productId": r["product_id"], "quantity": r["quantity"]} for r in rows]
    return jsonify(items)


@app.post("/api/cart")
@require_login
def add_to_cart():
    body = request.get_json(silent=True) or {}
    try:
        product_id = int(body["productId"])
        quantity = int(body.get("quantity", 1))
    except (KeyError, TypeError, ValueError):
        abort(400, "productId is required")
    if quantity < 1:
        abort(400, "quantity must be at least 1")
    get_product(product_id)  # makes sure the product exists

    with db:
        # insert a new line, or increase the quantity of an existing one
        list(db.query(
            "INSERT INTO cart_items (user_id, product_id, quantity) "
            "VALUES (:user_id, :product_id, :quantity) "
            "ON CONFLICT (user_id, product_id) "
            "DO UPDATE SET quantity = cart_items.quantity + :quantity RETURNING id",
            user_id=g.user_id, product_id=product_id, quantity=quantity,
        ))
    return jsonify(message="Added to cart"), 201


@app.delete("/api/cart/<int:product_id>")
@require_login
def remove_from_cart(product_id):
    with db:
        db["cart_items"].delete(user_id=g.user_id, product_id=product_id)
    return jsonify(message="Removed")


@app.post("/api/checkout")
@require_login
def checkout():
    with db:  # one transaction: any error below puts the cart back
        # 1. take the items out of the cart
        items = list(db.query(
            "DELETE FROM cart_items WHERE user_id = :user_id RETURNING product_id, quantity",
            user_id=g.user_id,
        ))
        if not items:
            abort(400, "Your cart is empty")

        # 2. check stock and add up the total
        total = Decimal("0")
        lines = []
        for item in items:
            product = get_product(item["product_id"])
            if product["inventory"] < item["quantity"]:
                abort(409, f"Not enough stock for {product['name']}")
            total += Decimal(str(product["price"])) * item["quantity"]
            lines.append({"productId": item["product_id"], "quantity": item["quantity"]})

        # 3. save the order
        order_id = db["orders"].insert(
            {"user_id": g.user_id, "items": json.dumps(lines), "total": total})

    # 4. tell the workers
    send_checkout_event({"orderId": order_id, "userId": g.user_id,
                         "total": f"{total:.2f}", "items": lines})
    return jsonify(orderId=order_id, total=f"{total:.2f}"), 201
```

### `cart-service/requirements.txt`

```text
Flask==3.1.0
gunicorn==23.0.0
dataset==2.0.0
psycopg2-binary==2.9.10
PyJWT==2.10.1
pika==1.3.2
requests==2.32.3
```

### `cart-service/Dockerfile`

```dockerfile
FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY *.py ./
USER 10001
EXPOSE 5000
CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:5000", "--access-logfile", "-", "app:app"]
```

### `cart-service/.dockerignore`

```text
__pycache__
.venv
.env
```

## 10. React frontend

It calls the same APIs and checks the mock inbox every 3 seconds.

### `frontend/src/main.jsx`

```jsx
import React, { useCallback, useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
import { api } from "./api.js";
import "./styles.css";

function Login({ onLogin, setMessage }) {
  const [email, setEmail] = useState("demo@example.com");
  const [password, setPassword] = useState("password123");

  async function submit(action) {
    try {
      const data = await api(`/auth/${action}`, { method: "POST", body: { email, password } });
      setMessage(`Signed in as ${data.email}`);
      onLogin(data.token);
    } catch (err) {
      setMessage(err.message);
    }
  }

  return (
    <form onSubmit={e => { e.preventDefault(); submit("login"); }}>
      <h2>Login / Register</h2>
      <input type="email" value={email} onChange={e => setEmail(e.target.value)} aria-label="Email" />
      <input type="password" value={password} onChange={e => setPassword(e.target.value)} aria-label="Password" />
      <button type="submit">Login</button>
      <button type="button" onClick={() => submit("register")}>Register</button>
    </form>
  );
}

function Shop({ token, onLogout, setMessage }) {
  const [products, setProducts] = useState([]);
  const [cart, setCart] = useState([]);
  const [emails, setEmails] = useState([]);
  const [busy, setBusy] = useState(false);

  const fail = useCallback(err => {
    if (err.status === 401) onLogout();
    setMessage(err.message);
  }, [onLogout, setMessage]);

  const refresh = useCallback(async () => {
    try {
      const [list, current] = await Promise.all([
        api("/products", { token }),
        api("/cart", { token })
      ]);
      setProducts(list);
      setCart(current);
    } catch (err) {
      fail(err);
    }
  }, [token, fail]);

  useEffect(() => { refresh(); }, [refresh]);

  // check the mock inbox (and stock) every 3 seconds
  useEffect(() => {
    const timer = setInterval(async () => {
      try {
        setEmails(await api("/notifications", { token }));
        await refresh();
      } catch (err) {
        fail(err);
      }
    }, 3000);
    return () => clearInterval(timer);
  }, [token, refresh, fail]);

  async function act(work) {
    setBusy(true);
    try {
      await work();
      await refresh();
    } catch (err) {
      fail(err);
    } finally {
      setBusy(false);
    }
  }

  const add = productId => act(async () => {
    await api("/cart", { token, method: "POST", body: { productId, quantity: 1 } });
    setMessage("Added to cart");
  });

  const remove = productId => act(async () => {
    await api(`/cart/${productId}`, { token, method: "DELETE" });
    setMessage("Removed from cart");
  });

  const checkout = () => act(async () => {
    const order = await api("/checkout", { token, method: "POST" });
    setMessage(`Order #${order.orderId} placed. Total $${order.total}`);
  });

  const nameOf = id => products.find(p => p.id === id)?.name || `Product #${id}`;

  return (
    <>
      <button onClick={onLogout}>Logout</button>

      <h2>Products <button onClick={refresh}>Refresh</button></h2>
      {products.map(p => (
        <div className="row" key={p.id}>
          <span><b>{p.name}</b> · ${Number(p.price).toFixed(2)} · stock {p.inventory}</span>
          <button disabled={busy || p.inventory === 0} onClick={() => add(p.id)}>Add to cart</button>
        </div>
      ))}

      <h2>Cart</h2>
      {cart.length === 0 && <p>Your cart is empty.</p>}
      {cart.map(item => (
        <div className="row" key={item.productId}>
          <span>{nameOf(item.productId)} × {item.quantity}</span>
          <button disabled={busy} onClick={() => remove(item.productId)}>Remove</button>
        </div>
      ))}
      <button disabled={busy || cart.length === 0} onClick={checkout}>Checkout</button>

      <h2>Mock inbox</h2>
      {emails.length === 0 && <p>No emails yet.</p>}
      {emails.map(n => <div className="mail" key={n.orderId}>{n.message}</div>)}
    </>
  );
}

function App() {
  const [token, setToken] = useState(() => localStorage.getItem("token") || "");
  const [message, setMessage] = useState("");

  const login = value => {
    localStorage.setItem("token", value);
    setToken(value);
  };
  const logout = useCallback(() => {
    localStorage.removeItem("token");
    setToken("");
    setMessage("Signed out");
  }, []);

  return (
    <main>
      <h1>Mini Commerce</h1>
      <p role="status">{message}</p>
      {token
        ? <Shop token={token} onLogout={logout} setMessage={setMessage} />
        : <Login onLogin={login} setMessage={setMessage} />}
    </main>
  );
}

createRoot(document.getElementById("root")).render(<App />);
```

### `frontend/src/api.js`

```js
// One helper for every call. nginx (or Vite) forwards /api to the gateway.
export async function api(path, { token, method = "GET", body } = {}) {
  const headers = {};
  if (token) headers.Authorization = `Bearer ${token}`;
  if (body) headers["Content-Type"] = "application/json";

  const response = await fetch(`/api${path}`, {
    method,
    headers,
    body: body ? JSON.stringify(body) : undefined
  });
  const data = await response.json().catch(() => ({}));
  if (!response.ok) {
    const error = new Error(data.error || `Request failed (${response.status})`);
    error.status = response.status;
    throw error;
  }
  return data;
}
```

### `frontend/src/styles.css`

```css
body { font-family: system-ui, sans-serif; margin: 0; color: #1f2933; }
main { max-width: 720px; margin: 32px auto; padding: 0 16px; }
input, button { font: inherit; padding: 6px 12px; margin: 0 8px 8px 0; }
.row { display: flex; justify-content: space-between; align-items: center; gap: 12px;
       border-bottom: 1px solid #ddd; padding: 10px 0; }
.row button { margin: 0; white-space: nowrap; }
.mail { background: #eef6ff; border-left: 4px solid #2f80ed; padding: 10px; margin-bottom: 8px; }
```

### `frontend/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mini Commerce</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### `frontend/vite.config.js`

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    // "npm run dev": send API calls to the gateway running in Docker
    proxy: { "/api": "http://localhost:8080" }
  }
});
```

### `frontend/package.json`

```json
{
  "name": "mini-commerce-frontend",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^6.0.7"
  }
}
```

### `frontend/nginx.conf`

```nginx
server {
  listen 80;
  server_name _;
  root /usr/share/nginx/html;
  index index.html;

  location /api/ {
    proxy_pass http://api-gateway:8080;
    proxy_set_header Host $host;
  }

  location / {
    try_files $uri $uri/ /index.html;
  }
}
```

### `frontend/Dockerfile`

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY index.html vite.config.js ./
COPY src ./src
RUN npm run build

FROM nginx:1.28-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

### `frontend/.dockerignore`

```text
node_modules
dist
.env
npm-debug.log
```

## 11. Run with Docker Compose

### `docker-compose.yml`

```yaml
name: mini-commerce

x-jwt: &jwt
  JWT_SECRET: ${JWT_SECRET:?set JWT_SECRET in .env}
  JWT_ISSUER: ${JWT_ISSUER:-mini-commerce-user-service}

services:
  rabbitmq:
    image: rabbitmq:4.3-management
    hostname: rabbitmq
    restart: unless-stopped
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER:?}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:?}
    ports:
      - "127.0.0.1:15672:15672"
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "check_port_connectivity"]
      interval: 10s
      timeout: 10s
      retries: 12
      start_period: 20s

  user-service:
    build: ./user-service
    image: mini-commerce/user-service:1.0
    restart: unless-stopped
    environment:
      <<: *jwt
      DATABASE_URL: ${DATABASE_URL:?}
      WORKER_SECRET: ${WORKER_SECRET:?}

  node-worker:
    image: mini-commerce/user-service:1.0
    command: ["node", "src/worker.js"]
    pull_policy: never   # image is built by the service above
    restart: unless-stopped
    environment:
      RABBITMQ_URL: ${RABBITMQ_URL:?}
      WORKER_SECRET: ${WORKER_SECRET:?}
      USER_SERVICE_URL: http://user-service:3001
    depends_on:
      rabbitmq: { condition: service_healthy }
      user-service: { condition: service_started }

  product-service:
    build: ./product-service
    image: mini-commerce/product-service:1.0
    restart: unless-stopped
    environment:
      <<: *jwt
      JDBC_DATABASE_URL: ${JDBC_DATABASE_URL:?}
      DB_USER: ${DB_USER:?}
      DB_PASSWORD: ${DB_PASSWORD:?}
      RABBITMQ_URL: ${RABBITMQ_URL:?}
    depends_on:
      rabbitmq: { condition: service_healthy }

  cart-service:
    build: ./cart-service
    image: mini-commerce/cart-service:1.0
    restart: unless-stopped
    environment:
      <<: *jwt
      DATABASE_URL: ${DATABASE_URL:?}
      PRODUCT_SERVICE_URL: http://product-service:8081
      RABBITMQ_URL: ${RABBITMQ_URL:?}
    depends_on:
      rabbitmq: { condition: service_healthy }

  api-gateway:
    build: ./api-gateway
    image: mini-commerce/api-gateway:1.0
    restart: unless-stopped
    environment:
      <<: *jwt
      USER_SERVICE_URL: http://user-service:3001
      PRODUCT_SERVICE_URL: http://product-service:8081
      CART_SERVICE_URL: http://cart-service:5000
    ports:
      - "127.0.0.1:8080:8080"
    depends_on: [user-service, product-service, cart-service]

  frontend:
    build: ./frontend
    image: mini-commerce/frontend:1.0
    restart: unless-stopped
    ports:
      - "3000:80"
    depends_on: [api-gateway]

volumes:
  rabbitmq-data:
```

```bash
# only if you ran the earlier version: removes the old RabbitMQ queues
docker compose down -v --remove-orphans

docker compose up --build -d
docker compose ps
docker compose logs -f node-worker product-service cart-service
```

Open <http://localhost:3000>, register, add a product and check out.

## 12. Smoke test

```bash
chmod +x scripts/smoke-test.sh
./scripts/smoke-test.sh
```

### `scripts/smoke-test.sh`

```bash
#!/usr/bin/env bash
# Register, add to cart, check out, read the mock email.
# Usage: ./scripts/smoke-test.sh [base-url]
set -euo pipefail
BASE="${1:-http://localhost:8080}"
json() { python3 -c "import json,sys; print(json.load(sys.stdin)$1)"; }

echo "1. register"
TOKEN=$(curl -fsS "$BASE/api/auth/register" -H 'Content-Type: application/json' \
  -d "{\"email\":\"test$(date +%s)@example.com\",\"password\":\"password123\"}" | json '["token"]')
AUTH="Authorization: Bearer $TOKEN"

echo "2. list products"
BEFORE=$(curl -fsS "$BASE/api/products" -H "$AUTH" | json '[0]["inventory"]')
ID=$(curl -fsS "$BASE/api/products" -H "$AUTH" | json '[0]["id"]')

echo "3. add to cart"
curl -fsS "$BASE/api/cart" -H "$AUTH" -H 'Content-Type: application/json' \
  -d "{\"productId\":$ID}"; echo

echo "4. check out"
curl -fsS -X POST "$BASE/api/checkout" -H "$AUTH"; echo

echo "5. wait for both workers"
sleep 5
curl -fsS "$BASE/api/notifications" -H "$AUTH" | grep "Mock email"; echo
AFTER=$(curl -fsS "$BASE/api/products/$ID" -H "$AUTH" | json '["inventory"]')
echo "stock: $BEFORE -> $AFTER"
[ "$AFTER" -lt "$BEFORE" ]
echo "ALL CHECKS PASSED"
```

## 13. Deploy to Kubernetes

Traffic enters through the `frontend` LoadBalancer; everything else is internal.

### Step 1: Build and push images

`--platform linux/amd64` matters if you build on an Apple Silicon machine and your nodes are x86.

```bash
REG=registry.digitalocean.com/YOUR_REGISTRY_NAME   # or any registry

for svc in user-service product-service cart-service api-gateway frontend; do
  docker build --platform linux/amd64 -t $REG/$svc:1.0 ./$svc
  docker push $REG/$svc:1.0
done
```

Log in to the registry first (`docker login`, or `doctl registry login` on DigitalOcean). The cluster also needs pull access; on DigitalOcean, connect the registry to the cluster in the control panel.

### Step 2: Point the manifests at your registry

In `k8s/kustomization.yaml`, replace every `YOUR_REGISTRY` with the value of `REG`.

### Step 3: Create the namespace and secret

Run `db/init.sql` on Neon if you have not already. The secret is built from your `.env`, so no credentials are written into YAML.

```bash
kubectl apply -f k8s/namespace.yaml
kubectl -n mini-commerce create secret generic commerce-secrets --from-env-file=.env
```

### Step 4: Apply and watch

```bash
kubectl apply -k k8s/
kubectl -n mini-commerce get pods -w
kubectl -n mini-commerce get svc frontend      # wait for EXTERNAL-IP
```

Open `http://EXTERNAL-IP`, or test with `./scripts/smoke-test.sh http://EXTERNAL-IP`.

On a local cluster without a load balancer:

```bash
kubectl -n mini-commerce port-forward svc/frontend 3000:80
```

The LoadBalancer serves plain HTTP. Put TLS in front of it (Ingress or Gateway API with cert-manager) before sending real passwords.

### Day-two commands

```bash
kubectl -n mini-commerce logs deploy/api-gateway -f
kubectl -n mini-commerce logs deploy/node-worker -f
kubectl -n mini-commerce describe pod -l app=product-service
kubectl -n mini-commerce port-forward svc/rabbitmq 15672:15672
kubectl -n mini-commerce rollout restart deploy/cart-service
kubectl delete namespace mini-commerce        # remove everything
```

After changing `.env`, delete and recreate the secret, then restart the deployments. RabbitMQ keeps its original password on its volume, so changing it also requires changing it inside RabbitMQ.

### Manifests

### `k8s/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: mini-commerce
resources:
  - namespace.yaml
  - rabbitmq.yaml
  - user.yaml
  - product.yaml
  - cart.yaml
  - api-gateway.yaml
  - frontend.yaml
# Replace YOUR_REGISTRY, e.g. registry.digitalocean.com/my-registry
images:
  - { name: mini-commerce/user-service, newName: YOUR_REGISTRY/user-service, newTag: "1.0" }
  - { name: mini-commerce/product-service, newName: YOUR_REGISTRY/product-service, newTag: "1.0" }
  - { name: mini-commerce/cart-service, newName: YOUR_REGISTRY/cart-service, newTag: "1.0" }
  - { name: mini-commerce/api-gateway, newName: YOUR_REGISTRY/api-gateway, newTag: "1.0" }
  - { name: mini-commerce/frontend, newName: YOUR_REGISTRY/frontend, newTag: "1.0" }
```

### `k8s/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mini-commerce
```

### `k8s/rabbitmq.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
spec:
  selector: { app: rabbitmq }
  ports:
    - { name: amqp, port: 5672, targetPort: 5672 }
    - { name: management, port: 15672, targetPort: 15672 }
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: rabbitmq
spec:
  serviceName: rabbitmq
  replicas: 1
  selector:
    matchLabels: { app: rabbitmq }
  template:
    metadata:
      labels: { app: rabbitmq }
    spec:
      enableServiceLinks: false   # avoids a clashing RABBITMQ_PORT variable
      securityContext: { fsGroup: 999 }
      containers:
        - name: rabbitmq
          image: rabbitmq:4.3-management
          ports:
            - containerPort: 5672
            - containerPort: 15672
          env:
            - name: RABBITMQ_DEFAULT_USER
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: RABBITMQ_USER } }
            - name: RABBITMQ_DEFAULT_PASS
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: RABBITMQ_PASSWORD } }
          readinessProbe:
            exec: { command: ["rabbitmq-diagnostics", "-q", "check_port_connectivity"] }
            initialDelaySeconds: 20
            periodSeconds: 15
            timeoutSeconds: 10
          resources:
            requests: { cpu: 100m, memory: 384Mi }
            limits: { memory: 768Mi }
          volumeMounts:
            - { name: data, mountPath: /var/lib/rabbitmq }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 1Gi } }
```

### `k8s/user.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector: { app: user-service }
  ports: [{ port: 3001, targetPort: 3001 }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 1
  selector:
    matchLabels: { app: user-service }
  template:
    metadata:
      labels: { app: user-service }
    spec:
      enableServiceLinks: false
      containers:
        - name: user-service
          image: mini-commerce/user-service:1.0
          ports: [{ containerPort: 3001 }]
          env:
            - name: JWT_SECRET
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_SECRET } }
            - name: JWT_ISSUER
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_ISSUER } }
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: DATABASE_URL } }
            - name: WORKER_SECRET
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: WORKER_SECRET } }
          readinessProbe:
            httpGet: { path: /health, port: 3001 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 3001 }
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests: { cpu: 50m, memory: 96Mi }
            limits: { memory: 256Mi }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-worker
spec:
  replicas: 1
  selector:
    matchLabels: { app: node-worker }
  template:
    metadata:
      labels: { app: node-worker }
    spec:
      enableServiceLinks: false
      containers:
        - name: node-worker
          image: mini-commerce/user-service:1.0
          command: ["node", "src/worker.js"]
          env:
            - name: RABBITMQ_URL
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: RABBITMQ_URL } }
            - name: WORKER_SECRET
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: WORKER_SECRET } }
            - { name: USER_SERVICE_URL, value: "http://user-service:3001" }
          resources:
            requests: { cpu: 50m, memory: 96Mi }
            limits: { memory: 256Mi }
```

### `k8s/product.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector: { app: product-service }
  ports: [{ port: 8081, targetPort: 8081 }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 1
  selector:
    matchLabels: { app: product-service }
  template:
    metadata:
      labels: { app: product-service }
    spec:
      enableServiceLinks: false
      containers:
        - name: product-service
          image: mini-commerce/product-service:1.0
          ports: [{ containerPort: 8081 }]
          env:
            - name: JWT_SECRET
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_SECRET } }
            - name: JWT_ISSUER
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_ISSUER } }
            - name: JDBC_DATABASE_URL
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JDBC_DATABASE_URL } }
            - name: DB_USER
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: DB_USER } }
            - name: DB_PASSWORD
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: DB_PASSWORD } }
            - name: RABBITMQ_URL
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: RABBITMQ_URL } }
          startupProbe:
            httpGet: { path: /health, port: 8081 }
            periodSeconds: 5
            failureThreshold: 36
          readinessProbe:
            httpGet: { path: /health, port: 8081 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 8081 }
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests: { cpu: 50m, memory: 384Mi }
            limits: { memory: 768Mi }
```

### `k8s/cart.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cart-service
spec:
  selector: { app: cart-service }
  ports: [{ port: 5000, targetPort: 5000 }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cart-service
spec:
  replicas: 1
  selector:
    matchLabels: { app: cart-service }
  template:
    metadata:
      labels: { app: cart-service }
    spec:
      enableServiceLinks: false
      containers:
        - name: cart-service
          image: mini-commerce/cart-service:1.0
          ports: [{ containerPort: 5000 }]
          env:
            - name: JWT_SECRET
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_SECRET } }
            - name: JWT_ISSUER
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_ISSUER } }
            - name: DATABASE_URL
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: DATABASE_URL } }
            - name: RABBITMQ_URL
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: RABBITMQ_URL } }
            - { name: PRODUCT_SERVICE_URL, value: "http://product-service:8081" }
          readinessProbe:
            httpGet: { path: /health, port: 5000 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 5000 }
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests: { cpu: 50m, memory: 128Mi }
            limits: { memory: 384Mi }
```

### `k8s/api-gateway.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-gateway
spec:
  selector: { app: api-gateway }
  ports: [{ port: 8080, targetPort: 8080 }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 1
  selector:
    matchLabels: { app: api-gateway }
  template:
    metadata:
      labels: { app: api-gateway }
    spec:
      enableServiceLinks: false
      containers:
        - name: api-gateway
          image: mini-commerce/api-gateway:1.0
          ports: [{ containerPort: 8080 }]
          env:
            - name: JWT_SECRET
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_SECRET } }
            - name: JWT_ISSUER
              valueFrom: { secretKeyRef: { name: commerce-secrets, key: JWT_ISSUER } }
            - { name: USER_SERVICE_URL, value: "http://user-service:3001" }
            - { name: PRODUCT_SERVICE_URL, value: "http://product-service:8081" }
            - { name: CART_SERVICE_URL, value: "http://cart-service:5000" }
          readinessProbe:
            httpGet: { path: /health, port: 8080 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /health, port: 8080 }
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests: { cpu: 50m, memory: 96Mi }
            limits: { memory: 256Mi }
```

### `k8s/frontend.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: LoadBalancer
  selector: { app: frontend }
  ports: [{ port: 80, targetPort: 80 }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels: { app: frontend }
  template:
    metadata:
      labels: { app: frontend }
    spec:
      enableServiceLinks: false
      containers:
        - name: frontend
          image: mini-commerce/frontend:1.0
          ports: [{ containerPort: 80 }]
          readinessProbe:
            httpGet: { path: /, port: 80 }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /, port: 80 }
            initialDelaySeconds: 15
            periodSeconds: 20
          resources:
            requests: { cpu: 50m, memory: 32Mi }
            limits: { memory: 128Mi }
```

## 14. If something fails

| Problem | Check |
|---|---|
| `401` | Same `JWT_SECRET` everywhere; tokens last 1 hour, so log in again |
| `502` | `docker compose ps`, then that service's logs |
| `PRECONDITION_FAILED` | Old queues: `docker compose down -v` |
| Java cannot reach the database | Format of `JDBC_DATABASE_URL` |
| No email or stock change | Logs of `node-worker` and `product-service` |

## 15. What the simple version leaves out

- If RabbitMQ is down just after an order is saved, the event is lost and the API returns an error although the order exists.
- A message delivered twice would reduce stock twice.
- If stock runs out between checkout and the Java worker, the worker only logs a warning.
- There is no rate limiting, so add it before going public.
- The inbox needs a single user-service copy.

The earlier, longer guide handles the first, second and fourth of these.

## 16. What was tested

The gateway, user API and React flow ran together in a headless browser against mock product and cart backends, with stand-ins for Express, `pg`, `bcryptjs` and `jsonwebtoken`. Cart logic ran with a stand-in for `dataset` and a mocked publisher. The schema and cart SQL ran on PostgreSQL 16. Compose and YAML files parse.

**Not run:** Spring Boot compile, Docker builds, RabbitMQ, Neon, the real packages above, and Kubernetes.