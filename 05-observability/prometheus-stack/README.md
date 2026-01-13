# Kube Prometheus Stack

The best way to install this is via Helm, but here is the quickstart.

## Helm Install

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack --create-namespace --namespace monitoring
```
