# 5g-core-mockup

Kubernetes skeleton for three 5G-core example services:

- PCF
- NRF
- UDM

Each service has separate Deployment and ClusterIP Service manifests in [k8s/](k8s):

- pcf-deployment.yaml / pcf-service.yaml
- nrf-deployment.yaml / nrf-service.yaml
- udm-deployment.yaml / udm-service.yaml

The pods use nginx and serve a simple response that includes the service name and the pod id.

Apply everything with:

```bash
kubectl apply -f k8s/
```