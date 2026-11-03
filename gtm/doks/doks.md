# Migration Guide: Rail-Optimized GPU Fabric with DOKS

## Table of Contents

- [Overview](#overview)
- [Impact and Required Actions](#impact-and-required-actions)
- [Deployment of DOKS Worker Nodes](#deployment-of-doks-worker-nodes)
  - [SU-Aware Deployment](#su-aware-deployment)
  - [SU-Agnostic Deployment](#su-agnostic-deployment)
- [DOKS Worker Node Validation](#doks-worker-node-validation)
- [GPU Fabric Test](#gpu-fabric-test)
- [Workload Test](#workload-test)
  - [Deploy the Test Workload](#deploy-the-test-workload)
  - [Host-Side NIC Handover Verification](#host-side-nic-handover-verification)
  - [In-Pod Test](#in-pod-test)
  - [Host-Side Restoration Verification After Workload Deletion](#host-side-restoration-verification-after-workload-deletion)
  - [MPI Operator AllReduce Test](#mpi-operator-allreduce-test)
  - [Manifests](#manifests)
- [Documentation and Resources](#documentation-and-resources)

## Overview

The rail-only GPU fabric in the MKC1 region will be upgraded to a rail-optimized architecture: the isolated Layer 2 networks are replaced by a Layer 3 routed fabric, organized into two independent network planes, each comprising eight fabric interfaces per B300x8 server:

- **Plane 0**: even-numbered interfaces (`fabric0`, `fabric2`, `fabric4`, `fabric6`, `fabric8`, `fabric10`, `fabric12`, `fabric14`)
- **Plane 1**: odd-numbered interfaces (`fabric1`, `fabric3`, `fabric5`, `fabric7`, `fabric9`, `fabric11`, `fabric13`, `fabric15`)

After the fabric upgrade and the required application configuration changes, distributed AI workloads — model training, inference, and other GPU-intensive applications — running on B300x8 servers across multiple SUs will be able to use RDMA for cross-SU and cross-rail communication within each network plane. **RDMA communication between the two planes is not supported.**

## Impact and Required Actions

[↑ Back to Table of Contents](#table-of-contents)

**Upgrade impact on existing workloads:**

- Multi-node applications running on existing servers **will lose RDMA connectivity** during the upgrade.
- Single-node workloads **remain unaffected**.

**Required actions before the upgrade:**

- Plan workload scheduling and operations around the expected maintenance window.
- Understand the target network architecture.
- Identify the application and communication-library settings that may need to change to support the upgraded GPU fabric.

**Required actions after the upgrade:**

- Redeploy DOKS worker nodes: existing nodes retain their old RDMA network configurations and are incompatible with the new architecture.
- Update multi-node application configurations as needed to take advantage of the upgraded GPU fabric.

## Deployment of DOKS Worker Nodes

[↑ Back to Table of Contents](#table-of-contents)

Newly provisioned DOKS worker nodes created after the network upgrade are automatically configured to support the target network architecture. No additional DOKS version upgrades or networking configuration are required on the customer side.

To replace existing worker nodes, use one of the following approaches:

- Recreate the DOKS cluster after deleting the existing cluster to release the servers.
- Scale an existing cluster's node pool from N → 0 → N.

### SU-Aware Deployment

[↑ Back to Table of Contents](#table-of-contents)

SU-aware deployment is no longer strictly required with the rail-optimized architecture, as the GPU servers across different SUs can share a unified RDMA backend after the upgrade. However, for large clusters spanning multiple SUs, SU-aware deployment can still be beneficial when applications have visibility into the underlying infrastructure, since routine maintenance activities — such as firmware and hardware upgrades — are typically performed on an SU basis.

**SU-aware DOKS deployment is currently supported only through the API.**

The following example demonstrates an SU-aware deployment: the `gpu_network_uuid` parameter restricts server selection to a specific SU for DOKS worker node provisioning. Replace the example parameters with your own values before running the commands below (if your contracted servers span multiple SUs, you would receive the corresponding `gpu_network_uuid` values).

```bash
# Show VPCs
doctl vpcs list | grep mkc1

# Create a cluster with a CPU node pool
doctl kubernetes cluster create rs-rail-optimized-doks-demo \
  --region mkc1 \
  --version 1.36.0-do.2 \
  --node-pool "name=rs-cpu-pool;size=s-8vcpu-16gb-480gb-intel;count=1" \
  --tag "rs-test"

# Show the provisioned DOKS
doctl kubernetes cluster list | grep demo
dcda14f6-3751-4707-8cc3-91da4efb8a4d    rs-rail-optimized-doks-demo           mkc1      1.36.0-do.2    false           running    rs-cpu-pool

# Add a GPU node pool bound to a specific SU via the API and the provided GPU Network ID
DIGITALOCEAN_ACCESS_TOKEN=**********

curl -fsS -X POST "https://api.digitalocean.com/v2/kubernetes/clusters/dcda14f6-3751-4707-8cc3-91da4efb8a4d/node_pools" \
  -H "Authorization: Bearer ${DIGITALOCEAN_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @- <<JSON
{
  "name": "rs-su6-b300x8-pool",
  "size": "gpu-b300x8-2304gb-lc-fabric-contracted",
  "count": 2,
  "gpu_network_uuid": "11f17ee5-b409-9047-b5e3-4eb79cae99cd"
}
JSON

# Show the provisioned DOKS
doctl kubernetes cluster list | grep demo
dcda14f6-3751-4707-8cc3-91da4efb8a4d    rs-rail-optimized-doks-demo           mkc1      1.36.0-do.2    false           running    rs-cpu-pool rs-su6-b300x8-pool
```

### SU-Agnostic Deployment

[↑ Back to Table of Contents](#table-of-contents)

If all your contracted servers belong to a single SU, an SU-agnostic deployment is sufficient; you can provision the DOKS cluster using the DigitalOcean UI, DOCTL CLI, or the API.

The following example creates a DOKS cluster with two GPU worker nodes on any available B300x8 servers across all SUs in your team account:

```bash
# Provision a SU-agnostic DOKS using the CLI
doctl kubernetes cluster create rs-rail-optimized-doks-demo \
  --region mkc1 \
  --version 1.36.0-do.2 \
  --node-pool "name=rs-cpu-pool;size=s-8vcpu-16gb-480gb-intel;count=1" \
  --node-pool "name=rs-b300x8-pool;size=gpu-b300x8-2304gb-lc-fabric-contracted;count=2" \
  --tag "rs-test"

# Show the provisioned DOKS
doctl kubernetes cluster list | grep demo
24adaf1c-b91e-4664-bb4b-6d8e64389141    rs-rail-optimized-doks-demo           mkc1      1.36.0-do.2    false           running    rs-cpu-pool rs-b300x8-pool

# Download the kubeconfig file
doctl kubernetes cluster kubeconfig save rs-rail-optimized-doks-demo

# Show the nodes
kubectl get nodes -o wide
NAME                    STATUS   ROLES    AGE    VERSION   INTERNAL-IP   EXTERNAL-IP       OS-IMAGE                      KERNEL-VERSION             CONTAINER-RUNTIME
rs-b300x8-pool-3gvac0   Ready    <none>   2m6s   v1.36.0   10.132.0.25   165.245.194.138   Debian GNU/Linux 13 (trixie)  6.12.94+deb13-amd64 (amd64)  containerd://2.2.3
rs-b300x8-pool-3gvwb1   Ready    <none>   7m1s   v1.36.0   10.132.0.7    201.79.46.95      Debian GNU/Linux 13 (trixie)  6.12.94+deb13-amd64 (amd64)  containerd://2.2.3
rs-cpu-pool-3gvwb0      Ready    <none>   21m    v1.36.0   10.132.0.8    165.245.195.247   Debian GNU/Linux 13 (trixie)  6.12.94+deb13-amd64 (amd64)  containerd://2.2.3
```

## DOKS Worker Node Validation

[↑ Back to Table of Contents](#table-of-contents)

**To access DOKS worker nodes via SSH, allow SSH traffic through the Cloud Firewall using tags to match the DOKS worker nodes, and deploy a DaemonSet to install the public key on each worker node.** Alternatively, you can launch pods to perform similar tests (see the *Workload Test* section below).

After provisioning a DOKS worker node on the rail-optimized GPU fabric, verify from within the node that the RDMA NICs and their routing were configured correctly. The validation consists of six checks:

1. The fabric metadata is reachable and lists every RDMA NIC.
2. Every fabric interface is UP with its ULA address assigned, and every VRF device exists.
3. Every VRF routing table contains the connected route and the summary route.
4. Every RDMA device is active and bound to the expected netdev.
5. Every RDMA device exposes the expected GIDs.
6. The fabric data path is reachable via a VRF ping (see the *GPU Fabric Test* section below).

First, confirm that the metadata service endpoint is reachable from within the node. On a successful deployment, it returns the fabric metadata: one IPv6 ULA address per RDMA NIC (16 NICs on a B300x8 node), each with a /64 prefix, together with the summary route (`fd02::/24`).

```bash
root@rs-b300x8-pool-3gvwb1:~# curl http://169.254.169.254/v1/gpu-fabric-nics
{
  "count": 16,
  "nics": [
    { "guid": "cf:d75e", "address": "fd02:0:400:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d75f", "address": "fd02:1:400:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d77e", "address": "fd02:0:500:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d77f", "address": "fd02:1:500:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d78e", "address": "fd02:0:600:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d78f", "address": "fd02:1:600:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d76e", "address": "fd02:0:700:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d76f", "address": "fd02:1:700:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d7ce", "address": "fd02:0:300:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d7cf", "address": "fd02:1:300:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d7ae", "address": "fd02:0:200:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d7af", "address": "fd02:1:200:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d79e", "address": "fd02:0:100:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d79f", "address": "fd02:1:100:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d7be", "address": "fd02:0:0:527::1", "prefix": "/64", "family": "IPv6" },
    { "guid": "cf:d7bf", "address": "fd02:1:0:527::1", "prefix": "/64", "family": "IPv6" }
  ],
  "summary_route": "fd02::/24"
}
```

Next, verify the interface and VRF configuration. On DOKS worker nodes, the fabric configuration is applied automatically at provisioning time and is stored in `/etc/netplan/55-gpu-fabric.yaml`:

```bash
root@rs-b300x8-pool-3gvwb1:~# ls -la /etc/netplan/
total 20
-rw-------   1 root root  591 Oct 28 18:25 50-cloud-init.yaml
-rw-------   1 root root 5919 Oct 28 18:25 55-gpu-fabric.yaml
```

Then check the interfaces: in the output, `eth0` is the public interface for Internet access and `eth1` is the VPC interface; neither is part of the GPU fabric. The 16 fabric NICs are named `fabric0` through `fabric15`. The fabric interfaces are organized into two independent network planes: Plane 0 uses the even-numbered fabric interfaces (`fabric0`, `fabric2`, `fabric4`, `fabric6`, `fabric8`, `fabric10`, `fabric12`, `fabric14`) and Plane 1 uses the odd-numbered fabric interfaces (`fabric1`, `fabric3`, `fabric5`, `fabric7`, `fabric9`, `fabric11`, `fabric13`, `fabric15`).

Each GPU has one fabric NIC per plane with PCI affinity: GPU *i* (for *i* = 0–7) is attached to `fabric(2i)` on Plane 0 and `fabric(2i+1)` on Plane 1. For example, GPU 0 uses `fabric0`/`fabric1` and GPU 7 uses `fabric14`/`fabric15`.

In both planes, every fabric interface must be UP and carry two IPv6 addresses: the ULA address reported by the metadata service, and an automatically configured link-local address, which can be ignored. The second hextet of the ULA address identifies the plane: `0` for Plane 0, `1` for Plane 1. A corresponding VRF device (`vrf-fabric0` through `vrf-fabric15`) must exist and be UP:

```bash
root@rs-b300x8-pool-3gvwb1:~# ip -br a
eth0             UP             201.79.46.95/20 fe80::70b8:40ff:fe56:bbc/64
eth1             UP             10.132.0.7/20 fe80::f8ce:1aff:fe78:ce74/64
fabric0          UP             fd02:0:400:527::1/64 fe80::ac3a:e2ff:fecf:d75e/64
fabric1          UP             fd02:1:400:527::1/64 fe80::ac3a:e2ff:fecf:d75f/64
fabric2          UP             fd02:0:500:527::1/64 fe80::ac3a:e2ff:fecf:d77e/64
fabric3          UP             fd02:1:500:527::1/64 fe80::ac3a:e2ff:fecf:d77f/64
fabric4          UP             fd02:0:600:527::1/64 fe80::ac3a:e2ff:fecf:d78e/64
fabric5          UP             fd02:1:600:527::1/64 fe80::ac3a:e2ff:fecf:d78f/64
fabric6          UP             fd02:0:700:527::1/64 fe80::ac3a:e2ff:fecf:d76e/64
fabric7          UP             fd02:1:700:527::1/64 fe80::ac3a:e2ff:fecf:d76f/64
fabric8          UP             fd02:0:300:527::1/64 fe80::ac3a:e2ff:fecf:d7ce/64
fabric9          UP             fd02:1:300:527::1/64 fe80::ac3a:e2ff:fecf:d7cf/64
fabric10         UP             fd02:0:200:527::1/64 fe80::ac3a:e2ff:fecf:d7ae/64
fabric11         UP             fd02:1:200:527::1/64 fe80::ac3a:e2ff:fecf:d7af/64
fabric12         UP             fd02:0:100:527::1/64 fe80::ac3a:e2ff:fecf:d79e/64
fabric13         UP             fd02:1:100:527::1/64 fe80::ac3a:e2ff:fecf:d79f/64
fabric14         UP             fd02:0:0:527::1/64 fe80::ac3a:e2ff:fecf:d7be/64
fabric15         UP             fd02:1:0:527::1/64 fe80::ac3a:e2ff:fecf:d7bf/64
......
vrf-fabric0      UP
vrf-fabric1      UP
vrf-fabric2      UP
vrf-fabric3      UP
vrf-fabric4      UP
vrf-fabric5      UP
vrf-fabric6      UP
vrf-fabric7      UP
vrf-fabric8      UP
vrf-fabric9      UP
vrf-fabric10     UP
vrf-fabric11     UP
vrf-fabric12     UP
vrf-fabric13     UP
vrf-fabric14     UP
vrf-fabric15     UP
```

Then, confirm that the routing table of each VRF contains the directly connected `/64` route for its fabric interface and the summary route pointing to the leaf-side next hop (the `::2` address), marked `onlink`:

```bash
root@rs-b300x8-pool-3gvwb1:~# ip -6 route show vrf vrf-fabric0
fd02:0:400:527::/64 dev fabric0 proto kernel metric 256 pref medium
fd02::/24 via fd02:0:400:527::2 dev fabric0 proto static metric 1024 onlink pref medium
fe80::/64 dev fabric0 proto kernel metric 256 pref medium
multicast ff00::/8 dev fabric0 proto kernel metric 256 pref medium
```

Then, verify that every fabric RDMA device is active. Each `mlx5` device must report `state ACTIVE` and `physical_state LINK_UP`, and be bound to the expected netdev:

```bash
root@rs-b300x8-pool-3gvwb1:~# rdma link
link mlx5_0/1 state ACTIVE physical_state LINK_UP netdev fabric0
link mlx5_1/1 state ACTIVE physical_state LINK_UP netdev fabric1
link mlx5_2/1 state ACTIVE physical_state LINK_UP netdev fabric2
link mlx5_3/1 state ACTIVE physical_state LINK_UP netdev fabric3
link mlx5_4/1 state ACTIVE physical_state LINK_UP netdev fabric4
link mlx5_5/1 state ACTIVE physical_state LINK_UP netdev fabric5
link mlx5_6/1 state ACTIVE physical_state LINK_UP netdev fabric6
link mlx5_7/1 state ACTIVE physical_state LINK_UP netdev fabric7
link mlx5_8/1 state ACTIVE physical_state LINK_UP netdev fabric8
link mlx5_9/1 state ACTIVE physical_state LINK_UP netdev fabric9
link mlx5_10/1 state ACTIVE physical_state LINK_UP netdev fabric10
link mlx5_11/1 state ACTIVE physical_state LINK_UP netdev fabric11
link mlx5_12/1 state ACTIVE physical_state LINK_UP netdev fabric12
link mlx5_13/1 state ACTIVE physical_state LINK_UP netdev fabric13
link mlx5_14/1 state ACTIVE physical_state LINK_UP netdev fabric14
link mlx5_15/1 state ACTIVE physical_state LINK_UP netdev fabric15
```

Finally, inspect the GID table of each RDMA device. Every fabric NIC must expose both its link-local GID and its ULA GID, each in RoCE v1 and v2 form, and all GIDs must be bound to the correct netdev:

```bash
root@rs-b300x8-pool-3gvwb1:~# show_gids

DEV	PORT	INDEX	GID					IPv4  		VER	DEV
---	----	-----	---					------------  	---	---
mlx5_0	1	0	fe80:0000:0000:0000:ac3a:e2ff:fecf:d75e			v1	fabric0
mlx5_0	1	1	fe80:0000:0000:0000:ac3a:e2ff:fecf:d75e			v2	fabric0
mlx5_0	1	2	fd02:0000:0400:0527:0000:0000:0000:0001			v1	fabric0
mlx5_0	1	3	fd02:0000:0400:0527:0000:0000:0000:0001			v2	fabric0
......
mlx5_15	1	0	fe80:0000:0000:0000:ac3a:e2ff:fecf:d7bf			v1	fabric15
mlx5_15	1	1	fe80:0000:0000:0000:ac3a:e2ff:fecf:d7bf			v2	fabric15
mlx5_15	1	2	fd02:0001:0000:0527:0000:0000:0000:0001			v1	fabric15
mlx5_15	1	3	fd02:0001:0000:0527:0000:0000:0000:0001			v2	fabric15
```

## GPU Fabric Test

[↑ Back to Table of Contents](#table-of-contents)

This section performs the final check from the validation list above: end-to-end reachability of the fabric data path. The examples use the two demo worker nodes, whose interface IP addresses are listed below (IPv6 link-local addresses, `fe80::/64`, are omitted):

| Interface | Plane | rs-b300x8-pool-3gvwb1 | rs-b300x8-pool-3gvac0 |
| --------- | ----- | --------------------- | --------------------- |
| eth0 | — | 201.79.46.95/20 | 165.245.194.138/21 |
| eth1 | — | 10.132.0.7/20 | 10.132.0.25/20 |
| fabric0 | 0 | fd02:0:400:527::1/64 | fd02:0:400:52e::1/64 |
| fabric1 | 1 | fd02:1:400:527::1/64 | fd02:1:400:52e::1/64 |
| fabric2 | 0 | fd02:0:500:527::1/64 | fd02:0:500:52e::1/64 |
| fabric3 | 1 | fd02:1:500:527::1/64 | fd02:1:500:52e::1/64 |
| fabric4 | 0 | fd02:0:600:527::1/64 | fd02:0:600:52e::1/64 |
| fabric5 | 1 | fd02:1:600:527::1/64 | fd02:1:600:52e::1/64 |
| fabric6 | 0 | fd02:0:700:527::1/64 | fd02:0:700:52e::1/64 |
| fabric7 | 1 | fd02:1:700:527::1/64 | fd02:1:700:52e::1/64 |
| fabric8 | 0 | fd02:0:300:527::1/64 | fd02:0:300:52e::1/64 |
| fabric9 | 1 | fd02:1:300:527::1/64 | fd02:1:300:52e::1/64 |
| fabric10 | 0 | fd02:0:200:527::1/64 | fd02:0:200:52e::1/64 |
| fabric11 | 1 | fd02:1:200:527::1/64 | fd02:1:200:52e::1/64 |
| fabric12 | 0 | fd02:0:100:527::1/64 | fd02:0:100:52e::1/64 |
| fabric13 | 1 | fd02:1:100:527::1/64 | fd02:1:100:52e::1/64 |
| fabric14 | 0 | fd02:0:0:527::1/64 | fd02:0:0:52e::1/64 |
| fabric15 | 1 | fd02:1:0:527::1/64 | fd02:1:0:52e::1/64 |

**First**, verify that every RDMA NIC can reach its gateway — the leaf switch, i.e. the `::2` address on the same /64. Run the ping from inside the corresponding VRF, once for each of the 16 fabric interfaces (`fabric0` through `fabric15`); all 16 pings should be successful.

```bash
# Gateway connectivity: leaf-side next hop of fabric0 (Plane 0)
root@rs-b300x8-pool-3gvwb1:~# ip vrf exec vrf-fabric0 ping -c3 fd02:0:400:527::2

# Gateway connectivity: leaf-side next hop of fabric15 (Plane 1)
root@rs-b300x8-pool-3gvwb1:~# ip vrf exec vrf-fabric15 ping -c3 fd02:1:0:527::2
```

**Second**, verify connectivity across rails, nodes, and SUs within each plane. From each fabric NIC of this node, ping the ULA addresses (`::1`) of the 8 fabric NICs on the peer node in the same plane — 8 × 8 pings per plane. All in-plane pings should be successful.

```bash
# Cross-SU/node/rail connectivity: from 3gvwb1's fabric0 (Plane 0) to 3gvac0's fabric14 (Plane 0)
root@rs-b300x8-pool-3gvwb1:~# ip vrf exec vrf-fabric0 ping -c3 fd02:0:0:52e::1
```

Note that the two planes are independent networks: a ping from a Plane 0 VRF to a Plane 1 address (for example `ip vrf exec vrf-fabric0 ping -c2 -W2 fd02:1:0:52e::1`) is expected to fail.

If all checks pass, the worker node is ready for cross-SU and cross-rail RDMA communication within each network plane.

## Workload Test

[↑ Back to Table of Contents](#table-of-contents)

This section verifies the same data path from inside a workload: after the 16 fabric NICs are moved from the host netns into pods — one pod per GPU worker node — the RDMA reachability checks are repeated from within the pods.

### Deploy the Test Workload

[↑ Back to Table of Contents](#table-of-contents)

To give the workload access to the fabric, the 16 fabric NICs are moved into the pods by the `ip-preserving-host-device` CNI plugin, which preserves their IPv6 ULA addresses and VRF configuration. The deployment proceeds in the steps shown below.

```bash
# 1. Multus - attaches the additional NICs defined by the NADs
kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset-thick.yml

# 2. The ip-preserving-host-device CNI plugin: moves the RDMA NICs into pods while preserving their IPv6 ULA addresses and routes
kubectl apply -f daemonset.yaml

# 3. NADs (expect 16)
kubectl apply -f network-attachments.yaml

# 4. Create the test workload
kubectl apply -f test-workload.yaml

kubectl get pods -o wide
NAME                    READY   STATUS    RESTARTS   AGE     IP             NODE                    NOMINATED NODE   READINESS GATES
8-gpu-16-fabric-pod-0   1/1     Running   0          5m29s   10.133.0.140   rs-b300x8-pool-3gvwb1   <none>           <none>
8-gpu-16-fabric-pod-1   1/1     Running   0          2m55s   10.133.1.120   rs-b300x8-pool-3gvac0   <none>           <none>
```

### Host-Side NIC Handover Verification

[↑ Back to Table of Contents](#table-of-contents)

Once the pods are running with all 16 NADs attached, verify on each DOKS worker node that the 16 fabric NICs — together with their IPv6 addresses, VRF membership, and VRF routes — have moved from the host netns into the pod netns: the `fabric0` through `fabric15` interfaces no longer appear in the host's `ip -br a` output, and they now appear in the pod netns with their ULA addresses and VRF configuration intact.

### In-Pod Test

[↑ Back to Table of Contents](#table-of-contents)

From within the pod, repeat the checks from the *DOKS Worker Node Validation* and *GPU Fabric Test* sections — the interface and VRF state, the RDMA link state, and the pings to the leaf next hop and to the peer node — and expect the same results as on the host.

```bash
kubectl exec -it 8-gpu-16-fabric-pod-0 -- /bin/bash
root@8-gpu-16-fabric-pod-0:/workspace# ip -br a
root@8-gpu-16-fabric-pod-0:/workspace# rdma link

# Gateway connectivity: leaf-side next hop of fabric0 (Plane 0)
root@8-gpu-16-fabric-pod-0:/workspace# ping -6 -I fabric0 -c3 fd02:0:400:527::2

# Gateway connectivity: leaf-side next hop of fabric15 (Plane 1)
root@8-gpu-16-fabric-pod-0:/workspace# ping -6 -I fabric15 -c3 fd02:1:0:527::2

# Cross-SU/node/rail connectivity: from pod-0's fabric0 (Plane 0) to pod-1's fabric14 (Plane 0)
root@8-gpu-16-fabric-pod-0:/workspace# ping -6 -I fabric0 -c3 fd02:0:0:52e::1
```

### Host-Side Restoration Verification After Workload Deletion

[↑ Back to Table of Contents](#table-of-contents)

After the tests are complete, delete the workload, then verify on the worker nodes that the fabric NICs are cleanly returned from the pod netns to the host: the interfaces, VRF attachment, IPv6 addresses, and VRF routes are all restored to the pre-deployment state.

```bash
# Delete the test workload
kubectl delete -f test-workload.yaml
```

### MPI Operator AllReduce Test

[↑ Back to Table of Contents](#table-of-contents)

Run the multi-node AllReduce test with the MPI Operator, and verify that the `algbw` and `busbw` values reported in the launcher's log fall within the expected ranges for the given configuration.

```bash
# Deploy the MPI Operator
kubectl apply -f https://raw.githubusercontent.com/kubeflow/mpi-operator/v0.4.0/deploy/v2beta1/mpi-operator.yaml

# Create the test job
kubectl apply -f allreduce-2-b300x8-16-fabric.yaml

kubectl get pods
NAME                               READY   STATUS    RESTARTS   AGE
mpi-multus-b300x8-launcher-9d8qr   1/1     Running   0          105s
mpi-multus-b300x8-worker-0         1/1     Running   0          106s
mpi-multus-b300x8-worker-1         1/1     Running   0          106s

# All results are printed in the launcher's log
kubectl logs -f mpi-multus-b300x8-launcher-9d8qr

# Clean up
kubectl delete -f allreduce-2-b300x8-16-fabric.yaml
```

### Manifests

[↑ Back to Table of Contents](#table-of-contents)

The manifests referenced by the commands in this section (`daemonset.yaml`, `network-attachments.yaml`, `test-workload.yaml`, and `allreduce-2-b300x8-16-fabric.yaml`) are provided as separate files alongside this document; save each one under its indicated file name in your working directory before running the commands.

## Documentation and Resources

[↑ Back to Table of Contents](#table-of-contents)

- [How to Configure Networking for Multi-Node GPU Worker Nodes](https://docs.digitalocean.com/products/kubernetes/how-to/configure-multinode-gpus/)