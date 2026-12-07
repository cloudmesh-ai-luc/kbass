# CloudOps AI — Deployment Guide

CloudOps AI is an AI-assisted cloud monitoring and troubleshooting dashboard built with Flask, Prometheus, Grafana, cAdvisor, Redis, and Docker Compose.

This guide documents local deployment, remote Jetstream2 deployment, configuration, verification, and the remaining cloud deployment work.

## Deployment Environments

| Environment | Validation Status |
|---|---|
| Local Docker Compose (macOS) | Verified |
| Linux AMD64 Docker image | Build and health checks verified |
| Indiana University Jetstream2 | Full remote deployment verified |
| Jetstream2 five-service smoke test | Passed (5/5) |
| Remote Prometheus and cAdvisor metrics | Verified |
| Remote Grafana dashboard access | Verified through SSH tunnel |
| AWS EC2 | Validation pending |
| Chameleon Cloud | Validation pending |

**Deployment evidence:** On December 7, 2026, CloudOps AI was successfully deployed on a dedicated Ubuntu 24.04.5 LTS virtual machine on Indiana University Jetstream2. All five services passed the deployment smoke test. Prometheus target discovery, alert-rule loading, live infrastructure metrics, Grafana health, and remote browser access through SSH port forwarding were verified. The VM is retained for reuse through OpenStack shelving rather than being deleted.

---

## 1. Prerequisites

The following tools are required:

- Git
- Python 3
- Docker Engine or Docker Desktop
- Docker Compose v2
- Make

For remote Linux deployments, an Ubuntu virtual machine with sufficient disk space, memory, and CPU resources is required.

Docker must be running before starting the application.

## 2. Local Installation

Clone the repository and select the implementation branch:

```bash
git clone https://github.com/kbass-maker/kbass.git
cd kbass
git checkout project-implementation
```

Verify prerequisites:

```bash
make check
```

Initialize the configuration:

```bash
make setup
```

The setup command creates `.env.cloudops` with generated administrator credentials and initializes the required directories. Existing configuration is preserved.

## 3. Start CloudOps AI Locally

Build and start the Docker Compose services:

```bash
make up
```

Check container status:

```bash
make status
```

Wait until all five services report healthy before running the smoke tests.

## 4. Access the Local Services

| Service | Local URL |
|---|---|
| Flask application | http://localhost:8000 |
| Flask health endpoint | http://localhost:8000/health |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| cAdvisor | http://localhost:8081 |

Services are bound to localhost by default. Redis is accessible internally through the Docker Compose network.

## 5. Verify the Local Deployment

Run the deployment smoke tests:

```bash
make smoke
```

The existing smoke-test script verifies:

1. Flask health endpoint.
2. Prometheus readiness endpoint.
3. Grafana health API.
4. cAdvisor health endpoint.
5. Redis connectivity using `redis-cli ping`.

A successful execution reports:

```text
Results: 5/5 checks passed
```

Run automated Python tests:

```bash
make test
```

The automated tests verify application functionality, authentication, monitoring integration, troubleshooting, caching, inference budgeting, and failure handling.

## 6. Stop the Local Application

Stop the services:

```bash
make down
```

To remove orphan containers:

```bash
make clean
```

These commands do not intentionally remove persistent application data.

---

## 7. Cloud Deployment Configuration

The project includes two Compose configuration files:

| File | Responsibility |
|---|---|
| `compose.yaml` | Defines the five application and monitoring services |
| `compose.cloud.yaml` | Adds cloud-specific environment configuration and persistent Grafana storage |

The cloud override retains all five services:

- Flask application.
- Prometheus.
- cAdvisor.
- Grafana.
- Redis.

It also replaces the Flask environment file with `.env.cloud` and introduces a persistent Grafana Docker volume.

### 7.1 Cloud Environment File

The cloud deployment uses `.env.cloud`, not `.env.cloudops`.

Create a cloud environment file from the template:

```bash
cp .env.example .env.cloud
chmod 600 .env.cloud
```

Edit the file:

```bash
nano .env.cloud
```

Configure the following values:

- `CLOUDOPS_ADMIN_TOKEN`
- `CLOUDOPS_SESSION_SECRET`
- `CLOUDOPS_AI_ENABLED`
- `CLOUDOPS_AI_PROVIDER`
- `CLOUDOPS_AI_MODEL`
- AI provider endpoint and credentials, if hosted inference is enabled.

Replace both administrator credential placeholders with independently generated strong secrets.

AI inference should remain disabled unless the selected provider is reachable and its credentials have been configured.

For Ollama, ensure that the configured URL is reachable from the application container. Do not assume that a macOS-specific hostname such as `host.docker.internal` is automatically valid in a remote Linux deployment.

