# Storefront architecture

## Checkout request path

A checkout request enters through the private Ingress, then passes through the gateway to the checkout service. Checkout uses Redis as a shared dependency. The gateway and checkout write structured request logs that can be correlated by request ID.

```mermaid
flowchart LR
    Client["Checkout client"] --> Ingress["Private Ingress"]
    Ingress --> Gateway

    subgraph Shop["Storefront workloads · pe-shop"]
        Gateway["Gateway"] --> Checkout["Checkout service"]
        Checkout --> Redis["Redis"]
    end

    subgraph GitOps["GitOps · pe-argo"]
        Argo["Argo CD · platform-checkout"]
    end

    Gitea["Storefront Git repository · Gitea"]
    Argo -->|Fetches main branch| Gitea
    Argo -->|Applies the Storefront Helm chart| Checkout
```

## Where the evidence comes from

Prometheus scrapes the gateway, checkout, and Redis exporter. Alloy collects Kubernetes pod logs and sends them to Loki. Grafana queries both data sources. Use the dashboard to establish the time window and Explore to inspect the underlying signals.

```mermaid
flowchart LR
    Metrics["Gateway, checkout, and Redis exporter metrics"] --> Prometheus["Prometheus"]
    PodLogs["Storefront pod logs"] --> Alloy["Alloy"] --> Loki["Loki"]
    Grafana["Grafana"] -->|Queries metrics| Prometheus
    Grafana -->|Queries logs| Loki
```

| Where to look | What you can establish |
|---|---|
| Checkout endpoint | Which response a shopper sees and when. Give a request an ID to correlate it across services. |
| Grafana and Prometheus | When status rates or latency changed and whether the symptom affects all requests or a subset. |
| Loki and kubectl logs | Which component handled a request and what it recorded. Relevant fields include `request_id`, `service`, and `event`. |
| Kubernetes in `pe-shop` | Workload and replica state, Service endpoints, and recent events. |
| Argo CD Application in `pe-argo` | The revision Argo compared, whether resources are in sync, and the reported resource health. |
| Storefront Git repository | The changes recorded on `main` and the desired configuration in `deploy/`. |

## Change and recovery checks

The Storefront Git repository runs on a separate Git service, and the access handoff has its browser address. Argo CD renders the Helm chart under `deploy/` from `main` and reconciles the gateway, checkout, Redis, and their Services in `pe-shop`. The chart loads `deploy/values.yaml`. Platform owns the telemetry and supporting components through separate Argo CD applications. Use the incident’s access handoff for all service URLs.

Compare the exact Git revision, the live Kubernetes state, and the checkout response after a change. Argo sync status tells you whether the resources match the revision. The request path tells you whether checkout is serving successfully.

[Common queries and kubectl commands](queries.md)
