# Ingress Nginx Controller

Since we have MetalLB, Ingress Nginx will automatically get a LoadBalancer IP.

## Installation

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

## Verification

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
```
It should show an `EXTERNAL-IP` from your MetalLB pool.
