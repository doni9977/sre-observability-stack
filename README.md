# SRE Capstone — Observability, Autoscaling and CI/CD on Kubernetes

An end-to-end Site Reliability Engineering project: a small Go web service deployed to a local Kubernetes cluster (Minikube) with infrastructure-as-code, autoscaling, monitoring, alerting, load testing and an automated delivery pipeline.

The application itself is intentionally tiny — the project is about the **platform around it**.

## What is inside

| Area | What it does | Where |
|---|---|---|
| Application | Minimal Go HTTP service (port 8080), multi-stage Docker build | `app/` |
| Infrastructure as Code | Terraform provisions the `sre-capstone` Kubernetes namespace | `terraform/` |
| Kubernetes manifests | Deployment, Service and **HorizontalPodAutoscaler** (2–10 replicas, scales on CPU at 65% target and on memory) | `k8s/` |
| Monitoring | Prometheus + Grafana + Alertmanager via Helm values, a `ServiceMonitor` for the app, custom Prometheus rules and a Grafana cluster dashboard | `monitoring/` |
| Alerting | Rules such as `InstanceDown` (`up == 0`) and `HighCPUUsage` (> 80% for the node); Alertmanager routing config | `monitoring/alerts-rules.yaml`, `monitoring/alertmanager-config.yaml` |
| Load testing | **k6** staged test (ramp to 150 virtual users, thresholds: error rate < 1%, p95 latency < 200 ms) and a **Locust** scenario | `load-test.js`, `load-tests/` |
| CI/CD | GitHub Actions: build and push the Docker image to Docker Hub, then deploy to Minikube from a self-hosted runner | `.github/workflows/deploy.yml` |
| Helper script | Applies the HPA and shows live pod / autoscaler status during a load test | `run-sre-tests.sh` |

## Flow

```
git push ─► GitHub Actions ─► build image ─► Docker Hub ─► deploy to Minikube
                                                              │
                      Prometheus ◄── ServiceMonitor ◄─────────┤
                          │                                   │
                  Alertmanager / Grafana            HPA scales pods under k6/Locust load
```

## Run it

Requirements: Minikube, kubectl, Helm, Terraform, k6 (optional: Locust).

```bash
# 1. cluster + namespace
minikube start
cd terraform && terraform init && terraform apply && cd ..

# 2. monitoring stack (kube-prometheus-stack)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -f monitoring/values.yaml

# 3. app + autoscaler + alert rules
kubectl apply -f k8s/
kubectl apply -f monitoring/

# 4. generate load and watch the autoscaler react
./run-sre-tests.sh        # in one terminal
k6 run load-test.js       # in another
```

> `monitoring/values.yaml` contains a default Grafana password and is meant for a throw-away local cluster only. Real alerting tokens are kept out of the repository.

## Tech stack

Go · Docker · Kubernetes · Terraform · Helm · Prometheus · Alertmanager · Grafana · k6 · Locust · GitHub Actions

## What I practised

- Defining an SLO-style performance target (p95 < 200 ms, errors < 1%) and testing it
- Horizontal pod autoscaling and observing it under load
- Alerting rules and notification routing
- A reproducible pipeline from commit to running pods
