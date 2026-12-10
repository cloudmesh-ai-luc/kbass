# AI-Assisted Cloud Monitoring & Troubleshooting Dashboard

### COMP 488 — Individual Project

**Presented by:** Khalidou Bass\
**Institution:** Loyola University Chicago\
**Date:** December 2026

---

# 1. Project Overview

## What did we build?

We developed an AI-assisted cloud monitoring and troubleshooting dashboard that brings together application monitoring, infrastructure metrics, alerting, and intelligent diagnostic recommendations.

The system combines traditional monitoring tools with AI-assisted troubleshooting to help developers and administrators understand potential operational problems.

### Main capabilities

- Monitor application availability and HTTP performance.
- Collect infrastructure and container resource metrics.
- Detect operational problems through automated alerts.
- Provide rule-based and AI-assisted troubleshooting recommendations.
- Visualize monitoring information through Grafana.
- Control AI inference usage through budgeting and caching mechanisms.

---

# 2. Problem & Motivation

## Why is this project important?

Modern applications depend on multiple interconnected services, containers, and infrastructure components.

When something goes wrong, developers need to identify the problem, understand its possible causes, and determine appropriate corrective actions.

Traditional monitoring systems are effective at collecting metrics and detecting predefined conditions. However, identifying the underlying problem and deciding what to investigate can still require significant manual effort.

### The challenges

1. **Limited visibility:** Application and infrastructure information may be distributed across different monitoring tools.
2. **Delayed detection:** Problems may remain unnoticed until monitoring thresholds are reached.
3. **Manual troubleshooting:** Developers must interpret alerts, inspect logs, and investigate possible causes.
4. **Operational efficiency:** Repeated diagnostic requests can increase AI inference costs and resource consumption.

### Our approach

Combine established monitoring technologies with AI-assisted diagnostic guidance to provide a more integrated monitoring and troubleshooting experience.

---

# 3. Project Objectives

The project was designed around five main objectives.

| Objective | Description |
|---|---|
| Application monitoring | Track application availability and HTTP activity. |
| Infrastructure monitoring | Observe container CPU and memory utilization. |
| Automated alerting | Detect predefined operational conditions using Prometheus. |
| AI-assisted troubleshooting | Generate explanations, possible causes, and recommended actions. |
| Visualization | Present monitoring information through an integrated Grafana dashboard. |

### Design principle

**AI assists human operators; it does not independently execute infrastructure remediation.**

---

# 4. System Architecture

## How the components work together

The system uses a containerized architecture in which individual services perform specialized responsibilities.

```mermaid
flowchart TB
    U["User / Administrator"]
    subgraph STACK["Docker Compose Monitoring Stack"]
        APP["Flask Application<br/>Dashboard and APIs"]
        PROM["Prometheus<br/>Metrics and Alerting"]
        CAD["cAdvisor<br/>Container Metrics"]
        GRAF["Grafana<br/>Visualization"]
        REDIS["Redis<br/>Shared AI Inference Budget"]

        subgraph AI["AI-Assisted Troubleshooting"]
            HYBRID["Hybrid Troubleshooting"]
            RULES["Rule-Based Diagnosis"]
            CACHE["Diagnosis Cache"]
            PROVIDER["AI Provider Interface"]
            OPENAI["OpenAI Provider"]
            OLLAMA["Ollama Provider"]
        end
    end

    U --> APP
    APP --> PROM
    PROM --> APP
    PROM --> CAD
    PROM --> GRAF
    APP --> REDIS
    APP --> HYBRID
    HYBRID --> RULES
    HYBRID --> CACHE
    HYBRID --> PROVIDER
    PROVIDER --> OPENAI
    PROVIDER --> OLLAMA
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| Flask | Application APIs, dashboard, incident processing and application metrics. |
| Prometheus | Metrics collection, querying and alert evaluation. |
| cAdvisor | Container resource monitoring. |
| Grafana | Monitoring dashboards and visualization. |
| Redis | Shared AI inference budget across application workers. |
| Diagnosis Cache | Reuse recent diagnostic results. |
| AI Providers | Generate structured troubleshooting recommendations. |
| Docker Compose | Define and orchestrate the application services. |

### Monitoring flow

1. Flask exposes application metrics.
2. cAdvisor exposes container metrics.
3. Prometheus periodically collects these metrics.
4. Prometheus evaluates configured alert rules.
5. Flask retrieves active and pending alerts.
6. The hybrid troubleshooting component generates diagnostic guidance.
7. Grafana visualizes the monitoring information.

---

# 5. Technology Stack

## Technologies and their roles

Our project combines application development, infrastructure monitoring, container orchestration, and AI integration.

| Technology | Role in the project |
|---|---|
| Python | Main programming language |
| Flask | Backend application and REST APIs |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring dashboards and visualization |
| cAdvisor | Container resource monitoring |
| Redis | Shared AI inference budget storage |
| OpenAI-compatible API | External language-model inference |
| Ollama | Local model runtime; Qwen3:4B (`qwen3:4b`) |
| Pytest | Automated testing |
| Make | Simplified development and deployment commands |

### Architectural approach

Each technology has a specific responsibility. Rather than implementing all monitoring functionality inside one application, we integrate specialized services into a unified system.

---

# 6. DevOps Implementation

## Containerization and orchestration

We use Docker and Docker Compose to package and coordinate the different services.

Instead of installing and managing every component independently, Docker Compose defines the services, their configurations, dependencies, health checks, networks, and persistent storage.

### Our Docker Compose services

| Service | Responsibility |
|---|---|
| app | Runs the Flask monitoring application |
| prometheus | Collects metrics and evaluates alert rules |
| cadvisor | Collects container resource metrics |
| grafana | Displays monitoring dashboards |
| redis | Supports shared AI inference budgeting |

### Service architecture

```mermaid
flowchart TB
    APP["Flask Application"]
    REDIS["Redis"]
    PROM["Prometheus"]
    CAD["cAdvisor"]
    GRAF["Grafana"]

    APP --> REDIS
    PROM --> APP
    PROM --> CAD
    GRAF --> PROM
