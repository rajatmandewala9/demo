# API, Streaming & Message Queue Client — Architecture

## 1. Runtime, Build & Compatibility Baseline
- **Minimum Java Version:** Java 17 (`<maven.compiler.release>17</maven.compiler.release>`), forward-compatible with newer JDK runtimes (Java 21, 25, and later).
  - Use only standard Java 17 language features and JDK 17 standard APIs.
  - Do **not** use Java 21+ APIs (such as Virtual Threads or `SequencedCollection`) in compiled source files.
  - Do **not** use removed/restricted JVM APIs (`SecurityManager`, `Thread.stop()`, or internal `sun.*` packages).
- **Build Tool:** Apache Maven multi-module build with centralized `<dependencyManagement>` in the root `pom.xml`. Always verify builds with `mvn test-compile` or `mvn clean verify`.
- **Zero-Cloud Policy:** 100% offline/local by default. No login, sign-up, cloud sync servers, telemetry, analytics beacons, or background update checks.

## 2. Root Folders, Persistence, Security & Logging
On startup, the application ensures these root directories exist:
- `data/`: Stores all collections, folders, requests, environments, SSL certificates/keystores, and saved broker profiles locally (with support for opening any other local/Git folder).
  - All writes to `data/` must be **atomic** (write to a temporary file, then `Files.move(..., StandardCopyOption.ATOMIC_MOVE, StandardCopyOption.REPLACE_EXISTING)`).
  - Sensitive values (`secret: true` variables, tokens, passwords, SASL/broker credentials) are masked in UI/logs and encrypted at rest (AES-GCM with a local key/passphrase option).
- `logs/`: Stores application trace/diagnostic logs using SLF4J + Logback (`logback.xml`) with **daily rolling file generation** (`TimeBasedRollingPolicy`, e.g., `app-%d{yyyy-MM-dd}.log` and active `app.log`), `maxHistory=30`, and `totalSizeCap=500MB`.
  - A custom Logback `SecretMasker` converter must mask secrets/tokens/credentials before writing log lines to disk.
- **JSON-Only Collection Import / Export:** All collection import and export operations use **JSON** format exclusively (native JSON format and Postman Collection v2.1 JSON; OpenAPI 3.0/3.1 and Swagger 2.0 JSON from local files or remote Swagger/OpenAPI URLs; plus raw `cURL` command parsing into HTTP requests).

## 3. Multi-Module Structure & Package Boundaries
Dependencies point strictly toward `client-core` with zero circular dependencies:

- `client-core` (`com.apiclient.core`)
  - Domain models (`HttpRequestModel`, `GraphQlRequestModel`, `WebSocketRequestModel`, `GrpcRequestModel`, body/auth configs, `CollectionModel`, `FolderModel`, `EnvironmentModel`, Markdown docs, MQ broker profiles).
  - Scoped variable resolver (`Local` > `Environment` > `Collection` > `Global`) with `{{variable}}` interpolation and `secret: true` masking.
  - Atomic local persistence under `data/`, secret encryption/masking, and `JsonImportExportService` (JSON import/export, Swagger/OpenAPI URL & file import, Postman v2.1 JSON, cURL parser).
  - *Must not depend on `client-ui` or transport/broker implementations.*

- `protocol-http` (`com.apiclient.protocol.http`)
  - Depends on `client-core`.
  - HTTP/REST client (OkHttp) supporting all HTTP methods, query/headers/body/auth types (including OAuth2 and AWS SigV4), custom SSL/TLS (trust toggle, `.pem`/`.pfx` client certs), HTTP/SOCKS proxies, XXE-safe XML handling, and `EventListener` phase timing (DNS, TCP, TLS, TTFB, total).
  - Code snippet generator (`cURL`, `fetch`, `Axios`, Python `requests`, Go `net/http`).
  - `GraphQlClient` (queries, mutations, introspection), `WebSocketSessionManager` (connect/disconnect/auto-reconnect/history), and `GrpcDynamicClient` (dynamic `.proto` descriptor loading, Unary & Server-Streaming RPCs, JSON conversion).

- `runner-engine` (`com.apiclient.runner`)
  - Depends on `client-core` and `protocol-http`.
  - Declarative `AssertionRule` evaluator (status, timing, headers, JSONPath/XPath expressions).
  - Sandboxed Java 17–compatible JS scripting (`Pre-request` & `Post-response` with `pm` API: `pm.response`, `pm.environment`, `pm.variables`, `pm.test`, `pm.expect`) and no-code response variable extractors for request chaining.
  - Collection runner supporting **Sequential** (with configurable per-request delay) and **Parallel** execution (Java 17 `ExecutorService` + `CompletableFuture` + `Semaphore`), iterations, CSV/JSON data-driven datasets, `RetryPolicy`, `PollingConfig`, and JSON + JUnit XML report export.

- `protocol-mq` (`com.apiclient.protocol.mq`)
  - Depends on `client-core`.
  - Unified `MessageBrokerClient` interface (`connect`, `disconnect`, `publish`, `subscribe`, `unsubscribe`, callbacks).
  - `KafkaBrokerClient` (bootstrap brokers, SSL/TLS, SASL PLAIN/SCRAM-SHA-256/SCRAM-SHA-512, producer partition/key/headers/compression/acks/`{{$uuid}}`/`{{$timestamp}}`/offset & latency ack, consumer `group.id`/earliest/latest/partition+offset/auto or manual commit, topic metadata).
  - `RabbitMqBrokerClient` (host/URI/vhost/TLS, exchange/routing-key/headers/properties, queue consume with auto/manual ack/nack) and `MqttBrokerClient` (broker URL/clientId/cleanSession/TLS, QoS 0/1/2, retain, wildcard `+`/`#` subscriptions).
  - Ring-buffered / time-batched stream dispatcher (e.g., ~150ms flush interval, bounded capacity) to prevent UI freezes and `OutOfMemoryError`.

- `client-ui` (`com.apiclient.ui`)
  - Depends on `client-core`, `protocol-http`, `runner-engine`, and `protocol-mq`.
  - JavaFX 21 desktop application (compatible with Java 17+) styled with `postman-dark.css` (default) and `postman-light.css` matching Postman's layout, method badges, and accent colors (`#FF6C37` orange, `#0265D2` Send blue).
  - Includes top bar (with JSON file, Swagger/OpenAPI URL, and cURL import modal), left icon rail, collapsible collection/environment sidebar, tabbed request/stream editor (`Params`, `Authorization`, `Headers`, `Body`, `Scripts`, `Assertions`, `Docs`), split response pane (`Body` Pretty/Raw/Preview + size guard/save-to-disk, `Cookies`, `Headers`, `Test Results`, status/timing/size pills), right utility bar (`Docs`, `Code Snippets`, `Request Info`), Collection Runner view, and Message Queue Producer/Consumer view.
  - Includes global uncaught exception handler logging to `logs/app.log` and graceful resource shutdown on exit.

## 4. Threading & Lifecycle Rules
- Never execute blocking network, gRPC, WebSocket, file I/O, or Kafka/RabbitMQ/MQTT poll loops on the JavaFX Application Thread.
- Run background tasks via `ExecutorService` / JavaFX `Task` / `CompletableFuture`, marshaling UI updates with `Platform.runLater(...)`.
- Cleanly close all executors, HTTP clients, gRPC channels, WebSocket sessions, and broker connections on application shutdown.
