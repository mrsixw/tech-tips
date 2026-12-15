# Kubernetes: Watch a rollout, then roll it back

After changing a Deployment, watch the rollout instead of guessing from one `kubectl get` snapshot:

```sh
kubectl rollout status deployment/api
```

If the new pod template is unhealthy, inspect the history and roll back:

```sh
kubectl rollout history deployment/api
kubectl rollout history deployment/api --revision=2
kubectl rollout undo deployment/api --to-revision=2
kubectl rollout status deployment/api
```

Undo restores the selected Deployment pod template, not the whole application: it does not roll back separate ConfigMaps or Secrets. The Deployment also needs to retain an older ReplicaSet; history can be limited or disabled. A rollback is a useful parachute, but keep the change and its cause visible in your normal deployment record too.

If Helm manages the Deployment, use `helm history <release>` and `helm rollback <release> <revision>` so the release record stays in step. If another deployment tool owns the source, update that source too or a later update can reapply the unwanted template.

**Sources:** [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [Helm rollback command](https://helm.sh/docs/helm/helm_rollback/), [Kubernetes releases](https://kubernetes.io/releases/). Availability checked 15 December 2026; Kubernetes 1.37.4 and Helm 4.3.3.
