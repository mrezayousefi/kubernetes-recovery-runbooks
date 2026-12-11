# Kubernetes Recovery — Pre-Change Checklist

Use this checklist before changing control-plane configuration. It is intentionally conservative: if a critical item is unknown, stop and collect evidence first.

## 1. Scope and access

- [ ] Confirm cluster type, Kubernetes version, node role, and whether the cluster is single-node or HA.
- [ ] Confirm the intended new IP, subnet, gateway, interface, DNS, and hostname.
- [ ] Confirm out-of-band/console access in case SSH or the API becomes unavailable.
- [ ] Identify the maintenance window and expected impact.
- [ ] Confirm whether the IP is referenced by external load balancers, firewalls, DNS, monitoring, backup jobs, or other nodes.

## 2. Capture the current state

```bash
date -Is
hostname
ip -br address
ip route
ip route get <API_SERVER_OR_PEER_IP>
ss -lntp
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc,endpoints -A
kubectl -n kube-system get ds,deploy
crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps -a
```

- [ ] Save command output in a timestamped incident directory.
- [ ] Record current node InternalIP and API endpoint.
- [ ] Record etcd member list, member IDs, peer URLs, and endpoint health.
- [ ] Record CNI version, IP pools, IPAM state, and autodetection settings.
- [ ] Record kube-proxy mode and relevant Service/Pod CIDRs.

## 3. Backups

- [ ] Back up `/etc/kubernetes` with ownership and permissions preserved.
- [ ] Back up the static Pod manifests and relevant kubelet/container-runtime configuration.
- [ ] Create an etcd snapshot using the version-compatible etcd tooling and correct TLS credentials.
- [ ] Verify the snapshot file exists, has a plausible size, and passes the appropriate snapshot status/integrity check.
- [ ] Store backups outside the directory being modified and restrict permissions.
- [ ] Document a tested restore path. A filesystem tar archive of `/var/lib/etcd` is an additional safety copy, not a substitute for a verified etcd snapshot.

## 4. Change plan

- [ ] Inventory old-IP references; do not perform blind global replacement.
- [ ] Determine which certificates require the new IP in SANs.
- [ ] Preserve CA keys/certificates unless a separate CA rotation is explicitly planned.
- [ ] Generate replacement leaf certificates in a separate staging directory.
- [ ] Verify certificate SANs, validity, and chain before installing them.
- [ ] Record exact files to change and their backup paths.
- [ ] Plan the order of changes and a stop condition after each layer.
- [ ] Do not remove/recreate etcd members unless a documented quorum-aware procedure requires it.
- [ ] Do not run `kubeadm reset`, delete `/var/lib/etcd`, disable IP pools, or flush iptables/nftables as generic troubleshooting steps.

## 5. Validation gates

Proceed to the next stage only after the current one passes.

- [ ] Host IP, routes, and name resolution are correct.
- [ ] etcd member list is as expected and endpoint health is healthy.
- [ ] API Server certificate validates for the new endpoint and `/readyz` succeeds.
- [ ] All relevant kubeconfig endpoints point to the intended API address.
- [ ] Controller manager and scheduler are healthy.
- [ ] Kubernetes Service endpoint points to the correct API Server address.
- [ ] Service ClusterIP is reachable.
- [ ] CNI Pods and CNI operations are healthy.
- [ ] CoreDNS and representative workloads are healthy.
- [ ] No unexpected old-IP references remain in active configuration.

## 6. Closeout

- [ ] Capture final `kubectl get nodes -o wide` and `kubectl get pods -A -o wide`.
- [ ] Capture API Server and etcd health results.
- [ ] Record remaining warnings and explain why they are non-blocking, if applicable.
- [ ] Remove temporary files containing sensitive data securely.
- [ ] Review logs and documentation for secrets, tokens, private keys, and internal details before publishing.
- [ ] Update the incident timeline, root-cause analysis, and lessons learned.
