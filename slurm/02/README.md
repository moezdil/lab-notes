# 2. Run a Slurm Cluster on Your Laptop

```sh
docker --version
git clone --branch 3.0.2 https://github.com/giovtorres/slurm-docker-cluster.git
cd slurm-docker-cluster
printf '%s\n' COMPOSE_PROJECT_NAME=slurm SLURM_VERSION=26.05.5 SSH_AUTHORIZED_KEYS=/dev/null > .env
cat .env
docker pull giovtorres/slurm-docker-cluster:26.05.5-3.0.2
docker tag giovtorres/slurm-docker-cluster:26.05.5-3.0.2 slurm-docker-cluster:26.05.5
make up
make status        # a worker shows Exited? run make up again
make shell
sinfo
sinfo --version
sbatch --wait --wrap hostname
echo $?
cat slurm-1.out
exit
docker exec slurm-cpu-worker-1 uname -r
docker exec slurm-cpu-worker-2 uname -r
```

The image in the video, pinned by digest:
`giovtorres/slurm-docker-cluster:26.05.5-3.0.2@sha256:947fca3c27d78abcdf97f21639e3483a2d6c0569ec812cb514e9cdf2526e0d90`

Reset: `make clean && make up`

## Exercise

Give your cluster a third worker.

1. Add a third worker: `make SHELL=/bin/bash scale-cpu-workers N=3`
2. Check `sinfo`: how many idle nodes in the partition cpu?
3. What's the name of the new node?

[Solution](solution.md)
