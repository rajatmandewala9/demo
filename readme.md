Build a complete, modular Java + Maven desktop API, streaming, and message-queue testing client application in this workspace.

### 1. Runtime, Build & Compatibility Constraints
- **Java Version:** Strictly compile targeting a **minimum Java 17 baseline** (`<maven.compiler.release>17</maven.compiler.release>`) while remaining forward-compatible with newer Java runtimes (Java 21, 25, and later).
  - Use only standard Java 17 language features and JDK 17 standard APIs (do NOT use Java 21+ APIs such as Virtual Threads or `SequencedCollection` in shared/compiled sources).
  - Avoid deprecated/removed or restricted JVM APIs (`SecurityManager`, `Thread.stop()`, `sun.*` internals).
- **Zero-Cloud Architecture:** 100% offline/local by default. No login, sign-up, cloud sync servers, telemetry, analytics beacons, or background update checks. Store all collections, environments, SSL certs, and configurations locally under `~/.api-client/` or any user-selected local/Git folder.
- **Build Tool:** Apache Maven multi-module project with clean dependency direction (`client-ui` -> `runner-engine`, `protocol-http`, `protocol-mq` -> `client-core`, with no circular dependencies).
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
  - Interpolate `{{variable_name}}` placeholders and support secret masking flags (`secret: true`) so sensitive values are masked in UI/logs.
- **Local Persistence:**
  - Save collections, folders, requests, and environments locally on disk in human-readable files (YAML/JSON) so workspaces are offline and Git-friendly.
- **Import / Export (JSON Format):**
  - Implement `JsonImportExportService` so all collection import and export actions use **JSON format** only.
  - Import collections from **JSON** files: Postman Collection v2.1 JSON (plus Postman Environment JSON) and native JSON collection format into `CollectionModel` / request / folder models.
  - Import OpenAPI 3.0 / 3.1 **JSON** specifications into structured folders and requests with sample payloads generated from schemas.
  - Parse raw `cURL` commands (`-X`, `-H`, `-d`, `--data-raw`, `-u`, `-F`, `--insecure`, etc.) into `HttpRequestModel` instances that can be saved or exported as JSON.
  - Export any `CollectionModel` strictly as a formatted **JSON** file (supporting both native JSON collection export and Postman v2.1 JSON format).

#### Module 2: `protocol-http` (`com.apiclient.protocol.http`)
- **HTTP / REST Engine (OkHttp):**
  - Execute requests with query params, headers, all body types, and all Auth models (including AWS SigV4 signing and OAuth2 bearer handling).
  - Support custom SSL/TLS settings: disable/enable SSL verification, load client certificates (`.pem`, `.pfx`/PKCS12), and configure HTTP/SOCKS proxies.
  - Capture response status, headers, cookies, body size, and phase timing breakdown (DNS, TCP, TLS, TTFB, total time) using OkHttp `EventListener`.
- **Code Snippet Generator:**
  - Generate snippets from a request for `cURL`, JavaScript `fetch`, `Axios`, Python `requests`, and `Go` (`net/http`).
- **GraphQL, WebSocket & gRPC:**
  - `GraphQlClient`: Execute queries/mutations and run GraphQL introspection queries.
  - `WebSocketSessionManager`: Connect, disconnect, auto-reconnect, send messages, and record sent/received messages with timestamps.
  - `GrpcDynamicClient`: Dynamically load `.proto` files at runtime using Protobuf descriptors/dynamic messages, list services/methods, and execute Unary and Server-Streaming RPCs with JSON payload conversion.

#### Module 3: `runner-engine` (`com.apiclient.runner`)
- **Declarative Assertions (`AssertionRule`):**
  - Validate status code, response time, headers, and JSONPath/XPath body expressions using operators like `equals`, `contains`, `matchesRegex`, `exists`, and `lessThan`.
- **Parallel Collection Runner:**
  - Run requests/collections concurrently using a Java 17–compatible `ExecutorService` (`Executors.newFixedThreadPool(...)` / daemon pool with `CompletableFuture`) bounded by a configurable `Semaphore` for concurrency control and iteration counts.
  - Support per-request `RetryPolicy` (retry count, backoff delay, retry on status or assertion failure) and `PollingConfig` (poll interval and timeout until target assertions pass).
  - Export test run summaries and details to JSON and JUnit XML files.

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
  - Implement a ring-buffered / time-batched dispatcher (e.g., flushing every 150ms) so high-rate broker streams do not flood UI threads.

