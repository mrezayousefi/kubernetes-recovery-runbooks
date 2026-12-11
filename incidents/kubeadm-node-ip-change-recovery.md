# Kubernetes Cluster Recovery After Node IP Change

## Incident report and recovery runbook

| Property | Value |
|---|---|
| Kubernetes | `v1.32.13` |
| Operating system | Debian GNU/Linux 13 |
| Container runtime | containerd `1.7.24` |
| Cluster type | Single-node kubeadm |
| CNI | Calico `v3.30.3` |
| Node name | `server` |
| Previous node IP | `192.168.1.88` |
| New node IP | `192.168.1.89` |

> **Scope and safety:** This is a record of a specific recovery, not a universal copy-and-paste procedure. The commands below must be reviewed against the actual cluster state. Do not run destructive commands blindly. Preserve `/var/lib/etcd`; do not use `kubeadm reset` as a shortcut.

---

## 1. Incident overview

The node IP address was changed because the previous address conflicted with another device on the local network.

After the address change, several Kubernetes components continued to reference the old IP. This caused control-plane and networking problems, including:

- etcd peer and listener configuration referencing the previous address.
- API Server certificate SANs and advertised address requiring review.
- kubeconfig files containing the previous API Server endpoint.
- kube-controller-manager and kube-scheduler continuing to use stale mounted configuration.
- kube-proxy not programming Kubernetes Service networking correctly.
- Calico CNI initialization failing when it attempted to reach the API Server through the Kubernetes Service IP.

The recovery goal was to restore the existing cluster while preserving its etcd data and Kubernetes resources.

## 2. Recovery principles

1. Back up `/etc/kubernetes` and etcd data before changes.
2. Preserve `/var/lib/etcd`.
3. Do not run `kubeadm reset` during this recovery.
4. Do not delete or disable Calico IP pools without evidence that they are the cause.
5. Do not flush iptables or nftables rules as a troubleshooting shortcut.
6. Avoid restarting etcd or the API Server unless required and planned.
7. Validate each layer independently: host networking, certificates, etcd, API Server, kubeconfigs, Service networking, and CNI.

## 3. Verify the node network

Inspect the interfaces and routes:

```bash
ip addr show
ip route
ip -4 addr show enp0s8
hostname
```

The expected host address in this incident was:

```text
192.168.1.89/24
```

The node name remained:

```text
server
```

## 4. Back up the existing cluster state

The following commands were used to create backups:

```bash
mkdir -p /root/k8s-backup
mkdir -p /root/k8s-backup/pki-before-ip-change

cp -a /etc/kubernetes /root/k8s-backup/kubernetes

tar -czpf /root/k8s-backup-etcd.tar.gz -C /var/lib etcd

cp -a /etc/kubernetes/pki \
  /root/k8s-backup/pki-before-ip-change

cp -a /etc/kubernetes/manifests/etcd.yaml \
  /root/k8s-backup/etcd.yaml.before-ip-change

cp -a /etc/kubernetes/manifests/kube-apiserver.yaml \
  /root/k8s-backup/kube-apiserver.yaml.before-ip-change
```

The etcd archive is a safety copy, not a substitute for a verified etcd snapshot. For future incidents, create and validate an etcd snapshot using the cluster's supported etcd tooling and document its restore procedure.

## 5. Find references to the previous IP

Search Kubernetes configuration files:

```bash
grep -R "192.168.1.88" \
  /etc/kubernetes \
  --exclude='*.key' \
  --exclude='*.crt'
```

Important files to inspect include:

```text
/etc/kubernetes/admin.conf
/etc/kubernetes/controller-manager.conf
/etc/kubernetes/scheduler.conf
/etc/kubernetes/super-admin.conf
/etc/kubernetes/kubelet.conf
/etc/kubernetes/manifests/etcd.yaml
/etc/kubernetes/manifests/kube-apiserver.yaml
```

Do not replace every occurrence automatically without reviewing the file and understanding what the address represents.

## 6. Prepare and validate kubeadm configuration

A recovery configuration was prepared for the new address. The certificate output directory was kept separate from the live PKI directory so the generated files could be inspected first.

Example configuration used in this incident:

```yaml
apiVersion: kubeadm.k8s.io/v1beta4
kind: ClusterConfiguration
kubernetesVersion: v1.32.13
certificatesDir: /root/k8s-cert-test

apiServer:
  certSANs:
    - 192.168.1.89

etcd:
  local:
    dataDir: /var/lib/etcd
    serverCertSANs:
      - 192.168.1.89
    peerCertSANs:
      - 192.168.1.89

---
apiVersion: kubeadm.k8s.io/v1beta4
kind: InitConfiguration

localAPIEndpoint:
  advertiseAddress: 192.168.1.89
  bindPort: 6443

nodeRegistration:
  name: server
```

