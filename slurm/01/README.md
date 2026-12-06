# 1. Slurm Explained: How a Shared Cluster Runs Your Job

Lab: `make -C lab slurm-up`, then `cd lab/slurm-docker-cluster`

```sh
make shell
sbatch --wrap "hostname; sleep 20"
squeue
squeue        # 20 seconds later, the queue is empty
cat slurm-1.out   # 1 is the job ID that sbatch printed
```

Reset: `make -C lab slurm-down`

## Exercise

Where does each thing live? Which layer, and which part, like slurmctld, slurmd, or the login node?

1. The reason your job is waiting
2. Your SSH session
3. The process that runs your script
4. The message "this node is alive"
5. Your output file
6. The list of jobs in the queue

[Solution](solution.md)
