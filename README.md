# 5g-core-mockup

Kubernetes skeleton for three 5G-core example services:

- PCF
- NRF
- UDM

Each service has its own Deployment and ClusterIP Service in [k8s/](k8s). The pods use nginx and serve a simple response that includes the service name and the pod id.

Apply everything with:

```bash
kubectl apply -f k8s/
```