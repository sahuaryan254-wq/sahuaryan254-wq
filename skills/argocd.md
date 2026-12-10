<p align="center">
  <img src="../assets/neon-divider.svg" width="100%" alt="Neon Divider"/>
</p>

<h1 align="center">🔄 GitOps &amp; Argo CD</h1>

<p align="center">
  <img src="https://img.shields.io/badge/GitOps-ArgoCD-00ff9f?style=for-the-badge&logo=argo&logoColor=00ff9f&labelColor=050814"/>
  <img src="https://img.shields.io/badge/Source_of_Truth-Git-00f0ff?style=for-the-badge&logo=git&logoColor=00f0ff&labelColor=050814"/>
  <img src="https://img.shields.io/badge/Target-Kubernetes-9d4edd?style=for-the-badge&logo=kubernetes&logoColor=00f0ff&labelColor=050814"/>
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

Implementing **GitOps** continuous delivery with **Argo CD**, where Git repositories serve as the single source of truth for Kubernetes cluster state.

## ⚙️ How My GitOps Flow Works

1. Application code changes are built and packaged into versioned Docker images.
2. Kubernetes manifests in Git are updated with the new image tag.
3. **Argo CD** continuously monitors the Git repository, detects drift, and syncs the cluster state automatically.
4. Self-heal and prune policies keep live cluster resources aligned with declarative Git manifests.

```mermaid
flowchart LR
    G["Git Manifests Repo"] -->|Watches & Pulls| ARGO["Argo CD Controller"]
    ARGO -->|Sync / Self-Heal| K8S["Kubernetes Cluster"]
```

## 🚀 Featured GitOps Project

- **[ConnectX Social Media](https://github.com/sahuaryan254-wq/connectx-social-media)** — Deployed and managed using Kubernetes and Argo CD GitOps workflows.

---

### 🔗 Explore Other Skills
[⚡ DevOps & CI/CD](devops.md) • [☁️ AWS Cloud](aws.md) • [☸️ Kubernetes](kubernetes.md) • [📊 Observability](observability.md) • [💻 Dev Tools](dev-tools.md)
