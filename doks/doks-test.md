# Rail-Optimized GPU Fabric on DOKS

Test cluster: region `mkc1`, 1 CPU node + 4 B300x8 GPU nodes (8 GPUs + 16 RDMA NICs per node).
All commands are run on the jump host `nuc` (kubectl context: `do-mkc1-rs-mkc1-unification`).

Files in this directory:

| File | Purpose |
|---|---|
| `daemonset.yaml` | Installs the `ip-preserving-host-device` CNI plugin on every node |
| `network-attachments.yaml` | 16 NADs: `roce-net-fabric0..15`, one per RDMA NIC |
| `test-workload.yaml` | StatefulSet, 4 pods (one per GPU node), each pod with 8 GPUs + 16 fabric NICs |
| `allreduce-4-b300x8-16-fabric.yaml` | MPIJob (chapter 3): nccl-tests AllReduce with 4 workers x 8 GPUs + 16 NADs |
| `allreduce-4-nodes.log` | Full raw log of the chapter-3 test (launcher, 4402 lines) |

Current GPU nodes (the physical server for each node name can be looked up via `http://192.168.68.203:8000/fde_lookup?droplet=<node-name>`):

| Node | Server | Public IP | Internal IP |
|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | mkc1node436 | 201.79.41.35 | 10.132.0.9 |
| rs-b300x8-gpu-pool-3o7tzg | mkc1node437 | 201.79.46.16 | 10.132.0.17 |
| rs-b300x8-gpu-pool-3o7wq3 | mkc1node431 | 165.245.197.47 | 10.132.0.5 |
| rs-b300x8-gpu-pool-3o7wq8 | mkc1node433 | 165.245.197.60 | 10.132.0.12 |

<a id="toc"></a>
## Contents

