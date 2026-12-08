# CloudOps AI

**AI-Assisted Cloud Monitoring and Troubleshooting Platform**

An academic project exploring the integration of cloud application monitoring, incident detection, and hybrid AI-assisted troubleshooting.

**COMP 488 – Cloud Computing, DevOps, and AI**

Loyola University Chicago · December 2026

---

## Project Overview

Modern cloud applications require continuous monitoring to maintain availability, performance, and operational reliability. Conventional monitoring systems can detect predefined failure conditions, but investigating incidents and identifying appropriate troubleshooting actions often requires manual effort.

CloudOps AI explores an integrated approach combining conventional monitoring infrastructure, deterministic incident diagnosis, and optional large language model (LLM) assistance.

The platform is built using Flask, Prometheus, Grafana, cAdvisor, SQLite, Redis, and Docker Compose.

## System Architecture

![CloudOps AI system architecture](project/images/project-overview.png)

**Figure 1.** Overall architecture of the CloudOps AI platform.

### Technology Stack

| Component | Responsibility |
|---|---|
| Flask | Web dashboard, backend APIs, authentication, and incident management |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring visualization |
| cAdvisor | Container resource monitoring |
| SQLite | Persistent application registry |
| Redis | Shared request limiting and AI inference budgeting |
| Ollama / OpenAI-compatible API | Optional LLM-assisted troubleshooting |
| Docker Compose | Container orchestration and deployment |

## Key Capabilities

- Application registration and health monitoring.
- Automated application and infrastructure monitoring.
- Prometheus-based incident detection and alerting.
- Rule-based incident diagnosis.
- Optional AI-assisted troubleshooting using LLM providers.
- Diagnosis caching and shared inference budgeting.
- Administrator authentication and protected management endpoints.
- Automated testing and deployment verification.

## Incident Detection and Troubleshooting

The system follows a hybrid troubleshooting approach.

1. Prometheus collects application and infrastructure metrics.
2. Alerting rules identify abnormal conditions.
3. Flask retrieves and normalizes detected incidents.
4. The rule-based engine provides deterministic recommendations.
5. When enabled and available, an LLM provides additional diagnostic guidance.
6. Invalid or unavailable AI responses fall back to rule-based recommendations.

AI-generated recommendations are read-only. The system does not autonomously execute remediation actions.

## Experimental Highlights

The project was evaluated through functional testing, performance benchmarking, controlled failure simulation, and reliability experiments.

| Evaluation | Result |
|---|---:|
| Automated testing | 156 tests and 10 subtests passed |
| Sustained HTTP benchmark | 29,000 successful requests |
| Sustained throughput | 938.92 requests/second |
| Mean HTTP latency | 9.752 ms |
| Average application failure detection | 24.658 seconds |
| Average recovery detection | 9.619 seconds |
| Redis concurrent reservations | 10 accepted out of 20 attempts |
| Redis failure experiment | Monitoring and rule-based diagnosis remained operational |

These results represent the tested experimental environments, not production-scale performance guarantees.

## Deployment and Validation

The complete five-service Docker Compose environment was verified locally.

A complete five-service remote deployment was verified on an Indiana University Jetstream2 virtual machine on December 7, 2026. Flask, Prometheus, Grafana, cAdvisor, and Redis all passed the deployment smoke tests (5/5). Prometheus target discovery, alert rules, container CPU metrics, and Grafana health were also verified.

AWS EC2 and Chameleon Cloud deployment validation remains outstanding.

## Project Documentation

- [Academic Project Report](project/project.md) — Research background, architecture, implementation, experiments, and conclusions.
- [Deployment Guide](deployment.md) — Installation, configuration, and deployment verification.
- [Final Project Presentation](project/presentation/final/presentation.md) — Complete presentation covering architecture, implementation, demonstrations, and experimental results.
- [Midterm Report](project/midterm.md) — Earlier project development and progress.

## Source Code

[GitHub Repository](https://github.com/cloudmesh-ai-luc/kbass)

[Published Documentation](https://cloudmesh-ai-luc.github.io/kbass/)

---

**Student:** Khalidou Bass
**Course:** COMP 488
**Institution:** Loyola University Chicago
