# 1. Slinky Explained: Slurm Inside Kubernetes

Lab: `make -C lab slinky-up` (about 3 minutes from zero)

```sh
export KUBECONFIG=~/.kube/slinky-lab
kubectl -n slurm get pods
kubectl exec -n slurm slurm-controller-0 -- srun hostname
```

Reset: `make -C lab slinky-down`

## Exercise

Who takes care of each situation: Kubernetes, the slurm-operator, or slurmctld?

1. A worker Pod is deleted, and a new worker Pod appears
2. Your job waits as PENDING
3. Your NodeSet CR is stored in the cluster
4. A worker Pod lands on a Kubernetes node
5. A StatefulSet appears for your Controller CR
6. A node is picked for your srun command

[Solution](solution.md)