Redis and Prometheus internal service URLs should retain their Docker network configuration.

Never commit `.env.cloud` or actual credentials to Git.

### 7.2 Validate Cloud Configuration

Before deployment, validate the combined Compose configuration:

```bash
docker compose -f compose.yaml -f compose.cloud.yaml config --quiet
```

Check the Compose version:

```bash
docker compose version
```

A successful configuration check confirms that Docker Compose can parse the configuration. It does not establish that the services have been deployed successfully.

---

## 8. Verified Remote Deployment — Jetstream2

### 8.1 Deployment Environment

On December 7, 2026, CloudOps AI was successfully deployed on a virtual machine hosted by Indiana University Jetstream2.

The verified environment had the following specifications:

| Property | Configuration |
|---|---|
| Cloud platform | Indiana University Jetstream2 |
| Instance flavor | m3.quad |
| vCPUs | 4 |
| RAM | 15 GiB |
| Root disk | 20 GB |
| Operating system | Ubuntu 24.04.5 LTS |
| Architecture | AMD64 |
| Deployment method | Docker Compose |
| Project branch | project-implementation |

The deployment used the project's implementation branch:

https://github.com/kbass-maker/kbass

The upstream project repository is:

https://github.com/cloudmesh-ai-luc/kbass

### 8.2 Application Architecture

The remote deployment consists of five containerized services:

| Service | Responsibility |
|---|---|
| Flask | Monitoring application and API |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring visualization |
| cAdvisor | Container resource monitoring |
| Redis | Shared request limiting and AI inference budgeting |

The deployment uses:

- `compose.yaml` for the application and monitoring services.
- `compose.cloud.yaml` for cloud-specific configuration and persistent Grafana storage.
- `.env.cloud` for private deployment configuration.

The cloud environment file contains independently generated administrator and session secrets. It is excluded from Git and must never be published.

### 8.3 Reproducing the Remote Deployment

The following procedure describes how to reproduce the Jetstream2 deployment.

**Step 1 — Provision an Ubuntu virtual machine**

Create an Ubuntu 24.04 virtual machine on Jetstream2.

The verified deployment used an `m3.quad` instance with four vCPUs, 15 GiB RAM, and a 20 GB root disk.

Configure SSH access through the cloud security group and record the assigned public IP address.

**Step 2 — Connect to the virtual machine**

From the development machine:

```bash
ssh ubuntu@JETSTREAM2_PUBLIC_IP
```

**Step 3 — Install prerequisites**

```bash
sudo apt-get update
```

Install Git, Python, and other required utilities.

Install Docker Engine and the Compose plugin using the official Ubuntu instructions:

https://docs.docker.com/engine/install/ubuntu/

Verify:

```bash
docker --version
docker compose version
git --version
python3 --version
```

Enable Docker:

```bash
sudo systemctl enable --now docker
sudo docker info
```

**Step 4 — Clone the project**

```bash
git clone https://github.com/kbass-maker/kbass.git
cd kbass
```

Add the upstream repository:

```bash
git remote add upstream \
  https://github.com/cloudmesh-ai-luc/kbass.git

git fetch upstream
```

Select the implementation branch:

```bash
git switch -c project-implementation \
  --track origin/project-implementation
```

Verify:

```bash
git status
git branch --show-current
```

**Step 5 — Configure the cloud environment**

Generate independent administrator and session secrets:

```bash
umask 077

ADMIN_TOKEN=$(openssl rand -hex 32)
SESSION_SECRET=$(openssl rand -hex 32)
```

Create the private cloud environment file:

```bash
cat > .env.cloud <<EOF
CLOUDOPS_ADMIN_TOKEN=${ADMIN_TOKEN}
CLOUDOPS_SESSION_SECRET=${SESSION_SECRET}

CLOUDOPS_HTTPS_ENABLED=false

CLOUDOPS_AI_ENABLED=false
CLOUDOPS_AI_PROVIDER=ollama
CLOUDOPS_AI_MODEL=qwen3:4b
CLOUDOPS_OLLAMA_URL=http://localhost:11434

CLOUDOPS_RATE_LIMIT_STORAGE_URI=redis://redis:6379/0
CLOUDOPS_AI_BUDGET_REDIS_URL=redis://redis:6379/0

PROMETHEUS_URL=http://prometheus:9090

ENABLE_ERROR_SIMULATION=false
EOF

chmod 600 .env.cloud
```

Initialize the required directories:

```bash
mkdir -p data prometheus/targets

printf '[]\n' > prometheus/targets/registered-apps.json
```

AI inference remains disabled unless an authorized and reachable provider has been configured.

Never publish `.env.cloud` or its contents.

**Step 6 — Validate the Compose configuration**

