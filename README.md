# Kubernetes EC2 Infrastructure Operator ☁️

## Overview

Kubernetes EC2 Automator is an infrastructure operator built with Go and Kubebuilder. It addresses two sources of manual work: managing AWS EC2 instances separately from application deployments and restoring Kubernetes workloads after accidental changes.

<br>

**Cluster**: 1 Server for control plane, 2 Agents for running workloads

- `EC2Instance` manages the creation, update, and deletion of AWS EC2 instances through the AWS SDK.
- `ManagedWorkload` creates Kubernetes Deployments, monitors workload health, repairs replica drift, and recreates deleted resources.

<br>

<ins> Tech Stack: Go, Kubernetes, Docker, Prometheus, Linux, AWS EC2 </ins>

<br>

## API

### EC2Instance

#### `EC2InstanceSpec`

| Spec field | Meaning |
| --- | --- |
| `amiID` | ID of the Amazon Machine Image used to launch the instance. |
| `region` | AWS region used to launch, monitor, and terminate the instance. |
| `instanceName` | Requested AWS instance name |
| `instanceType` | EC2 instance type passed to the launch request |
| `sshKey` | Requested EC2 key pair name. |
| `subnet` | Requested subnet ID. |


#### `EC2InstanceStatus`

| Status field | Meaning |
| --- | --- |
| `instanceID` | AWS instance ID used for later lookups and termination. |
| `phase` | Observed EC2 state, such as `running`. |
| `publicIP` | Public IP address when one is available. |

<br>

### ManagedWorkload

#### `ManagedWorkloadSpec`

| Spec field | Meaning |
| --- | --- |
| `image` | Container image used by the Deployment.|
| `replicas` | Desired number of replicas. |
| `port` | A positive value enables HTTP startup, readiness, and liveness probes on `/`. |

#### `ManagedWorkloadStatus`

| Status field | Meaning |
| --- | --- |
| `phase` | `Healthy` when available replicas meet the desired count, otherwise `Recovering`. |
| `readyReplicas` | Number of Deployment replicas that are ready. |
| `availableReplicas` | Number of Deployment replicas that Kubernetes considers available. |
| `recoveryCount` | Number of observed transitions from `Recovering` to `Healthy`. Initial startup can count as a recovery. |
| `recoveryStartedAt` | Time the controller first observed the current recovery. Cleared when recovery completes. |
| `lastRecoveryTime` | Time the last recovery completed. |
| `lastRecoveryDurationSeconds` | Elapsed seconds for the last recovery. |

<br>

## Controller

### EC2 Controller

1. **Handle deletion first.** `kubectl delete` sets `metadata.deletionTimestamp` while the finalizer keeps the object available. If the controller's finalizer is present and `status.instanceID` is set, `deleteEC2Instance()` calls AWS `TerminateInstances` and waits up to five minutes for `terminated`. The controller removes the finalizer after successful cleanup, or immediately if no ID was recorded. AWS errors leave the finalizer in place for a retry.

2. **Save the finalizer before launch.** If the finalizer is missing, the controller saves `webapp.cloud.com/ec2-finalizer` and requeues the resource to read latest object

3. **`status.instanceID` for create and monitor.**
   - **No ID recorded.** `createEC2Instance()` calls `RunInstances()` for one instance with the requested AMI and instance type. After AWS reports `running`, `Reconcile()` saves the ID and phase.

   - **ID recorded.** `checkEC2InstanceExists()` calls `DescribeInstances` using the stored ID. The controller writes phase or public IP changes to `status` and schedules another check after 30 seconds. If AWS reports the instance missing, the controller sets `phase: not-found` and keeps the ID.

<br>

### Workload Controller

- **Create** Uses `CreateOrUpdate` to configure an owned Deployment from `ManagedWorkload.spec`.
- **Update** Watches the owned Deployment to recreate it after deletion or restore its replica count after manual scaling. Kubernetes' ReplicaSet controller replaces deleted Pods.
- **Observe.** `updateManagedWorkloadStatus()` compares available replicas with the requested count, records recovery in `status`, and publishes health, recovery counts, and recovery duration through Prometheus.

<br>

## Infrastructure Architecture

### EC2Instance workflow

```text
                kubectl apply -f ec2instance.yaml
                               │
                               ▼
              ┌────────────────────────────────┐
              │ Kubernetes API Server          │
              │ Validates and stores the CR    │
              └────────────────┬───────────────┘
                               │ 
                               ▼
              ┌────────────────────────────────┐
              │ EC2Instance Controller         │
              │ Reconciles the resource        │
              └────────────────┬───────────────┘
                               │ Calls AWS through the SDK
                               ▼
                        Reconcile action
                          ├── Create
                          │   Persist finalizer before RunInstances
                          │   Wait for running, then record instance ID
                          ├── Update
                          │   Poll DescribeInstances for the recorded ID
                          │   Update phase and public IP in CR status
                          └── Delete
                              Terminate the recorded instance and wait
                              Remove finalizer to complete CR deletion
```

<br>

### ManagedWorkload workflow

```text
              kubectl apply -f managedworkload.yaml
                               │
                               ▼
              ┌────────────────────────────────┐
              │ Kubernetes API Server          │
              │ Validates and stores the CR    │
              └────────────────┬───────────────┘
                               │ ManagedWorkload watch event
                               ▼
              ┌────────────────────────────────┐
              │ ManagedWorkload Controller     │
              │ Reads image and replica count  │
              └──────┬─────────────────▲───────┘
                     │                 │ Deployment watch events
                     │                 │ and observed replica counts
                     ▼                 │
              ┌────────────────────────┴───────┐
              │ Owned Kubernetes Deployment    │
              │ Create, recreate, or restore   │
              │ the declared replica count     │
              └────────────────┬───────────────┘
                               │ Kubernetes controllers
                               ▼
                       ReplicaSet → Pods

              ManagedWorkload Controller
                ├──► CR status in Kubernetes API
                │    Phase, replica counts, recovery count and timing
                └──► Prometheus health and recovery metrics
```

<br>

## Results

### EC2 provisioning

![AWS EC2 Instance Provisioned by the Kubernetes Operator](./images/image.png)

The AWS console shows the provisioned instance in the `Running` state. The controller records the AWS instance ID in Kubernetes `status` and refreshes the instance phase and public IP during reconciliation.

<br>

### Automated workload recovery

![Automated Kubernetes Workload Recovery Tests](./images/image-2.png)


| Scenario | Passed | Results |
| --- | --- | --- |
| Pod deletion | 10/10 | Kubernetes replaced the Pod, and the Operator observed and recorded the workload's recovery. |
| Deployment deletion | 10/10 | The Operator recreated the missing Deployment from the original `ManagedWorkload` spec. |
| Replica drift | 10/10 | After the Deployment was scaled to zero, the Operator restored the requested replica count. |

<br>

### Prometheus monitoring

1. Do each pod has at least as many available replicas as requested ?

![Workload Healthy](./images/image-3.png)

<br>

2. How long might take a recovery took from observed to recover and become healthy ?

![Recovery for Pod1](./images/image-4.png)

<br>

3. What is the resource usage of these pods ?

![Prometheus CPU Monitoring Across 20 Managed Workloads](./images/image-5.png)

The green line is the workload-1, which is the only one I do the recovery time test.






