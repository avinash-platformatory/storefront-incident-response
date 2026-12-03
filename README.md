# Storefront incident response

You’re taking over on-call for Storefront. Start with the incident in your handoff, then use kubectl and the browser to investigate and restore checkout.

- [Checkout failures during releases](briefs/01-rollout.md)
- [Checkout errors after a capacity increase](briefs/02-scale.md)
- [Checkout failures after a security change](briefs/03-network-policy.md)

See the [Storefront architecture](architecture.md) for the checkout request path, telemetry, and deployment flow.

## Get connected

Use the kubeconfig and service links supplied with your handoff. Connect to the private network before opening the checkout endpoint, Grafana, and the Storefront Git repository. Keep credentials in the secure channel used to deliver them. The [access sheet](session-details.example.md) lists the information you need.

```sh
export KUBECONFIG=/path/to/storefront.kubeconfig
kubectl config current-context
kubectl -n pe-shop get deployments,pods,services,endpointslices
kubectl -n pe-argo get application.argoproj.io platform-checkout
```

## Investigate

Open **Checkout / incident investigation** in Grafana and select a time range that includes the reported failures. Use **Explore** for Prometheus and Loki. [Common queries and kubectl commands](queries.md)

Review the change history on `main` in the Storefront Gitea repository. The Helm chart lives under `deploy/`. Compare `deploy/values.yaml` and the chart templates with the live workload, customer responses, and the timing of the failures.

## Mitigate and validate

Tell the incident lead what you propose to change, its expected impact, and how you would roll it back. Coordinate any temporary live changes with the incident lead. For a durable change, use Gitea’s web editor and commit the agreed change to `main`. Record the commit SHA, confirm Argo CD reconciles it, and verify the customer path and any constraints from the incident handoff.

In your next update, cover current impact, what the evidence supports, what you changed or recommend changing, and what you’ll check next.
