# AI‑Assisted Cloud Monitoring and Troubleshooting Dashboard
**Author:** Khalidou Bass
**Supervisor:** Gregor von Laszewski
**Keywords:** AI‑Assisted Monitoring, Cloud Computing, DevOps, Prometheus, Grafana, LLM‑Assisted Troubleshooting

# Project Overview
The project delivers a containerized platform that combines conventional monitoring (Prometheus, Grafana, cAdvisor) with rule‑based incident diagnosis and optional large‑language‑model (LLM) assistance.  It enables administrators to detect application downtime, high error‑rate alerts, and resource anomalies, then receive deterministic explanations and, when enabled, AI‑generated troubleshooting recommendations.  The prototype demonstrates a practical hybrid of Cloud‑Ops monitoring and AI‑assisted diagnostics while remaining fully reproducible via Docker Compose.

# Cloud Computing
The platform is provisioned on an Indiana University **Jetstream2** OpenStack virtual machine (Ubuntu 24.04, ≈2 vCPU, 6 GiB RAM).  The VM hosts the five Docker services (Flask app, Prometheus, Grafana, cAdvisor, Redis) orchestrated by Docker Compose.  Jetstream2 provides on‑demand compute, networking, and storage, allowing the entire stack to be deployed, tested, and torn down with minimal cost.  The architecture isolates the monitoring stack behind an SSH tunnel, exposing only the Grafana UI and health endpoint to the internet, thus delivering secure, scalable cloud deployment.

# DevOps
Development is tracked in GitHub with a full CI pipeline on **GitHub Actions**.  The workflow runs unit‑ and integration‑tests (156 passing tests), builds the Docker images, validates the Docker Compose configuration, and executes a deployment‑verification script (`scripts/smoke.py`) that confirms service health, alert detection, and AI‑fallback behavior on the remote Jetstream2 VM.  Docker Compose provides reproducible local development, while the CI pipeline ensures consistent container builds, automated testing, and a release‑gate that only allows merges when all stages (static analysis, testing, image build, vulnerability scan, and optional AI inference) succeed.

# AI
AI is integrated through a **provider abstraction** supporting an OpenAI‑compatible API or a locally‑hosted Ollama model.  When enabled, the platform sends selected incident information to the LLM, which returns a structured explanation, possible causes, and recommended remediation steps.  Inference requests are controlled by a **Redis‑backed budget** (`CLOUDOPS_AI_ENABLED`, `CLOUDOPS_AI_BUDGET`) to limit usage and cost.  If the AI service is unavailable, times out, or yields an invalid response, the system automatically falls back to deterministic rule‑based troubleshooting, guaranteeing continuous operation.

# Cross‑Domain Integration
The solution tightly couples cloud provisioning, DevOps automation, and AI assistance:
* **Cloud:** Jetstream2 provides the compute instance where all Docker services run.
* **DevOps:** CI builds, tests, and deploys the container stack; Docker Compose orchestrates the services; health checks and smoke tests verify end‑to‑end behavior.
* **AI:** The optional LLM layer consumes monitoring alerts, applies inference‑budget controls, and augments deterministic diagnostics with natural‑language explanations.
This integration showcases how a cloud‑native monitoring stack can be extended with AI‑assisted troubleshooting while preserving reproducibility and operational safety through DevOps practices.

# References
- Repository URL: [https://github.com/cloudmesh-ai-luc/kbass](https://github.com/cloudmesh-ai-luc/kbass)  
- Report URL: [https://github.com/cloudmesh-ai-luc/kbass/blob/main/project/project.md](https://github.com/cloudmesh-ai-luc/kbass/blob/main/project/project.md)  
- Documentation/Manual URL: [https://cloudmesh-ai-luc.github.io/kbass/](https://cloudmesh-ai-luc.github.io/kbass/)