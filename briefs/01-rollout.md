# Checkout failures during releases

## On-call handoff

Storefront Support has reported intermittent checkout failures during recent releases. Affected requests return HTTP 503. The Deployment eventually reports success, and checkout appears stable between releases.

The application team reports no changes to checkout business logic in the affected releases. They’re holding the next release while Platform investigates. Coordinate with the release owner if a controlled redeploy would help confirm your findings.

## Service context

Checkout requests pass through the gateway to the checkout service, which uses Redis.

- Kubernetes namespace `pe-shop` contains the storefront workloads.
- Grafana dashboard **Checkout / incident investigation** shows request metrics. Use Explore for logs.
- The Storefront Git repository tracks desired state on `main` under `deploy/`. Argo CD reports the deployed revision in the `platform-checkout` Application in `pe-argo`.
- Use the checkout and tool URLs in your access handoff.

## Next incident update

Report when the failures occur, what changed around the affected releases, and the strongest evidence linking the two. Recommend whether to hold or resume deployments. If you make a change, explain how a fresh release will demonstrate recovery and what result would make you roll it back.