```

### Health checks and service dependencies

Our Docker Compose configuration includes health checks for the main services.

These checks help determine whether a container is operational rather than simply running.

For example:

- Flask is checked through its `/health` endpoint.
- Prometheus is checked through its readiness endpoint.
- Grafana is checked through its health API.
- cAdvisor is checked through its health endpoint.
- Redis is checked using `redis-cli ping`.

The Flask application also waits for Redis to become healthy before starting.

This improves startup reliability and helps avoid starting the application before its required shared storage service is available.

### Development and cloud configuration

We maintain two Compose configuration files:

- `compose.yaml`: Main application and monitoring stack configuration.
- `compose.cloud.yaml`: Cloud-specific configuration overrides, including cloud environment settings and persistent Grafana storage.

This allows us to adapt deployment configuration without duplicating the entire service definition.

---

## 6.1 The Makefile: Simplifying DevOps Workflows

We use a Makefile to provide convenient commands for common development, testing, and deployment operations.

Instead of remembering long Docker commands, developers can use short, consistent commands.

### Important Makefile commands

| Command | Purpose |
|---|---|
| `make check` | Verify required development tools |
| `make setup` | Initialize project configuration |
| `make up` | Build and start the Docker stack |
| `make status` | Display running services |
| `make smoke` | Execute deployment health checks |
| `make test` | Run automated tests |
| `make logs` | Follow service logs |
| `make view` | Display service URLs |
| `make down` | Stop Docker services |
| `make clean` | Stop services and remove orphan containers |

### Typical development workflow

```mermaid
flowchart TD
    A["make check"] --> B["make setup"]
    B --> C["make up"]
    C --> D["make status"]
    D --> E["make smoke"]
    E --> F["make test"]
    F --> G["make logs / make view"]
    G --> H["make down"]
```

### Why is this important?

The Makefile improves developer productivity and makes common operations easier to reproduce.

It also provides a consistent interface for interacting with the project, whether we are setting up the environment, running tests, or managing the monitoring stack.

### Example commands

```bash
# Verify prerequisites
make check

# Initialize configuration
make setup

# Build and start all services
make up

# Check service status
make status

# Run deployment health checks
make smoke

# Execute automated tests
make test

# Display service URLs
make view

