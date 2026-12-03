# Checkout failures after a security change

## On-call handoff

Checkout started returning HTTP 503 shortly after a platform security change restricted service-to-service traffic. The checkout Pods are Ready and Argo CD reports the application as Synced. The application team says there was no accompanying checkout release.

Platform owns the investigation. Security wants the intended traffic restrictions preserved while Storefront restores checkout.

## Service context

Checkout requests pass through the gateway to the checkout service, which uses Redis.

- Kubernetes namespace `pe-shop` contains the storefront workloads.
- Grafana dashboard **Checkout / incident investigation** shows request metrics. Use Explore for logs.
- The Storefront Git repository tracks desired state on `main` under `deploy/`. Argo CD reports the deployed revision in the `platform-checkout` Application in `pe-argo`.
- Use the checkout and tool URLs in your access handoff.

## Next incident update

Identify the failing part of the request path and show the evidence that connects it to a change. Propose a scoped way to restore checkout. Verify the customer path and demonstrate that the intended traffic restrictions still hold after the change.
