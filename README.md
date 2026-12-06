This repo goes with my YouTube videos. Each series gets its own folder.

`slurm/` has 70 episodes, from the basics up to running Slurm in production, and `slinky/` has 40 episodes on running Slurm on Kubernetes. More series will follow later, like HAMi, Volcano, Kueue, and KAI Scheduler.

Every episode has a numbered folder where its commands and exercises will go. The README in each series folder lists the episodes, and I tick one off once it's out.

`lab/` builds the labs the episodes run on: `make -C lab slurm-up` or `make -C lab slinky-up`. All versions are pinned in `lab/VERSIONS`.
