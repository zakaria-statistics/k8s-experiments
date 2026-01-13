# Longhorn Distributed Block Storage

Great for PersistentVolumes in homelabs.

## Prerequisites
Ensure `open-iscsi` is installed on all workers (we handled this in the base image, but verify).

## Installation

```bash
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/v1.5.3/deploy/longhorn.yaml
```

## Access UI

Longhorn creates a frontend service. You can expose it via NodePort or Ingress.
```bash
kubectl get svc -n longhorn-system longhorn-frontend
```
