# Docker and Kubernetes Labs

My hands-on lab work from studying for the Kubernetes certifications (CKA, CKS,
KCNA, and KCSA) and from learning Docker, Docker Swarm, Ansible, and GitHub
Actions. Each folder holds the manifests, Dockerfiles, Compose files, and
playbooks I wrote while practising one topic, plus my notes.

## What's inside

| Folder | Topics |
| --- | --- |
| [`Kubernetes/cka/`](Kubernetes/cka) | Cluster administration: Pods, ReplicaSets, Deployments, DaemonSets, Services, namespaces; scheduling with node selectors, affinity, taints and tolerations, priority classes, and a custom scheduler; ConfigMaps, Secrets, and encryption at rest; init and sidecar containers; HPA and VPA; PersistentVolumes, claims, and StorageClasses; Ingress and the Gateway API; RBAC, ServiceAccounts, NetworkPolicies, TLS, and CRDs; Helm charts; Kustomize; practice exam tasks |
| [`Kubernetes/cks/`](Kubernetes/cks) | Cluster security: certificate signing requests, AppArmor and seccomp profiles, OPA Gatekeeper policies, and Cilium network policies |
| [`Kubernetes/kcsa/`](Kubernetes/kcsa) | Security fundamentals: audit logging, etcd and secrets encryption, security contexts, namespace isolation, Falco runtime detection, and Istio mutual TLS |
| [`Kubernetes/kcna/`](Kubernetes/kcna) | Kubernetes and cloud-native basics: workloads, scheduling, networking, storage, autoscaling, observability, service mesh, and deploying a Java app |
| [`Kubernetes/samples/`](Kubernetes/samples) | Small Pod and Deployment examples |
| [`Docker/`](Docker) | Dockerfiles, `ENTRYPOINT` and `CMD` patterns, Docker Compose stacks with NGINX and Drupal, and image security |
| [`Swarm/`](Swarm) | Docker Swarm services, stacks, and secrets, including a multi-service voting app stack |
| [`Ansible/`](Ansible) | Ansible on two Vagrant VMs: an inventory and a first playbook that installs Apache and deploys a web page |
| [`_github/workflow-examples/`](_github/workflow-examples) | GitHub Actions workflows that build Docker images, add multi-platform builds and image metadata, scan for CVEs, and run unit tests |
| `Kubernetes/notes/`, `Kubernetes/cka/notes/`, `examples/notes/` | My study notes and command cheat sheets |

## Try a lab

Requirements:

- A Kubernetes cluster for the `Kubernetes/` labs, such as
  [kind](https://kind.sigs.k8s.io/) or [minikube](https://minikube.sigs.k8s.io/),
  and `kubectl`.
- [Docker Engine](https://docs.docker.com/engine/) with the Compose plugin for
  the `Docker/` and `Swarm/` labs.
- Vagrant with VirtualBox and Ansible for the `Ansible/` labs.

Apply any manifest to your cluster, for example a Deployment:

```sh
kubectl apply -f Kubernetes/cka/core-concepts/deployment-def.yaml
kubectl get deployments,pods
```

Run a Compose example:

```sh
cd Docker/compose/sample-1
docker compose up -d
```

Start the Ansible VMs and run the playbook:

```sh
cd Ansible/day-1
vagrant up
vagrant ssh-config > ssh_config
ANSIBLE_SSH_ARGS="-F ssh_config" ansible-playbook -i inventory.yaml ../day-2/first-playbook.yaml
```

Some labs need more than a basic cluster: the Gateway API labs need the Gateway
API CRDs and a gateway controller, the OPA labs need OPA Gatekeeper, the Cilium
policies need the Cilium CNI, and the AppArmor and seccomp profiles must be
loaded on the nodes first.
