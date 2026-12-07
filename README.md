# CloudOps AI

**AI-Assisted Cloud Monitoring and Troubleshooting Dashboard**

CloudOps AI is a containerized monitoring and troubleshooting platform that integrates application monitoring, infrastructure observability, automated incident detection, and hybrid AI-assisted diagnosis.

The project explores how conventional monitoring systems can be extended with deterministic troubleshooting and optional large language model (LLM) assistance.

**Course:** COMP 488 — Cloud Computing, DevOps, and AI

**Institution:** Loyola University Chicago

**Student:** Khalidou Bass

## Architecture

The platform uses a containerized architecture consisting of:

| Component | Responsibility |
|---|---|
| Flask | Web dashboard, backend APIs, authentication, and incident management |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring visualization |
| cAdvisor | Container resource monitoring |
| SQLite | Persistent application registry |
| Redis | Shared request limiting and AI inference budgeting |
| Ollama / OpenAI-compatible API | Optional LLM-assisted troubleshooting |
| Docker Compose | Container orchestration |

## Key Features

- Application registration and health monitoring.
- Application and infrastructure metrics collection.
- Prometheus-based incident detection and alerting.
- Rule-based incident diagnosis.
- Optional LLM-assisted troubleshooting.
- Diagnosis caching and inference budgeting.
- Administrator authentication and protected management endpoints.
- Automated testing and deployment verification.
- Read-only AI recommendations with deterministic fallback.

## Incident Detection and AI-Assisted Troubleshooting

The system follows a hybrid troubleshooting workflow:

1. Prometheus collects application and infrastructure metrics.
2. Alerting rules detect abnormal conditions.
3. Flask retrieves and normalizes incidents.
4. The rule-based engine generates deterministic diagnostic recommendations.
5. When enabled and available, an LLM provides additional diagnostic guidance.
6. Invalid responses or AI service failures trigger rule-based fallback.

AI-generated recommendations do not autonomously execute infrastructure changes or remediation actions.

## Experimental Results

The project was evaluated through automated testing, HTTP benchmarking, controlled failure simulation, and reliability experiments.

| Evaluation | Result |
|---|---:|
| Automated testing | 156 tests and 10 subtests passed |
| Sustained HTTP benchmark | 29,000 successful requests |
| Sustained throughput | 938.92 requests/second |
| Average HTTP latency | 9.752 ms |
| Average application failure detection | 24.658 seconds |
| Average recovery detection | 9.619 seconds |
| Redis concurrent reservations | 10 accepted out of 20 attempts |
| Redis failure resilience | Monitoring and rule-based diagnosis remained operational |

These measurements reflect the tested experimental environments and should not be interpreted as production-scale performance guarantees.

## Deployment Status

| Environment | Status |
|---|---|
| Local Docker Compose (macOS) | Verified |
| Linux AMD64 image build and health checks | Verified |
| Jetstream2 remote deployment | All five services verified; smoke tests passed (5/5) |
| AWS EC2 | Validation pending |
| Chameleon Cloud | Validation pending |

The complete five-service Docker Compose environment was verified locally and remotely on Jetstream2 on December 7, 2026. All five remote smoke tests passed. Prometheus target discovery, alert-rule loading, container CPU metrics, Grafana health, and remote browser access through SSH port forwarding were verified.

## Quick Start

**Prerequisites:** Git, Python 3, Docker with Compose v2, and Make.

Clone the repository and start the application:

```bash
git clone https://github.com/cloudmesh-ai-luc/kbass.git
cd kbass

make check
make setup
make up
make status
make smoke
```

Once the services are healthy, access the dashboard:

http://localhost:8000

Other monitoring interfaces:

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- cAdvisor: http://localhost:8081

Stop the services:

```bash
make down
```

## Documentation

- [Published Documentation](https://cloudmesh-ai-luc.github.io/kbass/)
- [Academic Project Report](docs/project/project.md)
- [Deployment Guide](docs/deployment.md)
- [Midterm Report](docs/project/midterm.md)

## Source Code

[GitHub Repository](https://github.com/cloudmesh-ai-luc/kbass)

---

**COMP 488 — Loyola University Chicago**
**December 2026**
