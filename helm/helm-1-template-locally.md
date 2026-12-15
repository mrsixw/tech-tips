# Helm: Render a chart without installing it

Want to see the YAML a chart will produce before it meets a cluster? `helm template` renders it locally:

```sh
helm template demo ./chart \
  --values values.yaml \
  --debug
```

The output is rendered manifests, not a deployment. Local rendering fakes values that would normally come from the cluster and does not run server-side API validation. With Helm 4, `helm template --dry-run=server` performs server-side simulation and validation. With Helm 3, use `helm template --validate` for validation against the current cluster. Helm 3 is in security-only support through 10 February 2027.

**Sources:** [Helm 4 `template` command](https://helm.sh/docs/helm/helm_template/), [Helm 3 `template` command](https://helm.sh/docs/v3/helm/helm_template/), [Helm 3 support schedule](https://helm.sh/blog/helm-v3-end-of-life/), [Helm releases](https://github.com/helm/helm/releases). Availability checked 15 December 2026; Helm 4.3.3 and Helm 3.22.2.
