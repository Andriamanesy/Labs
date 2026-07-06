# ☁️ Cloud & DevOps - Programme Expert

## Vue d'ensemble

Programme complet de **50 exercices** pour maîtriser **containerization, orchestration, infrastructure automation**.

- **Format** : Docker, Kubernetes, Terraform, CI/CD pipelines
- **Progression** : Débutant containers → Cloud architect
- **Durée Estimée** : 8-12 semaines (10-15 ex/semaine)
- **Prérequis** : Linux, networking, scripting basics

---

## ⚙️ Setup & Outils Essentiels

### Installation
```bash
# Docker & container tools
sudo apt-get install docker.io docker-compose
sudo apt-get install podman

# Kubernetes
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Minikube (local K8s)
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

# Infrastructure as Code
sudo apt-get install terraform

# CI/CD tools
sudo apt-get install gitlab-runner jenkins
```

---

## 🟥 Module 1 : Docker & Containers (Exercices 1-15)

### Exercice 1 : Dockerfile Fundamentals
- **Objectif** : Build custom container images
- **Consigne** : FROM, RUN, COPY, CMD, ENTRYPOINT
- **Best Practices** : Multi-stage builds, minimal base images

### Exercice 2 : Docker Image Optimization
- **Objectif** : Reduce image size
- **Techniques** : Alpine base, layer caching, .dockerignore
- **Result** : 50MB+ → 10MB typical optimization

### Exercice 3 : Volume & Bind Mounts
- **Objectif** : Persist data & share with host
- **Consigne** : Named volumes vs bind mounts
- **Use Case** : Database persistence, development

### Exercice 4 : Docker Networking
- **Objectif** : Container-to-container communication
- **Types** : Bridge, overlay, host networks
- **DNS** : Service discovery via container names

### Exercice 5 : Docker Compose Multi-Container
- **Objectif** : Orchestrate multiple services
- **Consigne** : Web service + database + cache services
- **File** : docker-compose.yml defines stack

### Exercice 6 : Health Checks & Graceful Shutdown
- **Objectif** : Reliable container lifecycle
- **Consigne** : HEALTHCHECK, SIGTERM handling
- **Liveness** : Kubernetes uses these

### Exercice 7 : Secrets & Environment Variables
- **Objectif** : Manage configuration & credentials
- **Consigne** : Never hardcode, use secrets
- **Tool** : Docker secrets in swarm

### Exercice 8 : Resource Limits (CPU/Memory)
- **Objectif** : Prevent container runaway
- **Consigne** : limits, requests in compose/K8s
- **Enforcement** : cgroups restrict actual resources

### Exercice 9 : Container Security (Privilege, Rootless)
- **Objectif** : Run containers non-root, drop capabilities
- **Consigne** : user field, drop NET_ADMIN, read-only rootfs
- **Scanning** : Image vulnerability scanning

### Exercice 10 : Image Registry & Push
- **Objectif** : Docker Hub, private registries
- **Consigne** : Tag image, push/pull from registry
- **Security** : Sign images, scan for vulnerabilities

### Exercice 11 : Container Logging
- **Objectif** : Centralize logs from containers
- **Drivers** : json-file, syslog, splunk, ELK
- **Output** : STDOUT/STDERR captured automatically

### Exercice 12 : Multi-Architecture Docker Builds
- **Objectif** : Build for ARM64, AMD64, etc.
- **Consigne** : buildx with docker manifest
- **Usage** : Raspberry Pi, cloud consistency

### Exercice 13 : Docker Rootless Mode
- **Objectif** : Run daemon as non-root
- **Security** : Reduce container escape impact
- **Setup** : dockerd-rootless-setuptool.sh

### Exercice 14 : Container Runtime Interface (CRI)
- **Objectif** : Alternative runtimes (containerd, CRI-O)
- **Consigne** : Swappable container execution
- **Advantage** : More flexible than Docker daemon

### Exercice 15 : Practical Multi-Service Application
- **Objectif** : Deploy 3-tier app
- **Stack** : Frontend (Nginx), API (Python/Node), Database (PostgreSQL)
- **Networking** : Services communicate, volumes persist

---

## 🟧 Module 2 : Kubernetes (Exercices 16-35)

