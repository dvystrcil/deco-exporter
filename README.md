# deco-exporter

Kubernetes deploy manifests (kustomize, Argo CD-managed) for the Deco traffic
exporter. The image is built in
[`dvystrcil/deco-exporter-docker`](https://github.com/dvystrcil/deco-exporter-docker),
which documents the metrics and configuration.

Tracking issue: [dvystrcil/homelab#1931](https://github.com/dvystrcil/homelab/issues/1931).

## Layout

| Path | What |
|---|---|
| `base/deployment.yaml` | one replica, `Recreate`: one poller, one Deco admin session |
| `base/deco-password-secret.yaml` | InfisicalSecret → `deco-exporter-password` (`DECO_PASSWORD` only) |
| `base/harbor-pull-secret.yaml` | InfisicalSecret → Harbor pull credentials |
| `base/servicemonitor.yaml` | `release: prometheus`, 60 s |
| `base/image-updater-rbac.yaml` | lets argocd-image-updater read the pull secret |
| `base/vpa.yaml` | `updateMode: Off`, for re-sizing from measured peaks |
| `overlays/kustomization.yaml` | the image tag; argocd-image-updater writes it |
| `image-updater/` | the `ImageUpdater` CR (semver tags from Harbor `ai/deco-exporter`) |

## Mesh stats

`DECO_MESH_STATS_ENABLED` is `"true"`, every 300 s. It turns on the exporter's
`device_list` read (homelab#1931 AC8): each Deco's parent, connection state, and
signal and link rate per band. It is also the call reported to interrupt wireless
backhaul on some Deco firmware, so it stays on only if a measurement shows it
doesn't hurt MAIN↔CORE RTT or loss. In `dvystrcil/homelab`:

```bash
bin/poll-backhaul-impact.py run --duration 7200 --post 10 \
  --poll-metric deco_mesh_last_attempt_timestamp_seconds \
  --duration-metric deco_mesh_read_duration_seconds
```

Two hours holds about 24 reads. Keep it on if both MAIN↔CORE paths say
`NO-WORSE`, and read the per-poll table too: a spike on most reads matters even
when the percentiles pass.

To turn it off, set the flag to `"false"` and change the check in
`tests/test-render.sh`. That check makes either setting a deliberate, reviewed
change.

## Checks

```bash
tests/test-render.sh   # rendered-overlay invariants (also run in validate.yaml)
```

## License

[MIT](LICENSE).