```bash
docker compose \
  -f compose.yaml \
  -f compose.cloud.yaml \
  config --quiet
```

**Step 7 — Build and start the deployment**

```bash
docker compose \
  -f compose.yaml \
  -f compose.cloud.yaml \
  up -d --build
```

**Step 8 — Check service status**

```bash
docker compose \
  -f compose.yaml \
  -f compose.cloud.yaml \
  ps
```

Wait until all five services report healthy status.

Inspect logs if necessary:

```bash
docker compose \
  -f compose.yaml \
  -f compose.cloud.yaml \
  logs --tail=100
```

**Step 9 — Execute the deployment smoke test**

Run from the project directory:

```bash
COMPOSE_FILE=compose.yaml:compose.cloud.yaml \
python3 scripts/smoke.py
```

The successful December 7 deployment produced:

```text
CloudOps AI — Deployment Smoke Test
-----------------------------------
PASS: Flask
PASS: Prometheus
PASS: Grafana
PASS: cAdvisor
PASS: Redis

Results: 5/5 checks passed
```

All five service health checks passed under the tested deployment configuration.

### 8.4 Prometheus Target Verification

Prometheus successfully discovered two monitoring targets:

| Target | Endpoint | Health |
|---|---|---|
| Flask application | app:8000 | UP |
| cAdvisor | cadvisor:8080 | UP |

Inspect the targets API:

```bash
curl -s http://localhost:9090/api/v1/targets \
  | python3 -m json.tool
```

The successful deployment returned healthy target states, empty scrape errors, and five-second scrape intervals.

No dropped targets were reported.

### 8.5 Alert-Rule Verification

Inspect the Prometheus rules API:

```bash
curl -s http://localhost:9090/api/v1/rules \
  | python3 -m json.tool
```

All four configured alert rules were successfully loaded.

| Alert | Condition | Duration | Severity |
|---|---|---:|---|
| ApplicationDown | Application scrape unavailable | 15 seconds | Critical |
| HighErrorRate | HTTP 5xx ratio above 5% | 30 seconds | Warning |
| HighCPUUsage | CPU usage above 80% | 60 seconds | Warning |
| HighMemoryUsage | Memory usage above 512 MiB | 60 seconds | Warning |

All four rules reported healthy evaluation status.

They were inactive during deployment verification because no incidents were being simulated.

This confirms successful rule loading and evaluation, not remote reproduction of every incident simulation.

### 8.6 Live Infrastructure Metrics

Prometheus was queried to verify metrics collection.

The following query was executed:

```promql
up
```

The result was:

| Target | Value |
|---|---:|
| flask-app | 1 |
| cadvisor | 1 |

A second query was executed:

```promql
count(container_cpu_usage_seconds_total)
```

The initial deployment returned:

```text
48
```

This confirmed that cAdvisor was exposing container CPU metric series to Prometheus.

The observed count is specific to the tested deployment and is not a fixed expected value.

### 8.7 Grafana Verification

Grafana health was verified using:

```bash
curl -s http://localhost:3000/api/health \
  | python3 -m json.tool
```

The remote deployment returned:

- Database status: `ok`
- Grafana version: `13.2.3`

The Grafana web interface was also successfully accessed remotely through SSH port forwarding.

### 8.8 Remote Browser Access Through SSH

The application and monitoring interfaces are bound to localhost on the remote VM.

SSH port forwarding provides access without directly exposing the administrative interfaces to the public internet.

From the development machine, execute:

```bash
ssh -N \
  -L 8000:127.0.0.1:8000 \
  -L 9090:127.0.0.1:9090 \
  -L 3000:127.0.0.1:3000 \
  ubuntu@JETSTREAM2_PUBLIC_IP
```

Keep the SSH connection open while using the browser.

The following addresses provide access to the remote services:

| Service | Browser address |
|---|---|
| CloudOps AI | http://localhost:8000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

The browser runs locally, but the application and monitoring services execute on the remote Jetstream2 virtual machine.

This provides a practical demonstration of the deployed cloud application without publicly exposing administrative interfaces.

### 8.9 Deployment Verification Summary

The December 7, 2026 deployment successfully demonstrated:

- Deployment of five Docker Compose services.
- Healthy status for all five services.
- Successful five-service smoke test (5/5).
- Prometheus discovery of Flask and cAdvisor.
- Successful loading of four Prometheus alert rules.
- Collection of live container CPU metrics.
- Healthy Grafana database status.
- Remote browser access through SSH port forwarding.

These results demonstrate successful remote deployment and monitoring under the tested conditions.

They do not establish production-scale performance or quantitative AI diagnostic accuracy.

---

## 9. Presentation and VM Lifecycle

The Jetstream2 deployment can be retained between demonstrations by shelving and subsequently recovering the virtual machine.