### Exercice 16 : Kubernetes Basics (Pods, Nodes, Clusters)
- **Objectif** : Understand K8s architecture
- **Components** : API server, etcd, scheduler, controller-manager
- **Workload** : Pod = smallest deployable unit

### Exercice 17 : Deployments & ReplicaSets
- **Objectif** : Manage pod replicas
- **Consigne** : Desired state → controller reconciles
- **Updates** : Rolling deployments, canary, blue-green

### Exercice 18 : Services & Service Discovery
- **Objectif** : Expose pods as network services
- **Types** : ClusterIP (internal), NodePort (external), LoadBalancer
- **DNS** : service-name.namespace.svc.cluster.local

### Exercice 19 : Ingress Controllers
- **Objectif** : Layer 7 routing, TLS termination
- **Controller** : Nginx, Traefik, HAProxy
- **Paths** : Route /api → backend, /web → frontend

### Exercice 20 : Namespace Isolation
- **Objectif** : Multi-tenancy, resource quotas
- **Consigne** : NetworkPolicy, RBAC per namespace
- **Benefit** : Team isolation, cost tracking

### Exercice 21 : Configuration Management (ConfigMaps & Secrets)
- **Objectif** : Decouple config from images
- **ConfigMaps** : Non-sensitive configuration
- **Secrets** : Passwords, API keys (base64 encoded, encryption at rest)

### Exercice 22 : StatefulSets & Persistent Volumes
- **Objectif** : Stateful applications
- **Consigne** : Databases, message queues need stable identity + storage
- **PVC** : Persistent Volume Claims for dynamic provisioning

### Exercice 23 : DaemonSets & Jobs
- **Objectif** : Pod on every node (DaemonSet), run-to-completion (Job)
- **DaemonSet** : Logging, monitoring agents
- **Job** : Batch processing, one-time tasks

### Exercice 24 : Horizontal Pod Autoscaling (HPA)
- **Objectif** : Scale based on CPU/memory metrics
- **Consigne** : min/max replicas, target utilization
- **Metrics** : Custom metrics supported

### Exercice 25 : Resource Requests & Limits
- **Objectif** : Guarantee QoS
- **Classes** : Guaranteed (requests=limits), Burstable, BestEffort
- **Eviction** : OOMKilled if over limit

### Exercice 26 : Liveness & Readiness Probes
- **Objectif** : Health checking
- **Liveness** : Kill & restart if unhealthy
- **Readiness** : Remove from service if not ready
- **Probe Type** : HTTP, TCP, exec

### Exercice 27 : Rolling & Blue-Green Deployments
- **Objectif** : Update strategy
- **Rolling** : Gradual replacement (default)
- **Blue-Green** : Instant switch, easy rollback

### Exercice 28 : Helm Package Manager
- **Objectif** : Template & package K8s apps
- **Charts** : Reusable Helm templates
- **Values** : Customize deployments via values.yaml

### Exercice 29 : RBAC & Network Policies
- **Objectif** : Security controls
- **RBAC** : Role-based access to API
- **NetworkPolicy** : Firewall-like pod connectivity rules

### Exercice 30 : Cluster Monitoring (Prometheus/Grafana)
- **Objectif** : Observe cluster health
- **Prometheus** : Metrics collection
- **Grafana** : Visualization dashboards

### Exercice 31 : Container Registry Integration
- **Objectif** : Private Docker registry in cluster
- **Pull Secrets** : Authenticate to private registries
- **Image Scanning** : Security scanning before pull

### Exercice 32 : Kubernetes Troubleshooting
- **Tools** : kubectl logs, kubectl describe, kubectl port-forward
- **Debugging** : Ephemeral containers, node shell access

### Exercice 33 : Multi-Cluster Management
- **Objectif** : Federation, service mesh
- **Istio** : Advanced traffic management, observability
- **GitOps** : Fleet management

### Exercice 34 : Operators & Custom Resources
- **Objectif** : Domain-specific K8s extensions
- **CRD** : Custom Resource Definitions
- **Operator** : Automates complex operational logic

### Exercice 35 : Practical Microservices Deployment
- **Stack** : Frontend, API, Database, Cache, Message Queue
- **All components** : Running in K8s with proper networking

