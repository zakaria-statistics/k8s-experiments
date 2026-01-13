# Kubernetes Experiment Repository

This repository contains standard configurations for bootstrapping a functional Kubernetes cluster on Proxmox/VMs.

## Structure

- **00-networking/**: Connectivity essentials.
  - **MetalLB**: Provides `LoadBalancer` implementation (since we aren't on AWS/GCP).
- **01-apps/**: Sample applications.
  - **Nginx**: Basic web server to verify routing and load balancing.
- **02-operators/**: Operational logic (monitoring, etc.).

## Quick Start

1. **Install MetalLB (Networking)**
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml
   # Wait for controller to be running
   kubectl wait --namespace metallb-system \
                --for=condition=ready pod \
                --selector=app=metallb \
                --timeout=90s
   # Apply configuration
   kubectl apply -f 00-networking/metallb/config.yaml
   ```

2. **Deploy Test App**
   ```bash
   kubectl apply -f 01-apps/nginx/
   ```

