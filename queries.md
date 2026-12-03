# Investigation reference

Use a consistent time range when comparing a deployment change, request traffic, and logs.

## Kubernetes

```sh
kubectl -n pe-shop get deployments,pods,services,endpointslices
kubectl -n pe-shop get events --sort-by=.metadata.creationTimestamp
kubectl -n pe-shop logs deploy/gateway --since=5m --tail=30
kubectl -n pe-argo get application.argoproj.io platform-checkout -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision
```

## Prometheus

Compare gateway request rate by HTTP status in Explore.

```promql
sum by (status) (rate(gateway_requests_total{namespace="pe-shop"}[1m]))
```

## Loki

Use a sample request ID to correlate logs. To label a browser request, append `?id=my-check-001` to the checkout URL and inspect the response status in your browser's Network tab.

```logql
{namespace="pe-shop"} | json | request_id="my-check-001"
```
