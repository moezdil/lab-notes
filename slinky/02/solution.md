# Solution

```sh
helm upgrade slurm oci://ghcr.io/slinkyproject/charts/slurm --version 1.3.0 -f values.yaml -n slurm --set nodesets.slinky.replicas=2
kubectl -n slurm get pods
kubectl exec -n slurm slurm-controller-0 -- sinfo
```

1. A second worker Pod starts: `slurm-worker-slinky-1`.
2. Two, after about half a minute: `all*  up  infinite  2  idle slinky-[0-1]`
3. `slinky-1`

Fresh start: `kind delete cluster`
