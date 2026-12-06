# Enterprise API Observability

A hands-on project to design and build an enterprise-style observability platform for cloud-native applications.

## Objective

Build an API platform with multiple microservices and implement end-to-end observability using metrics, logs, and distributed traces.

The project will evolve from a local Docker Compose environment to Kubernetes-based deployment.

## Planned Architecture

- API Gateway
- Customer Service
- Payment Service
- Prometheus – Metrics collection
- Grafana – Dashboards and alerting
- Loki and Alloy – Log aggregation
- OpenTelemetry Collector – Telemetry collection
- Tempo – Distributed tracing

## Learning Roadmap

1. Build the application and local development environment.
2. Implement Prometheus metrics and Grafana dashboards.
3. Centralise application logs using Loki.
4. Instrument services with OpenTelemetry.
5. Implement distributed tracing using Tempo.
6. Investigate simulated production incidents.
7. Containerise and deploy the platform on Kubernetes.
8. Introduce Terraform, Helm and GitLab CI/CD.

## Incident Scenarios

- Investigate increased API response latency.
- Identify and troubleshoot payment service failures.
- Correlate metrics, logs and traces.
- Investigate high CPU and memory utilisation.

## Repository Structure

The repository structure will evolve as the project progresses.

## Status

<escape>🚧</escape> Initial setup – project development in progress.
