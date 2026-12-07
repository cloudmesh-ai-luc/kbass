# Evaluation and Results

This directory documents the scope of the experimental evaluation presented in the COMP 488 final project presentation.

## Evaluation areas

The presentation reports experiments covering:

- Application availability and incident detection.
- HTTP error-rate monitoring.
- CPU and memory alert behavior.
- Concurrent Redis-backed AI inference-budget reservations.
- Redis failure and rule-based troubleshooting resilience.
- HTTP performance under the tested workload.
- Remote deployment and monitoring verification.

## Selected verified results

### AI inference budget

| Metric | Result |
|---|---:|
| Concurrent attempts | 20 |
| Accepted reservations | 10 |
| Rejected reservations | 10 |
| Configured limit | 10 per 60 seconds |

### Redis failure resilience

During the controlled Redis outage experiment:

- Flask health checks continued returning HTTP 200.
- Prometheus continued detecting incidents.
- The incident API remained operational.
- AI inference was prevented because the shared budget was unavailable.
- Rule-based troubleshooting remained available.

### Jetstream2 remote deployment

The December 7, 2026 deployment successfully verified:

- Five services deployed and healthy.
- Five out of five smoke tests passed.
- Prometheus target discovery.
- Alert-rule loading.
- Container CPU metric collection.
- Grafana health.
- Remote browser access through SSH tunneling.

## Interpretation and limitations

These results demonstrate functional integration and the tested failure-handling behavior. They should not be interpreted as proof of production-scale performance or quantitative AI diagnostic accuracy.

AI diagnostic accuracy against independently verified root causes has not yet been quantitatively established.

HTTP benchmark results were obtained using the Flask development server and a lightweight endpoint rather than production workloads.

AWS and Chameleon Cloud deployment evaluations remain outstanding.

## Supporting evidence

The final presentation contains the summarized experimental findings and references the relevant incident screenshots.

Raw deployment evidence and private environment configuration are maintained separately and are not included in this public documentation directory.
