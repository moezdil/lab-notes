# Solution

1. In the project folder, `make SHELL=/bin/bash scale-cpu-workers N=3` starts a third worker container, and its slurmd joins Slurm with `-Z`.
2. `sinfo` shows 3 idle nodes in the partition cpu: `c[1-3]`.
3. The new node is `c3`. Workers get the names c1, c2, and c3 in order.

Why `SHELL=/bin/bash`? This Makefile target uses bash process substitution, `<(...)`, and make's default shell `/bin/sh` doesn't know it. On a Mac you see `syntax error near unexpected token`, but the exit code is 0, and the new worker still joins, because the `docker compose` line runs first. The line that breaks is the one that removes old nodes: when you lower N without bash, the node of the removed worker stays in Slurm.

Back to two workers: `make SHELL=/bin/bash scale-cpu-workers N=2`. Fresh start: `make clean && make up`.
