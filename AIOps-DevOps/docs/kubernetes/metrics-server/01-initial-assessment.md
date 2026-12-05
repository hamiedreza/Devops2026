# Kubernetes Metrics Server – Initial Assessment & Troubleshooting

## 1. Overview

This document describes the initial assessment of the Kubernetes Metrics Server component in the AIOps-DevOps lab environment.

The purpose of this assessment is to identify the current Metrics API availability, verify Kubernetes cluster health, document the observed symptoms, and define the troubleshooting scope before making any configuration changes.

**Current Status:** Metrics Server is not installed or available in the cluster.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Kubernetes Distribution | kubeadm |
| Kubernetes Version | v1.34.11 |
| Container Runtime | containerd 2.3.4 |
| Operating System | Ubuntu 24.04 LTS |
| CNI Plugin | Flannel |
| Cluster Nodes | 3 |
| Metrics Server | Not Installed |

### Node Configuration

| Node | Role | Internal IP | Status |
|---|---|---|---|
| server01 | Control Plane | 192.168.93.149 | Ready |
| server02 | Worker | 192.168.93.150 | Ready |
| server03 | Worker | 192.168.93.152 | Ready |

## 3. Initial Cluster Health Assessment

The following commands were executed to evaluate the cluster infrastructure.

### 3.1 Node Status

```bash
kubectl get nodes -o wide
```

**Result:**

All three Kubernetes nodes are in Ready state.

### 3.2 System Pods

```bash
kubectl get pods -n kube-system -o wide
```

**Result:**

Core Kubernetes components were observed in Running state, including:

- kube-apiserver
- kube-controller-manager
- kube-scheduler
- kube-proxy
- etcd
- CoreDNS

### 3.3 Kubernetes Version

```bash
kubectl version
```

**Result:**

```text
Client Version: v1.34.11
Server Version: v1.34.11
```

The Kubernetes client and server versions are aligned.

## 4. Problem Identification

### 4.1 Metrics APIService Check

```bash
kubectl get apiservices | grep metrics
```

**Observed Result:**

No matching APIService was found.

### 4.2 Metrics Server Pod Check

```bash
kubectl get pods -A | grep -i metrics
```

**Observed Result:**

No Metrics Server pods were found.

### 4.3 Metrics Server Deployment Check

```bash
kubectl get deployment -A | grep -i metrics
```

**Observed Result:**

No Metrics Server deployment was found.

### 4.4 Kubernetes Resource Metrics

```bash
kubectl top nodes
```

**Observed Error:**

```text
error: Metrics API not available
```

### 4.5 Helm Installation Check

```bash
helm list -A
```

**Observed Result:**

No Metrics Server Helm release was found.

### 4.6 Manifest Search

```bash
find /opt/Devops2026 \
  -iname '*metrics*' \
  -o -iname '*prometheus*'
```

**Observed Result:**

No matching local Metrics or Prometheus-related file was returned by this search.

## 5. Root Cause Assessment

Based on the collected evidence, the Metrics Server component is currently unavailable in the Kubernetes cluster.

The absence of the following resources confirms that the Metrics API is not currently registered:

- Metrics Server Deployment
- Metrics Server Pod
- metrics.k8s.io APIService

As a result, Kubernetes cannot provide resource usage information through the `kubectl top` command.

**Current Assessment:** Missing Metrics Server component.

Further investigation is required before installation.

## 6. Related Infrastructure Warnings

During the cluster event inspection, two additional issues were identified.

### 6.1 MinIO ImagePullBackOff

Namespace: `velero`

Observed error:

```text
Failed to pull image:
quay.io/minio/minio:latest

401 Unauthorized
```

Another image retrieval attempt also returned an EOF error.

Current status:

```text
ImagePullBackOff
```

This issue is tracked separately and is not considered the direct cause of Metrics API unavailability.

### 6.2 Redis Readiness Probe Warning

Namespace: `ns-1`

Pod:

```text
my-redis-master-0
```

Observed warning:

```text
Readiness probe failed:
command timed out
```

This issue requires independent investigation.

## 7. Troubleshooting Plan

The following steps are planned before deploying Metrics Server.

### Step 1 – Node Taints

```bash
kubectl describe nodes | grep -A5 "Taints:"
```

Purpose:
- Identify node scheduling restrictions.
- Verify control-plane scheduling policies.
- Determine appropriate Metrics Server placement.

### Step 2 – Kubelet Endpoint Verification

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{" : "}{.status.daemonEndpoints.kubeletEndpoint.port}{"\n"}{end}'
```

Purpose:
- Identify Kubelet endpoint ports.
- Verify the expected Kubelet communication configuration.

### Step 3 – Kubelet Network Connectivity

```bash
for ip in \
192.168.93.149 \
192.168.93.150 \
192.168.93.152
do
    echo "Checking $ip"
    nc -zvw3 "$ip" 10250
done
```

Purpose:
- Verify TCP connectivity to Kubelet.
- Identify potential network or firewall restrictions.

### Step 4 – Repository State Verification

```bash
git status --short
```

Purpose:
- Check the current repository state.
- Avoid unintended changes during troubleshooting.

## 8. Planned Implementation

The planned Metrics Server implementation will use a release compatible with Kubernetes v1.34.

Target version:

```text
Metrics Server: v0.9.1
Kubernetes: v1.34.11
```

Planned activities:

1. Verify Kubelet connectivity.
2. Review Metrics Server deployment configuration.
3. Review TLS and API aggregation requirements.
4. Configure appropriate node scheduling.
5. Deploy Metrics Server.
6. Verify Metrics APIService registration.
7. Validate node and pod resource metrics.

## 9. Validation Criteria

The implementation will be considered successful when the following commands return valid resource metrics.

```bash
kubectl get apiservices | grep metrics
```

```bash
kubectl get pods -n kube-system | grep metrics
```

```bash
kubectl top nodes
```

```bash
kubectl top pods -A
```

Expected outcome:

- Metrics APIService becomes Available.
- Metrics Server Pod becomes Ready.
- Node CPU and Memory metrics are accessible.
- Pod CPU and Memory metrics are accessible.

## 10. Important Architecture Consideration

Metrics Server and Prometheus have different responsibilities.

| Component | Responsibility |
|---|---|
| Metrics Server | Kubernetes resource metrics API |
| Prometheus | Metrics collection and monitoring |
| Grafana | Metrics visualization and dashboards |
| HPA | CPU/Memory-based workload autoscaling |

Metrics Server is primarily designed for Kubernetes resource metrics and autoscaling.

It should not replace Prometheus as the primary monitoring and observability platform in this AIOps project.

## 11. Current Progress

| Activity | Status |
|---|---|
| Kubernetes cluster health check | Completed |
| Node status verification | Completed |
| Kubernetes version verification | Completed |
| Metrics API investigation | Completed |
| Metrics Server availability check | Completed |
| Kubelet connectivity investigation | Pending |
| Metrics Server deployment | Pending |
| Metrics API validation | Pending |

**Current Milestone:** Initial Assessment Completed – Metrics Server Troubleshooting Pending.

---

**References**

- Metrics Server Official Repository: https://github.com/kubernetes-sigs/metrics-server
- Metrics Server Documentation: https://kubernetes-sigs.github.io/metrics-server/
- Metrics Server Releases: https://github.com/kubernetes-sigs/metrics-server/releases
- Kubernetes Resource Metrics Pipeline: https://kubernetes.io/docs/tasks/debug-application-cluster/resource-metrics-pipeline/
