# Scaler DevOps Assessment: Deploy to Amazon EKS with Terraform and RDS

**Project:** DevOps Task Board

## Overview

You have been assigned to deploy **DevOps Task Board**, a lightweight Python web application, to AWS. Users can create, view, complete, and delete tasks through a web interface and REST APIs. The application also exposes `/healthcheck` and `/readyz` endpoints.

The application currently stores tasks **in process memory**. This causes two problems on Kubernetes:

- Tasks disappear when a Pod restarts.
- Each replica keeps its own task list, so users see different data depending on which Pod answers.

Your mission is to containerize the application, provision an EKS cluster and an RDS database with Terraform, move the task data into RDS, and run the application securely on the cluster.

### Target architecture

```text
                        AWS VPC (Terraform)
+---------------------------------------------------------------+
|  Private subnets                                              |
|                                                               |
|  EKS cluster                                                  |
|  +---------------------------------------------------------+  |
|  | Namespace: tools           Namespace: task-board        |  |
|  |                                                         |  |
|  | Test client Pod  ------->  Service (ClusterIP)          |  |
|  |                                |                        |  |
|  |                       +--------+--------+               |  |
|  |                     Pod 1    Pod 2    Pod N  <-- HPA    |  |
|  |                       +--------+--------+               |  |
|  +--------------------------------|------------------------+  |
|                                   | port 5432                 |
|                                   v                           |
|                       RDS for PostgreSQL (private)            |
+---------------------------------------------------------------+
```

### Repository contents

| Path | Description |
|---|---|
| `devops-task-board/app.py` | Python application: web server and REST API |
| `devops-task-board/index.html`, `devops-task-board/static/` | Frontend |
| `test/` | API tests for the original in-memory version. Not part of this assessment |

### Application endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Web dashboard |
| GET | `/healthcheck` | Liveness |
| GET | `/readyz` | Readiness |
| GET | `/api/tasks` | List tasks |
| POST | `/api/tasks` | Create a task: `{"title": "My task"}` |
| PATCH | `/api/tasks/<id>` | Update a task: `{"done": true}` |
| DELETE | `/api/tasks/<id>` | Delete a task |

### Rules

- Create all AWS infrastructure with Terraform, not by hand in the AWS Console. The only exception is the storage for Terraform remote state (see Task 2.1).
- Application changes are allowed, but existing functionality must continue to work.
- Do not commit passwords, AWS keys, Terraform state, or Secret manifests containing real values.
- Do not use a `LoadBalancer` Service. The application Service must be `ClusterIP`.
- Demonstrate working behavior. YAML and Terraform files alone are not sufficient.

### Cost warning

EKS, EC2 worker nodes, NAT gateways, and RDS are **billed while they exist, even when idle**. Set an AWS Budget alert before you start, and run `terraform destroy` whenever you finish working. Because everything is in Terraform, you can recreate it later.

### Prerequisites

An AWS account with permission to create VPC, EKS, EC2, IAM, RDS, and S3 resources, plus Docker, Terraform, AWS CLI v2, and `kubectl`.

---

## Task 1: Dockerize the Application

### 1.1 Create the Dockerfile

Create an optimized `Dockerfile` that:

1. Uses a suitable minimal Python image.
2. Minimizes image size and excludes unnecessary files with `.dockerignore`.
3. Runs as a non-root user.
4. Sends logs to stdout/stderr.
5. Exposes port `8080` and serves both the frontend and REST APIs.

**Validation:**

```bash
docker build -t devops-task-board:v1 .
docker run -d --name task-board -p 8080:8080 devops-task-board:v1
curl http://localhost:8080/healthcheck
curl http://localhost:8080/api/tasks
```

Create a task via the API and verify it appears in the dashboard.

### 1.2 Publish the image

Push the image to a registry of your choice:

| Option | What the cluster needs |
|---|---|
| Amazon ECR, private (recommended) | ECR read permission on the worker node IAM role. Create the repository with Terraform |
| Docker Hub, private | An `imagePullSecret` in the application namespace |
| Docker Hub, public | Nothing extra |

Use versioned tags such as `v1` and `v2`. Do not deploy `latest`.

**Deliverable:** `Dockerfile`, `.dockerignore`, and a versioned image in a registry.

---

## Task 2: Provision AWS Infrastructure with Terraform

You may write the resources yourself or use the community modules (`terraform-aws-modules/vpc/aws` and `terraform-aws-modules/eks/aws`). If you use modules, pin their versions and be ready to explain what they create.

### 2.1 Remote state

Store the Terraform state in an S3 backend instead of on your laptop. Set this up before creating anything else.

| Setting | Specification |
|---|---|
| Backend | S3 |
| Bucket versioning | Enabled, so an earlier state can be recovered |
| Encryption | Enabled |
| Public access | Blocked |
| State locking | Enabled, with S3 native locking (`use_lockfile = true`, Terraform 1.10 or later) or a DynamoDB table |

The bucket must exist before `terraform init` can use it, so it cannot be created by the same configuration that stores its state there. Create it with a small separate Terraform configuration or the AWS CLI.

