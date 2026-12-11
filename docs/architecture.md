# Architecture and Recovery Flow

## Incident topology

The incident involved one kubeadm control-plane node. The node address changed from `192.168.1.88` to `192.168.1.89`; the cluster identity and etcd data were intended to remain unchanged.

```mermaid
flowchart TB
    subgraph Node["server — Debian 13 — 192.168.1.89"]
        Kubelet["kubelet"]
        subgraph CP["kubeadm control plane (static Pods / hostNetwork)"]
            API["kube-apiserver :6443"]
            ETCD["etcd :2379 / :2380"]
            CM["kube-controller-manager"]
            SCH["kube-scheduler"]
        end
        KP["kube-proxy"]
        CAL["Calico CNI / calico-node"]
        DNS["CoreDNS"]
        CRI["containerd"]
    end
    Client["kubectl / admin.conf"] --> API
    API <--> ETCD
    CM --> API
    SCH --> API
    Kubelet --> CRI
    Kubelet --> API
    KP --> API
    CAL --> API
    DNS --> API
    KP -. "Service VIP routing" .-> DNS
```

> This is a conceptual view, not a complete packet-flow diagram. Exact traffic paths depend on kube-proxy mode, Calico configuration, host firewall rules, and cluster networking settings.

## Why one IP change can affect many layers

A node address can be referenced independently by:

- Host network configuration and node InternalIP.
- API Server advertise address and serving-certificate SANs.
- etcd client/peer listener URLs, peer certificate SANs, and member metadata.
- kubeconfig `clusters[].cluster.server` endpoints.
- Static Pod manifests and kubeadm annotations.
- CNI and Service-networking paths that depend on the API endpoint.

Updating only the host interface does not update those references automatically.

## Recovery dependency flow

```mermaid
flowchart TD
    A["Confirm new host IP, routes and hostname"] --> B["Back up configuration and etcd"]
    B --> C["Inventory old-IP references"]
    C --> D["Validate kubeadm recovery configuration"]
    D --> E["Generate replacement certificates in a separate directory"]
    E --> F["Verify SANs and certificate chains"]
    F --> G["Update existing etcd member peer URL and manifest"]
    G --> H["Validate etcd health"]
    H --> I["Update API Server manifest and kubeconfigs"]
    I --> J["Validate API Server readiness"]
    J --> K["Recreate only components proven to retain stale config"]
    K --> L["Validate kube-proxy and Kubernetes Service VIP"]
    L --> M["Validate Calico/CNI and workloads"]
    M --> N["Run final health checks and document outcome"]
```

## Evidence hierarchy

When status output appears inconsistent, correlate multiple independent signals:

1. **Configuration:** manifests, kubeconfigs, etcd member URLs.
2. **Runtime:** actual process arguments and container state.
3. **Network:** listening sockets, routes, Service endpoints, connectivity.
4. **Health:** API Server `/readyz`, etcd endpoint health, Node readiness, Pod readiness.

Do not make a disruptive change based on one stale or ambiguous status field.
