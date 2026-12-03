# Platform Engineering interview lab

You are on call for a small storefront. The interviewer will assign one exercise, provide access to a live Kubernetes lab, and share the session's browser links and Git login. You need kubectl and a browser. Plan for about 60 minutes.

- [01 · Checkout failures during releases](briefs/01-rollout.md)
- [02 · Checkout reliability after scale-out](briefs/02-scale.md)
- [03 · Checkout failures after security hardening](briefs/03-network-policy.md)

## Connect

Save the candidate kubeconfig provided privately by the interviewer. Set its path explicitly and confirm your session context.

```sh
export KUBECONFIG=/path/to/candidate.kubeconfig
kubectl config current-context
kubectl -n pe-shop get deployments,pods,services,endpointslices
kubectl -n pe-argo get application.argoproj.io platform-checkout
```

Open the checkout, Grafana and Gitea links from your session invitation. Use the session's private network connection. A copy of [session-details.example.md](session-details.example.md) can hold the links. Keep credentials in the secure channel your interviewer provides.

## Investigate

Open **Checkout / incident investigation** in Grafana. Select a time range that includes the customer symptom and note the times of your observations. Use **Explore** for Prometheus metrics and Loki logs. The [query examples](queries.md) show the labels and commands common to all exercises.

In the live Gitea repository, inspect the commits on `main` and the manifests in `deploy/`. For a durable change, sign in to Gitea with your session login, edit the file in the browser, and commit to `main`. Note the commit SHA, then re-run the Argo Application command above until it shows that revision. Verify the customer path and any behavior your change was intended to preserve.

Discuss temporary changes with the interviewer. If you run out of time, summarize the evidence, your current hypothesis, and the next test or mitigation you would run.
