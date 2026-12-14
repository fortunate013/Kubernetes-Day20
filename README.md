# Kubernetes Day 20

This project shows how to run NGINX on Kubernetes using Pods, Deployments, and Services.

## What’s included

All Kubernetes manifests are in the `manifests/` folder.

| File | What it creates |
|---|---|
| `pod.yaml` | One standalone NGINX Pod |
| `deployment.yaml` | A Deployment that runs two NGINX Pods |
| `service.yaml` | A ClusterIP Service for the `web-app` Deployment |
| `academy-web.yaml` | A Deployment that runs three NGINX Pods |
| `academy-service.yaml` | A ClusterIP Service for the `academy` Deployment |

The standalone Pod is separate from the Deployments. Each Service selects the Pods belonging to its matching Deployment.

## Requirements

- A running Kubernetes cluster
- `kubectl` configured to access the cluster

Check which cluster you are using:

```bash
kubectl config current-context
