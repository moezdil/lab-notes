# 2. Install Slinky with Helm and Run a Smoke Job

```sh
kind version
git clone https://github.com/moezdil/lab-notes.git
cd lab-notes/slinky/02
kind create cluster --config kind.yaml
kubectl get nodes
helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version v1.21.3 -n cert-manager --create-namespace --set crds.enabled=true --wait
helm install slurm-operator-crds oci://ghcr.io/slinkyproject/charts/slurm-operator-crds --version 1.3.0
helm install slurm-operator oci://ghcr.io/slinkyproject/charts/slurm-operator --version 1.3.0 -n slinky --create-namespace --wait
kubectl -n slinky get pods
cat values.yaml
helm install slurm oci://ghcr.io/slinkyproject/charts/slurm --version 1.3.0 -f values.yaml -n slurm --create-namespace
kubectl -n slurm get pods
kubectl exec -n slurm slurm-controller-0 -- sinfo
kubectl exec -n slurm slurm-controller-0 -- sinfo --version
kubectl exec -n slurm slurm-controller-0 -- srun hostname
```

`kind.yaml` is `hack/kind.yaml` from slurm-operator v1.3.0. `values.yaml` pins every image by digest.

Reset: `kind delete cluster`

## Exercise

Give your NodeSet a second worker.

1. Set replicas to 2 for the NodeSet slinky: `helm upgrade slurm oci://ghcr.io/slinkyproject/charts/slurm --version 1.3.0 -f values.yaml -n slurm --set nodesets.slinky.replicas=2`
2. Check `sinfo`: how many idle nodes in the partition all?
3. What's the name of the new node?

[Solution](solution.md)
