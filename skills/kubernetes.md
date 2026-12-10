<p align="center">
  <img src="../assets/neon-divider.svg" width="100%" alt="Neon Divider"/>
</p>

<h1 align="center">☸️ Kubernetes &amp; Container Orchestration</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-Learning_%26_Building-9d4edd?style=for-the-badge&logo=kubernetes&logoColor=00f0ff&labelColor=050814"/>
  <img src="https://img.shields.io/badge/Workloads-Pods_%26_Deployments-00f0ff?style=for-the-badge&labelColor=050814"/>
  <img src="https://img.shields.io/badge/GitOps-Argo_CD_Ready-00ff9f?style=for-the-badge&labelColor=050814"/>
</p>

<p align="center">
  <a href="../README.md">
    <img src="https://img.shields.io/badge/←_Back_to_Profile-00f0ff?style=for-the-badge&labelColor=050814"/>
  </a>
</p>

<p align="center">
  <img src="../assets/neon-divider.svg" width="100%" alt="Neon Divider"/>
</p>

## 🧭 Overview

Orchestrating containerized applications with **Kubernetes** for declarative scaling, self-healing workloads, rolling updates, and service discovery.

## 🛠️ Key Concepts & Objects

- **Workloads:** `Pod`, `ReplicaSet`, `Deployment` (rolling updates & rollbacks), `StatefulSet`
- **Networking:** `Service` (`ClusterIP`, `NodePort`, `LoadBalancer`), `Ingress` routing
- **Configuration:** `ConfigMap`, `Secret`, environment injection, resource requests & limits
- **Cluster Operations:** `kubectl` troubleshooting, pod logs, events, namespaces, readiness & liveness probes

## 🔄 Deployment Architecture

```mermaid
flowchart TB
    U["Users"] --> ING["Ingress / Service"]
    ING --> POD1["App Pod 1"]
    ING --> POD2["App Pod 2"]
    CM["ConfigMap & Secrets"] --> POD1
    CM --> POD2
```

## 🚀 Related Projects

- **[ConnectX Social Media](https://github.com/sahuaryan254-wq/connectx-social-media)** — Social media web application with Kubernetes manifests and Argo CD continuous deployment.
- **[DevOps Hands-on Projects](https://github.com/sahuaryan254-wq?tab=repositories)** — Kubernetes practice deployments and container orchestration exercises.

---

### 🔗 Explore Other Skills
[⚡ DevOps & CI/CD](devops.md) • [☁️ AWS Cloud](aws.md) • [🔄 GitOps & Argo CD](argocd.md) • [📊 Observability](observability.md) • [💻 Dev Tools](dev-tools.md)
