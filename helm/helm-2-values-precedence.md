# Helm: The last values file wins

Need one small environment-specific override? Put the base settings in one values file and the changes in another. For matching keys, the right-most `-f` file wins. `--set` values override files regardless of where those flags appear:

```sh
helm upgrade --install demo ./chart \
  -f values.yaml \
  -f values-staging.yaml \
  --set replicaCount=2
```

Here, `values-staging.yaml` overrides matching keys from `values.yaml`, and `replicaCount` is set to `2`. If you repeat `--set` for the same key, its right-most value wins. It is a tidy way to keep common defaults common and the occasional override obvious.

Maps merge by key; lists are replaced wholesale, so include every list item you want to keep in the override.

**Sources:** [Helm upgrade command](https://helm.sh/docs/helm/helm_upgrade/), [Helm 4 values flag handling](https://github.com/helm/helm/blob/v4.3.3/pkg/cli/values/options.go), [Helm 4 map merging](https://github.com/helm/helm/blob/v4.3.3/pkg/chart/v2/loader/load.go). Availability checked 15 December 2026; Helm 4.3.3.
