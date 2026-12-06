# Solution

1. Control, slurmctld.
2. Login, the login node.
3. Execution, slurmstepd.
4. Execution, slurmd. slurmctld asks, and slurmd answers.
5. Storage, the shared storage. The step writes the file on the node.
6. Control, slurmctld.
