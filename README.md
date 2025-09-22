# ndr-helm-stack

Deploy **Zeek** + **Suricata** on Kubernetes using Helm charts with integrated Prometheus/Grafana monitoring.

## Quick Start
```bash
helm dependency update
helm install zeek ./charts/zeek
helm install suricata ./charts/suricata
```
