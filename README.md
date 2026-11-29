# Kubernetes EC2 Infrastructure Operator ☁️

## Overview

Kubernetes EC2 Automator is an infrastructure operator built with Go and Kubebuilder that uses Kubernetes as a single control plane for application workloads and AWS EC2 instances management.

Because deploying an application is only the first step. If someone deletes its Kubernetes Deployment or changes how many copies are running, someone has to restore the intended setup. With this operator it can specify the application's container image and how many copies you want. The operator creates the Deployment, reports when the application is available, and automatically recreates a deleted Deployment or restores the requested number of copies. It also reduces manual AWS work by letting create, monitor, and terminate EC2 instances through Kubernetes.

The operator provides two custom resources.

- `EC2Instance` manages the creation, monitoring, and termination of AWS EC2 instances through the AWS SDK for Go.
- `ManagedWorkload` creates Kubernetes Deployments, monitors workload health, repairs replica drift, and recreates deleted resources.

<br>

<ins> Tech Stack: Go, Kubernetes, Docker, Prometheus, Linux, AWS EC2 </ins>

<br>

## Infrastructure Architecture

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

### EC2Instance workflow

```text
                kubectl apply -f ec2instance.yaml
                               │
                               ▼
              ┌────────────────────────────────┐
              │ Kubernetes API Server          │
              │ Validates and stores the CR    │
              └────────────────┬───────────────┘
                               │ EC2Instance watch event
                               ▼
              ┌────────────────────────────────┐
              │ EC2Instance Controller         │
              │ Reconciles the resource        │
              └────────────────┬───────────────┘
                               │ Calls AWS through the SDK for Go
                               ▼
                        Reconcile action
                          ├── Create
                          │   Persist finalizer before RunInstances
                          │   Wait for running, then record instance ID
                          ├── Monitor
                          │   Poll DescribeInstances for the recorded ID
                          │   Update phase and public IP in CR status
                          └── Delete
                              Terminate the recorded instance and wait
                              Remove finalizer to complete CR deletion
```


<br>

## API Reference

### ManagedWorkload

| Spec field | Behavior |
| --- | --- |
| `image` | Container image for the application. |
| `replicas` | Desired replica count. The controller restores this value after direct changes to the Deployment. |
| `port` | A positive port enables HTTP startup, readiness, and liveness probes on `/`. |
| `env` | Optional map of environment variable names to string values. |

Status includes the `Healthy` or `Recovering` phase, an `Available` condition, ready and available replica counts, and recovery count and timing fields. The controller considers a workload healthy when the number of available replicas meets the desired count. Initial startup can count as a recovery.

### EC2Instance

| Spec field | Behavior |
| --- | --- |
| `region` | AWS region used to launch, describe, and terminate the instance. |
| `amiID` | AMI used to launch the instance. Choose an AMI available in the specified region. |
| `instanceType` | EC2 instance type passed to the launch request. |
| `instanceName` | Required by the schema. The launch code currently leaves the EC2 Name tag unset. |
| `sshKey`, `subnet`, `tags`, `storage`, `additionalStorage` | Declared in the schema. |

<br>

## Results

![AWS EC2 Instance Provisioned by the Kubernetes Operator](image.png)

The `EC2Instance` controller provisioned an EC2 instance and synchronized its instance ID, state, IP addresses, and DNS information into Kubernetes custom-resource status.

<br>

![Prometheus CPU Monitoring Across 20 Managed Workloads](image-1.png)

Prometheus collected container CPU metrics from 20 workloads distributed across a three-node Kubernetes cluster.


<br>

![Automated Kubernetes Workload Recovery Tests](image-2.png)

The automated failure-injection suite completed **30/30 recovery tests successfully**:

- 10 Pod-deletion scenarios
- 10 Deployment-deletion scenarios
- 10 replica-drift scenarios




