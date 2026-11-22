# Kubernetes Course Tasks

A collection of practical Kubernetes exercises completed as part of a Kubernetes/MLOps course. The tasks use Minikube and Kubernetes manifests to demonstrate core workload, configuration, networking, storage, and troubleshooting concepts.

## What this repository covers

- Deployments and replica management
- Init containers and continuously running sidecar containers
- Shared process namespaces between containers
- ConfigMaps and Secrets
- PersistentVolumes and PersistentVolumeClaims
- Kubernetes Services and internal service discovery
- Readiness and liveness probes
- NGINX Ingress routing
- Port-forwarding, rollout inspection, and failure troubleshooting
- A FastAPI application backed by MySQL

## Repository structure

```text
.
├── Task-1/
│   ├── deployment.yaml   # NGINX Deployment with init and sidecar containers
│   └── README.md         # Deployment, troubleshooting, and verification notes
├── Task-2/
│   ├── 01-namespace.yaml # webapp-stack namespace
│   ├── mysql-secret.yaml  # MySQL and application credentials
│   ├── webapp-config.yaml # Application and database configuration
│   ├── mysql-pv.yaml      # 2 GiB hostPath PersistentVolume
│   ├── mysql-pvc.yaml     # PersistentVolumeClaim for MySQL
│   ├── mysql.yaml         # MySQL Deployment and ClusterIP Service
│   ├── webapp.yaml        # FastAPI Deployment and ClusterIP Service
│   ├── ingress.yaml       # NGINX Ingress for the API
│   └── README.md          # Task-specific verification notes and screenshots
└── README.md
```

## Prerequisites

- A working Kubernetes cluster; the examples were tested with Minikube
- `kubectl` configured for the target cluster
- An NGINX Ingress controller for Task 2
- The application images required by Task 2 available to the cluster:
  - `webapp-api:task2`
  - `webapp-mysql:task2`

For Minikube, enable ingress before applying Task 2:

```bash
minikube addons enable ingress
```

## Task 1: NGINX deployment with init and sidecar containers

`Task-1/deployment.yaml` creates the `web-deployment` workload in the `webapp` namespace with three NGINX replicas.

The manifest demonstrates:

- An `init-done` init container that must complete before the application starts
- A `time-updater` sidecar that continuously updates the NGINX page
- `shareProcessNamespace: true`, allowing the sidecar to locate the NGINX process
- A shared pod filesystem and the `SYS_PTRACE` capability needed by the update logic

Apply and inspect the deployment:

```bash
kubectl apply -f Task-1/deployment.yaml
kubectl -n webapp get deployment,pods
kubectl -n webapp rollout status deployment/web-deployment
```

To access the application locally, use a free local port:

```bash
kubectl -n webapp port-forward deployment/web-deployment 8081:80
curl http://127.0.0.1:8081
```

The manifest also includes a commented failure command for the init container. Uncomment it and reapply to observe how a failed init container prevents the application containers from starting, then use `kubectl describe pod` and rollout commands to troubleshoot the failure.

## Task 2: FastAPI and MySQL application stack

Task 2 deploys a guestbook-style FastAPI application and MySQL database in the isolated `webapp-stack` namespace.

### Architecture

```text
Client
  │
  ▼
NGINX Ingress (webapp-ingress)
  │  /
  ▼
webapp-api Service ──► FastAPI Deployment (2 replicas)
                              │
                              ▼
                       mysql Service
                              │
                              ▼
                   MySQL Deployment (1 replica)
                              │
                              ▼
                       mysql-pvc → mysql-pv
```

The resources demonstrate:

- `webapp-config` for non-sensitive application and database settings
- `mysql-secret` for database credentials
- A 2 GiB manually bound PersistentVolume and PersistentVolumeClaim
- Node affinity that schedules MySQL storage on `minikube-m02`
- Internal `ClusterIP` Services for API-to-database communication
- HTTP health probes for the FastAPI application
- MySQL readiness and liveness probes
- NGINX Ingress routing `/` to the API service

Apply the manifests in dependency order:

```bash
kubectl apply -f Task-2/01-namespace.yaml
kubectl apply -f Task-2/mysql-secret.yaml
kubectl apply -f Task-2/webapp-config.yaml
kubectl apply -f Task-2/mysql-pv.yaml
kubectl apply -f Task-2/mysql-pvc.yaml
kubectl apply -f Task-2/mysql.yaml
kubectl apply -f Task-2/webapp.yaml
kubectl apply -f Task-2/ingress.yaml
```

Check the deployed resources:

```bash
kubectl -n webapp-stack get all
kubectl -n webapp-stack get configmap,secret,pv,pvc,ingress
kubectl -n webapp-stack rollout status deployment/mysql
kubectl -n webapp-stack rollout status deployment/webapp-api
```

You can test the API through the service using port-forwarding:

```bash
kubectl -n webapp-stack port-forward service/webapp-api 8081:80
curl http://127.0.0.1:8081/health
curl http://127.0.0.1:8081/api/info
curl http://127.0.0.1:8081/api/messages
```

The Ingress path exposes the same application when the Minikube ingress controller and host/network configuration are available.

## Troubleshooting commands

```bash
kubectl get events --sort-by=.lastTimestamp
kubectl -n webapp-stack describe pod <pod-name>
kubectl -n webapp-stack logs deployment/webapp-api
kubectl -n webapp-stack logs deployment/mysql
kubectl -n webapp-stack get pvc mysql-pvc
kubectl -n webapp-stack describe ingress webapp-ingress
```

## Cleanup

Remove each task independently:

```bash
kubectl delete -f Task-1/deployment.yaml
kubectl delete -f Task-2/ingress.yaml
kubectl delete -f Task-2/webapp.yaml
kubectl delete -f Task-2/mysql.yaml
kubectl delete -f Task-2/mysql-pvc.yaml
kubectl delete -f Task-2/mysql-pv.yaml
kubectl delete -f Task-2/webapp-config.yaml
kubectl delete -f Task-2/mysql-secret.yaml
kubectl delete -f Task-2/01-namespace.yaml
```

## Security note

The example Secret contains demonstration credentials in plain text because it is a learning exercise. Do not reuse these values in a real environment. In production, manage credentials with a secure secret-management solution and avoid committing sensitive values to version control.

For task-specific screenshots and execution notes, see [`Task-1/README.md`](Task-1/README.md) and [`Task-2/README.md`](Task-2/README.md).