Save as `/root/k8s-recovery.yaml`, then validate:

```bash
kubeadm config validate --config /root/k8s-recovery.yaml
```

Expected result:

```text
ok
```

**Note:** This is an incident-specific configuration excerpt. In a production recovery, preserve all relevant settings from the cluster's original kubeadm configuration, including networking, feature gates, image repository, and other custom options. Do not assume the short example is a complete replacement for the original configuration.

## 7. Generate and verify replacement certificates

The following certificate phases were used to generate files in the separate certificate directory:

```bash
kubeadm init phase certs apiserver \
  --config /root/k8s-recovery.yaml

kubeadm init phase certs etcd-server \
  --config /root/k8s-recovery.yaml

kubeadm init phase certs etcd-peer \
  --config /root/k8s-recovery.yaml
```

Inspect the SANs:

```bash
openssl x509 \
  -in /root/k8s-cert-test/apiserver.crt \
  -noout -text | grep -A2 "Subject Alternative Name"

openssl x509 \
  -in /root/k8s-cert-test/etcd/server.crt \
  -noout -text | grep -A2 "Subject Alternative Name"

openssl x509 \
  -in /root/k8s-cert-test/etcd/peer.crt \
  -noout -text | grep -A2 "Subject Alternative Name"
```

The new IP must be present in the relevant SAN entries. Verify certificate chains before installing replacement files:

```bash
openssl verify \
  -CAfile /etc/kubernetes/pki/ca.crt \
  /root/k8s-cert-test/apiserver.crt

openssl verify \
  -CAfile /etc/kubernetes/pki/etcd/ca.crt \
  /root/k8s-cert-test/etcd/server.crt

openssl verify \
  -CAfile /etc/kubernetes/pki/etcd/ca.crt \
  /root/k8s-cert-test/etcd/peer.crt
```

In this incident, after backing up the live files and verifying the generated certificates, the following pairs were installed:

```text
/etc/kubernetes/pki/apiserver.crt
/etc/kubernetes/pki/apiserver.key
/etc/kubernetes/pki/etcd/server.crt
/etc/kubernetes/pki/etcd/server.key
/etc/kubernetes/pki/etcd/peer.crt
/etc/kubernetes/pki/etcd/peer.key
```

Do not replace CA certificates as part of an IP-address change unless a separate, justified CA migration is intended.

## 8. Update the etcd static Pod configuration

Inspect `/etc/kubernetes/manifests/etcd.yaml` and ensure the relevant arguments use the new address:

```yaml
- --initial-advertise-peer-urls=https://192.168.1.89:2380
- --listen-client-urls=https://127.0.0.1:2379,https://192.168.1.89:2379
- --listen-peer-urls=https://192.168.1.89:2380
```

The static Pod retained:

```yaml
hostNetwork: true
```

The etcd data directory remained:

```text
/var/lib/etcd
```

### Inspect the existing etcd member

Find the etcd container:

```bash
crictl --runtime-endpoint \
  unix:///run/containerd/containerd.sock \
  ps --name etcd
```

Run `etcdctl member list` inside the existing etcd container, using the health-check client credentials:

```bash
crictl --runtime-endpoint \
  unix:///run/containerd/containerd.sock \
  exec <ETCD_CONTAINER_ID> \
  etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member list
```

In this incident, the existing member ID was:

```text
cf4065c779197da1
```

Its peer URL was updated to the new address:

```bash
crictl --runtime-endpoint \
  unix:///run/containerd/containerd.sock \
  exec <ETCD_CONTAINER_ID> \
  etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member update cf4065c779197da1 \
  --peer-urls=https://192.168.1.89:2380
```

Verify the member list after the update. Do not remove the existing member or initialize a new etcd cluster.

## 9. Update the API Server static Pod manifest

Inspect `/etc/kubernetes/manifests/kube-apiserver.yaml`.

The advertised address and kubeadm annotation were updated to:

```yaml
- --advertise-address=192.168.1.89
```

```yaml
kubeadm.kubernetes.io/kube-apiserver.advertise-address.endpoint: 192.168.1.89:6443
```

The manifest retained:

```yaml
hostNetwork: true
```

## 10. Update kubeconfig API endpoints

