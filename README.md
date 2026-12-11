# Kubernetes Recovery Runbooks

Practical troubleshooting and recovery documentation for Kubernetes clusters.

## Incidents

| Document | Description |
|---|---|
| [Kubeadm Node IP Change Recovery](incidents/kubeadm-node-ip-change-recovery.md) | Recovery of a single-node kubeadm cluster after changing the node IP, including etcd, certificates, kubeconfigs, static Pods, kube-proxy, and Calico validation. |

## Environment covered

- Kubernetes: `v1.32.13`
- OS: Debian GNU/Linux 13
- Container runtime: containerd `1.7.24`
- Cluster: single-node kubeadm
- CNI: Calico `v3.30.3`
- Previous node IP: `192.168.1.88`
- New node IP: `192.168.1.89`

> **Important:** These documents describe a specific recovery incident. Review every command and adapt it to your environment before execution. Back up the cluster and preserve etcd data before performing control-plane operations.

## Repository structure

```text
kubernetes-recovery-runbooks/
├── README.md
└── incidents/
    └── kubeadm-node-ip-change-recovery.md
```
