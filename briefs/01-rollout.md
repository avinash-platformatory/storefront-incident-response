# Incident 01 - Checkout failures during releases

You are on call for the Storefront team. The session lasts about 60 minutes. Explain your findings and next steps if you run out of time.

## Situation

The Storefront team reports a spike in checkout failures during routine application releases. Customers sometimes receive **503** responses for a short period, even though the release completes successfully. Between deployments the system appears healthy. This started after a recent deployment configuration change.

There are no code changes to the business logic. The team needs a safe fix that will also work for future releases.

## Environment

Synthetic traffic flows through the gateway and checkout service to Redis on a disposable k3s cluster. Argo CD reconciles checkout from the local Git repository. Ask the interviewer to start another release when you want to reproduce the failure.

- Kubernetes namespace `pe-shop`. Use the session kubeconfig supplied by the interviewer.
- Use the session links for the checkout endpoint, Grafana, and the live Git repository.
- Argo CD status is available on the `platform-checkout` Application in `pe-argo`.

Use kubectl and your browser. Discuss any temporary cluster changes with the interviewer. Commit durable changes in the session Git repository so Argo CD can reconcile them.

## Your task

Investigate the failed requests, identify the most likely cause, and describe the evidence. Implement a safe fix if possible, verify it during a new deployment, and explain how you would roll it out in production. If you cannot finish, explain your current hypothesis and next investigation steps.
