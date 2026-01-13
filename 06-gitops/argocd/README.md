# ArgoCD

## Installation

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## Access

By default, the Argo CD server is not exposed with an external IP.

**Option 1: Port Forward**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Option 2: LoadBalancer (MetalLB)**
Patch the service to use LoadBalancer:
```bash
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
```

## Initial Password
Get the initial admin password:
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```
User: `admin`