#### Module 5: `client-ui` (`com.apiclient.ui`)
- Build a clean JavaFX desktop application (JavaFX 21, compatible with Java 17 and newer JDKs) with all I/O executed off the JavaFX Application Thread (`Task` / `CompletableFuture` + `Platform.runLater`).
- **Postman-Identical Look & Feel (Exact Layout, Colors & UX):**
  - **Color Themes (Light & Dark matching Postman):**
    - Default **Postman Dark** palette (deep charcoal main background `#212121`, elevated sidebar/panels `#262626`, input borders `#3B3B3B`, primary accent orange `#FF6C37`, Send button blue `#0265D2`, crisp white/light-gray text) plus a matching **Postman Light** theme (`#FFFFFF` / `#F9F9F9` surfaces, `#EDEDED` borders, `#FF6C37` accent).
    - **HTTP Method Color Badges:** Color-coded consistently across sidebar tree items, open tabs, and dropdowns (`GET` green `#0CBB52`, `POST` amber `#FFB400`, `PUT` blue `#097BED`, `PATCH` purple `#9C6ADE`, `DELETE` red `#EB2013`, `HEAD`/`OPTIONS` teal/gray).
  - **Exact 4-Region Postman Shell:**
    1. **Top Header Bar:** Workspace selector on the left, global search bar in the center (`Ctrl/Cmd+K` feel), Import button, Environment dropdown selector + quick-look eye icon on the right, and theme toggle / settings icon.
    2. **Far-Left Vertical Icon Rail:** Slim navigation strip (`Collections`, `APIs`, `Environments`, `History`, `Runner`, `Message Queues`) with active orange indicator line.
    3. **Collapsible Left Sidebar:** Filter box, `+` New Request button, and hierarchical `TreeView` showing color-coded HTTP methods beside each request name, plus folder expand/collapse and context menus (Rename, Duplicate, Delete, Export JSON).
    4. **Main Tabbed Editor & Bottom Split Pane:**
       - Horizontal scrollable browser-style request tabs (showing method badge, request name, dirty dot indicator, close button, and `+` new tab button).
       - Breadcrumb row above URL bar (e.g., `Collection / Folder / Request Name`) with a `Save` button (`Ctrl/Cmd+S`).
       - Unified URL Bar: Rounded bordered bar combining the colored Method `ComboBox`, URL input field with orange `{{var}}` highlighting, and prominent blue `Send` button (with split-dropdown for Send & Download).
       - Request Sub-Tabs with Postman-style thin orange active underline: `Params`, `Authorization`, `Headers` (with count badges), `Body` (radio buttons: `none`, `form-data`, `x-www-form-urlencoded`, `raw` with JSON/XML selector, `binary`, `GraphQL`), `Assertions`, `Docs`.
       - Bottom Resizable Response Pane (`SplitPane`): Sub-tabs (`Body`, `Cookies`, `Headers`, `Test Results`) on the left, paired with Postman-style inline status pills (`Status: 200 OK` green, `Time: 124 ms` with hover breakdown for DNS/TCP/TLS/TTFB, `Size: 1.4 KB`) on the right. Response `Body` toolbar includes `Pretty` / `Raw` / `Preview` toggle pills, format dropdown, and copy/search buttons.
  - **Right-Edge Slim Utility Bar:** Vertical icon strip for toggling `Documentation`, `Code Snippets` (`</>`), and `Request Info`.
  - **Collection Runner View:** Postman-style runner screen opened inside the main tab area to select collection/folder, set concurrency, iterations, retry/polling settings, run tests with live pass/fail bars, and export JSON/JUnit XML reports.
  - **Message Queue View:** Clean Postman-style tab layout for Kafka, RabbitMQ, and MQTT with top broker connection bar, `Producer` panel (topic/exchange/routing-key, key, headers, payload with `{{$uuid}}`/`{{$timestamp}}`, single send & burst send, ack badge), and `Consumer` panel (start/pause/clear, offset/QoS/ack controls, live filter, message table + payload inspector, and "Replay to Producer").

### 3. Deliverables
1. Create `ARCHITECTURE.md` documenting the Java 17 baseline, module layout, package names, threading model, local storage structure, JSON-only import/export rule, and Postman UI design tokens.
2. Generate the root `pom.xml`, all module `pom.xml` files, JavaFX CSS stylesheets (`postman-dark.css` and `postman-light.css`), and complete, compilable Java source files across all five modules.
3. Add JUnit 5 unit tests covering variable interpolation, local persistence, JSON import/export (native + Postman v2.1 + OpenAPI JSON), cURL parsing, assertions/runner retry & polling, and MQ stream batching.
4. Run `mvn test-compile` (or `mvn test`) and report any build or test issues clearly.
