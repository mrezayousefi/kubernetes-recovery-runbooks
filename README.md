# Kubernetes Recovery Runbooks

Practical, incident-driven troubleshooting and recovery documentation for Kubernetes clusters.

This repository focuses on **recovering existing clusters safely**, preserving state, validating each layer, and documenting the evidence behind recovery decisions.

## Runbooks

| Document | Purpose |
|---|---|
| [Kubeadm Node IP Change Recovery](incidents/kubeadm-node-ip-change-recovery.md) | Detailed recovery of a single-node kubeadm cluster after its node IP changed. Covers etcd, PKI, kubeconfigs, static Pods, kube-proxy, Calico/CNI, and final validation. |
| [Pre-Recovery Checklist](docs/pre-recovery-checklist.md) | A reusable checklist to collect evidence, create backups, plan changes, and validate recovery safely. |
| [Architecture and Recovery Flow](docs/architecture.md) | Control-plane/networking relationships and the high-level recovery sequence. |

## Incident environment

| Component | Version / value |
|---|---|
| Kubernetes | `v1.32.13` |
| Operating system | Debian GNU/Linux 13 |
| Container runtime | containerd `1.7.24` |
| Cluster type | Single-node kubeadm |
| CNI | Calico `v3.30.3` |
| Previous node IP | `192.168.1.88` |
| New node IP | `192.168.1.89` |
| Node name | `server` |

> **Safety:** The incident report records one specific environment. It is not a universal copy-and-paste procedure. Review every command and adapt it to the actual cluster. Preserve `/var/lib/etcd`; do not use `kubeadm reset`, delete Calico IP pools, or flush firewall rules as shortcuts.

## Repository structure

```text
kubernetes-recovery-runbooks/
├── README.md
├── incidents/
│   └── kubeadm-node-ip-change-recovery.md
└── docs/
    ├── architecture.md
    └── pre-recovery-checklist.md
```

## Core recovery principles

1. Collect evidence before changing the cluster.
2. Back up Kubernetes configuration, PKI, manifests, and etcd using a verified snapshot procedure.
3. Preserve the existing etcd member and data directory.
4. Validate certificates, SANs, etcd membership, manifests, and kubeconfig endpoints independently.
5. Check Kubernetes Service networking before changing CNI configuration.
6. Avoid restarting healthy critical components just to clear misleading status output.
7. Record the exact commands, expected results, and rollback considerations.

## Disclaimer

Examples contain private RFC1918 addresses from a lab incident. Replace them with your own values before reuse. Never publish kubeconfig files, private keys, tokens, certificates containing sensitive material, etcd snapshots, or unredacted logs.