The following kubeconfig files were backed up and checked:

```text
/etc/kubernetes/admin.conf
/etc/kubernetes/controller-manager.conf
/etc/kubernetes/scheduler.conf
/etc/kubernetes/super-admin.conf
/etc/kubernetes/kubelet.conf
```

The API endpoint needed to be:

```yaml
server: https://192.168.1.89:6443
```

After backups and file-by-file review, the old address was replaced in the relevant kubeconfigs:

```bash
sed -i 's/192\.168\.1\.88/192.168.1.89/g' \
  /etc/kubernetes/admin.conf \
  /etc/kubernetes/controller-manager.conf \
  /etc/kubernetes/scheduler.conf \
  /etc/kubernetes/super-admin.conf \
  /etc/kubernetes/kubelet.conf
```

Verify:

```bash
grep -H "server:" /etc/kubernetes/*.conf
```

For root shell commands:

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```

Test the API Server directly:

```bash
curl -k --connect-timeout 5 \
  https://192.168.1.89:6443/readyz
```

Expected:

```text
ok
```

## 11. Recreate control-plane components that retained stale configuration

Updating a kubeconfig file on disk does not guarantee that an already-running process will immediately reload it. In this incident, kube-controller-manager and kube-scheduler continued using stale mounted configuration.

Their static Pod manifests were backed up and temporarily moved outside the watched manifest directory so kubelet would recreate the Pods after the files were restored.

### kube-controller-manager

```bash
cp -a \
  /etc/kubernetes/manifests/kube-controller-manager.yaml \
  /root/k8s-backup/kube-controller-manager.yaml.before-restart-20261211

mv /etc/kubernetes/manifests/kube-controller-manager.yaml \
  /root/k8s-backup/kube-controller-manager.yaml.temporary

sleep 45

mv /root/k8s-backup/kube-controller-manager.yaml.temporary \
  /etc/kubernetes/manifests/kube-controller-manager.yaml

sleep 60
```

### kube-scheduler

```bash
cp -a \
  /etc/kubernetes/manifests/kube-scheduler.yaml \
  /root/k8s-backup/kube-scheduler.yaml.before-restart-20261211

mv /etc/kubernetes/manifests/kube-scheduler.yaml \
  /root/k8s-backup/kube-scheduler.yaml.temporary

sleep 45

mv /root/k8s-backup/kube-scheduler.yaml.temporary \
  /etc/kubernetes/manifests/kube-scheduler.yaml

sleep 60
```

Verify the Pods:

```bash
kubectl -n kube-system get pods -o wide
```

**Caution:** This procedure causes temporary unavailability of the affected control-plane component. Use it only after checking the cluster state and backing up the manifest. Do not apply it casually to etcd or the API Server.

## 12. Recover kube-proxy and Service networking

After the controller-manager and scheduler were recreated, kube-proxy became operational.

Check the DaemonSet:

```bash
kubectl -n kube-system get daemonset kube-proxy
```

Check its Pod:

```bash
kubectl -n kube-system get pods -o wide | grep kube-proxy
```

Check the Kubernetes Service and endpoint:

```bash
kubectl get svc kubernetes -o wide
kubectl get endpoints kubernetes -o wide
```

The endpoint was expected to be:

```text
192.168.1.89:6443
```

Test the Service ClusterIP:

```bash
curl -k --connect-timeout 5 \
  https://10.96.0.1:443/readyz
```

Expected:

```text
ok
```

Initially, this request timed out. After kube-proxy recovered, the request succeeded. Do not manually flush iptables or nftables rules as a shortcut.

## 13. Investigate Calico CNI initialization

During the incident, the Calico `install-cni` init container logged an error similar to:

```text
Unable to create token for CNI kubeconfig

Post "https://10.96.0.1:443/api/v1/namespaces/kube-system/serviceaccounts/calico-cni-plugin/token":

dial tcp 10.96.0.1:443: i/o timeout
```

This occurred while the Kubernetes Service ClusterIP was unavailable. Once kube-proxy recovered and the Service IP became reachable, Calico Pods returned to `Running` and `Ready`.

Useful checks:

```bash
kubectl -n kube-system get pods -o wide

kubectl -n kube-system get daemonset calico-node

kubectl -n kube-system logs \
  -l k8s-app=calico-node \
  --all-containers=true \
  --tail=80