**Validation:** Run `terraform state list` and show that the state file is in the bucket. Your project folder should have no `terraform.tfstate` file at its top level.

**Question to answer:** What could go wrong if two people run `terraform apply` at the same time without state locking?

### 2.2 Network

| Setting | Specification |
|---|---|
| Region | Any one region, set through a variable |
| VPC CIDR | `10.0.0.0/16` |
| Availability Zones | 2 |
| Public subnet | 1, for the NAT gateway |
| Private subnets: worker nodes | 2, one per Availability Zone |
| Private subnets: database | 2, one per Availability Zone |
| NAT gateway | 1, in the public subnet |

> **Note:** EKS and RDS each require subnets in at least two Availability Zones, which is why there are two of each private subnet.

**What the NAT gateway does:** the worker nodes are in private subnets, so they have no direct route to the internet. They still need outbound access to join the cluster and pull container images. The NAT gateway provides that outbound access without letting anything on the internet open a connection to the nodes. For this to work:

- The public subnet's route table sends `0.0.0.0/0` to an internet gateway.
- The worker node subnets' route table sends `0.0.0.0/0` to the NAT gateway.
- The database subnets need no internet route.

If the nodes never join the cluster, check these routes first.

### 2.3 EKS cluster

| Setting | Specification |
|---|---|
| Cluster name | `task-board-eks` |
| Kubernetes version | Any version currently in EKS **standard support** |
| Subnets | The 2 worker node subnets, for both the cluster and the node group |
| Node group | EKS managed node group |
| Instance type | `t3.medium` |
| Node count | Minimum 2, desired 2, maximum 3 |
| Add-ons | VPC CNI, CoreDNS, kube-proxy, Metrics Server |
| API endpoint | Public access is acceptable. Restrict it to your IP address if possible |

**Network policy support must be switched on.** The VPC CNI add-on does not enforce NetworkPolicies by default. Without this setting, Kubernetes accepts your policies but nothing is blocked:

```hcl
configuration_values = jsonencode({
  enableNetworkPolicy = "true"
})
```

### 2.4 RDS database

| Setting | Specification |
|---|---|
| Engine | PostgreSQL |
| Instance class | `db.t3.micro` or `db.t4g.micro` |
| Storage | 20 GB, encrypted |
| Database name | `taskboard` |
| DB subnet group | The 2 database subnets |
| Public access | Disabled |
| Multi-AZ | Not required |
| Security group | Allow inbound port `5432` **only** from the security group attached to the worker nodes |
| Teardown | `skip_final_snapshot = true` and `deletion_protection = false`, for this assessment only |

Do not hardcode the database password. Generate it with Terraform (for example, `random_password`) or pass it in as a sensitive variable.

> **Note:** RDS does not accept `/`, `@`, `"`, or spaces in the master password.

### 2.5 Terraform practices

- Organize the code into clear files or modules.
- Use variables for the region, names, and sizes.
- Provide outputs for the cluster name, region, RDS endpoint, and ECR URL if used. Mark any password output as `sensitive`.
- Terraform state can contain the database password in plain text. Limit who can read the state bucket, and never commit state files. Add `*.tfstate*`, `*.tfvars`, and `.terraform/` to `.gitignore`. Do commit `.terraform.lock.hcl`.

**Validation:**

```bash
terraform fmt -check
terraform validate
terraform apply
aws eks update-kubeconfig --region <region> --name task-board-eks
kubectl get nodes
kubectl top nodes
```

Both nodes must be `Ready`, and `kubectl top nodes` must return values.

**Validation challenge:** Show that the RDS endpoint is reachable on port 5432 from a Pod in the cluster but not from your laptop.

**Deliverable:** Terraform code that creates the full environment with `terraform apply` and removes it with `terraform destroy`.

---

## Task 3: Connect the Application to RDS

### 3.1 Observe the problem

Deploy the `v1` image with two replicas, without a database. Create a few tasks, compare the task lists returned by each Pod, then restart the Deployment. Record what happens and explain why.

> **Note:** `kubectl port-forward` to a Service connects to a single Pod. To compare replicas, port-forward to each Pod separately.

### 3.2 Update the application

Change `app.py` to store tasks in PostgreSQL instead of Python memory. Read the connection settings from environment variables:

| Variable | Source in Kubernetes | Example |
|---|---|---|
| `DB_HOST` | ConfigMap | RDS hostname, without the port |
| `DB_PORT` | ConfigMap | `5432` |
| `DB_NAME` | ConfigMap | `taskboard` |
| `DB_SSLMODE` | ConfigMap | `require` |
| `DB_USER` | Secret | |
| `DB_PASSWORD` | Secret | |

Requirements:

1. All existing API endpoints behave as before.
2. SQL queries are parameterized. Do not build them by joining strings.
3. `/readyz` returns HTTP `503` when the database is unreachable.
4. `/healthcheck` does **not** depend on the database. Otherwise a database outage would make Kubernetes restart healthy Pods.
5. The application creates the tasks table at startup if it does not exist. Several Pods can start together, so this must be safe to repeat and must never delete existing data.
6. If the database is unreachable at startup, the application keeps running, reports not ready, and retries until it connects.
7. Database errors are logged without exposing the password.

