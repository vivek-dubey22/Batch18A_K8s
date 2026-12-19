# Kubernetes Hands-On — Batch 18A

A step-by-step learning path that takes a simple app from a single NGINX pod to a two-tier
application (Node.js backend + MongoDB) running on **Amazon EKS** with persistent storage,
secrets, config and a public load balancer.

Each session builds on the previous one. Read the concepts, apply the manifests, then run the
verification commands to see what Kubernetes actually did.

---

## Table of contents

1. [Prerequisites](#prerequisites)
2. [Repository layout](#repository-layout)
3. [What we are building](#what-we-are-building)
4. [Session 1 — Namespaces, Deployments and Services](#session-1--namespaces-deployments-and-services)
5. [Session 2 — Two-tier app: MongoDB + Backend](#session-2--two-tier-app-mongodb--backend)
6. [Session 3 — Moving to Amazon EKS](#session-3--moving-to-amazon-eks)
7. [Session 4 — Configuration with ConfigMaps](#session-4--configuration-with-configmaps)
8. [Command cheat sheet](#command-cheat-sheet)
9. [Troubleshooting](#troubleshooting)
10. [Cleanup](#cleanup)

---

## Prerequisites

| Tool | Used for | Check |
|------|----------|-------|
| `kubectl` | Talking to any Kubernetes cluster | `kubectl version --client` |
| A local cluster (minikube / kind / Docker Desktop) | Sessions 1–2 | `kubectl get nodes` |
| AWS CLI v2 (configured) | Session 3+ | `aws sts get-caller-identity` |
| `eksctl` | Creating and managing EKS | `eksctl version` |

---

## Repository layout

```
k8s/
├── session1/                  # Basics: namespace, deployment, NodePort service
│   ├── staging_namespace.yml
│   ├── dev_deployment.yml
│   └── dev_service.yml
├── session2/                  # Two-tier app on a local cluster
│   ├── db-namespace.yml       db-pv.yml   db-pvc.yml   db-deployment.yml   db-svc.yml
│   ├── be-namespace.yml       be-secret.yml   be-deployment.yml   be-svc.yml
│   └── notes.md               # raw class notes (summarised in this README)
├── session3/                  # EKS overrides: dynamic storage + LoadBalancer
│   ├── db-storageclass.yml
│   ├── db-pvc.yml
│   └── be-svc.yml
└── session4/                  # App configuration
    └── be-configmap.yml
```

> Files in later sessions **replace** the file with the same name from earlier sessions
> (e.g. `session3/be-svc.yml` replaces `session2/be-svc.yml`). Everything else is reused.

---

## What we are building

```mermaid
flowchart LR
    U[User / Browser] -->|HTTP :80| LB[AWS Load Balancer]
    subgraph ns_backend[namespace: backend]
        LB --> BSVC[Service backend-svc]
        BSVC -->|:3001| BE[Pod: travelmemory-be]
        CM[(ConfigMap backend-config)] -.env.-> BE
        SEC[(Secret backend-secret)] -.MONGO_URI.-> BE
    end
    subgraph ns_db[namespace: database]
        DSVC[Service mongodb-svc<br/>ClusterIP :27017] --> DB[Pod: mongo]
        DB --- PVC[(PVC mongodb-pvc)]
    end
    BE -->|mongodb-svc.database.svc.cluster.local:27017| DSVC
    PVC --- VOL[(PV / EBS gp3 volume)]
```

---

## Session 1 — Namespaces, Deployments and Services

### Goal
Run NGINX in its own namespace and reach it from outside the cluster.

### Concepts

| Object | What it does |
|--------|--------------|
| **Namespace** | A logical folder inside the cluster that isolates names and resources (`dev`, `backend`, ...). |
| **Deployment** | Declares *what* to run (image, replicas). It creates a ReplicaSet, which keeps the requested number of Pods alive. |
| **Pod** | The smallest runnable unit — one or more containers sharing a network IP. |
| **Service** | A stable name + IP in front of a changing set of Pods, matched by **labels**. |
| **NodePort** | A Service type that opens a port (30000–32767) on every node. |

### How the pieces connect

```
Deployment  ── template.metadata.labels: app=devnginx ──►  Pods
Service     ── selector: app=devnginx ─────────────────►  same Pods
```
The Service finds Pods **only** through labels — if `selector` and Pod labels don't match,
the Service has no endpoints.

Note the `targetPort: http` in [dev_service.yml](session1/dev_service.yml): it refers to the
**named** container port `http` in the Deployment, so the port number lives in one place.

### Apply

```bash
kubectl apply -f session1/staging_namespace.yml   # creates namespace "dev"
kubectl apply -f session1/dev_deployment.yml
kubectl apply -f session1/dev_service.yml
```

### Verify

```bash
kubectl get all -n dev
kubectl get endpoints devnginx-svc -n dev     # should list a Pod IP
curl http://<node-ip>:30081                   # NGINX welcome page
```

> On minikube use `minikube service devnginx-svc -n dev --url` to get a reachable URL.

---

## Session 2 — Two-tier app: MongoDB + Backend

### Goal
Deploy the **TravelMemory** backend and a MongoDB database in separate namespaces, with
persistent data and the DB connection string kept in a Secret.

### Concepts

| Object | Why we need it |
|--------|----------------|
| **PersistentVolume (PV)** | A piece of storage in the cluster. Here: a `hostPath` folder `/mnt/data` on the node. PVs are **cluster-wide** (not namespaced). |
| **PersistentVolumeClaim (PVC)** | A Pod's *request* for storage ("1Gi, ReadWriteOnce"). Kubernetes binds it to a matching PV. |
| **ClusterIP Service** | Internal-only Service. The DB should never be exposed outside the cluster. |
| **Secret** | Holds sensitive values (base64-encoded) and injects them into Pods as env vars or files. |

### Cross-namespace DNS

Every Service gets a DNS name of the form:

```
<service-name>.<namespace>.svc.cluster.local
```

So the backend reaches MongoDB at:

```
mongodb-svc.database.svc.cluster.local
```

and the full connection string is:

```
mongodb://mongodb-svc.database.svc.cluster.local:27017/travelmemory
```

You can see the DNS search domains a Pod uses by reading `/etc/resolv.conf` inside it:

```bash
kubectl exec -n backend deploy/backend-deployment -- cat /etc/resolv.conf
```

> Inside the **same** namespace the short name (`mongodb-svc`) is enough. Across namespaces,
> use at least `mongodb-svc.database`.

### Creating the Secret value

Secret `data` values must be base64-encoded:

```bash
echo -n 'mongodb://mongodb-svc.database.svc.cluster.local:27017/travelmemory' | base64
```

Paste the output under `data.MONGO_URI` in [be-secret.yml](session2/be-secret.yml).

> ⚠️ base64 is **encoding, not encryption** — anyone with the file can decode it.
> Don't commit real credentials to git.

### How the backend gets its config

[be-deployment.yml](session2/be-deployment.yml) uses three sources of environment variables:

```yaml
envFrom:
  - configMapRef: { name: backend-config }   # all keys from a ConfigMap (Session 4)
env:
  - name: PORT
    value: "3001"                             # plain value
  - name: MONGO_URI
    valueFrom:
      secretKeyRef:                           # one key from a Secret
        name: backend-secret
        key: MONGO_URI
```

> The deployment references `backend-config`, which is created in
> [Session 4](#session-4--configuration-with-configmaps). Apply
> `session4/be-configmap.yml` first or the Pod will stay in `CreateContainerConfigError`.

### Apply (order matters)

```bash
# 1. Database tier
kubectl apply -f session2/db-namespace.yml
kubectl apply -f session2/db-pv.yml
kubectl apply -f session2/db-pvc.yml
kubectl apply -f session2/db-deployment.yml
kubectl apply -f session2/db-svc.yml

# 2. Backend tier
kubectl apply -f session2/be-namespace.yml
kubectl apply -f session4/be-configmap.yml
kubectl apply -f session2/be-secret.yml
kubectl apply -f session2/be-deployment.yml
kubectl apply -f session2/be-svc.yml
```

### Verify

```bash
kubectl get pv,pvc -n database              # PVC STATUS should be "Bound"
kubectl get pods -n database
kubectl get pods -n backend
kubectl logs -n backend deploy/backend-deployment   # look for a successful Mongo connection
```

### Access the backend

```bash
# Option A — port-forward (works on any cluster)
kubectl port-forward -n backend svc/backend-svc 3001:3001
# then open http://localhost:3001

# Option B — NodePort
curl http://<node-ip>:30085
```

### Updating a Secret

Pods read env vars **only at start-up**. After changing a Secret (or ConfigMap), restart the
Deployment so new Pods pick up the value:

```bash
kubectl apply -f session2/be-secret.yml
kubectl rollout restart deployment/backend-deployment -n backend
kubectl rollout status  deployment/backend-deployment -n backend
```

---

## Session 3 — Moving to Amazon EKS

### Goal
Run the same app on a managed EKS cluster, replacing the local-only pieces:

| Local (Session 2) | EKS (Session 3) | Why |
|-------------------|-----------------|-----|
| `hostPath` PV created by hand | **StorageClass** that creates EBS volumes on demand | A node's disk disappears with the node; EBS volumes survive. |
| `NodePort` Service | **LoadBalancer** Service | AWS provisions a public load balancer automatically. |

### 1. Create worker nodes

Cluster name used in class: `prashant-eks-demo`, region `ap-south-1` (Mumbai).

```bash
eksctl create nodegroup \
  --cluster prashant-eks-demo \
  --region ap-south-1 \
  --name worker-nodes \
  --node-ami-family AmazonLinux2023 \
  --node-type t3.small \
  --nodes 2 --nodes-min 1 --nodes-max 4 \
  --managed
```

> This assumes the cluster already exists. If not, create it first without a node group, e.g.
> `eksctl create cluster --name prashant-eks-demo --region ap-south-1 --without-nodegroup`.

### 2. Point `kubectl` at the cluster

```bash
eksctl utils write-kubeconfig --cluster prashant-eks-demo --region ap-south-1
# OR
aws eks update-kubeconfig --name prashant-eks-demo --region ap-south-1

kubectl get nodes     # should show 2 Ready nodes
```

### 3. Dynamic storage with a StorageClass

[db-storageclass.yml](session3/db-storageclass.yml) defines `ebs-gp3`:

| Field | Meaning |
|-------|---------|
| `provisioner: ebs.csi.aws.com` | The AWS EBS CSI driver creates the volumes. |
| `type: gp3`, `fsType: ext4` | EBS volume type and filesystem. |
| `volumeBindingMode: WaitForFirstConsumer` | Create the volume only when a Pod is scheduled, so it lands in the **same AZ** as that Pod. |
| `reclaimPolicy: Delete` | Deleting the PVC deletes the EBS volume (and its data). |
| `allowVolumeExpansion: true` | You can grow the PVC later. |
| `is-default-class: "true"` | PVCs without a `storageClassName` use this class. |

[session3/db-pvc.yml](session3/db-pvc.yml) adds `storageClassName: ebs-gp3`, so **no PV file is
needed** — the PV is created automatically.

> The EBS CSI driver must be installed on the cluster (EKS add-on `aws-ebs-csi-driver`) and
> the nodes need EBS permissions; otherwise the PVC stays `Pending`.

### 4. Expose the backend with a LoadBalancer

[session3/be-svc.yml](session3/be-svc.yml): `type: LoadBalancer`, `port: 80 → targetPort: 3001`.
Users hit port 80 on the AWS load balancer, which forwards to the container on 3001.

### Apply

```bash
kubectl apply -f session2/db-namespace.yml
kubectl apply -f session3/db-storageclass.yml
kubectl apply -f session3/db-pvc.yml           # replaces session2 PV + PVC
kubectl apply -f session2/db-deployment.yml
kubectl apply -f session2/db-svc.yml

kubectl apply -f session2/be-namespace.yml
kubectl apply -f session4/be-configmap.yml
kubectl apply -f session2/be-secret.yml
kubectl apply -f session2/be-deployment.yml
kubectl apply -f session3/be-svc.yml           # replaces NodePort service
```

### Verify

```bash
kubectl get sc
kubectl get pvc -n database                    # Bound once the Mongo Pod is scheduled
kubectl get svc backend-svc -n backend         # wait for EXTERNAL-IP (an *.elb.amazonaws.com name)
curl http://<EXTERNAL-IP>
```

---

## Session 4 — Configuration with ConfigMaps

### Goal
Move non-secret settings out of the image and into a **ConfigMap**.

### ConfigMap vs Secret

| | ConfigMap | Secret |
|-|-----------|--------|
| For | Non-sensitive config (env, URLs, flags) | Passwords, tokens, connection strings |
| Stored as | Plain text | base64 (optionally encrypted at rest) |
| Injected via | `configMapRef` / `configMapKeyRef` | `secretRef` / `secretKeyRef` |

### Keys in [be-configmap.yml](session4/be-configmap.yml)

| Key | Value | Purpose |
|-----|-------|---------|
| `NODE_ENV` | `production` | Run Node.js in production mode. |
| `TRUST_PROXY` | `1` | Trust one proxy hop (the AWS load balancer) so the app sees the real client IP/protocol. |
| `CORS_ORIGIN` | load balancer URL | Only allow browser requests from the frontend's address. |

`CORS_ORIGIN` is only known **after** the load balancer gets its address. Workflow:

```bash
kubectl get svc -n backend                      # copy the EXTERNAL-IP / hostname
# edit CORS_ORIGIN in session4/be-configmap.yml
kubectl apply -f session4/be-configmap.yml
kubectl rollout restart deployment/backend-deployment -n backend
```

---

## Command cheat sheet

```bash
# Inspect
kubectl get all -n <ns>
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>          # events explain most failures
kubectl logs <pod> -n <ns> [-f] [--previous]
kubectl exec -it <pod> -n <ns> -- sh

# Change
kubectl apply -f <file-or-folder>
kubectl delete -f <file-or-folder>
kubectl rollout restart deployment/<name> -n <ns>
kubectl rollout status  deployment/<name> -n <ns>
kubectl scale deployment/<name> --replicas=3 -n <ns>

# Access
kubectl port-forward -n <ns> svc/<svc> <local>:<remote>

# Secrets
echo -n 'value' | base64
kubectl get secret <name> -n <ns> -o jsonpath='{.data.<KEY>}' | base64 -d
```

---

## Troubleshooting

| Symptom | Likely cause | Check / fix |
|---------|--------------|-------------|
| Service has no endpoints | Selector doesn't match Pod labels | `kubectl get endpoints <svc> -n <ns>`; compare labels |
| Pod `CreateContainerConfigError` | Missing ConfigMap or Secret / wrong key name | `kubectl describe pod`; apply the missing object |
| Pod `ImagePullBackOff` | Wrong image name/tag or private registry | `kubectl describe pod` → Events |
| Pod `CrashLoopBackOff` | App exits (often can't reach Mongo) | `kubectl logs --previous`; verify `MONGO_URI` |
| PVC stuck `Pending` (local) | No PV matches size / access mode | `kubectl describe pvc`; compare with PV |
| PVC stuck `Pending` (EKS) | EBS CSI driver missing or no IAM permissions | Install `aws-ebs-csi-driver` add-on; check node role |
| LoadBalancer `EXTERNAL-IP` `<pending>` | Still provisioning (1–3 min) or subnet tags missing | `kubectl describe svc` → Events |
| New config not picked up | Env vars only load at Pod start | `kubectl rollout restart deployment/...` |

---

## Cleanup

> 💸 EKS nodes, EBS volumes and load balancers cost money while running. Clean up after class.

```bash
# Remove app resources (also deletes the AWS load balancer and EBS volume)
kubectl delete namespace backend database

# Remove the worker nodes
eksctl delete nodegroup --cluster prashant-eks-demo --name worker-nodes --region ap-south-1

# Remove the whole cluster when you are done with the course
eksctl delete cluster --name prashant-eks-demo --region ap-south-1
```

Delete the namespaces **before** the cluster so Kubernetes can release the load balancer and
EBS volumes; otherwise they may be left behind in your AWS account.
