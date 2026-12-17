Build a complete, production-ready, modular Java + Maven desktop API, streaming, and message-queue testing client application in this workspace.

### 1. Runtime, Build & Compatibility Constraints
- **Java Version:** Strictly compile targeting a **minimum Java 17 baseline** (`<maven.compiler.release>17</maven.compiler.release>`) while remaining forward-compatible with newer Java runtimes (Java 21, 25, and later).
  - Use only standard Java 17 language features and JDK 17 standard APIs (do NOT use Java 21+ APIs such as Virtual Threads or `SequencedCollection` in shared/compiled sources).
  - Avoid deprecated/removed or restricted JVM APIs (`SecurityManager`, `Thread.stop()`, `sun.*` internals).
- **Zero-Cloud Architecture:** 100% offline/local by default. No login, sign-up, cloud sync servers, telemetry, analytics beacons, or background update checks.
- **Root Folder Structure (Mandatory):** On startup, ensure the following two folders exist in the application's root directory:
  1. `data/` — stores all collections, folders, requests, environments, SSL certs, and saved broker profiles locally (with support for opening any other local/Git folder if desired).
  2. `logs/` — stores application trace/diagnostic logs configured with **daily rolling file generation** (Logback/SLF4J `TimeBasedRollingPolicy`, e.g., `logs/app-2026-12-17.log` and active `logs/app.log`) with `maxHistory=30` and `totalSizeCap=500MB`.
- **Build Tool:** Apache Maven multi-module project with clean dependency direction (`client-ui` -> `runner-engine`, `protocol-http`, `protocol-mq` -> `client-core`, with no circular dependencies) and centralized `<dependencyManagement>` in the root `pom.xml`.
- **Collection Import / Export Rule:** All collection import and export operations MUST use **JSON format** exclusively.

### 2. Multi-Module Structure & Features to Implement