kubectl get ippools.crd.projectcalico.org -o wide
```

The existing Calico IP pool configuration was preserved. No IP pool was disabled or deleted during this recovery.

The Calico DaemonSet used IP autodetection, and the host interface was `enp0s8`. Do not change autodetection or IP pool configuration unless current logs and observed node addresses demonstrate that it is necessary.

## 14. Make the pause image available

The expected pause image was not available locally. It was pulled from an accessible registry mirror and tagged with the image name expected by Kubernetes:

```bash
crictl pull mirror-k8s.pkg.shecan.ir/pause:3.10

ctr -n k8s.io images tag \
  mirror-k8s.pkg.shecan.ir/pause:3.10 \
  registry.k8s.io/pause:3.10
```

Verify:

```bash
crictl images | grep pause
```

This step is environment-specific. Use an approved, trusted registry mirror and verify image provenance and digest according to your organization's policy.

## 15. Final validation

Set the admin kubeconfig:

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```

### Node status

```bash
kubectl get nodes -o wide
```

Expected node address:

```text
192.168.1.89
```

Expected status:

```text
Ready
```

### System Pods

```bash
kubectl get pods -A
```

All nine system Pods were `1/1 Running` at the end of the incident:

- calico-kube-controllers
- calico-node
- two CoreDNS Pods
- etcd
- kube-apiserver
- kube-controller-manager
- kube-proxy
- kube-scheduler

### API Server health

```bash
curl -k https://192.168.1.89:6443/readyz
```

Expected:

```text
ok
```

### etcd health

```bash
ETCD_CONTAINER_ID=$(
  crictl --runtime-endpoint unix:///run/containerd/containerd.sock \
  ps -q --name etcd
)

crictl --runtime-endpoint unix:///run/containerd/containerd.sock \
  exec "$ETCD_CONTAINER_ID" \
  etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  endpoint health
```

Expected output includes:

```text
https://127.0.0.1:2379 is healthy
```

### Kubernetes Service networking

```bash
curl -k --connect-timeout 5 \
  https://10.96.0.1:443/readyz
```

Expected:

```text
ok
```

### Kubernetes API endpoint

```bash
kubectl get endpoints kubernetes -o wide
```

Expected:

```text
192.168.1.89:6443
```

## 16. Understanding the stale `POD_IP` display

During final checks, the following status was observed:

```text
NAME                    HOST_IP        POD_IP
etcd-server             192.168.1.89   192.168.1.88
kube-apiserver-server   192.168.1.89   192.168.1.88
```

Further inspection showed that both static Pods used `hostNetwork: true`, and their CRI sandboxes used the node network namespace. The CRI sandbox network IP field was empty. The actual etcd listeners used `192.168.1.89`, and the API Server health check succeeded.

Therefore, the old `POD_IP` field was not evidence that either process was listening on the old address. The host IP, manifest arguments, listening sockets, and health checks were the relevant evidence.

Do not restart etcd or the API Server just to change a displayed status field when the services are healthy. Investigate kubelet and runtime status reporting before making changes.

## 17. Final outcome

| Component | Final result |
|---|---|
| Node | `Ready` |
| Node Internal IP | `192.168.1.89` |
| API Server | Health check passed |
| etcd | Endpoint health passed |
| kube-controller-manager | `Running` |
| kube-scheduler | `Running` |
| kube-proxy | `Running` |
| Calico Node | `Running` |
| Calico Controller | `Running` |
| CoreDNS | Both Pods `Running` |
| Kubernetes Service ClusterIP | Reachable |
| Kubernetes API endpoint | `192.168.1.89:6443` |

The existing single-node kubeadm cluster was recovered without intentionally recreating the cluster or deleting its etcd database.

## 18. Lessons learned

1. Back up etcd and Kubernetes configuration before control-plane changes.
2. Changing the host IP alone is not sufficient; inspect certificates, SANs, etcd member URLs, manifests, and kubeconfigs.
3. Updating a mounted configuration file does not necessarily reload it in an already-running process.
4. A broken Service ClusterIP can cause downstream CNI failures. Check kube-proxy and Service networking before changing Calico.
5. Preserve existing Calico IP pools unless there is evidence that they are incorrect.
6. Validate actual listening sockets and health endpoints instead of relying only on Pod status output.
7. Treat `kubeadm reset` and deleting `/var/lib/etcd` as destructive operations, not routine troubleshooting steps.
8. Keep a record of the exact changes and validate every recovery layer independently.

## 19. Quick troubleshooting reference