This avoids deleting the instance and recreating the deployment for every presentation.

### 9.1 Recover the VM

Activate the CloudMesh virtual environment on the development machine:

```bash
source ~/.venvs/cloudmesh-ai-vm/bin/activate
```

Set the instance name using the name assigned during provisioning:

```bash
export VM_NAME="YOUR_VM_NAME"
```

Check the instance:

```bash
openstack --os-cloud jetstream server show \
  "$VM_NAME" \
  -c status -c addresses
```

If the instance is shelved, recover it:

```bash
openstack --os-cloud jetstream server unshelve "$VM_NAME"
```

Wait until its status becomes `ACTIVE`.

Verify its current floating IP before connecting.

### 9.2 Verify the Deployment

Connect to the VM:

```bash
ssh ubuntu@JETSTREAM2_PUBLIC_IP
```

Navigate to the repository:

```bash
cd ~/kbass
```

Check the services:

```bash
docker compose \
  -f compose.yaml \
  -f compose.cloud.yaml ps
```

Run the smoke test again:

```bash
COMPOSE_FILE=compose.yaml:compose.cloud.yaml \
python3 scripts/smoke.py
```

Confirm that the services are healthy before presenting.

### 9.3 Demonstrate the Application

From the development machine, establish the SSH tunnel:

```bash
ssh -N \
  -L 8000:127.0.0.1:8000 \
  -L 9090:127.0.0.1:9090 \
  -L 3000:127.0.0.1:3000 \
  ubuntu@JETSTREAM2_PUBLIC_IP
```

Open the Flask application, Prometheus, and Grafana in the browser.

Demonstrate the monitoring interface, application metrics, container resource metrics, and alert configuration.

### 9.4 Shelve the VM After the Demonstration

Terminate the SSH tunnel using `Ctrl+C`.

Shelve the instance from the development machine:

```bash
openstack --os-cloud jetstream server shelve "$VM_NAME"
```

Verify the resulting state:

```bash
openstack --os-cloud jetstream server show \
  "$VM_NAME" \
  -c status
```

The expected state after offloading is:

```text
SHELVED_OFFLOADED
```

Shelving preserves the instance for subsequent reuse. Actual resource allocation and billing treatment should be checked against Jetstream2 policies.

---

## 10. AWS EC2 and Chameleon Cloud

AWS EC2 and Chameleon Cloud remain future deployment evaluation targets.

The successful Jetstream2 deployment establishes a verified remote Linux deployment, but does not establish successful deployment on AWS or Chameleon Cloud.

Before either environment can be marked as verified, the following steps are required:

1. Provision the remote environment.
2. Install Docker Engine and Docker Compose.
3. Configure the cloud environment file.
4. Deploy all required services.
5. Execute the smoke tests.
6. Verify Prometheus target discovery and Grafana operation.
7. Record the deployment results.

No successful end-to-end AWS or Chameleon deployment is claimed in this report.

---

## 11. Security Considerations

- Never commit `.env.cloudops`, `.env.cloud`, API keys, administrator tokens, or session secrets.
- Use independent administrator and session secrets.
- Restrict SSH access using cloud firewall or security-group rules.
- Keep administrative dashboards inaccessible from the public internet unless protected by appropriate authentication and TLS.
- Enable hosted AI inference only with authorized provider credentials.
- Review incident information before sending it to external AI providers.
- Maintain backups of persistent application data and configuration.
- Avoid exposing Redis directly to external networks.
- Use SSH tunneling for administrative access during initial cloud deployment.
- Use placeholders for public IP addresses and instance names in shared documentation.

---

## 12. Deployment Validation Summary

| Environment | Status |
|---|---|
| Local Docker Compose (macOS) | Verified |
| Linux AMD64 Docker image build and health checks | Verified |
| Jetstream2 remote deployment | Verified |
| Jetstream2 five-service smoke test | Passed (5/5) |
| Prometheus target discovery | Verified |
| Four Prometheus alert rules | Loaded and healthy |
| Live cAdvisor CPU metrics | Verified |
| Grafana health | Verified |
| Remote browser access through SSH | Verified |
| AWS EC2 | Validation pending |
| Chameleon Cloud | Validation pending |

The Jetstream2 deployment demonstrates that CloudOps AI can operate as a complete five-service monitoring stack on a remote cloud virtual machine.

The successful smoke test, Prometheus target discovery, alert-rule loading, live infrastructure metrics, and remote dashboard access provide evidence of the deployment's operational readiness under the tested configuration.

The previously conducted local incident simulations provide complementary evidence of monitoring and alerting behavior.

The findings should be interpreted within the scope of the tested environments and configurations. They do not establish production-scale performance, multi-cloud deployment readiness, or quantitative AI diagnostic accuracy.