---

## 🟨 Module 3 : Infrastructure as Code (Exercices 36-45)

### Exercice 36 : Terraform Basics
- **Objectif** : Declarative infrastructure
- **Consigne** : resource, variable, output blocks
- **Provider** : AWS, Azure, GCP, Kubernetes

### Exercice 37 : Terraform State Management
- **Objectif** : Track resource state
- **Backend** : Local, S3, Terraform Cloud
- **Lock** : Prevent concurrent modifications

### Exercice 38 : Modules & Reusability
- **Objectif** : DRY infrastructure code
- **Module** : Encapsulate related resources
- **Registry** : Use Terraform Module Registry

### Exercice 39 : Ansible Configuration Management
- **Objectif** : Automate server configuration
- **Playbooks** : YAML scripts for tasks
- **Idempotent** : Safe to run multiple times

### Exercice 40 : CloudFormation vs Terraform
- **Objectif** : Compare AWS native vs multi-cloud
- **Trade-off** : CloudFormation AWS-only but native, Terraform portable

### Exercice 41 : Infrastructure Validation & Testing
- **Objectif** : Pre-deploy validation
- **Tools** : Terraform validate, tflint, terratest
- **Testing** : Automated tests for IaC

### Exercice 42 : GitOps Workflow
- **Objectif** : Version-controlled infrastructure
- **Consigne** : Git as source of truth
- **Tools** : ArgoCD, Flux for K8s deployment

### Exercice 43 : Secrets Management in IaC
- **Objectif** : Never hardcode secrets
- **Tools** : Vault, AWS Secrets Manager, Azure KeyVault
- **Integration** : Reference secrets in Terraform

### Exercice 44 : Disaster Recovery Planning
- **Objectif** : RTO/RPO requirements
- **Backup** : Automated snapshots, replication
- **Testing** : Regularly test recovery

### Exercice 45 : Cost Optimization
- **Objectif** : Reduce cloud spending
- **Techniques** : Reserved instances, auto-scaling, right-sizing
- **Monitoring** : Track cost per service, optimization recommendations

---

## 🟩 Module 4 : CI/CD Pipelines (Exercices 46-50)

### Exercice 46 : Git Workflow & Branching
- **Objectif** : Feature branches, pull requests
- **Strategy** : GitHub Flow, git-flow
- **Code Review** : Enforce PR reviews before merge

### Exercice 47 : GitHub Actions / GitLab CI / Jenkins
- **Objectif** : Automated testing & deployment
- **Stages** : Build → Test → Security Scan → Deploy
- **Triggers** : On push, PR, schedule

### Exercice 48 : Artifact Repository
- **Objectif** : Store build artifacts
- **Repository** : Docker images, JAR/WAR, binaries
- **Retention** : Clean old artifacts

### Exercice 49 : Environment Parity (Dev/Staging/Prod)
- **Objectif** : Identical environments → predictable deploys
- **Terraform** : Same IaC, different variables
- **Testing** : Staging mirrors production

### Exercice 50 : Canary & Feature Flag Deployments
- **Objectif** : Safe rollouts
- **Canary** : Rollout to 5% traffic first
- **Feature Flags** : Toggle features without deploy

---

## 📚 Ressources Essentielles

- **"The Phoenix Project"** - DevOps culture & mindset
- **"Google SRE Book"** - Production excellence
- **Kubernetes Documentation** - Official reference
- **Terraform Docs** - IaC best practices
- **12 Factor App** - Cloud-native design principles

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines |
|--------|----|---------| 
| **1 - Docker** | 1-15 | 2-3 |
| **2 - K8s** | 16-35 | 3-4 |
| **3 - IaC** | 36-45 | 2.5-3.5 |
| **4 - CI/CD** | 46-50 | 1.5-2 |

**Total : 8-12 semaines**

---

## 🏆 Cloud & DevOps Expert

Après 50 exercices, vous pouvez :
✅ Design scalable cloud architectures
✅ Automate everything with IaC
✅ Build robust CI/CD pipelines
✅ Manage Kubernetes clusters
✅ Implement observability & monitoring

**Vous êtes maintenant DevOps Expert !** 🚀
