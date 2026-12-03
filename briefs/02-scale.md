# Incident 02 - Scaling out makes checkout less reliable

You are on call for the Storefront team. The session lasts about 60 minutes. Explain your findings and next steps if you run out of time.

## Situation

The Storefront team has increased capacity ahead of a promotion. Since checkout was scaled out, customers have seen a sustained rise in **503** responses. The Deployment has the expected number of Ready replicas, and recent resource usage appears normal. Repeating a request sometimes works and sometimes fails.

The application was healthy before the capacity change. You are the primary on-call engineer; the application team is available for questions, but they expect the platform team to coordinate mitigation.

## Environment

Synthetic traffic flows through the gateway and checkout service to Redis on a disposable k3s cluster. Argo CD reconciles checkout from the local Git repository. Continuous synthetic traffic exercises the same path as your requests.

- Kubernetes namespace `pe-shop`. Use the session kubeconfig supplied by the interviewer.
- Use the session links for the checkout endpoint, Grafana, and the live Git repository.
- Argo CD status is available on the `platform-checkout` Application in `pe-argo`.

Use kubectl and your browser. Discuss any temporary cluster changes with the interviewer. Commit durable changes in the session Git repository so Argo CD can reconcile them.

## Your task

Determine why extra replicas have not improved reliability. Suggest immediate mitigation, then a durable fix that considers the impact on shared services. Make a change and demonstrate an improvement if possible. Explain what you would monitor after rollout.
