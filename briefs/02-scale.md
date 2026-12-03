# Checkout errors after a capacity increase

## On-call handoff

Storefront increased checkout capacity ahead of a promotion. The service was healthy before the change. Since then, shoppers have seen a sustained rise in HTTP 503 responses, and some requests succeed on retry.

The Deployment shows the requested number of Ready replicas. The application team saw normal CPU and memory usage in its initial check and is available to help. The promotion team needs a recommendation on whether to proceed at the current capacity.

## Service context

Checkout requests pass through the gateway to the checkout service, which uses a shared Redis dependency.

- Kubernetes namespace `pe-shop` contains the storefront workloads.
- Grafana dashboard **Checkout / incident investigation** shows request metrics. Use Explore for logs.
- The Storefront Git repository tracks desired state on `main` under `deploy/`. Argo CD reports the deployed revision in the `platform-checkout` Application in `pe-argo`.
- Use the checkout and tool URLs in your access handoff.

## Next incident update

Quantify the impact and identify where the errors originate. Recommend an immediate mitigation and explain its capacity trade-offs. If you make a durable change, verify the customer path and check the signals that would tell you whether the system can handle the planned demand.