- [1. Create the DOKS Cluster and Basic Verification](#sec-1)
  - [1.1 DOKS Worker Basic Checks](#sec-1-1)
  - [1.2 Gateway Ping Test](#sec-1-2)
  - [1.3 Same-Node 16x16 Ping](#sec-1-3)
  - [1.4 Cross-Node 16x16 Ping](#sec-1-4)
- [2. Workload Tests](#sec-2)
  - [2.1 Host-Side NIC Handover Verification](#sec-2-1)
  - [2.2 In-Pod Basic Checks](#sec-2-2)
  - [2.3 Cross-Pod 16x16 Ping](#sec-2-3)
  - [2.4 In-Pod RDMA Bandwidth Test (ib_write_bw)](#sec-2-4)
  - [2.5 Cross-Pod PyTorch GPU-to-GPU RDMA (NCCL)](#sec-2-5)
  - [2.6 Cross-Pod PyTorch AllReduce (4 pods x 8 GPUs = 32 GPUs, dual plane)](#sec-2-6)
  - [2.7 Host-Side Restoration Verification After Workload Deletion](#sec-2-7)
- [3. MPI Operator AllReduce Test](#sec-3)

---

<a id="sec-1"></a>
## 1. Create the DOKS Cluster and Basic Verification
[↑ Back to contents](#toc)

``` bash
# 1. Create the cluster (GPU nodes use the fabric-contracted size)
$ doctl kubernetes cluster create rs-mkc1-unification \
  --region mkc1 \
  --version 1.36.0-do.2 \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=rs-gpu-pool;size=gpu-b300x8-2304gb-lc-fabric-contracted;count=4" \
  --tag "rs-test"

# 2. Wait until all 5 nodes are Ready
$ kubectl get nodes -o wide

# 3. Download the kubeconfig
$ doctl kubernetes cluster kubeconfig save rs-mkc1-unification
Notice: Adding cluster credentials to kubeconfig file found in "/root/.kube/config"
Notice: Setting current-context to do-mkc1-rs-mkc1-unification
```

<a id="sec-1-1"></a>
### 1.1 DOKS Worker Basic Checks
[↑ Back to contents](#toc)

Scope: the 4 GPU nodes (on the hosts, no pods running, all NICs in the host network namespace). Each node should have:

| # | Check item | Expected |
|---|---|---|
| 1 | GPU | 8x B300 SXM6 |
| 2 | fabric NICs | 16 NICs `fabric0..15`, `operstate=up`, `carrier=1`, MTU 4200 |
| 3 | VRF | 16 `vrf-fabricN` devices; `fabricN`'s master is `vrf-fabricN`, table number `100+N` |
| 4 | VRF routes | Each VRF has the interface's `/64` connected route plus one `fd02::/24 via <::2 of this /64> onlink` |
| 5 | RDMA devices | `mlx5_N` maps to `fabricN` (N=0..15), `ACTIVE` / `LINK_UP`, link layer Ethernet (RoCE) |
| 6 | GID | `GID[3]` is RoCE v2, its value equals the interface's IPv6 address, netdev is `fabricN` |
| 7 | Gateway connectivity | Every NIC can ping its own gateway (`::2`), neighbor state `REACHABLE` |

Key commands (run on each GPU node's host, `ssh root@<public IP>`):

```bash
nvidia-smi -L | wc -l                                  # 1. expect 8
ip -br link | grep -c "^fabric.*UP"                    # 2. expect 16
cat /sys/class/net/fabricN/{operstate,carrier,mtu}     # 2. up / 1 / 4200
ip -br link show type vrf | grep -c vrf-fabric         # 3. expect 16
ip -d link show fabricN | grep -oE "master [^ ]+|vrf_slave table [0-9]+"   # 3. master vrf-fabricN, table 100+N
ip -6 route show vrf vrf-fabricN                       # 4. see below
rdma link show | grep "mlx5_N/"                        # 5. ACTIVE / LINK_UP, netdev fabricN
ibv_devinfo -d mlx5_N -v | grep -E "state:|link_layer|GID"   # 5/6. PORT_ACTIVE, Ethernet, GID[3]
ping -6 -I fabricN -c 5 <gateway>                      # 7. -I is mandatory (VRF)
```

Sample output (`rs-b300x8-gpu-pool-3o75ng`, fabric0):

```
$ nvidia-smi -L
GPU 0: NVIDIA B300 SXM6 PC (UUID: GPU-21c19f88-...)
GPU 1: NVIDIA B300 SXM6 PC (UUID: GPU-68bfe4c5-...)
...(8 in total)

$ ip -br link | grep -E "^fabric(0|1|15) "
fabric0          UP             ae:3a:e2:d1:cf:ea <BROADCAST,MULTICAST,UP,LOWER_UP>
fabric1          UP             ae:3a:e2:d1:cf:eb <BROADCAST,MULTICAST,UP,LOWER_UP>
fabric15         UP             ae:3a:e2:d1:d0:4b <BROADCAST,MULTICAST,UP,LOWER_UP>

$ ip -d link show fabric0 | grep -oE "master [^ ]+|vrf_slave table [0-9]+"
master vrf-fabric0
vrf_slave table 100

$ ip -6 route show vrf vrf-fabric0
fd02:0:400:521::/64 dev fabric0 proto kernel metric 256 pref medium
fd02::/24 via fd02:0:400:521::2 dev fabric0 proto static metric 1024 onlink pref medium
fe80::/64 dev fabric0 proto kernel metric 256 pref medium
multicast ff00::/8 dev fabric0 proto kernel metric 256 pref medium

$ rdma link show | grep -E "mlx5_(0|1|15)/"
link mlx5_0/1 state ACTIVE physical_state LINK_UP netdev fabric0
link mlx5_1/1 state ACTIVE physical_state LINK_UP netdev fabric1
link mlx5_15/1 state ACTIVE physical_state LINK_UP netdev fabric15

$ ibv_devinfo -d mlx5_0 -v | grep -E "state:|link_layer|GID"
        state:          PORT_ACTIVE (4)
        link_layer:     Ethernet
        phys_state:     LINK_UP (5)
        GID[  0]:       fe80:0000:0000:0000:ac3a:e2ff:fed1:cfea, RoCE v1
        GID[  1]:       fe80::ac3a:e2ff:fed1:cfea, RoCE v2
        GID[  2]:       fd02:0000:0400:0521:0000:0000:0000:0001, RoCE v1
        GID[  3]:       fd02:0:400:521::1, RoCE v2
```

Results (4 nodes: 8 GPUs per node; every NIC checked against the 6 conditions of check items 2-7, all passed, no failures):

| Node | Server | GPU | NICs UP | VRF | VRF routes | RDMA ACTIVE | GID[3] | Gateway ping |
|---|---|---|---|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | mkc1node436 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| rs-b300x8-gpu-pool-3o7tzg | mkc1node437 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| rs-b300x8-gpu-pool-3o7wq3 | mkc1node431 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| rs-b300x8-gpu-pool-3o7wq8 | mkc1node433 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |

Gateway ping: 5/5 packets received on every NIC, RTT about 0.10-0.15 ms (quick check, includes first-packet neighbor
discovery; the precise 20-packet test after flushing the neighbor table is in section 1.2, average 0.074 - 0.106 ms);
neighbor state is `REACHABLE` everywhere.

Notes:

- **Network layout**: on this cluster each node's fabric address has the form `fd02:<0|1>:<leaf>:<node>::1/64`
  (`<0|1>` is 0 for even-numbered NICs and 1 for odd-numbered ones); the gateway is `::2` within the same `/64`.
  The summary route in each VRF is `fd02::/24`, not the `fd02::/32` from the earlier lab guide.
- **GID**: `GID[3]` (RoCE v2) is exactly the NIC's IPv6 address; use `-x 3` / `NCCL_IB_GID_INDEX=3` in RDMA tests.
- **Device count**: `ibv_devices` lists 20 devices: `mlx5_0..15` are the 16 fabric NICs; `mlx5_16..19` are 4 extra
  ports (link layer InfiniBand, not part of the fabric). For NCCL tests, `NCCL_IB_HCA` must use exact matching
  (a leading `=`, e.g. `NCCL_IB_HCA==mlx5_0,mlx5_1`), otherwise `mlx5_1` prefix-matches `mlx5_10..19`.
- **VRF**: cross-node routes live only in their per-NIC VRF tables, not in the main table, so `ping` must use
  `-I fabricN`; without it you get `Network is unreachable`.
- **What interface state means**: these NICs are SR-IOV VFs; `UP` and `Link detected` only reflect the VF state and
  do not prove the physical link to the leaf is up — that is why check item 7 (gateway ping) cannot be skipped.

<a id="sec-1-2"></a>
### 1.2 Gateway Ping Test
[↑ Back to contents](#toc)

Purpose: on each GPU node, ping each fabric interface's own leaf gateway, record packet loss and RTT, and confirm
each interface's connectivity and latency to its leaf.

Method (run on each GPU node's host, no pods running; all 4 nodes tested simultaneously):

```bash
# For fabric0..15: flush the neighbor table first, then send 20 pings (0.2 s interval)
for n in $(seq 0 15); do
  a=$(ip -6 -br addr show fabric$n scope global | awk '{print $3}' | cut -d/ -f1); gw=${a%::1}::2   # gateway = ::2 in this /64
  ip -6 neigh flush dev fabric$n
  ping -6 -I fabric$n -c 20 -i 0.2 -W 1 -q $gw          # -I is mandatory (each NIC is in its own VRF)
done
```

Result summary:

- **Loss**: all 64 interfaces (4 nodes x 16) had 0% packet loss.
- **RTT**: minimum 0.044 ms, maximum 0.346 ms, mean of per-interface averages 0.088 ms (per-interface averages
  range 0.074 - 0.106 ms).
- **Maximum**: the largest single RTT was 0.346 ms on 3o7wq8 (mkc1node433) fabric15. All other interfaces stayed
  below 0.3 ms; the per-interface 20-packet standard deviation (mdev) is 0.022 - 0.063 ms — the max is one-off
  jitter, the average reflects the norm.

| Node | Server | Min (ms) | Avg (ms) | Max (ms) |
|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | mkc1node436 | 0.057 | 0.095 | 0.262 |
| rs-b300x8-gpu-pool-3o7tzg | mkc1node437 | 0.053 | 0.084 | 0.225 |
| rs-b300x8-gpu-pool-3o7wq3 | mkc1node431 | 0.044 | 0.083 | 0.227 |
| rs-b300x8-gpu-pool-3o7wq8 | mkc1node433 | 0.053 | 0.091 | 0.346 |

Full results (only one node listed, rs-b300x8-gpu-pool-3o75ng; 20 packets per interface, RTT in ms):

| Node | Server | Interface | Local address | Gateway | Loss | min | avg | max | mdev |
|---|---|---|---|---|---|---|---|---|---|
| 3o75ng | mkc1node436 | fabric0 | `fd02:0:400:521::1` | `fd02:0:400:521::2` | 0% | 0.062 | 0.087 | 0.262 | 0.040 |
| 3o75ng | mkc1node436 | fabric1 | `fd02:1:400:521::1` | `fd02:1:400:521::2` | 0% | 0.070 | 0.099 | 0.226 | 0.037 |
| 3o75ng | mkc1node436 | fabric2 | `fd02:0:500:521::1` | `fd02:0:500:521::2` | 0% | 0.061 | 0.085 | 0.207 | 0.030 |
| 3o75ng | mkc1node436 | fabric3 | `fd02:1:500:521::1` | `fd02:1:500:521::2` | 0% | 0.077 | 0.106 | 0.242 | 0.037 |
| 3o75ng | mkc1node436 | fabric4 | `fd02:0:600:521::1` | `fd02:0:600:521::2` | 0% | 0.072 | 0.093 | 0.216 | 0.030 |
| 3o75ng | mkc1node436 | fabric5 | `fd02:1:600:521::1` | `fd02:1:600:521::2` | 0% | 0.075 | 0.096 | 0.219 | 0.030 |
| 3o75ng | mkc1node436 | fabric6 | `fd02:0:700:521::1` | `fd02:0:700:521::2` | 0% | 0.057 | 0.083 | 0.222 | 0.034 |
| 3o75ng | mkc1node436 | fabric7 | `fd02:1:700:521::1` | `fd02:1:700:521::2` | 0% | 0.076 | 0.096 | 0.229 | 0.032 |
| 3o75ng | mkc1node436 | fabric8 | `fd02:0:300:521::1` | `fd02:0:300:521::2` | 0% | 0.071 | 0.094 | 0.220 | 0.030 |
| 3o75ng | mkc1node436 | fabric9 | `fd02:1:300:521::1` | `fd02:1:300:521::2` | 0% | 0.059 | 0.085 | 0.215 | 0.031 |
| 3o75ng | mkc1node436 | fabric10 | `fd02:0:200:521::1` | `fd02:0:200:521::2` | 0% | 0.074 | 0.100 | 0.225 | 0.032 |
| 3o75ng | mkc1node436 | fabric11 | `fd02:1:200:521::1` | `fd02:1:200:521::2` | 0% | 0.069 | 0.101 | 0.224 | 0.037 |
| 3o75ng | mkc1node436 | fabric12 | `fd02:0:100:521::1` | `fd02:0:100:521::2` | 0% | 0.069 | 0.092 | 0.207 | 0.029 |
| 3o75ng | mkc1node436 | fabric13 | `fd02:1:100:521::1` | `fd02:1:100:521::2` | 0% | 0.077 | 0.105 | 0.220 | 0.031 |
| 3o75ng | mkc1node436 | fabric14 | `fd02:0:0:521::1` | `fd02:0:0:521::2` | 0% | 0.070 | 0.098 | 0.245 | 0.035 |
| 3o75ng | mkc1node436 | fabric15 | `fd02:1:0:521::1` | `fd02:1:0:521::2` | 0% | 0.078 | 0.099 | 0.216 | 0.031 |

<a id="sec-1-3"></a>
### 1.3 Same-Node 16x16 Ping
[↑ Back to contents](#toc)

Purpose: verify connectivity between the 16 fabric interfaces on the same node; in this case traffic goes through the
Spine layer. The rail-optimized fabric consists of 2 independent physical planes: the even-numbered interfaces
`fabric0/2/4/6/8/10/12/14` (second address field `0`) and the odd-numbered interfaces `fabric1/3/5/7/9/11/13/15`
(second address field `1`) belong to the two planes. **The planes are not interconnected — this is by design, not a
fault.** Only one node was tested (rs-b300x8-gpu-pool-3o75ng).

Method (run on that node's host; both source and destination are the node's own 16 interfaces; `/tmp/local.txt`
contains `index address` for the node's 16 interfaces, one per line):

```bash
for i in $(seq 0 15); do
  while read j addr; do
    [ "$i" = "$j" ] && continue               # skip pinging self, not tested
    ping -6 -I fabric$i -c 1 -W 2 -q $addr   # -I is mandatory (each source interface is in its own VRF)
  done < /tmp/local.txt
done
```

Results: of the 240 pairs (16x16 minus the 16 self-pairs), 112 reachable, 128 unreachable:

- **Reachable**: the 112 pairs with the **same parity** on both ends (even-to-even, odd-to-odd). RTT between
  different interfaces of the same plane is 0.060 - 0.150 ms — clearly network round-trip latency, showing that
  traffic between fabric interfaces goes out through the leaf and the Spine layer rather than staying local.
- **Unreachable**: the 128 pairs with **different parity** — all unreachable, without a single exception.
  Reason: the two physical planes of the fabric are isolated from each other, which is by design.

Table: rows are source interfaces, columns are destination interfaces (all on the same node); each cell is the
single-packet RTT (ms); `X` means unreachable, `-` means self-pair (not tested).

| Src \ Dst | f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 | f8 | f9 | f10 | f11 | f12 | f13 | f14 | f15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| f0 | - | X | 0.098 | X | 0.103 | X | 0.092 | X | 0.099 | X | 0.116 | X | 0.101 | X | 0.109 | X |
| f1 | X | - | X | 0.078 | X | 0.082 | X | 0.069 | X | 0.150 | X | 0.091 | X | 0.119 | X | 0.114 |
| f2 | 0.087 | X | - | X | 0.075 | X | 0.081 | X | 0.112 | X | 0.091 | X | 0.103 | X | 0.113 | X |
| f3 | X | 0.095 | X | - | X | 0.067 | X | 0.084 | X | 0.101 | X | 0.095 | X | 0.122 | X | 0.103 |
| f4 | 0.081 | X | 0.072 | X | - | X | 0.095 | X | 0.095 | X | 0.101 | X | 0.099 | X | 0.104 | X |
| f5 | X | 0.104 | X | 0.069 | X | - | X | 0.060 | X | 0.099 | X | 0.101 | X | 0.123 | X | 0.115 |
| f6 | 0.082 | X | 0.088 | X | 0.076 | X | - | X | 0.110 | X | 0.102 | X | 0.103 | X | 0.111 | X |
| f7 | X | 0.085 | X | 0.074 | X | 0.075 | X | - | X | 0.091 | X | 0.092 | X | 0.107 | X | 0.098 |
| f8 | 0.099 | X | 0.097 | X | 0.098 | X | 0.103 | X | - | X | 0.107 | X | 0.073 | X | 0.090 | X |
| f9 | X | 0.093 | X | 0.103 | X | 0.104 | X | 0.126 | X | - | X | 0.106 | X | 0.091 | X | 0.092 |
| f10 | 0.111 | X | 0.119 | X | 0.119 | X | 0.115 | X | 0.087 | X | - | X | 0.077 | X | 0.087 | X |
| f11 | X | 0.103 | X | 0.108 | X | 0.110 | X | 0.095 | X | 0.077 | X | - | X | 0.084 | X | 0.069 |
| f12 | 0.113 | X | 0.114 | X | 0.096 | X | 0.102 | X | 0.084 | X | 0.077 | X | - | X | 0.101 | X |
| f13 | X | 0.107 | X | 0.116 | X | 0.105 | X | 0.100 | X | 0.086 | X | 0.082 | X | - | X | 0.084 |
| f14 | 0.110 | X | 0.109 | X | 0.122 | X | 0.109 | X | 0.076 | X | 0.086 | X | 0.088 | X | - | X |
| f15 | X | 0.110 | X | 0.124 | X | 0.118 | X | 0.110 | X | 0.076 | X | 0.061 | X | 0.096 | X | - |

<a id="sec-1-4"></a>
### 1.4 Cross-Node 16x16 Ping
[↑ Back to contents](#toc)

Purpose: verify cross-node connectivity between fabric interfaces. Two nodes were chosen: node A
rs-b300x8-gpu-pool-3o75ng (mkc1node436) and node B rs-b300x8-gpu-pool-3o7tzg (mkc1node437). Each of node A's fabric
interfaces (16 sources) pings each of node B's fabric interfaces (16 destinations) once — 256 pairs in total,
direction A to B. Cross-node has no self-pairs, so all 256 pairs are valid. As in 1.3, even/odd interfaces belong to
two physical planes that are not interconnected.

Method (run on node A's host; `/tmp/dst.txt` contains `index address` for node B's 16 interfaces, one per line):

```bash
for i in $(seq 0 15); do
  while read j addr; do
    ping -6 -I fabric$i -c 1 -W 2 -q $addr   # -I is mandatory (each source interface is in its own VRF)
  done < /tmp/dst.txt
done
```

Results: of the 256 pairs, 128 reachable, 128 unreachable — exactly the same pattern as the same-node test (1.3):

- **Reachable**: the 128 pairs with the **same parity** on both ends (even-to-even, odd-to-odd). This includes
  same-index pairs (e.g. fabric0 to fabric0, same rail) and same-plane different-index pairs (e.g. fabric0 to
  fabric2); single-packet RTT: minimum 0.075 ms, average about 0.110 ms, maximum 0.155 ms — the same magnitude as
  the same-node cross-interface test (1.3).
- **Unreachable**: the 128 pairs with **different parity** — all unreachable, without a single exception. Same
  reason as 1.3: the two physical planes of the fabric are isolated from each other, by design.

Table: rows are node A's source interfaces, columns are node B's destination interfaces; each cell is the
single-packet RTT (ms); `X` means unreachable.

| Src \ Dst | f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 | f8 | f9 | f10 | f11 | f12 | f13 | f14 | f15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| f0 | 0.155 | X | 0.133 | X | 0.114 | X | 0.112 | X | 0.137 | X | 0.134 | X | 0.122 | X | 0.112 | X |
| f1 | X | 0.118 | X | 0.108 | X | 0.105 | X | 0.104 | X | 0.096 | X | 0.107 | X | 0.116 | X | 0.122 |
| f2 | 0.116 | X | 0.128 | X | 0.099 | X | 0.122 | X | 0.108 | X | 0.091 | X | 0.106 | X | 0.118 | X |
| f3 | X | 0.111 | X | 0.112 | X | 0.099 | X | 0.110 | X | 0.105 | X | 0.123 | X | 0.101 | X | 0.109 |
| f4 | 0.111 | X | 0.103 | X | 0.075 | X | 0.102 | X | 0.087 | X | 0.089 | X | 0.102 | X | 0.121 | X |
| f5 | X | 0.105 | X | 0.119 | X | 0.080 | X | 0.113 | X | 0.118 | X | 0.111 | X | 0.122 | X | 0.123 |
| f6 | 0.126 | X | 0.108 | X | 0.104 | X | 0.108 | X | 0.115 | X | 0.114 | X | 0.111 | X | 0.113 | X |
| f7 | X | 0.110 | X | 0.106 | X | 0.109 | X | 0.104 | X | 0.115 | X | 0.113 | X | 0.112 | X | 0.103 |
| f8 | 0.119 | X | 0.129 | X | 0.126 | X | 0.104 | X | 0.106 | X | 0.087 | X | 0.107 | X | 0.121 | X |
| f9 | X | 0.102 | X | 0.106 | X | 0.102 | X | 0.113 | X | 0.098 | X | 0.105 | X | 0.113 | X | 0.132 |
| f10 | 0.106 | X | 0.100 | X | 0.144 | X | 0.109 | X | 0.107 | X | 0.129 | X | 0.139 | X | 0.116 | X |
| f11 | X | 0.112 | X | 0.102 | X | 0.092 | X | 0.125 | X | 0.110 | X | 0.079 | X | 0.114 | X | 0.121 |
| f12 | 0.114 | X | 0.114 | X | 0.107 | X | 0.114 | X | 0.102 | X | 0.103 | X | 0.091 | X | 0.113 | X |
| f13 | X | 0.111 | X | 0.118 | X | 0.126 | X | 0.113 | X | 0.109 | X | 0.116 | X | 0.105 | X | 0.122 |
| f14 | 0.115 | X | 0.118 | X | 0.104 | X | 0.097 | X | 0.112 | X | 0.096 | X | 0.095 | X | 0.107 | X |
| f15 | X | 0.108 | X | 0.106 | X | 0.106 | X | 0.097 | X | 0.092 | X | 0.103 | X | 0.113 | X | 0.112 |


<a id="sec-2"></a>
## 2. Workload Tests
[↑ Back to contents](#toc)

Steps: install Multus -> install the CNI plugin -> create the NADs -> deploy the workload -> run the tests.
The order matters: the NADs depend on Multus (CRDs) and on the plugin binary; the pods depend on the NADs.

``` bash
# 1. Multus (thick) - attaches the additional NICs defined by the NADs
$ kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset-thick.yml

# 2. CNI plugin: moves the RDMA NICs into pods while preserving their IPv6 ULA addresses and routes
$ kubectl apply -f daemonset.yaml

# Expect DESIRED = READY = 5 (all nodes, including the CPU node)
$ kubectl get ds -n kube-system ip-preserving-host-device-cni

# 3. NADs (expect 16: kubectl get net-attach-def)
$ kubectl apply -f network-attachments.yaml

# 4. Create the test workload
$ kubectl apply -f test-workload.yaml

$ kubectl get pods -o wide
NAME                    READY   STATUS    RESTARTS   AGE     IP             NODE                        NOMINATED NODE   READINESS GATES
8-gpu-16-fabric-pod-0   1/1     Running   0          11m     10.154.7.232   rs-b300x8-gpu-pool-3o7tzg   <none>           <none>
8-gpu-16-fabric-pod-1   1/1     Running   0          8m46s   10.154.7.117   rs-b300x8-gpu-pool-3o7wq8   <none>           <none>
8-gpu-16-fabric-pod-2   1/1     Running   0          6m30s   10.154.8.78    rs-b300x8-gpu-pool-3o75ng   <none>           <none>
8-gpu-16-fabric-pod-3   1/1     Running   0          3m51s   10.154.5.167   rs-b300x8-gpu-pool-3o7wq3   <none>           <none>
```

<a id="sec-2-1"></a>
### 2.1 Host-Side NIC Handover Verification
[↑ Back to contents](#toc)

Purpose: after the pods are created with all 16 NADs attached, verify that the 16 fabric NICs — together with their
IPv6 addresses, VRF membership, and VRF routes — have moved from the host netns into the pod netns. Compare against
the pre-deployment state of the "DOKS Worker basic checks" (section 1.1); the host keeps only the empty
`vrf-fabricN` devices.

Scope: the hosts of the 4 GPU nodes (`ssh root@<public IP>`). Each node should show:

| # | Check item | Expected |
|---|---|---|
| 1 | fabric interfaces | `fabric0..15` are all absent from the host (`ip -br link` shows no fabric output) |
| 2 | VRF devices | the 16 `vrf-fabricN` devices still exist, but all are empty shells (no slave devices) |
| 3 | VRF routes | `ip -6 route show vrf vrf-fabricN` is empty (routes moved into the pod with the NIC) |
| 4 | main table | no `fd02` routes at all |

Key commands (run on each GPU node's host):

```bash
ip -br link | grep fabric                         # 1. expect no output
ip -br link show type vrf | grep -c vrf-fabric    # 2. expect 16
ip -6 route show vrf vrf-fabricN                  # 3. expect no output
ip -6 route show | grep -c fd02                   # 4. expect 0
```

Sample output (`rs-b300x8-gpu-pool-3o75ng`):

```
$ ip -br link | grep fabric
(no output: all 16 fabric NICs have moved into pod netns)

$ ip -br link show type vrf | head -2
vrf-fabric4      UP             22:8e:e9:09:fc:90 <NOARP,MASTER,UP,LOWER_UP>
vrf-fabric11     UP             a2:cb:f6:92:88:4c <NOARP,MASTER,UP,LOWER_UP>
...

$ ip -6 route show vrf vrf-fabric0
(no output: the VRF routing table moved into the pod with the NIC)

$ ip -6 route show | grep -c fd02
0
```

Results: all 4 nodes passed, in exactly the same state:

| Node | fabric interfaces left | vrf-fabricN devices | VRF routes left | fd02 routes in main table |
|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | 0 | 16 (empty shells) | 0 | 0 |
| rs-b300x8-gpu-pool-3o7tzg | 0 | 16 (empty shells) | 0 | 0 |
| rs-b300x8-gpu-pool-3o7wq3 | 0 | 16 (empty shells) | 0 | 0 |
| rs-b300x8-gpu-pool-3o7wq8 | 0 | 16 (empty shells) | 0 | 0 |

Notes:

- **Two-sided evidence**: this section verifies the "host-side removal"; the next section ("In-pod basic checks")
  verifies the "pod-side preservation" (address, MAC, VRF, routes, RDMA, GID). Together they demonstrate the behavior
  of `ip-preserving-host-device`: the NIC relocates along with its entire network identity.
- **Empty vrf-fabricN shells**: the VRF master device itself is not moved (it is not part of the NIC), but it has no
  slaves and no routes. When the pod is deleted the NIC is returned to the host and the pre-deployment state is
  restored.
- **RDMA verbs-layer exception**: on the host, `ibv_devinfo` can still see these NICs' GIDs (the RDMA subsystem is
  netns-shared, not isolated by netns), but this does not mean the host can use them — the network layer
  (netdevice/address/routes) belongs entirely to the pod.

<a id="sec-2-2"></a>
### 2.2 In-Pod Basic Checks
[↑ Back to contents](#toc)

Scope: the 4 pods (one per GPU node), performed inside the pods (same test cases as the DOKS Worker basic checks;
verifies that everything is preserved after the CNI plugin moves the NICs into the pod). Each pod should have:

| # | Check item | Expected |
|---|---|---|
| 1 | GPU | 8x B300 SXM6 (visible inside the pod) |
| 2 | fabric NICs | 16 NICs `fabric0..15`, `UP`, MTU 4200, MACs identical to the host's |
| 3 | VRF | 16 `vrf100..115`; `fabricN`'s master is `vrf(100+N)`, table number `100+N` (in-pod VRF names differ from the host's `vrf-fabricN`) |
| 4 | VRF routes | same as the host: the interface's `/64` connected route plus `fd02::/24 via <::2 of this /64> onlink` |
| 5 | RDMA devices | `rdma link show` lists 20 devices; `mlx5_0..15` map to `fabricN` (N=0..15), `ACTIVE` / `LINK_UP` |
| 6 | GID | `GID[3]` is RoCE v2, its value equals the interface's IPv6 address (same as the host) |
| 7 | Gateway connectivity | every NIC can ping its own gateway (`::2`), 0% loss |

Key commands (run inside the pod, `kubectl exec <pod> -- ...`):

```bash
nvidia-smi -L | wc -l                                  # 1. expect 8
ip -br link | grep -c "^fabric.*UP"                    # 2. expect 16
cat /sys/class/net/fabricN/mtu                         # 2. 4200
ip -d link show fabricN | grep -oE "master [^ ]+|vrf_slave table [0-9]+"   # 3. master vrf100+N, table 100+N
ip -6 route show vrf vrf100+N                          # 4. see below
rdma link show                                         # 5. 20 devices, mlx5_N maps to fabricN
ibv_devinfo -d mlx5_N -v | grep -E "state:|link_layer|GID"   # 5/6. PORT_ACTIVE, Ethernet, GID[3]
ping -6 -I fabricN -c 5 <gateway>                      # 7. -I is mandatory (VRF)
```

Sample output (`8-gpu-16-fabric-pod-2`, fabric0):

```
$ ip -d link show fabric0 | grep -oE "master [^ ]+|vrf_slave table [0-9]+"
master vrf100
vrf_slave table 100

$ ip -6 route show vrf vrf100
fd02:0:400:521::/64 dev fabric0 proto kernel metric 256 pref medium
fd02::/24 via fd02:0:400:521::2 dev fabric0 proto static metric 1024 onlink pref medium
fe80::/64 dev fabric0 proto kernel metric 256 pref medium
multicast ff00::/8 dev fabric0 proto kernel metric 256 pref medium

$ rdma link show | grep -E "mlx5_(0|1|15)/"
link mlx5_0/1 state ACTIVE physical_state LINK_UP netdev fabric0
link mlx5_1/1 state ACTIVE physical_state LINK_UP netdev fabric1
link mlx5_15/1 state ACTIVE physical_state LINK_UP netdev fabric15

$ ibv_devinfo -d mlx5_0 -v | grep -E "state:|link_layer|GID"
		state:			PORT_ACTIVE (4)
		link_layer:		Ethernet
		phys_state:		LINK_UP (5)
		GID[  0]:		fe80::ac3a:e2ff:fed1:cfea, RoCE v1
		GID[  3]:		fd02:0:400:521::1, RoCE v2

$ ping -6 -I fabric0 -c 5 -q fd02:0:400:521::2
5 packets transmitted, 5 received, 0% packet loss, time 4099ms
rtt min/avg/max/mdev = 0.102/0.115/0.138/0.012 ms
```

Results (4 pods; every NIC in every pod checked against the 6 conditions of check items 2-7, all passed, no
failures):

| Pod | Node | GPU | NICs UP | MTU 4200 | VRF | VRF routes | RDMA ACTIVE | netdev mapping | GID[3] | Gateway ping |
|---|---|---|---|---|---|---|---|---|---|---|
| 8-gpu-16-fabric-pod-0 | rs-b300x8-gpu-pool-3o7tzg | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| 8-gpu-16-fabric-pod-1 | rs-b300x8-gpu-pool-3o7wq8 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| 8-gpu-16-fabric-pod-2 | rs-b300x8-gpu-pool-3o75ng | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| 8-gpu-16-fabric-pod-3 | rs-b300x8-gpu-pool-3o7wq3 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |

Gateway ping: 5/5 packets received on every NIC, 0% loss, average RTT 0.097 - 0.134 ms — slightly higher than the
host-side precise measurement (0.074 - 0.106 ms), due to pod-netns overhead.

Notes:

- **Address and MAC preservation**: inside the pods, each `fabricN`'s IPv6 address and MAC are identical to the
  host's (the `ip-preserving` plugin moves the NIC into the pod together with its address).
- **VRF naming change**: on the host it is `vrf-fabricN`, inside the pod it is `vrf(100+N)` (e.g. fabric0 ->
  vrf100); the table number is unchanged (100+N) and the VRF's route contents are identical. Use the `vrf100+N`
  name when working inside pods.
- **RDMA**: `rdma link show` lists 20 devices (16 fabric NICs + 4 InfiniBand ports), the same as on the host;
  `mlx5_N` maps one-to-one to `fabricN`.
- **NCCL caveats** are the same as on the host: `NCCL_IB_GID_INDEX=3`, and `NCCL_IB_HCA` with the `=` prefix for
  exact matching.

<a id="sec-2-3"></a>
### 2.3 Cross-Pod 16x16 Ping
[↑ Back to contents](#toc)

Purpose: verify cross-pod connectivity between fabric interfaces, using the same test case as the cross-node 16x16
ping (section 1.4). Two pods were chosen: pod A `8-gpu-16-fabric-pod-0` (rs-b300x8-gpu-pool-3o7tzg / mkc1node437)
and pod B `8-gpu-16-fabric-pod-1` (rs-b300x8-gpu-pool-3o7wq8 / mkc1node433). Each of pod A's fabric interfaces
(16 sources) pings each of pod B's fabric interfaces (16 destinations) once — 256 pairs in total, direction A to
B. The two pods are on different nodes, so this test covers both the cross-pod and cross-node paths. Cross-pod has
no self-pairs, so all 256 pairs are valid.

Method (run inside pod A, `kubectl exec 8-gpu-16-fabric-pod-0 -- ...`; `/tmp/dst.txt` contains `index address` for
pod B's 16 interfaces, one per line):

```bash
for i in $(seq 0 15); do
  while read j addr; do
    ping -6 -I fabric$i -c 1 -W 2 -q $addr   # -I is mandatory (each source interface is in its own VRF)
  done < /tmp/dst.txt
done
```

Results: of the 256 pairs, 128 reachable, 128 unreachable — exactly the same pattern as the cross-node test
(section 1.4):

- **Reachable**: the 128 pairs with the **same parity** on both ends (even-to-even, odd-to-odd). Single-packet
  RTT: minimum 0.080 ms, average about 0.107 ms, maximum 0.238 ms (a single-packet spike on f13 to f7; all others
  below 0.14 ms) — the same magnitude as the host-side cross-node test (0.075 - 0.155 ms).
- **Unreachable**: the 128 pairs with **different parity** — all unreachable, without a single exception. Same
  reason as sections 1.3/1.4: the two physical planes of the fabric are isolated from each other, by design.

Table: rows are pod A's source interfaces, columns are pod B's destination interfaces; each cell is the
single-packet RTT (ms); `X` means unreachable.

| Src \ Dst | f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 | f8 | f9 | f10 | f11 | f12 | f13 | f14 | f15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| f0 | 0.136 | X | 0.114 | X | 0.090 | X | 0.119 | X | 0.122 | X | 0.126 | X | 0.114 | X | 0.094 | X |
| f1 | X | 0.101 | X | 0.107 | X | 0.108 | X | 0.097 | X | 0.104 | X | 0.129 | X | 0.116 | X | 0.113 |
| f2 | 0.121 | X | 0.102 | X | 0.102 | X | 0.121 | X | 0.118 | X | 0.090 | X | 0.086 | X | 0.098 | X |
| f3 | X | 0.105 | X | 0.105 | X | 0.111 | X | 0.105 | X | 0.112 | X | 0.111 | X | 0.107 | X | 0.120 |
| f4 | 0.096 | X | 0.111 | X | 0.082 | X | 0.103 | X | 0.107 | X | 0.102 | X | 0.116 | X | 0.108 | X |
| f5 | X | 0.118 | X | 0.113 | X | 0.080 | X | 0.107 | X | 0.100 | X | 0.117 | X | 0.100 | X | 0.107 |
| f6 | 0.114 | X | 0.103 | X | 0.084 | X | 0.082 | X | 0.109 | X | 0.092 | X | 0.089 | X | 0.112 | X |
| f7 | X | 0.114 | X | 0.113 | X | 0.094 | X | 0.117 | X | 0.105 | X | 0.105 | X | 0.120 | X | 0.090 |
| f8 | 0.121 | X | 0.101 | X | 0.113 | X | 0.098 | X | 0.108 | X | 0.121 | X | 0.095 | X | 0.100 | X |
| f9 | X | 0.121 | X | 0.117 | X | 0.100 | X | 0.109 | X | 0.112 | X | 0.104 | X | 0.119 | X | 0.105 |
| f10 | 0.120 | X | 0.101 | X | 0.096 | X | 0.110 | X | 0.113 | X | 0.082 | X | 0.107 | X | 0.114 | X |
| f11 | X | 0.100 | X | 0.119 | X | 0.114 | X | 0.092 | X | 0.096 | X | 0.098 | X | 0.110 | X | 0.115 |
| f12 | 0.118 | X | 0.098 | X | 0.087 | X | 0.105 | X | 0.117 | X | 0.095 | X | 0.120 | X | 0.105 | X |
| f13 | X | 0.111 | X | 0.108 | X | 0.088 | X | 0.238 | X | 0.098 | X | 0.102 | X | 0.108 | X | 0.094 |
| f14 | 0.117 | X | 0.102 | X | 0.108 | X | 0.104 | X | 0.108 | X | 0.097 | X | 0.090 | X | 0.104 | X |
| f15 | X | 0.103 | X | 0.109 | X | 0.119 | X | 0.095 | X | 0.100 | X | 0.093 | X | 0.095 | X | 0.117 |

<a id="sec-2-4"></a>
### 2.4 In-Pod RDMA Bandwidth Test (ib_write_bw)
[↑ Back to contents](#toc)

Purpose: verify that the RDMA data plane between two pods works and measure its bandwidth. Cross-plane
unreachability is by design (sections 1.3/1.4), so instead of a full 16x16 matrix the test uses two 8x8 matrices by
physical plane (64 pairs each), with 4 QPs for stable results. Two pods were chosen: pod A
`8-gpu-16-fabric-pod-0` (rs-b300x8-gpu-pool-3o7tzg / mkc1node437) and pod B `8-gpu-16-fabric-pod-1`
(rs-b300x8-gpu-pool-3o7wq8 / mkc1node433), direction A writes to B (pod A's 16 NICs -> pod B's 16 NICs, split
into two 8x8 matrices by plane).

Method:

- **OOB over eth0**: the connection target of `ib_write_bw` is only the out-of-band control channel used to
  exchange QP metadata; a fabric address cannot be used directly as the target (its routes are not in the main
  table and you get `Network is unreachable`), so the target is pod B's eth0 IP (`10.154.7.117`). The actual RDMA
  data uses the GID of the device given by `-d` (`-x 3`, the RoCEv2 ULA address) — the two are separate.
- **4 QPs** (`-q 4`): with a single QP (the default) the bandwidth fluctuates between 17 and 45 GB/s (single-thread
  polling is sensitive to CPU scheduling); with 4 QPs it is stable at line rate.
- **One short-lived server per pair**: a failed test leaves the server hung waiting for data (especially with
  cross-plane unreachability), and later tests on the same port would time out; adding `timeout` to the server so
  it exits automatically avoids this.
- Default parameters: 65536B, 5000 iterations per QP. `ib_write_bw` is in the `perftest` package (the image only
  ships `ibverbs-utils`; `apt install perftest` — version 6.20 was used here).

```bash
# server (pod B; one short-lived server per pair, auto-exits when the timeout fires)
kubectl exec 8-gpu-16-fabric-pod-1 -- ib_write_bw -d mlx5_<j> -x 3 -q 4 -p <port>

# client (pod A; the target is pod B's eth0 IP, not a fabric address)
kubectl exec 8-gpu-16-fabric-pod-0 -- ib_write_bw -d mlx5_<i> -x 3 -q 4 -p <port> 10.154.7.117
```

Sample output (pod A mlx5_0 -> pod B mlx5_0, same rail):

```
                    RDMA_Write BW Test
 Dual-port       : OFF		Device         : mlx5_0
 Number of qps   : 4		Transport type : IB
 Connection type : RC		Using SRQ      : OFF
 PCIe relax order: ON
 ibv_wr* API     : ON
 TX depth        : 128
 Mtu             : 4096[B]
 Link type       : Ethernet
 GID index       : 3
 Data ex. method : Ethernet
---------------------------------------------------------------------------------------
 local address: LID 0000 QPN 0x02a9 PSN 0x494ac9 RKey 0x021000 VAddr 0x007fa56dbf3000
 GID: 253:02:00:00:04:00:05:32:00:00:00:00:00:00:00:01        # fd02:0:400:520::1, pod A fabric0
 remote address: LID 0000 QPN 0x02ac PSN 0x540b9d RKey 0x021000 VAddr 0x007fc407b93000
 GID: 253:02:00:00:04:00:05:37:00:00:00:00:00:00:00:01        # fd02:0:400:525::1, pod B fabric0
 ...(4 QPs, one local/remote address pair per QP, omitted)
---------------------------------------------------------------------------------------
 #bytes     #iterations    BW peak[MB/sec]    BW average[MB/sec]   MsgRate[Mpps]
 65536      20000            46454.01            46450.27		   0.743204
```

Note: perftest prints GIDs in decimal bytes (e.g. `05:32` = 0x20), so `253:02:00:00:04:00:05:32` is
`fd02:0:400:520::1` — identical to the NIC address.

Results: 64 pairs per plane, 128 pairs in total, all successful, bandwidth stable at ~46 GB/s (close to the
effective 400G line rate). This shows the RDMA data plane (GID addressing via the NICs, forwarding through
leaf/Spine) works correctly, with no difference between same-rail and cross-rail pairs within a plane.

| Plane | Pairs | Bandwidth (GB/s) | Average (GB/s) |
|---|---|---|---|
| Even plane (fabric0/2/4/6/8/10/12/14) | 64 | 45.8 - 46.5 | 46.3 |
| Odd plane (fabric1/3/5/7/9/11/13/15) | 64 | 45.8 - 46.5 | 46.3 |

Tables: rows are pod A's source interfaces, columns are pod B's destination interfaces; each cell is the BW average
(GB/s).

#### Even plane 8x8 (fabric0/2/4/6/8/10/12/14)

| Src \ Dst | f0 | f2 | f4 | f6 | f8 | f10 | f12 | f14 |
|---|---|---|---|---|---|---|---|---|
| f0 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 45.8 | 46.4 | 45.8 |
| f2 | 46.4 | 46.5 | 46.4 | 45.8 | 46.4 | 45.8 | 46.4 | 46.0 |
| f4 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 45.8 | 46.4 | 46.0 |
| f6 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.0 | 46.4 | 46.4 |
| f8 | 46.4 | 46.4 | 46.4 | 46.0 | 46.4 | 45.8 | 46.4 | 46.1 |
| f10 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 45.8 | 46.4 | 46.0 |
| f12 | 46.4 | 46.4 | 46.4 | 46.0 | 46.4 | 46.1 | 46.4 | 46.0 |
| f14 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.0 | 46.4 | 45.8 |

#### Odd plane 8x8 (fabric1/3/5/7/9/11/13/15)

| Src \ Dst | f1 | f3 | f5 | f7 | f9 | f11 | f13 | f15 |
|---|---|---|---|---|---|---|---|---|
| f1 | 46.5 | 46.4 | 46.4 | 45.8 | 46.4 | 46.1 | 46.4 | 46.0 |
| f3 | 46.4 | 46.4 | 46.4 | 46.0 | 46.4 | 46.1 | 46.4 | 46.0 |
| f5 | 46.4 | 46.4 | 46.4 | 46.0 | 46.4 | 45.8 | 46.4 | 45.8 |
| f7 | 46.4 | 46.1 | 46.4 | 46.0 | 46.4 | 45.8 | 46.4 | 45.8 |
| f9 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.0 | 46.4 | 45.8 |
| f11 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.0 | 46.4 | 45.8 |
| f13 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.1 | 46.4 | 46.1 |
| f15 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 46.1 | 46.4 | 46.1 |

<a id="sec-2-5"></a>
### 2.5 Cross-Pod PyTorch GPU-to-GPU RDMA (NCCL)
[↑ Back to contents](#toc)

Purpose: verify GPUDirect RDMA between two pods and measure its bandwidth (GPU memory sends and receives directly,
without going through host memory). Only the even plane is used; each GPU uses its PCI-adjacent NIC (`GPU[n]`
shares a Root Complex with `mlx5_[2n]`, i.e. GPU0->fabric0, GPU1->fabric2 ... GPU7->fabric14). Two pods were
chosen: pod A `8-gpu-16-fabric-pod-0` (sender) and pod B `8-gpu-16-fabric-pod-1` (receiver); 8x8 = 64 pairs
(pod A GPU_i -> pod B GPU_j), 16 GB per pair.

Method:

- PyTorch `torch.distributed` + NCCL backend, `world_size=2`, one process group per pair (its own `MASTER_PORT`).
- **OOB over eth0**: `NCCL_SOCKET_IFNAME=eth0`; `MASTER_ADDR` is rank 0's (pod A's) eth0 IP (`10.154.7.232`).
- **Each GPU uses only its adjacent NIC**: the sender sets `NCCL_IB_HCA==mlx5_<2i>`, the receiver
  `NCCL_IB_HCA==mlx5_<2j>` (the `=` prefix forces exact matching, preventing `mlx5_1` from prefix-matching
  `mlx5_10..19`).
- `NCCL_IB_GID_INDEX=3` (RoCEv2 GID).
- 16 GB per transfer, 1 warmup + 3 timed iterations, averaged.

Test script (`/root/g2g.py`, identical on both pods):

```python
import os, time, torch
import torch.distributed as dist

SIZE_GB, WARMUP, ITERS = 16, 1, 3

rank = int(os.environ["RANK"])
dist.init_process_group(backend="nccl", rank=rank, world_size=2)
torch.cuda.set_device(0)          # CUDA_VISIBLE_DEVICES maps the target GPU to 0
device = torch.device("cuda:0")
peer = 1 - rank
nbytes = SIZE_GB * 1024**3
tensor = torch.empty(nbytes // 4, dtype=torch.float32, device=device)
if rank == 0:
    tensor.fill_(1.0)

for _ in range(WARMUP):
    if rank == 0: dist.send(tensor, dst=peer)
    else:         dist.recv(tensor, src=peer)
torch.cuda.synchronize(); dist.barrier()

times = []
for _ in range(ITERS):
    dist.barrier(); t0 = time.time()
    if rank == 0: dist.send(tensor, dst=peer)
    else:         dist.recv(tensor, src=peer)
    torch.cuda.synchronize(); dist.barrier()
    times.append(time.time() - t0)

if rank == 0:
    avg = sum(times) / len(times)
    print(f"RESULT bw={nbytes/avg/1e9:.2f}GB/s avg_time={avg*1000:.1f}ms", flush=True)
dist.destroy_process_group()
```

Key logs (confirming GPUDirect RDMA and the adjacent NIC; example GPU0->mlx5_0):

```
NCCL INFO NCCL_IB_HCA set to =mlx5_0
NCCL INFO Bootstrap: Using eth0:10.154.7.232<0>
NCCL INFO NET/IB : Using [0]mlx5_0:1/RoCE [RO]; OOB eth0:10.154.7.232<0>
NCCL INFO DMA-BUF is available on GPU device 0
```

Results: all 64 pairs succeeded, bandwidth 43.4 - 48.6 GB/s, average 47.9, most around 48.4 GB/s — slightly higher
than the 46.4 GB/s host-memory ib_write_bw result (section 2.4), confirming GPUDirect works and GPU memory reaches
the NIC directly. The GPU3 column (receiver NIC `mlx5_6`) is slightly lower overall (~46 GB/s); all other rows and
columns are uniform.

Table: rows are pod A's GPUs (source), columns are pod B's GPUs (destination); each cell is the average bandwidth
of the 16 GB transfer (GB/s).

| Src \ Dst | GPU0 | GPU1 | GPU2 | GPU3 | GPU4 | GPU5 | GPU6 | GPU7 |
|---|---|---|---|---|---|---|---|---|
| GPU0 | 48.4 | 48.4 | 48.4 | 47.9 | 48.4 | 48.4 | 48.4 | 48.5 |
| GPU1 | 48.4 | 48.4 | 48.3 | 46.7 | 48.4 | 48.5 | 48.4 | 47.8 |
| GPU2 | 48.4 | 48.4 | 48.4 | 47.0 | 48.4 | 48.4 | 48.4 | 46.0 |
| GPU3 | 48.4 | 48.4 | 48.4 | 45.8 | 48.4 | 43.4 | 48.5 | 48.4 |
| GPU4 | 48.4 | 48.5 | 48.4 | 48.0 | 48.2 | 47.4 | 48.5 | 47.5 |
| GPU5 | 48.4 | 48.4 | 48.4 | 44.8 | 48.4 | 47.0 | 48.6 | 48.3 |
| GPU6 | 48.4 | 48.4 | 48.3 | 43.6 | 48.2 | 46.3 | 48.6 | 48.6 |
| GPU7 | 48.4 | 48.4 | 48.4 | 45.8 | 48.4 | 48.0 | 48.1 | 48.0 |

<a id="sec-2-6"></a>
### 2.6 Cross-Pod PyTorch AllReduce (4 pods x 8 GPUs = 32 GPUs, dual plane)
[↑ Back to contents](#toc)

Purpose: run AllReduce across 4 pods (each with 8 GPUs + 16 NICs; every GPU has two PCI-adjacent rails: `mlx5_[2n]`
on the even plane and `mlx5_[2n+1]` on the odd plane) and make full use of the cross-node bandwidth of both planes
(all 16 NICs participating).

Pre-checks: even-plane connectivity between all node pairs (12 fabric0 pings, all OK); `/dev/shm` memory-backed
volume mounted.

Method:

- `torchrun --nnodes=4 --nproc_per_node=8`, `world_size=32`; OOB over eth0, `MASTER_ADDR` = node_rank 0's (pod 0's)
  eth0 IP.
- 16 GB per iteration, 2 warmups + 5 timed iterations, averaged; reported per nccl-tests convention as `algbw`
  (= size/time) and `busbw` (= algbw x 2(n-1)/n, n=32).
- NCCL version 2.29.7+cuda13.2 (shipped with the pytorch 2.13.0 image).

Environment variables (the configuration used for this section's results, also the recommended one):

```bash
NCCL_SOCKET_IFNAME=eth0    # OOB (bootstrap/rendezvous) over the pod's default network
NCCL_IB_GID_INDEX=3        # RoCEv2 GID (GID[3] = the NIC's ULA address)
NCCL_IB_TC=104             # critical: the fabric's QoS relies on the TC marking of RoCE traffic
NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15
                           # all 16 NICs (dual plane), natural order; '=' prefix for exact matching
                           # (prevents mlx5_1 from prefix-matching mlx5_10..19)
```

- **`NCCL_IB_TC=104` is mandatory**: without it RoCE traffic is forwarded as best-effort; under high concurrency
  this triggers switch congestion/packet loss, and RDMA retransmissions drag the effective bandwidth down — the
  higher the concurrency, the worse the degradation. Measured (with vs. without):

  | Concurrency | Without TC | With TC=104 | Recovered to plane ceiling |
  |---|---|---|---|
  | Dual plane, 16 NICs (768 GB/s aggregate ceiling) | ~32 GB/s (4%) | 609 - 642 GB/s | 82 - 84% |
  | Single plane, 8 NICs (384 GB/s aggregate ceiling) | 165 - 182 GB/s (about half) | 351 GB/s | 91% |

  Conclusion: set it at any scale; a single plane merely degrades more gently, it is not unaffected.
- **Not needed**: `NCCL_CROSS_NIC` (default 2 — prefer the same NIC for the same ring/tree, already a good fit for
  rail-optimized fabrics) and `NCCL_NET_DISABLE_INTRA` (default 0; intra-node NVLink P2P is always faster than the
  fabric detour, and setting it to 1 made no difference in testing). Both defaults were verified in the NCCL 2.29.7
  source: `NCCL_PARAM(CrossNic, "CROSS_NIC", 2)` (src/graph/search.cc) and
  `NCCL_PARAM(NetDisableIntra, "NET_DISABLE_INTRA", 0)` (src/graph/paths.cc).

Launch commands (one per pod; `MASTER_ADDR` = pod 0's eth0 IP `10.154.7.232`; start node_rank 1-3 in the background
first, then node_rank 0 — the RESULT line prints on node_rank 0's foreground):

```bash
# Pod-1 (8-gpu-16-fabric-pod-1, node_rank=1, background)
kubectl exec 8-gpu-16-fabric-pod-1 -- bash -c '
nohup env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=1 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py >/root/ar_node1.log 2>&1 &'

# Pod-2 (8-gpu-16-fabric-pod-2, node_rank=2, background)
kubectl exec 8-gpu-16-fabric-pod-2 -- bash -c '
nohup env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=2 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py >/root/ar_node2.log 2>&1 &'

# Pod-3 (8-gpu-16-fabric-pod-3, node_rank=3, background)
kubectl exec 8-gpu-16-fabric-pod-3 -- bash -c '
nohup env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=3 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py >/root/ar_node3.log 2>&1 &'

# Pod-0 (8-gpu-16-fabric-pod-0, node_rank=0, foreground, prints the RESULT line)
kubectl exec 8-gpu-16-fabric-pod-0 -- bash -c '
env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=0 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py'
```

Notes: `--master_addr/--master_port` must be identical in all four commands; `NCCL_DEBUG=INFO` can be dropped (it
was only used to capture logs); the node_rank 1-3 processes are backgrounded with `nohup ... &` and cleaned up
afterwards with `pkill -f ar.py`.

Test script (`/root/ar.py`, identical on all 4 pods):

```python
import os, time, torch
import torch.distributed as dist

SIZE_GB, WARMUP, ITERS = 16, 2, 5

local_rank = int(os.environ["LOCAL_RANK"])
world = int(os.environ["WORLD_SIZE"])
torch.cuda.set_device(local_rank)
device = torch.device(f"cuda:{local_rank}")
dist.init_process_group(backend="nccl")

nbytes = SIZE_GB * 1024**3
tensor = torch.full((nbytes // 4,), 1.0, dtype=torch.float32, device=device)

for _ in range(WARMUP):
    dist.all_reduce(tensor, op=dist.ReduceOp.SUM)
torch.cuda.synchronize(); dist.barrier()

times = []
for _ in range(ITERS):
    torch.cuda.synchronize(); dist.barrier()
    t0 = time.time()
    dist.all_reduce(tensor, op=dist.ReduceOp.SUM)
    torch.cuda.synchronize(); dist.barrier()
    times.append(time.time() - t0)

avg = sum(times) / len(times)
algbw = nbytes / avg / 1e9
busbw = algbw * 2 * (world - 1) / world
if int(os.environ["RANK"]) == 0:
    print(f"RESULT size={SIZE_GB}GB avg_time={avg*1000:.1f}ms "
          f"algbw={algbw:.2f}GB/s busbw={busbw:.2f}GB/s", flush=True)
dist.destroy_process_group()
```

Results (16 HCAs, dual plane + `NCCL_IB_TC=104`):

| Configuration | avg_time (ms) | algbw (GB/s) | busbw (GB/s) |
|---|---|---|---|
| 16 HCAs + `NCCL_IB_TC=104` | 51.8 | 331.6 | **642.5** |

Notes:

- busbw 609 - 642 GB/s (4 runs, mean ~627, per-run variation about 5%), i.e. ~82 - 84% of the dual-plane
  cross-node aggregate ceiling (8 NIC pairs x 96 GB/s = 768 GB/s).
- No tuning tried exceeded this configuration: `NCCL_CROSS_NIC=1` (623) and `=0` (589) are below the default of 2;
  `NCCL_IB_FIFO_TC=192` fluctuates heavily (524 - 652, mean below baseline); a single plane (8 HCAs + TC) reaches
  351 GB/s (91% of the single-plane ceiling of 384, but barely more than half of the dual-plane figure).
- NCCL binds each GPU's two cross-plane NICs into a composite virtual device (`NET/IB/16-23`; a single pair
  measured 96 GB/s, so the 2x aggregation works); channels run over the composite devices.
- GPUDirect RDMA throughout (`via NET/IB/*/GDRDMA`, `DMA-BUF is available`).

Sample log (16 HCAs + TC=104; ring edges of channel 00 — `0[0] -> 16[0]` means node0 GPU0 to node2 GPU0):

```
NCCL INFO NCCL version 2.29.7+cuda13.2
NCCL INFO NET/IB : Using [0]mlx5_0:1/RoCE [1]mlx5_1:1/RoCE ... [15]mlx5_15:1/RoCE [RO]; OOB eth0:10.154.7.232<0>
NCCL INFO Channel 00/0 : 0[0] -> 16[0] [send] via NET/IB/16/GDRDMA
NCCL INFO Channel 00/0 : 1[1] -> 9[1] [send] via NET/IB/17/GDRDMA
NCCL INFO Connected all rings, use ring PXN 0 GDR 1
```

<a id="sec-2-7"></a>
### 2.7 Host-Side Restoration Verification After Workload Deletion
[↑ Back to contents](#toc)

Purpose: after deleting `test-workload.yaml`, verify that the fabric NICs are cleanly returned from the pod netns
to the host — interfaces, VRF attachment, IPv6 addresses, and VRF routes all restored to the pre-deployment state
of the "DOKS Worker basic checks" (section 1.1); the mirror image of section 2.1 (host-side NIC handover
verification).

Method:

```bash
kubectl delete -f test-workload.yaml
kubectl get pods -l app=8-gpu-16-fabric-pod   # expect: No resources found
```

Then check on each GPU node's host (expectations identical to section 1.1):

| # | Check item | Expected |
|---|---|---|
| 1 | fabric interfaces | `fabric0..15` back on the host, `UP`, MTU 4200 |
| 2 | VRF attachment | `fabricN`'s master is `vrf-fabricN`, table number `100+N` |
| 3 | IPv6 addresses | identical to pre-deployment (e.g. fabric0 on 3o75ng: `fd02:0:400:521::1`) |
| 4 | VRF routes | the interface's `/64` connected route + `fd02::/24 via ::2 onlink` |
| 5 | Gateway connectivity | `ping -6 -I fabricN` succeeds |
| 6 | GPU | 8 GPUs |

Key commands (run on each GPU node's host):

```bash
ip -br link | grep -c "^fabric.*UP"              # 1. expect 16
cat /sys/class/net/fabricN/mtu                   # 1. 4200
ip -d link show fabricN | grep -oE "master [^ ]+|vrf_slave table [0-9]+"   # 2. master vrf-fabricN, table 100+N
ip -6 -br addr show fabricN scope global         # 3. identical to pre-deployment
ip -6 route show vrf vrf-fabricN                 # 4. /64 + fd02::/24 onlink
ping -6 -I fabricN -c 3 <gateway>                 # 5.
nvidia-smi -L | wc -l                             # 6. expect 8
```

Results: all 4 nodes fully restored; the per-NIC check (interface UP + VRF attachment + table number + onlink
route + address) passed 16/16; fabric0 addresses verified one by one against pre-deployment; all gateway pings
succeeded:

| Node | fabric UP | Per-NIC check | fabric0 address (= pre-deployment) | Gateway ping | GPU |
|---|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | 16/16 | 16/16 | `fd02:0:400:521::1` | OK | 8 |
| rs-b300x8-gpu-pool-3o7tzg | 16/16 | 16/16 | `fd02:0:400:520::1` | OK | 8 |
| rs-b300x8-gpu-pool-3o7wq3 | 16/16 | 16/16 | `fd02:0:400:527::1` | OK | 8 |
| rs-b300x8-gpu-pool-3o7wq8 | 16/16 | 16/16 | `fd02:0:400:525::1` | OK | 8 |

Notes:

- **IP-preserving works in both directions**: addresses/routes are preserved when handed into a pod (section 2.2)
  and likewise when returned to the host — fabric0's address is unchanged over the whole
  host -> pod -> host lifecycle.
- The mirror image of section 2.1: that section verifies "host stripped after handover into pods", this one
  verifies "host restored after pod deletion"; together they cover the CNI plugin's full lifecycle.
- The gateway pings here send only 3 packets without flushing the neighbor table (so they include first-packet
  neighbor discovery); the average RTT of 0.156 - 0.165 ms is higher than section 1.2's flushed 20-packet
  measurement (0.074 - 0.106 ms), which is expected.


<a id="sec-3"></a>
## 3. MPI Operator AllReduce Test
[↑ Back to contents](#toc)

Purpose: re-run the AllReduce with the community-standard MPI Operator and the official nccl-tests
`all_reduce_perf` binary, and compare against section 2.6 (torchrun + a PyTorch script) under an identical
configuration.
Precondition: section 2.7 has already deleted `test-workload.yaml`, so all GPUs are free (the MPI Operator
experiment requires the GPUs to be freed first).

Deploy the MPI Operator (v0.4.0):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubeflow/mpi-operator/v0.4.0/deploy/v2beta1/mpi-operator.yaml
```

```
namespace/mpi-operator created
customresourcedefinition.apiextensions.k8s.io/mpijobs.kubeflow.org created
...
deployment.apps/mpi-operator created

$ kubectl get pods -n mpi-operator
NAME                            READY   STATUS    RESTARTS   AGE
mpi-operator-65474ddc85-b2rdl   1/1     Running   0          2m16s    # runs on the CPU node
```

MPIJob definition: `allreduce-4-b300x8-16-fabric.yaml` in this directory. Key points:

- 4 workers x 8 GPUs (`slotsPerWorker: 8`, `-np 32`); the launcher runs on the CPU node and starts
  `/opt/nccl-tests/build/all_reduce_perf` on the workers over SSH (port 2222).
- Workers attach all 16 NADs (`roce-net-fabricN@fabricN`); resources `nvidia.com/gpu: 8` + `rdma/fabricN: 100`.
- **The NCCL environment is identical to section 2.6**: `NCCL_SOCKET_IFNAME=eth0`, `NCCL_IB_GID_INDEX=3`,
  `NCCL_IB_HCA==` (all 16, natural order), `NCCL_IB_TC=104`; everything else default.
- Test parameters: `all_reduce_perf -b 8 -e 16G -f 2 -g 1 -w 5 --iters 100` (sizes 8B - 16G, factor-2 steps).
- `cleanPodPolicy: Running`: workers are cleaned up automatically when the job finishes; the launcher goes
  `Completed` and is kept for reading the logs.

Key commands:

```bash
# Create the test job
$ kubectl apply -f allreduce-4-b300x8-16-fabric.yaml
mpijob.kubeflow.org/mpi-multus-b300x8 created

# Expect 5 pods: launcher (CPU node) + 4 workers (one per GPU node)
$ kubectl get pods -l training.kubeflow.org/job-name=mpi-multus-b300x8 -o wide
NAME                               READY   STATUS    RESTARTS   AGE    IP            NODE
mpi-multus-b300x8-launcher-wk6sd   1/1     Running   0          117s   10.154.0.46   rs-cpu-pool-3xk0m8
mpi-multus-b300x8-worker-0         1/1     Running   0          117s   10.154.7.50   rs-b300x8-gpu-pool-3o7wq8
mpi-multus-b300x8-worker-1         1/1     Running   0          117s   10.154.5.161  rs-b300x8-gpu-pool-3o7wq3
mpi-multus-b300x8-worker-2         1/1     Running   0          117s   10.154.8.126  rs-b300x8-gpu-pool-3o75ng
mpi-multus-b300x8-worker-3         1/1     Running   0          117s   10.154.7.202  rs-b300x8-gpu-pool-3o7tzg

# All results are printed in the launcher's log (the launcher going Completed after the run is normal, not an error)
$ kubectl logs mpi-multus-b300x8-launcher-wk6sd

# Clean up (before re-running you must delete first, then apply again; do not re-apply the same MPIJob name directly)
$ kubectl delete -f allreduce-4-b300x8-16-fabric.yaml
```

Key logs (from the launcher log, confirming the environment and both planes):

```
NCCL version 2.29.7+cuda13.2
NCCL INFO NET/IB : Using [0]mlx5_0:1/RoCE [1]mlx5_1:1/RoCE ... [15]mlx5_15:1/RoCE [RO]; OOB eth0:...
NCCL INFO TUNER/Plugin: Using SPCX (v5)          # this image's NCCL ships the SPCX tuner
NCCL INFO 32 coll channels, 32 collnet channels, 32 nvls channels, 32 p2p channels, 8 p2p channels per peer
NCCL INFO Connected all trees
```

Results (out-of-place, 32 ranks, validation `Out of bounds values : 0 OK`):

| size | time (us) | algbw (GB/s) | busbw (GB/s) |
|---|---|---|---|
| 4M | 156.7 | 26.77 | 51.86 |
| 8M | 242.6 | 34.58 | 67.01 |
| 16M | 445.6 | 37.65 | 72.95 |
| 32M | 471.4 | 71.19 | 137.93 |
| 64M | 551.7 | 121.63 | 235.66 |
| 128M | 690.8 | 194.30 | 376.45 |
| 256M | 1048.3 | 256.07 | 496.13 |
| 512M | 1656.9 | 324.02 | 627.79 |
| 1G | 2982.1 | 360.06 | 697.62 |
| 2G | 5504.1 | 390.16 | 755.94 |
| 4G | 10923 | 393.19 | 761.80 |
| 8G | 21815 | 393.76 | 762.91 |
| **16G** | **43305** | **396.72** | **768.64** |

(The full output contains all 32 sizes from 8B to 16G plus the in-place columns; in-place 16G busbw is 764.00,
consistent with out-of-place. `allreduce-4-nodes.log` in this directory is the complete raw log of a re-run, 16G
busbw 769.05, consistent with this table.)

Notes:

- **16G busbw 768.64 GB/s — about 100% of the dual-plane cross-node aggregate ceiling (8 NIC pairs x ~96 GB/s =
  768 GB/s)**: the bandwidth of both planes and all 16 rails is fully utilized.
- **Comparison with section 2.6**: under the same NCCL environment, nccl-tests is about 20% faster than torchrun +
  the PyTorch script (642.5 GB/s). The difference comes from the runtime: the coreweave image's NCCL build enables
  the **SPCX tuner (v5) and NVLS** (32 nvls channels; intra-node traffic uses NVLink SHARP), which the NCCL build
  bundled with the PyTorch image lacks. So 2.6's 642 is not a fabric ceiling — it is the result of the PyTorch
  image's NCCL running without the tuner.
- **SPCX = Spectrum-X**: the official NVIDIA NCCL plugin found in the image at `/opt/hpcx/nccl_spectrum-x_plugin/`
  (Spectrum-X is NVIDIA's adaptive-routing Ethernet switching platform). It provides both a net plugin and a tuner;
  when NCCL cannot find an external `libnccl-tuner.so` it loads the built-in tuner from the net plugin library
  (that is why the log shows "Could not find ..." followed by "Using SPCX"). Only its tuner was used here; the
  transport layer is still the standard NET/IB.
- `Avg bus bandwidth: 184.0` is the average over all 32 sizes (dragged down by the small sizes) and is not
  meaningful; comparisons should use the large-size endpoint (16G).
- Workers are cleaned up automatically by `cleanPodPolicy: Running` when the job finishes; the launcher stays
  `Completed` so its logs can still be read with `kubectl logs`.