Add the PostgreSQL client library to the image, then publish it as `v2`.

**Deliverable:** Updated application code and a published `v2` image.

---

## Task 4: Deploy to EKS

Write Kubernetes manifests for everything below and store them in Git.

### 4.1 Namespaces

| Namespace | Purpose |
|---|---|
| `task-board` | The application |
| `tools` | Test client and load generator |

### 4.2 Secret and ConfigMap

Store the database username and password in a Kubernetes **Secret**, and the non-sensitive settings in a **ConfigMap**. Inject both into the Pods as environment variables.

Create the Secret from the command line or Terraform rather than committing it. For example, with the values already in shell variables:

```bash
kubectl create secret generic task-board-db -n task-board \
  --from-literal=DB_USER="$DB_USER" \
  --from-literal=DB_PASSWORD="$DB_PASSWORD"
```

If you want to show its structure in Git, commit a `secret.example.yaml` with placeholder values.

**Question to answer:** Kubernetes Secrets are base64-encoded. Is that encryption? Who can read a Secret in your cluster?

### 4.3 Deployment

- At least two replicas of the `v2` image.
- Readiness probe on `/readyz` and liveness probe on `/healthcheck`.
- Rolling update strategy that keeps the application available.
- Resource requests and limits. The HPA cannot calculate CPU usage without a CPU request.

Suggested **initial** values:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 250m
    memory: 256Mi
```

### 4.4 Service

Expose the application inside the cluster with a **ClusterIP** Service. Use port-forwarding to open the dashboard:

```bash
kubectl port-forward -n task-board svc/task-board 8080:80
```

Then open `http://localhost:8080`.

### 4.5 Network policies

Start by denying all ingress and egress in the `task-board` namespace, then allow only what is needed:

| Direction | Allow | Port |
|---|---|---|
| Ingress | From the `tools` namespace to the application Pods | TCP 8080 |
| Egress | From the application Pods to cluster DNS in `kube-system` | UDP and TCP 53 |
| Egress | From the application Pods to both database subnet CIDRs | TCP 5432 |

RDS is outside the cluster, so it has no Pod labels to select. Use an `ipBlock` rule for it.

**Question to answer:** The RDS security group already restricts access to the database. What does the egress NetworkPolicy add?

### 4.6 Horizontal Pod Autoscaler

| Setting | Specification |
|---|---|
| Minimum replicas | 2 |
| Maximum replicas | 5 |
| Target | 60% average CPU utilization |

Once the HPA is active, it owns the replica count. Remove `replicas` from the Deployment manifest so that re-applying it does not undo the HPA's scaling.

**Validation:**

```bash
kubectl get pods,svc,hpa,networkpolicy -n task-board
kubectl logs <pod-name> -n task-board
```

**Deliverable:** Manifests that deploy a working application backed by RDS.

---

## Task 5: Validate and Demonstrate

Record the commands and output for each check.

| Check | How to test | Expected result |
|---|---|---|
| Persistence | Create tasks, then run `kubectl rollout restart` on the Deployment | Tasks are still there |
| Consistency | Query each Pod separately | Every Pod returns the same tasks |
| Failed rollout | Change `DB_HOST` in the ConfigMap to a wrong value and restart the Deployment | New Pods run but do not become ready, and the old Pods keep serving. Then recover |
| Network policy: allowed | Call the Service from a Pod in `tools` | Request succeeds |
| Network policy: blocked | Call the Service from a Pod in `default` | Request times out |
| Egress policy | From an application Pod, connect to an external website | Connection fails |
| Readiness | Block access to the database, for example by removing the egress rule for port 5432 | Pods become not ready but are not restarted. Then recover |
| Autoscaling | Generate load from the `tools` namespace | HPA scales out, then scales in after load stops |

Generate load from inside the cluster, against the Service, so that traffic reaches all replicas. Any tool is acceptable, such as `hey`, k6, or a simple request loop. Scale-in takes several minutes by default.

---

## Task 6: Documentation and Cleanup

### 6.1 Submission

Submit a Git repository containing:

1. Application code and modifications.
2. `Dockerfile` and `.dockerignore`.
3. Terraform code.
4. Kubernetes manifests.
5. An architecture diagram.
6. A `SOLUTION.md` file with setup, verification, troubleshooting, and teardown steps that another person can follow.
7. Evidence for every check in Task 5.
8. Answers to the questions in Tasks 2 and 4.

Suggested structure:

```text
.
|-- devops-task-board/
|-- terraform/
|-- k8s/
|-- docs/
|-- Dockerfile
|-- .dockerignore
|-- .gitignore
|-- SOLUTION.md
`-- readme.md
```

### 6.2 Cleanup

```bash
terraform destroy
```

Check the AWS Console afterwards to confirm that the EKS cluster, EC2 instances, NAT gateway, Elastic IP, and RDS instance are gone. If your ECR repository still contains images, delete them first or set `force_delete = true`.

The remote state bucket, and the DynamoDB table if you used one, are not removed by this command. Delete them last, only after `terraform destroy` has succeeded.