```bash
# Node status
kubectl get nodes -o wide

# All Pods
kubectl get pods -A -o wide

# Kubernetes Service and endpoint
kubectl get svc kubernetes -o wide
kubectl get endpoints kubernetes -o wide

# Search for old IP references
grep -R "192.168.1.88" /etc/kubernetes

# Listening control-plane ports
ss -lntp | grep -E ':2379|:2380|:6443'

# Container status
crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps -a

# kubelet logs
journalctl -u kubelet -n 100 --no-pager

# API Server health
curl -k https://192.168.1.89:6443/readyz

# Kubernetes Service health
curl -k --connect-timeout 5 https://10.96.0.1:443/readyz
```

---

## Conclusion

This incident demonstrated how a seemingly simple node IP change can affect multiple Kubernetes control-plane and networking components.

A successful recovery requires understanding the relationship between kubeadm, etcd, certificates, static Pods, kubeconfigs, kube-proxy, and the CNI plugin.

**The key principle: recover the existing cluster and preserve its state before considering destructive operations.**


## 20. Root-cause analysis

### Trigger

The node's host IP changed from `192.168.1.88` to `192.168.1.89` after an address conflict on the local network.

### Contributing conditions observed

The IP change left several independent Kubernetes references requiring reconciliation:

- etcd listener/peer configuration and the existing member's peer URL.
- API Server advertise address and certificate SANs.
- kubeconfig API endpoints.
- Controller Manager and Scheduler processes that continued using stale mounted configuration.
- kube-proxy Service routing, which affected access to the Kubernetes Service ClusterIP.
- Calico CNI initialization, which could not request its token while the Service IP was unreachable.

### Failure chain

The observed Calico token-request timeout to `10.96.0.1:443` was downstream of the Service networking failure. Once kube-proxy recovered and the Service ClusterIP became reachable, Calico initialization recovered without changing the existing IP pools.

This is an evidence-based incident analysis, not a claim that one isolated component caused every symptom. The incident demonstrated a dependency chain across host networking, control-plane configuration, Service routing, and CNI initialization.

### Resolution strategy

The existing cluster was retained. The recovery updated the required address references, regenerated and verified relevant leaf certificates, preserved the etcd data/member, refreshed components that retained stale configuration, and validated each network/control-plane layer before proceeding.

## 21. Recovery decision points

| Observation | What to inspect next | Avoid |
|---|---|---|
| API endpoint unavailable | Host route, API listener, API certificate SAN, manifest advertise address, kubeconfig endpoint | Resetting the cluster |
| etcd unhealthy | etcd logs, listener URLs, peer URLs, member list, certificate validity, data-dir mount | Deleting `/var/lib/etcd` or creating a new member blindly |
| API works directly but Service IP fails | `kubernetes` Service endpoints, kube-proxy Pods/logs/rules, host firewall | Flushing all iptables/nftables rules |
| Calico CNI token request times out at Service IP | First verify Service ClusterIP reachability and kube-proxy | Disabling/deleting Calico IP pools without evidence |
| Config file is correct but process behaves as before | Process arguments, mounted files, Pod/container recreation status | Assuming every process reloads files automatically |
| `POD_IP` looks stale for a hostNetwork static Pod | `hostNetwork`, HostIP, sandbox details, actual listening sockets, health checks | Restarting healthy etcd/API solely to change a displayed field |

## 22. Operational improvements after recovery

The following are preventive recommendations, not changes performed during this incident:

1. Reserve the control-plane node IP through DHCP reservation or static network configuration and document the dependency.
2. Keep a copy of the original kubeadm configuration and the exact Kubernetes/container-runtime/CNI versions.
3. Automate periodic etcd snapshots, verify snapshot integrity, and test restoration in a non-production environment.
4. Monitor etcd endpoint health, API Server readiness, Node readiness, kube-proxy, and CNI health.
5. Keep a documented inventory of API endpoints, certificate SANs, etcd peer URLs, Service CIDR, Pod CIDR, and node addresses.
6. Test recovery procedures against the same Kubernetes and etcd minor versions in a lab before production use.
7. Maintain console access and a rollback plan for network changes.

## 23. Publication and security review

This repository is intended as a sanitized technical case study. Before making it public or sharing updates, review all files and command output for:

- kubeconfig contents, bearer tokens, passwords, private keys, and certificate/key material.
- etcd snapshots or database files.
- Internal DNS names, public IPs, customer names, project names, and infrastructure topology that should not be disclosed.
- Logs containing request payloads, usernames, email addresses, or other personal/customer data.

The RFC1918 addresses in this report are private network addresses, but they still reveal lab topology. Replace them with placeholders if that detail is not intended to be public.
