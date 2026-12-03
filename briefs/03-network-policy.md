# Incident 03 - Checkout failures after security hardening

You are on call for the Storefront team. The session lasts about 60 minutes. Explain your findings and next steps if you run out of time.

## Situation

A platform security change was deployed to restrict application-to-application traffic. Soon afterward, checkout started returning **503** responses. Kubernetes shows healthy application Pods, and Argo CD reports that the application is **Synced**. There was no corresponding business application release.

Security does not want the namespace opened to unrestricted network access. The Storefront team needs checkout recovered and wants the right controls retained.

## Environment

Synthetic traffic flows through the gateway and checkout service to Redis on a disposable k3s cluster. Argo CD reconciles checkout from the local Git repository. Continuous synthetic traffic exercises the same path as your requests.

- Kubernetes namespace `pe-shop`. Use the session kubeconfig supplied by the interviewer.
- Use the session links for the checkout endpoint, Grafana, and the live Git repository.
- Argo CD status is available on the `platform-checkout` Application in `pe-argo`.

Use kubectl and your browser. Discuss any temporary cluster changes with the interviewer. Commit durable changes in the session Git repository so Argo CD can reconcile them.

## Your task

Find the failing part of the request path and the change responsible. Restore service while preserving reasonable network restrictions. Show how you validated the fix and how the platform team could prevent the same failure in future policy changes.