#### Module 1: `client-core` (`com.apiclient.core`)
- **Domain Models:**
  - Requests for HTTP/REST (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`), GraphQL (query, variables, schema introspection endpoint), WebSocket (URL, headers, auto-reconnect), and gRPC (`.proto` file path, service, method, metadata).
  - Body types: JSON, XML, Form-Data, URL-Encoded, Raw text, and Binary file path.
  - Auth types: None, Bearer Token, Basic Auth, API Key (header or query param), OAuth 2.0 (client credentials / token config), Digest Auth, and AWS Signature v4.
  - Collections, folders, Markdown documentation on collections/folders/requests, and saved MQ broker profiles.
- **Scoped Variables & Interpolation:**
  - Scopes with precedence: `Local` > `Environment` > `Collection` > `Global`.
  - Interpolate `{{variable_name}}` placeholders and support secret masking flags (`secret: true`) so sensitive values are masked in UI and logs.
- **Local Persistence, Atomic Writes & Logging:**
  - Save all collections, folders, requests, and environments inside the root `data/` folder in human-readable files (YAML/JSON) so workspaces are offline and Git-friendly.
  - Write all `data/` files atomically (write to `.tmp`, then `Files.move(..., ATOMIC_MOVE, REPLACE_EXISTING)`) so crashes never corrupt files.
  - Encrypt sensitive values at rest inside `data/` (AES-GCM with local key/passphrase option) while keeping non-sensitive request definitions readable.
  - Configure SLF4J + Logback (`logback.xml`) with a custom `SecretMasker` converter so secrets, tokens, passwords, keystores, and SASL credentials are never written in plaintext to `logs/`.
- **Import / Export (JSON Format):**
  - Implement `JsonImportExportService` so all collection import and export actions use **JSON format** only.
  - Import collections from **JSON** files: Postman Collection v2.1 JSON (plus Postman Environment JSON) and native JSON collection format into `CollectionModel` / request / folder models.
  - Import OpenAPI 3.0 / 3.1 and Swagger 2.0 **JSON** specifications from **both local files and remote Swagger/OpenAPI URLs** (HTTP/HTTPS fetch with optional auth headers, custom SSL/TLS verification toggle, and timeout) into structured folders and requests with sample payloads generated from schemas and base URL mapped to `{{baseUrl}}`.
  - Parse raw `cURL` commands (`-X`, `-H`, `-d`, `--data-raw`, `-u`, `-F`, `--insecure`, etc.) into `HttpRequestModel` instances.
  - Export any `CollectionModel` strictly as a formatted **JSON** file (supporting both native JSON collection export and Postman v2.1 JSON format).

#### Module 2: `protocol-http` (`com.apiclient.protocol.http`)
- **HTTP / REST Engine (OkHttp):**
  - Execute requests with query params, headers, all body types, and all Auth models (including AWS SigV4 signing and OAuth2 bearer handling).
  - Support custom SSL/TLS settings: disable/enable SSL verification, load client certificates (`.pem`, `.pfx`/PKCS12), and configure HTTP/SOCKS proxies.
  - Capture response status, headers, cookies, body size, and phase timing breakdown (DNS, TCP, TLS, TTFB, total time) using OkHttp `EventListener`.
  - Disable unsafe XML/XXE parsing when inspecting XML payloads.
- **Code Snippet Generator:**
  - Generate snippets for `cURL`, JavaScript `fetch`, `Axios`, Python `requests`, and `Go` (`net/http`).
- **GraphQL, WebSocket & gRPC:**
  - `GraphQlClient`: Execute queries/mutations and run GraphQL introspection queries.
  - `WebSocketSessionManager`: Connect, disconnect, auto-reconnect, send messages, and record sent/received messages with timestamps.
  - `GrpcDynamicClient`: Dynamically load `.proto` files at runtime using Protobuf descriptors/dynamic messages, list services/methods, and execute Unary and Server-Streaming RPCs with JSON payload conversion.

#### Module 3: `runner-engine` (`com.apiclient.runner`)
- **Declarative Assertions (`AssertionRule`):**
  - Validate status code, response time, headers, and JSONPath/XPath body expressions (`equals`, `contains`, `matchesRegex`, `exists`, `lessThan`).
- **Pre-Request & Post-Response Scripts & Request Chaining:**
  - Java 17–compatible sandboxed JavaScript engine (e.g., Rhino or GraalJS with no filesystem/OS command access) supporting `Pre-request` and `Post-response` scripts with a Postman-like `pm` object (`pm.response`, `pm.environment.get/set`, `pm.variables.get/set`, `pm.test(name, fn)`, `pm.expect(...)`).
  - Include no-code variable extraction rules (JSONPath / header / status capture) so values from one response chain automatically into subsequent requests.
- **Sequential & Parallel Collection Runner:**
  - Support both **Sequential (ordered)** execution (with configurable per-request delay in ms) and **Parallel** execution using a Java 17–compatible `ExecutorService` (`Executors.newFixedThreadPool(...)` / daemon pool with `CompletableFuture`) bounded by a configurable `Semaphore` for concurrency control and iteration counts.
  - Support **Data-Driven Testing** by loading a CSV or JSON dataset file and mapping each row's columns to `{{variable}}` placeholders across iterations.
  - Support per-request `RetryPolicy` (retry count, backoff delay, retry on status or assertion failure) and `PollingConfig` (poll interval and timeout until target assertions pass).
  - Export test run summaries and details (including declarative assertions and script `pm.test` results) to JSON and JUnit XML files.

#### Module 4: `protocol-mq` (`com.apiclient.protocol.mq`)
- **Unified Interface (`MessageBrokerClient`):**
  - Common lifecycle and pub/sub or producer/consumer contract (`connect`, `disconnect`, `publish`, `subscribe`, `unsubscribe`, listener callbacks).
- **Apache Kafka (`KafkaBrokerClient`):**
  - Connect using bootstrap servers, SSL/TLS, and SASL (`PLAIN`, `SCRAM-SHA-256`, `SCRAM-SHA-512`).
  - Produce to topic with optional partition, key, headers, compression (`none`, `gzip`, `snappy`, `lz4`, `zstd`), `acks`, and dynamic variables (`{{$uuid}}`, `{{$timestamp}}`), returning partition, offset, and latency.
  - Consume with `group.id`, seek mode (`earliest`, `latest`, or partition+offset), auto/manual commit toggle, and topic/partition metadata listing.
- **RabbitMQ (`RabbitMqBrokerClient`) & MQTT (`MqttBrokerClient`):**
  - RabbitMQ: Connect with host/URI/vhost/credentials/TLS; publish to exchange + routing key with headers/properties; consume from queue with auto or manual ack/nack.
  - MQTT: Connect with broker URL, client ID, clean session, auth, and TLS; publish with QoS (`0`, `1`, `2`) and retain flag; subscribe to wildcard topics (`+`, `#`).
- **High-Throughput Stream Batcher:**
  - Ring-buffered / time-batched dispatcher (flushing every 150ms, capped max message count e.g. 1,000–10,000) to prevent UI freezing and `OutOfMemoryError` on fast streams.

#### Module 5: `client-ui` (`com.apiclient.ui`)
- Build a JavaFX 21 desktop application (compatible with Java 17 and newer JDKs) with all I/O executed off the JavaFX Application Thread (`Task` / `CompletableFuture` + `Platform.runLater`).
- **Production Guards:**
  - Register a global uncaught exception handler that logs full stack traces to `logs/app.log` and shows a clean error dialog instead of crashing silently.
  - Shut down all `ExecutorService` pools, OkHttp connection pools, WebSocket sessions, gRPC channels, and Kafka/RabbitMQ/MQTT clients cleanly on exit.
  - Cap/lazily render huge response bodies (e.g., > 5–10 MB) with a "Save to Disk" action.
- **Postman-Identical Look & Feel (Exact Layout, Colors & UX):**
  - **Color Themes:** Default **Postman Dark** (`#212121` main background, `#262626` sidebar/panels, `#3B3B3B` borders, `#FF6C37` orange accent, `#0265D2` blue Send button) plus **Postman Light** (`#FFFFFF` / `#F9F9F9` surfaces, `#EDEDED` borders, `#FF6C37` accent).
  - **HTTP Method Color Badges:** `GET` `#0CBB52`, `POST` `#FFB400`, `PUT` `#097BED`, `PATCH` `#9C6ADE`, `DELETE` `#EB2013`, `HEAD`/`OPTIONS` teal/gray.
  - **Exact 4-Region Postman Shell:**
    1. **Top Header Bar:** Workspace selector, global search (`Ctrl/Cmd+K`), Import button (tabs: **JSON File**, **Swagger / OpenAPI URL** with auth headers & SSL toggle, **Raw cURL**), Environment dropdown + eye icon, theme toggle/settings.
    2. **Far-Left Vertical Icon Rail:** `Collections`, `APIs`, `Environments`, `History`, `Runner`, `Message Queues` with orange active indicator.
    3. **Collapsible Left Sidebar:** Filter box, `+` New Request, hierarchical `TreeView` with color-coded HTTP methods, folder expand/collapse, and context menus (Rename, Duplicate, Delete, Export JSON).
    4. **Main Tabbed Editor & Bottom Split Pane:**
       - Horizontal scrollable tabs (method badge, name, dirty dot, close button, `+` new tab).
       - Breadcrumb row + `Save` (`Ctrl/Cmd+S`).
       - Unified URL Bar: colored Method `ComboBox`, URL input with orange `{{var}}` highlighting, blue `Send` button (split-dropdown).
       - Request Sub-Tabs with thin orange underline: `Params`, `Authorization`, `Headers` (with count badges), `Body` (`none`, `form-data`, `x-www-form-urlencoded`, `raw` JSON/XML, `binary`, `GraphQL`), `Scripts` (`Pre-request`, `Post-response`, variable extractors), `Assertions`, `Docs`.
       - Bottom Resizable Response Pane: `Body` (`Pretty` / `Raw` / `Preview`, format dropdown, copy/search), `Cookies`, `Headers`, `Test Results` (declarative assertions + `pm.test` results), plus inline status pills (`Status`, `Time` with DNS/TCP/TLS/TTFB hover breakdown, `Size`).
  - **Right-Edge Slim Utility Bar:** `Documentation`, `Code Snippets` (`</>`), `Request Info`.
  - **Collection Runner View:** Select collection/folder, `Sequential` / `Parallel` mode, delay, concurrency, iterations, CSV/JSON data file upload, retry/polling settings, live pass/fail bars, and JSON/JUnit XML export.
  - **Message Queue View:** Broker profile selector (Kafka, RabbitMQ, MQTT), connect/disconnect bar, `Producer` panel (topic/exchange/routing-key, key, headers, payload with `{{$uuid}}`/`{{$timestamp}}`, single & burst send, ack badge), and `Consumer` panel (start/pause/clear, offset/QoS/ack controls, live filter, message table + payload inspector, "Replay to Producer").

### 3. Packaging, QA & Deliverables
1. Create `ARCHITECTURE.md` documenting the Java 17 baseline, module layout, package names, threading model, root `data/` and daily-rolling `logs/` folders, JSON-only import/export, Swagger URL import, security/masking rules, and Postman UI design tokens.
2. Create root `data/` and `logs/` directories (with `.gitkeep`) plus `logback.xml` with daily rolling logs and `SecretMasker`.
3. Generate the root `pom.xml` (with Maven Enforcer enforcing Java 17 compatibility and `<dependencyManagement>`), all child `pom.xml` files, `jpackage` packaging configuration for native installers, JavaFX CSS stylesheets (`postman-dark.css`, `postman-light.css`), and complete compilable Java sources across all five modules.
4. Add JUnit 5 unit tests covering variable interpolation, secret masking, atomic `data/` persistence, JSON import/export (native + Postman v2.1 + OpenAPI/Swagger file & URL), cURL parsing, assertions/scripts/chaining/data-driven runner (sequential & parallel, retry & polling), and MQ ring-buffer batching.
5. Run `mvn clean verify` and report any build or test issues clearly.
