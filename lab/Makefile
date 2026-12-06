include VERSIONS
export KUBECONFIG := $(HOME)/.kube/slinky-lab
SDC = slurm-docker-cluster
CHARTS = oci://ghcr.io/slinkyproject/charts
IMAGES = \
  --set controller.slurmctld.image.tag=$(SLURM_TAG) --set controller.slurmctld.image.digest=$(SLURMCTLD_DIGEST) \
  --set controller.reconfigure.image.tag=$(SLURM_TAG) --set controller.reconfigure.image.digest=$(SLURMCTLD_DIGEST) \
  --set restapi.slurmrestd.image.tag=$(SLURM_TAG) --set restapi.slurmrestd.image.digest=$(SLURMRESTD_DIGEST) \
  --set nodesetDefaults.slurmd.image.tag=$(SLURM_TAG) --set nodesetDefaults.slurmd.image.digest=$(SLURMD_DIGEST) \
  --set controller.logfile.image.digest=$(ALPINE_DIGEST) --set nodesetDefaults.logfile.image.digest=$(ALPINE_DIGEST)

.PHONY: slurm-up slurm-down slinky-up slinky-down

# worker-2 sometimes exits on a fresh start; a second `make up` brings it back
slurm-up:
	test -d $(SDC) || git clone -q --branch $(SDC_REF) https://github.com/giovtorres/slurm-docker-cluster.git $(SDC)
	printf '%s\n' COMPOSE_PROJECT_NAME=slurm SLURM_VERSION=$(SLURM_VERSION) SSH_AUTHORIZED_KEYS=/dev/null > $(SDC)/.env
	docker pull -q $(SDC_IMAGE)
	docker tag $(SDC_IMAGE) $(SDC):$(SLURM_VERSION)
	for try in 1 2 3; do $(MAKE) -C $(SDC) up; \
	  for s in $$(seq 30); do docker exec slurmctld sinfo -h -p cpu -t idle -o %D 2>/dev/null | grep -qx 2 && exit 0; \
	    docker ps -q -f status=exited -f name=slurm-cpu-worker | grep -q . && break; sleep 2; done; \
	done; exit 1

slurm-down:
	$(MAKE) -C $(SDC) clean

slinky-up:
	kind create cluster --image $(KIND_NODE) --config kind.yaml
	helm install cert-manager oci://quay.io/jetstack/charts/cert-manager --version $(CERT_MANAGER) \
	  -n cert-manager --create-namespace --set crds.enabled=true --wait
	helm install slurm-operator-crds $(CHARTS)/slurm-operator-crds --version $(SLINKY)
	helm install slurm-operator $(CHARTS)/slurm-operator --version $(SLINKY) -n slinky --create-namespace --wait
	helm install slurm $(CHARTS)/slurm --version $(SLINKY) -n slurm --create-namespace \
	  --set-json 'nodesets={"slinky":{}}' --set partitions.all.enabled=true $(IMAGES)
	for s in $$(seq 60); do kubectl -n slurm exec slurm-controller-0 -- sinfo -h -t idle -o %n 2>/dev/null | grep -q . && break; sleep 5; done
	kubectl -n slurm wait --for=condition=Ready pod --all --timeout=3m

slinky-down:
	kind delete cluster
