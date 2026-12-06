# Solution

1. slurm-operator. The NodeSet controller creates the Pod again.
2. slurmctld.
3. Kubernetes. The API server stores the CR.
4. Kubernetes. The scheduler picks the node, and kubelet starts the Pod.
5. slurm-operator. It sees the Controller CR and creates the StatefulSet for slurmctld.
6. slurmctld.