# Stop the stack
make down
```

---

# 7. Monitoring and Metrics Collection

## How does the system monitor applications and infrastructure?

Monitoring is one of the core functions of our system.

We use Prometheus to collect metrics from the Flask application and cAdvisor, which provides container-level resource information.

### 7.1 Application Metrics

Our Flask application exposes a `/metrics` endpoint using the Prometheus Python client.

We collect HTTP request metrics using a counter:

`app_http_requests_total`

Each request is recorded using three labels:

- `method`: HTTP method (GET, POST, etc.).
- `endpoint`: Requested application endpoint.
- `status`: HTTP response status code.

### Example metrics

```text
app_http_requests_total{
    endpoint="/api/incidents",
    method="GET",
    status="200"
} 7773
```

This allows us to examine application activity and distinguish successful requests from failed requests.

### 7.2 Infrastructure Metrics with cAdvisor

Application-level metrics alone do not provide a complete picture of system health.

We therefore use cAdvisor to collect container-level resource metrics.

The main resources monitored include:

- CPU utilization.
- Memory consumption.
- Container resource activity.

These metrics help identify infrastructure-related problems, such as excessive CPU usage or high memory consumption.

### 7.3 Prometheus Metrics Collection

Prometheus periodically retrieves metrics from configured targets.

Our current configuration uses:

| Configuration | Value |
|---|---|
| Scrape interval | 5 seconds |
| Evaluation interval | 5 seconds |
| Flask target | `app:8000` |
| cAdvisor target | `cadvisor:8080` |
| Registered applications | File-based service discovery |

A scrape interval of five seconds means Prometheus attempts to collect metrics from each configured target every five seconds.

The evaluation interval determines how frequently Prometheus evaluates its configured alerting rules.

### 7.4 Service Discovery

Our system also supports monitoring registered applications through Prometheus file-based service discovery.

The configuration uses:

`prometheus/targets/*.json`

Prometheus periodically checks these JSON files for monitoring targets.

This allows registered application endpoints to be added to the monitoring configuration without manually defining every target in the main Prometheus configuration file.

**Current deployment status:** The registered-apps target file is currently empty. The Flask and cAdvisor targets are successfully discovered and healthy.

### 7.5 Monitoring Architecture

```mermaid
flowchart TB
    subgraph SOURCES["Metric Sources"]
        FLASK["Flask Application<br/>HTTP Request Metrics"]
        CAD["cAdvisor<br/>Container CPU and Memory"]
        EXT["Registered Applications<br/>Optional Dynamic Targets"]
    end

    PROM["Prometheus<br/>Scraping and Metric Storage"]

    subgraph CONSUMERS["Monitoring Consumers"]
        ALERT["Alert Rules"]
        GRAF["Grafana Dashboard"]
        API["Flask Incident API"]
    end

    FLASK -->|"HTTP /metrics"| PROM
    CAD -->|"Container metrics"| PROM
    EXT -->|"File-based discovery"| PROM
    PROM --> ALERT
    PROM -->|"PromQL queries"| GRAF
    PROM -->|"/api/v1/alerts"| API
```

### 7.6 Why is this architecture useful?

Separating metric collection from visualization and application logic provides several advantages:

1. **Centralized monitoring:** Metrics from different sources are collected by Prometheus.
2. **Infrastructure visibility:** cAdvisor provides information beyond application-level HTTP metrics.
3. **Flexible discovery:** New monitoring targets can be introduced through file-based discovery.
4. **Historical analysis:** Prometheus stores time-series metrics that can be queried over time.
5. **Visualization:** Grafana transforms collected metrics into understandable dashboards.

### Key takeaway

**Prometheus collects and evaluates metrics, cAdvisor provides container-level visibility, and Grafana makes the collected information understandable.**

---

# 8. Alerting and Incident Detection

## From metrics to operational alerts

Collecting metrics is only part of monitoring. Our system also needs to identify abnormal conditions and notify the application when potential problems occur.

We use Prometheus alerting rules to evaluate collected metrics continuously.

Our implementation defines four main alert rules.

### 8.1 ApplicationDown

**Purpose:** Detect when a monitored application becomes unavailable.

- Metric: `up`
- Condition: `up == 0`
- Evaluation duration: 15 seconds
- Severity: Critical

Prometheus assigns a value of 1 when a target is successfully scraped and 0 when the scrape fails.

If a monitored Flask or registered application target remains unavailable for at least 15 seconds, Prometheus fires this alert.

### 8.2 HighErrorRate

**Purpose:** Detect an unusually high proportion of HTTP server errors.

- Metric: `app_http_requests_total`
- Condition: HTTP 5xx error rate exceeds 5%.
- Evaluation duration: 30 seconds.
- Severity: Warning.

The rule calculates the proportion of HTTP requests returning server errors (5xx) relative to total requests over a one-minute window.

This helps identify situations where an application is experiencing an unusual number of server-side failures.

### 8.3 HighCPUUsage

**Purpose:** Detect excessive CPU consumption by monitored containers.

- Metric: `container_cpu_usage_seconds_total`
- Condition: CPU usage exceeds 80% of one CPU core.
- Evaluation duration: 1 minute.
- Severity: Warning.

Prometheus calculates CPU consumption using the rate of increase in cumulative CPU usage over a two-minute window.

This helps identify containers consuming unusually high CPU resources.

### 8.4 HighMemoryUsage

**Purpose:** Detect excessive container memory consumption.

- Metric: `container_memory_working_set_bytes`
- Condition: Memory usage exceeds 512 MiB.
- Evaluation duration: 1 minute.
- Severity: Warning.

The rule converts memory usage from bytes into mebibytes (MiB) before evaluating the threshold.

This helps identify containers consuming more memory than the configured limit.

---

## 8.5 Alert Evaluation and Lifecycle

Our Prometheus configuration evaluates alert rules every five seconds.

An alert generally progresses through these states:

```mermaid
flowchart TD
    A["Metric condition evaluated"] --> B{"Condition satisfied?"}
    B -->|"No"| C["Inactive"]
    B -->|"Yes"| D["Pending"]
    D --> E{"Condition persists for<br/>configured duration?"}
    E -->|"No"| C
    E -->|"Yes"| F["Firing"]
```

- **Inactive:** The alert condition is not currently satisfied.
- **Pending:** The condition is satisfied, but its required duration has not yet elapsed.
- **Firing:** The condition has remained satisfied for the configured duration.

This approach reduces unnecessary alerts caused by short-lived fluctuations.

---

## 8.6 How Alerts Reach Our Application

Prometheus exposes alert information through its HTTP API.

Our Flask application retrieves this information using:

`GET /api/v1/alerts`

The application then exposes a normalized incident response through:

`GET /api/incidents`

The incident API extracts relevant information, including:

- Alert name.
- Severity.
- Alert state.
- Summary.
- Description.
- Activation time.

The incident is then passed to the hybrid troubleshooting component for diagnostic analysis.

### Alert processing flow

```mermaid
flowchart TD
    A["Prometheus Metrics"] --> B["Alert Rule Evaluation"]
    B --> C["Pending / Firing Alert"]
    C --> D["Prometheus Alerts API"]
    D --> E["Flask Incident API"]
    E --> F["Hybrid Troubleshooting"]
    F --> G["Diagnostic Recommendations"]
```

### Why is this important?

1. **Early detection:** Problems can be identified automatically.
2. **Consistent thresholds:** Operational conditions are evaluated using predefined rules.
3. **Severity classification:** Critical and warning conditions can be distinguished.
4. **Integration:** Alerts become structured incidents that our troubleshooting engine can analyze.
5. **Reduced manual effort:** Developers do not need to continuously inspect every metric manually.

### Key takeaway

**Prometheus identifies potential operational problems; Flask converts alerts into structured incidents that can be investigated using rule-based and AI-assisted troubleshooting.**

---

# 9. Hybrid AI-Assisted Troubleshooting

## Combining rule-based diagnosis with AI

One of the central features of our project is its hybrid troubleshooting architecture.

Instead of relying exclusively on an AI model, we combine predefined diagnostic rules with AI-generated recommendations.

This provides a fallback mechanism when AI analysis is disabled, unavailable, or produces an invalid response.

### 9.1 Rule-Based Troubleshooting

Our rule-based engine is implemented in:

`src/kbass_monitoring/troubleshooting.py`

It recognizes four predefined alert types:

| Alert | Diagnostic focus |
|---|---|
| ApplicationDown | Application availability, container status, network connectivity and logs. |
| HighErrorRate | HTTP server errors, application exceptions and service dependencies. |
| HighCPUUsage | Container CPU consumption and workload. |
| HighMemoryUsage | Container memory consumption and possible memory leaks. |

For each recognized alert, the engine returns:

- An explanation of the reported condition.
- Possible causes.
- Recommended investigation steps.
- A diagnosis classification.

Unknown alert types receive general troubleshooting recommendations.

### 9.2 AI-Assisted Troubleshooting

When AI is enabled, the system can request additional diagnostic guidance from a configured language model.

Unlike predefined rules, AI can generate contextual explanations and recommendations based on the available incident information.

The expected response contains three fields:

1. `explanation`
2. `possible_causes`
3. `recommended_actions`

The AI provides diagnostic assistance rather than executing infrastructure changes.

### 9.3 Hybrid Troubleshooting Workflow

The implementation is located in:

`src/kbass_monitoring/hybrid_troubleshooting.py`

The workflow follows these steps:

```mermaid
flowchart TD
    A["Incident received"] --> B["Generate rule-based fallback"]
    B --> C{"AI enabled?"}
    C -->|"No"| D["Return rule-based diagnosis"]
    C -->|"Yes"| E["Check diagnosis cache"]
    E -->|"Cache hit"| F["Return cached diagnosis"]
    E -->|"Cache miss"| G["Check inference budget"]
    G -->|"Unavailable or exhausted"| D
    G -->|"Allowed"| H["Request AI analysis"]
    H --> I{"Response valid?"}
    I -->|"No / Failure"| D
    I -->|"Yes"| J["Cache AI diagnosis"]
    J --> K["Return AI-assisted diagnosis"]
```

### 9.4 Response Validation and Fallback

The hybrid layer does not automatically trust every response returned by an AI provider.

It checks that:

- The response is a dictionary.
- All three required fields are present and non-empty.
- The explanation is a string.
- Possible causes and recommended actions are lists of non-empty strings.

If the response fails validation or inference encounters an error, the system returns its rule-based diagnosis.

### 9.5 Why Use a Hybrid Approach?

| Rule-based diagnosis | AI-assisted diagnosis |
|---|---|
| Predefined recommendations | Contextual recommendations |
| Predictable behavior | Flexible explanations |
| No external inference required | Requires a configured AI provider |
| Immediate fallback | Subject to inference availability |
| Handles known alert types | Can provide guidance for varied incidents |

### Important design decision

Our system never automatically assumes that a root cause has been confirmed.

Both rule-based and AI-assisted diagnoses explicitly identify their output as guidance rather than confirmed root-cause findings.

### Key takeaway

**The hybrid architecture combines the consistency of predefined diagnostic rules with the flexibility of AI, while retaining a fallback when AI is unavailable or unreliable.**

---

# 10. AI Provider Architecture

## Supporting multiple AI providers

Our application uses a provider abstraction that allows us to integrate different language models without changing the main troubleshooting logic.

The provider architecture currently supports:

- OpenAI-compatible API providers.
- Ollama for locally hosted AI models.

### 10.1 Provider Abstraction

The implementation is organized under:

`src/kbass_monitoring/providers/`

It contains:

| File | Responsibility |
|---|---|
| `base_provider.py` | Defines the common AI provider interface. |
| `openai_provider.py` | Implements cloud-based API inference. |
| `ollama_provider.py` | Implements locally hosted Ollama inference. |
| `__init__.py` | Provides the provider factory and supported provider registry. |

### 10.2 How Provider Selection Works

The application reads the provider configuration from:

`CLOUDOPS_AI_PROVIDER`

The provider factory uses this setting to select the appropriate implementation.

For example:

```text
CLOUDOPS_AI_PROVIDER=openai
```

or

```text
CLOUDOPS_AI_PROVIDER=ollama
```

The factory creates the selected provider through a common interface.

### 10.3 Provider Architecture

```mermaid
flowchart TD
    A["Hybrid Troubleshooting"]
    B["AI Client"]
    C["Provider Factory"]
    D["Common Provider Interface"]
    E["OpenAI-Compatible Provider"]
    F["Ollama Provider"]
    G["Cloud AI API"]
    H["Local Ollama Server"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> G
    F --> H
```

### 10.4 Structured AI Responses

Both providers are designed to return structured JSON containing:

- Explanation.
- Possible causes.
- Recommended actions.

This common response format allows the hybrid troubleshooting component to process results consistently, regardless of the selected provider.

### 10.5 Security and Input Restrictions

The provider implementations apply several safeguards:

- Only selected incident fields are sent to the AI provider.
- Incident details are treated as untrusted data rather than instructions.
- The AI is instructed to provide read-only troubleshooting guidance.
- The AI must not claim that a root cause has been confirmed.
- API endpoints are restricted to explicitly supported destinations.
- Request timeouts limit how long the application waits for AI responses.

### 10.6 Why This Architecture Matters

1. **Extensibility:** Additional providers can be introduced through the common interface.
2. **Flexibility:** The deployment can select between cloud-based and locally hosted inference.
3. **Maintainability:** Provider-specific communication logic remains separate from troubleshooting logic.
4. **Consistency:** All providers return the same expected diagnostic structure.

### Key takeaway

**The provider abstraction separates AI integration from incident troubleshooting, making the system easier to extend and maintain.**

---

### 10.7 Model Configuration and Development Assistance

#### Local Ollama Model

The local Ollama environment contains **Qwen3:4B** (`qwen3:4b`), a language model with an approximate size of 2.5 GB.

The project's example configuration specifies:

```text
CLOUDOPS_AI_PROVIDER=ollama
CLOUDOPS_AI_MODEL=qwen3:4b
```

The application reads the model name through `CLOUDOPS_AI_MODEL`. This allows the Ollama model to be configured independently of the core troubleshooting implementation.

The Ollama provider sends selected incident information to the configured local Ollama server and requests structured diagnostic guidance, including explanations, possible causes, and recommended actions.

The model listing confirms that Qwen3:4B is installed in the local environment. The example configuration documents the intended model selection; neither alone establishes that this model handled every inference request in the remote deployment.

#### Development-Assistance Model

**Gemma 4 31B IT** (`gemma-4-31b-it`), accessed through the Jetstream environment, was also used as a supplementary development-assistance model for implementation support and code-related problem solving.

This development use is distinct from the application's local Ollama inference configuration. Gemma 4 should not be interpreted as the model used for the documented local Ollama integration.

#### Important distinction

The project demonstrates a configurable multi-provider architecture. However, comprehensive quantitative comparisons of diagnostic accuracy across language models were not conducted.

---

# 11. AI Budgeting and Diagnosis Caching

## Controlling AI Usage and Improving Efficiency

AI-powered troubleshooting introduces additional considerations, particularly inference costs, response time, and resource consumption.

To address these concerns, we implemented two complementary mechanisms:

1. AI inference budgeting.
2. Diagnosis caching.

The budget controls how many AI inference attempts are permitted, while caching reduces the need to repeat previously completed inference.

---

## 11.1 AI Inference Budgeting

Our application uses a Redis-backed sliding-window budget to control AI inference requests.

### Configuration

| Parameter | Value |
|---|---|
| Maximum inference attempts | 10 |
| Time window | 60 seconds |
| Storage | Redis |
| Algorithm | Sliding window |
| Scope | Shared across application workers |

### How does it work?

1. An incident requires AI analysis.
2. The application asks Redis whether an inference attempt is permitted.
3. Redis removes request records older than the previous 60 seconds.
4. It counts the remaining requests.
5. If fewer than 10 exist, it records the new attempt and permits inference.
6. Otherwise, the request is rejected and the system uses rule-based troubleshooting.

### Why use a sliding window?

A sliding window continuously evaluates requests within the previous 60 seconds rather than resetting at fixed clock boundaries.

For example, if 10 inference attempts have already occurred within the previous 60 seconds, another attempt is rejected until an earlier request falls outside that window.

### Why Redis?

Redis provides shared storage for the inference budget.

This is important because multiple application workers may process requests simultaneously. A separate in-memory budget in each worker could allow the combined request volume to exceed the intended limit.

Our implementation uses a Redis Lua script to perform the budget check and update atomically.

Atomicity ensures that concurrent workers cannot independently pass the same budget check and exceed the configured limit.

### What happens if Redis becomes unavailable?

The system fails closed: if the shared budget cannot be checked, AI inference is not attempted.

Instead, the hybrid troubleshooting engine returns its rule-based diagnosis.

This prioritizes controlled resource usage and predictable fallback behavior.

---

## 11.2 Diagnosis Caching

Our application also implements a thread-safe, bounded, in-memory diagnosis cache.

### Cache configuration

| Parameter | Value |
|---|---|
| Time to live (TTL) | 15 minutes |
| Maximum entries | 100 per application process |
| Storage | In-memory |
| Eviction policy | Least Recently Used (LRU) |
| Concurrency protection | Per-incident locks |

### How does caching work?

1. An incident arrives.
2. The application generates a cache key using the provider, model, and relevant incident information.
3. It checks whether a valid diagnosis already exists.
4. If the diagnosis is cached, it returns the existing result.
5. If not, the system proceeds toward AI inference, subject to the budget.
6. A valid AI diagnosis is stored for future reuse.

### Why is caching important?

Imagine the same incident is requested repeatedly.

Without caching, every request could trigger another AI inference, increasing costs and response times.

With caching, the system can reuse the previous diagnosis instead of making another AI request.

### Additional implementation safeguards

- Expired entries are removed.
- The cache has a maximum capacity of 100 entries.
- LRU eviction removes the least recently accessed entry when capacity is exceeded.
- Thread locks protect cache operations.
- Deep copies prevent callers from modifying stored diagnosis objects.
- Monotonic time is used for reliable expiration measurement.

### Preventing duplicate concurrent inference

Our implementation also uses per-key inference locks.

For example, if two requests for the same incident arrive simultaneously:

1. The first request obtains the lock.
2. It checks the cache and performs AI inference if necessary.
3. It stores the resulting diagnosis.
4. The second request waits for the first.
5. Once the lock becomes available, the second request checks the cache again and can reuse the stored result.

This avoids unnecessary duplicate inference for identical concurrent requests within the same application process.

**Important limitation:** The diagnosis cache is local to each application process. It is not shared across workers and does not survive application restarts. Redis, in contrast, provides the shared inference budget.

---

## 11.3 Budgeting and Caching Together

The two mechanisms complement each other.

| Situation | System behavior |
|---|---|
| First request for an incident | Cache miss, budget check, AI inference and cache storage |
| Repeated identical request | Cache hit; existing diagnosis returned |
| Different incident | Cache miss; budget checked before AI inference |
| Budget exhausted | Rule-based fallback |
| Redis unavailable | Rule-based fallback |
| AI provider fails | Rule-based fallback |
| Invalid AI response | Rule-based fallback |

### Combined workflow

```mermaid
flowchart TD
    A["Incident received"] --> B["Generate cache key"]
    B --> C{"Diagnosis cached?"}
    C -->|"Yes"| D["Return cached diagnosis"]
    C -->|"No"| E["Acquire per-incident lock"]
    E --> F["Check cache again"]
    F -->|"Found"| D
    F -->|"Not found"| G["Check Redis inference budget"]
    G -->|"Allowed"| H["Request AI analysis"]
    G -->|"Exhausted / Unavailable"| I["Rule-based fallback"]
    H --> J{"Response valid?"}
    J -->|"Yes"| K["Store diagnosis in cache"]
    J -->|"No / Failure"| I
    K --> L["Return diagnosis"]
    I --> L
```

---

## 11.4 Monitoring AI Budget Decisions

We expose a Prometheus counter:

`cloudops_ai_budget_decisions_total`

It records three possible outcomes:

| Outcome | Meaning |
|---|---|
| allowed | AI inference was permitted |
| exhausted | The configured inference budget was reached |
| unavailable | The shared Redis budget could not be checked |

These metrics can be visualized in Grafana, providing visibility into how the AI inference controls behave.

---

## 11.5 Why Are These Mechanisms Important?

| Mechanism | Main benefit |
|---|---|
| Redis inference budget | Controls AI request volume across workers |
| Sliding-window algorithm | Enforces a rolling request limit |
| Diagnosis cache | Reduces repeated inference |
| TTL | Prevents indefinite reuse of old diagnoses |
| LRU eviction | Controls memory consumption |
| Per-key locks | Prevents duplicate concurrent inference |
| Prometheus metrics | Makes AI budget behavior observable |

### Key takeaway

**Budgeting controls AI usage, while caching avoids unnecessary AI requests. Together, they improve cost control, efficiency, and reliability.**

---

# 12. Security and Reliability

## Protecting the Application and Managing Failures

Security and reliability are important considerations in a monitoring system that handles administrative operations and communicates with external AI services.

Our implementation includes authentication controls, request protection, restricted AI communication, and fallback mechanisms.

---

## 12.1 Administrator Authentication

Our application supports two authentication methods for management operations.

**1. Token-based authentication**

Management API requests can provide an administrator token through the HTTP header:

`X-CloudOps-Token`

The application validates the supplied token against the configured administrator credential.

**2. Browser-session authentication**

Administrators can authenticate through a browser login endpoint.

After successful authentication, the application establishes a session containing administrator authentication state and a CSRF token.

### Authentication safeguards

- Constant-time token comparison using `secrets.compare_digest()`.
- HTTP-only session cookies.
- SameSite cookie protection.
- Optional secure cookies when HTTPS is enabled.
- HTTPS enforcement for browser authentication when configured.
- CSRF token validation for browser management operations.

Browser sessions have a configured lifetime of 30 minutes.

---

## 12.2 Rate Limiting

We use Flask-Limiter to protect browser login against excessive authentication attempts.

The login endpoint is limited to:

**5 requests per minute per client IP address.**

This helps reduce repeated login attempts and protects the authentication endpoint from excessive requests.

---

## 12.3 AI Integration Security

Our AI integration includes several restrictions:

- Only selected incident information is sent to the AI provider.
- Incident descriptions are treated as untrusted input.
- AI instructions explicitly restrict the assistant to read-only troubleshooting guidance.
- API endpoints are restricted to explicitly supported destinations.
- API credentials are supplied through environment variables.
- Configurable request timeouts prevent indefinitely waiting for an AI response.
- AI recommendations do not automatically execute infrastructure changes.

These measures help limit unnecessary data exposure and reduce the risks associated with processing untrusted incident information.

---

## 12.4 Reliability and Failure Handling

Our architecture includes fallback mechanisms for situations where dependencies or external services become unavailable.

| Potential failure | System behavior |
|---|---|
| AI provider unavailable | Return rule-based diagnosis |
| Invalid AI response | Return rule-based diagnosis |
| AI budget exhausted | Skip AI inference and use rule-based diagnosis |
| Redis budget unavailable | Do not attempt unbudgeted AI inference |
| Prometheus unavailable | Incident API returns HTTP 503 |
| Redis-dependent operation fails | Return HTTP 503 |

### Why is fallback important?

An AI service should not become a single point of failure for our troubleshooting functionality.

Even when AI inference is unavailable, the application can still provide predefined diagnostic recommendations for supported alert types.

This allows the core troubleshooting functionality to remain useful without depending entirely on an external AI service.

---

## 12.5 Read-Only Troubleshooting

A key design decision is that the AI assistant provides diagnostic guidance rather than directly modifying infrastructure.

For example, when a container experiences high CPU consumption, the assistant may recommend:

- Identifying the affected container.
- Inspecting CPU utilization.
- Reviewing application logs.
- Investigating recent workload changes.

However, it does not automatically restart containers, modify configurations, or execute remediation commands.

The administrator remains responsible for evaluating and carrying out corrective actions.

---

## 12.6 Security and Reliability Architecture

```mermaid
flowchart TD
    U["Administrator"] --> AUTH["Authentication"]
    AUTH --> CSRF["Session and CSRF Validation"]
    AUTH --> TOKEN["Management Token Validation"]

    CSRF --> API["Flask Management API"]
    TOKEN --> API

    API --> AI["AI Troubleshooting"]
    AI --> VALIDATE["Response Validation"]
    VALIDATE --> RESULT["Diagnostic Guidance"]

    AI --> BUDGET["Redis Inference Budget"]
    BUDGET -->|"Unavailable / Exhausted"| FALLBACK["Rule-Based Fallback"]
    VALIDATE -->|"Invalid Response"| FALLBACK
    AI -->|"Provider Failure"| FALLBACK
```

### Key takeaway

**Security controls protect management operations and AI integration, while fallback mechanisms help preserve troubleshooting functionality when external dependencies fail.**

---

# 13. Grafana Dashboard and Visualization

## Bringing Monitoring Data Together

Grafana provides the visualization layer of our monitoring system.

It connects to Prometheus as its data source and uses PromQL queries to retrieve and display application and infrastructure metrics.

Our dashboard is titled:

**AI-Assisted Cloud Monitoring Dashboard**

It automatically refreshes every five seconds.

---

## 13.1 Dashboard Overview

The dashboard contains seven panels:

| Panel | Visualization | Purpose |
|---|---|---|
| Total HTTP Requests | Stat | Displays the total number of HTTP requests. |
| Successful Requests | Stat | Displays requests returning HTTP 200. |
| Application Up | Stat | Indicates Flask application availability. |
| HTTP Request Rate | Time series | Shows request activity over time, grouped by endpoint. |
| AI Inference Budget Decisions | Time series | Tracks permitted, exhausted and unavailable AI budget decisions. |
| Container CPU Usage | Time series | Displays container CPU consumption. |
| Container Memory Usage | Time series | Displays container memory consumption. |

### 13.2 Application Performance Panels

**Total HTTP Requests**

PromQL query:

`sum(app_http_requests_total)`

Displays the total number of HTTP requests recorded by the Flask application.

**Successful Requests**

PromQL query:

`sum(app_http_requests_total{status="200"})`

Counts requests that returned HTTP 200 responses.

**Application Up**

PromQL query:

`up{job="flask-app"}`

Shows whether Prometheus can successfully scrape the Flask application.

A value of 1 indicates that the target is reachable, while 0 indicates a failed scrape.

**HTTP Request Rate**

PromQL query:

`sum by (endpoint) (rate(app_http_requests_total[1m]))`

Displays the rate of HTTP requests over a one-minute window, separated by application endpoint.

These panels help us understand application activity and availability.

---

## 13.3 AI Inference Budget Monitoring

PromQL query:

`sum by (outcome) (cloudops_ai_budget_decisions_total)`

This panel visualizes the three AI budget outcomes:

- Allowed: AI inference was permitted.
- Exhausted: The configured inference limit was reached.
- Unavailable: Redis could not provide the shared budget decision.

This allows us to observe how our AI resource-management mechanism behaves over time.

It also helps demonstrate that AI inference is controlled rather than unlimited.

---

## 13.4 Infrastructure Monitoring

We use cAdvisor metrics to observe container resource consumption.

**Container CPU Usage**

PromQL query:

```promql
label_replace(
  rate(container_cpu_usage_seconds_total{
    cpu="total",
    id=~"/docker/[a-f0-9]{64}"
  }[2m]) * 100,
  "container",
  "$1",
  "id",
  "/docker/([a-f0-9]{12}).*"
)
```

Displays container CPU consumption as a percentage of one CPU core.

The query also extracts a shortened container identifier for easier visualization.

**Container Memory Usage**

PromQL query:

```promql
label_replace(
  container_memory_working_set_bytes{
    id=~"/docker/[a-f0-9]{64}"
  } / 1024 / 1024,
  "container",
  "$1",
  "id",
  "/docker/([a-f0-9]{12}).*"
)
```

Displays container working-set memory consumption in MiB.

The shortened container identifier helps distinguish individual containers in the dashboard.

---

## 13.5 Why Is the Dashboard Important?

The dashboard provides several operational benefits:

1. **Centralized visibility:** Application and infrastructure metrics are available in one interface.
2. **Performance monitoring:** Request activity and response patterns can be observed over time.
3. **Availability monitoring:** Administrators can quickly identify application scrape failures.
4. **Resource monitoring:** CPU and memory consumption can be examined.
5. **AI observability:** Inference budget decisions can be monitored alongside application performance.

### Dashboard architecture

```mermaid
flowchart LR
    APP["Flask Metrics"]
    CAD["cAdvisor Metrics"]
    PROM["Prometheus"]
    GRAF["Grafana Dashboard"]

    APP --> PROM
    CAD --> PROM
    PROM -->|"PromQL queries"| GRAF
```

### Key takeaway

**Grafana transforms the metrics collected by Prometheus into a visual monitoring interface, allowing administrators to understand application performance, infrastructure utilization, and AI inference behavior.**

---

### 13.6 Interactive Application Dashboard

In addition to Grafana, our project provides a Flask-based web dashboard that serves as the main interface for monitoring incidents and viewing troubleshooting recommendations.

The application dashboard automatically refreshes every 15 seconds.

It retrieves information from three endpoints:

| Endpoint | Purpose |
|---|---|
| `/health` | Checks application availability. |
| `/api/incidents` | Retrieves active and pending incidents with diagnostic analysis. |
| `/api/applications` | Retrieves registered applications. |

### Incident Investigation

Administrators can select an incident using the **View Diagnosis** button.

The troubleshooting panel displays:

- Diagnosis source: AI-assisted or rule-based.
- Incident explanation.
- Possible causes.
- Recommended actions.
- Root-cause confirmation status.

This allows administrators to move from detecting an incident to understanding what they should investigate.

### Application Management

The dashboard also provides an administrator interface for registering monitored applications.

It supports:

- Token-based administrator login.
- Browser-session authentication.
- CSRF-protected management requests.
- Application registration.
- Secure logout.
- Session restoration after refreshing the browser.

### Two Complementary Visualization Interfaces

Our project uses two interfaces with different responsibilities:

| Flask Application Dashboard | Grafana |
|---|---|
| Displays incidents and diagnoses. | Displays monitoring metrics. |
| Shows severity and alert state. | Shows CPU and memory utilization. |
| Provides troubleshooting recommendations. | Shows HTTP request trends. |
| Supports application management. | Visualizes AI inference budget decisions. |

### Key takeaway

**The Flask dashboard connects monitoring alerts with actionable diagnostic guidance, while Grafana provides the underlying operational metrics and trends. Together, they provide a more complete monitoring and troubleshooting experience.**

---

# 14. Controlled Incident Demonstrations

## Demonstration method

We evaluated the monitoring pipeline using controlled incidents that exercised application availability, HTTP error rates, and container resource thresholds. For each scenario, we observed the Prometheus alert lifecycle and the Flask dashboard's incident and diagnosis views. After each simulation was stopped or the underlying condition was corrected, we verified that the alert resolved.

The four scenarios were:

| Alert | Simulated condition | Configured threshold | Verification |
|---|---|---|---|
| `ApplicationDown` | Monitored application became unavailable | `up == 0` for 15 seconds | Pending, firing, and recovery verified |
| `HighErrorRate` | Application generated HTTP 5xx responses | 5xx rate above 5% for 30 seconds | Pending, firing, and recovery verified |
| `HighCPUUsage` | Temporary container workload increased CPU use | Above 80% of one CPU core for 1 minute | Pending, firing, and recovery verified |
| `HighMemoryUsage` | Container memory use exceeded the configured limit | Above 512 MiB for 1 minute | Pending, firing, and recovery verified |

The alert thresholds and evaluation durations correspond to the Prometheus rules described in Section 8. The experiments demonstrate detection and alert-state transitions; the AI-generated explanations are troubleshooting suggestions and do not establish a confirmed root cause.

## 14.1 High CPU Usage

A temporary Docker container named `cloudops-cpu-demo` was used to generate sustained CPU load. Docker reported approximately 99.51% CPU utilization for the container. Prometheus subsequently reported a `HighCPUUsage` alert value of approximately 95.29%, above the configured 80% threshold.

The alert was first observed in the pending state and then transitioned to firing after the condition persisted for the configured one-minute duration. The Flask dashboard displayed the incident and its AI-assisted explanation, possible causes, and recommended investigation steps. The temporary workload was stopped and removed, and recovery was verified.

![Grafana CPU and memory utilization during the controlled CPU workload](images/incident-evidence/04_grafana_cpu_memory_spike.png){ .incident-screenshot }

*Figure 14.1. Grafana resource panels showing the temporary container's CPU utilization rising toward 100% during the controlled workload.*{: .incident-caption }

![HighCPUUsage pending state and diagnosis](images/incident-evidence/05_cpu_pending_diagnosis.png){ .incident-screenshot }

*Figure 14.2. Flask dashboard showing `HighCPUUsage` in the pending state with AI-assisted troubleshooting guidance.*{: .incident-caption }

![HighCPUUsage firing state and concurrent memory alert](images/incident-evidence/03_cpu_firing_and_memory_pending.png){ .incident-screenshot }

*Figure 14.3. Flask dashboard showing `HighCPUUsage` firing. `HighMemoryUsage` is also shown as pending in this captured view; the two alerts are separate conditions.*{: .incident-caption }

## 14.2 High HTTP Error Rate

The HTTP error scenario generated requests to the application's `/test/error` endpoint, producing HTTP 5xx responses. Grafana showed the corresponding increase in the `/test/error` request rate. Prometheus detected that the 5xx error proportion exceeded the configured threshold, and `HighErrorRate` progressed from pending to firing.

The Flask dashboard displayed the firing incident and AI-assisted diagnostic guidance. After the error-generation activity stopped and the error-rate condition cleared, recovery was verified.

![Grafana HTTP request rate during the error simulation](images/incident-evidence/06_grafana_http_error_spike.png){ .incident-screenshot }

*Figure 14.4. Grafana HTTP request-rate panel showing the temporary increase in requests to `/test/error` during the controlled error simulation.*{: .incident-caption }

![HighErrorRate pending state](images/incident-evidence/09_high_error_rate_pending.png){ .incident-screenshot }

*Figure 14.5. Flask dashboard showing `HighErrorRate` in the pending state.*{: .incident-caption }

![HighErrorRate firing state and diagnosis](images/incident-evidence/08_high_error_rate_firing.png){ .incident-screenshot }

*Figure 14.6. Flask dashboard showing `HighErrorRate` firing and the associated AI-assisted explanation, possible causes, and recommended actions.*{: .incident-caption }

## 14.3 Application Availability and Memory Pressure

The `ApplicationDown` and `HighMemoryUsage` scenarios were also exercised. For `ApplicationDown`, the monitored application was made unavailable long enough to satisfy the configured alert duration. For `HighMemoryUsage`, container memory usage exceeded the configured 512 MiB threshold for the required duration. In both cases, pending and firing states were observed, the triggering condition was corrected, and recovery was verified.

The screenshots in this evidence set include a `HighMemoryUsage` diagnosis view and a concurrent pending memory alert. They are included as supporting dashboard evidence; the complete pending-to-firing-to-recovery verification for both scenarios was recorded during the experiments.

## 14.4 Incident Demonstration Summary

| Scenario | Pending observed | Firing observed | Recovery verified |
|---|---:|---:|---:|
| `ApplicationDown` | Yes | Yes | Yes |
| `HighErrorRate` | Yes | Yes | Yes |
| `HighCPUUsage` | Yes | Yes | Yes |
| `HighMemoryUsage` | Yes | Yes | Yes |

These controlled experiments demonstrate that the system can detect application availability failures, elevated HTTP error rates, and container resource pressure. Prometheus evaluates the conditions and manages alert states; Flask retrieves the alerts and presents them as incidents; the hybrid troubleshooting component supplies rule-based or AI-assisted investigation guidance. Recovery is verified by observing the alert condition clear after the simulated fault is removed or corrected.

**Interpretation:** The experiments validate the end-to-end detection and incident-presentation workflow for the four configured alert types. They do not establish that the AI has identified the actual root cause or that the system performs automatic remediation.

---

# 15. Experimental Evaluation

## What did we actually demonstrate?

We evaluated the system through automated testing, controlled experiments, performance measurements, and remote deployment verification.

### 15.1 Automated Testing

Our automated test suite produced the following results:

| Metric | Result |
|---|---:|
| Tests passed | 156 |
| Additional subtests passed | 10 |
| Failed tests | 0 |

These tests covered application functionality, authentication, monitoring integration, AI provider handling, fallback mechanisms, caching, and Redis inference budgeting.

### 15.2 HTTP Performance Evaluation

We evaluated the Flask health endpoint under sequential, concurrent, and sustained workloads.

**Sustained workload results**

| Metric | Result |
|---|---:|
| Total requests | 29,000 |
| Successful requests | 29,000 |
| Failed requests | 0 |
| Success rate | 100% |
| Concurrent workers | 10 |
| Throughput | 938.92 requests/s |
| Mean latency | 9.752 ms |
| Median latency | 7.880 ms |
| P95 latency | 17.605 ms |
| P99 latency | 26.666 ms |

The results demonstrate that the application handled the tested HTTP workload successfully.

**Important qualification:** These measurements were obtained using the Flask development server and a lightweight health endpoint. They should not be interpreted as production capacity measurements.

### 15.3 Alert Detection and Recovery

We conducted three independent application failure and recovery trials.

| Metric | Average |
|---|---:|
| Application failure detection | 24.658 seconds |
| Application recovery detection | 9.619 seconds |

We also conducted a controlled HTTP error-rate experiment.

| Metric | Result |
|---|---:|
| Experiment duration | 100.2 seconds |
| HTTP 500 responses | 481 |
| Observed error ratio | 93.68% |
| HighErrorRate alert | Firing and subsequently resolved |

These experiments demonstrate that the monitoring system can detect both complete application unavailability and elevated HTTP error rates.

### 15.4 Redis Budget and Failure Resilience

We evaluated concurrent inference-budget reservations.


| Metric | Result |
|---|---:|
| Concurrent attempts | 20 |
| Accepted reservations | 10 |
| Rejected reservations | 10 |
| Configured limit | 10 per 60 seconds |

We also deliberately stopped Redis to evaluate system behavior.

During the experiment:

- Flask health checks continued returning HTTP 200.
- Prometheus continued detecting incidents.
- The incident API remained operational.
- AI inference was prevented because the shared budget was unavailable.
- Rule-based troubleshooting remained available.

This demonstrates that monitoring and deterministic troubleshooting do not depend entirely on AI availability.

### 15.5 Remote Cloud Deployment

We successfully deployed CloudOps AI on an Ubuntu 24.04.5 LTS virtual machine hosted on Indiana University Jetstream2.

The remote deployment included all five services:

- Flask application
- Prometheus
- Grafana
- cAdvisor
- Redis

**Deployment verification results:**

| Verification | Result |
|---|---|
| Docker Compose deployment | Successful |
| Service health checks | 5/5 healthy |
| Deployment smoke tests | 5/5 passed |
| Prometheus target discovery | Verified |
| Container CPU metrics | Available |
| Alert rules | Successfully loaded |
| Grafana health | Verified |
| Remote browser access | Verified through SSH tunneling |

The application and monitoring dashboards were accessed remotely through SSH port forwarding without exposing their administrative interfaces directly to the public internet.

AI inference was disabled during the remote deployment. This allowed us to validate the monitoring and deployment infrastructure independently of an external AI provider.

Equivalent AWS and Chameleon Cloud deployment evaluations remain outstanding.

### Overall evaluation

The experiments demonstrate successful functional integration, controlled incident detection, HTTP performance under the tested workload, and resilience of the rule-based troubleshooting path.

---

# 16. Limitations and Future Improvements

## What remains to be improved?

Although the project demonstrates a working monitoring and troubleshooting architecture, several limitations remain.

### Current limitations

1. **AI diagnostic evaluation:** We have not yet quantitatively measured AI diagnostic accuracy against independently verified root causes.
2. **Performance evaluation:** HTTP benchmarks used the Flask development server and a lightweight endpoint rather than production workloads.
3. **Alert evaluation:** Application failure detection was evaluated using three trials.
4. **Cloud deployment:** Remote deployment was verified on Jetstream2, but AWS and Chameleon evaluations remain outstanding.
5. **Cache distribution:** Diagnosis caching is local to each application process rather than shared across workers.
6. **Automatic remediation:** The system provides recommendations but does not automatically modify infrastructure.

### Future improvements

- Evaluate live AI recommendations against known incident causes.
- Compare OpenAI-compatible and Ollama providers.
- Deploy and evaluate the system on AWS and Chameleon Cloud.
- Conduct additional performance and scalability experiments.
- Introduce distributed diagnosis caching.
- Explore controlled, administrator-approved remediation workflows.

### Important design principle

The system prioritizes reliable monitoring and human-supervised troubleshooting over unverified autonomous infrastructure changes.

---

# 17. Conclusion and Questions

## What have we accomplished?

We developed an integrated cloud monitoring and AI-assisted troubleshooting dashboard that combines established DevOps technologies with optional AI capabilities.

### Three main contributions

**1. Unified Monitoring**

Integrated application metrics, container monitoring, Prometheus alerting, and Grafana visualization.

**2. Hybrid Troubleshooting**

Combined deterministic diagnostic rules with optional AI-generated explanations and recommendations.

**3. Reliability and Resource Management**

Implemented authentication controls, Redis-backed inference budgeting, diagnosis caching, response validation, and deterministic fallback mechanisms.

### Final message

The central contribution of this project is not simply adding AI to a monitoring dashboard.

It is demonstrating how AI-assisted troubleshooting can be integrated into an existing monitoring architecture while maintaining resource controls, security safeguards, and reliable fallback behavior.

**Thank you for your attention.**

Questions?
