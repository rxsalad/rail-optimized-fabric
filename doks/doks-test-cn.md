# DOKS 上的 Rail-Optimized GPU Fabric

测试集群:区域 `mkc1`,1 个 CPU 节点 + 4 个 B300x8 GPU 节点(每节点 8 GPU + 16 块 RDMA 网卡)。
所有命令都在跳板机 `nuc` 上执行(kubectl context:`do-mkc1-rs-mkc1-unification`)。

本目录的文件:

| 文件 | 用途 |
|---|---|
| `daemonset.yaml` | 在每个节点上安装 `ip-preserving-host-device` CNI 插件 |
| `network-attachments.yaml` | 16 个 NAD:`roce-net-fabric0..15`,每块 RDMA 网卡一个 |
| `test-workload.yaml` | StatefulSet,4 个 Pod(每个 GPU 节点一个),每个 Pod 8 GPU + 16 个 fabric 网卡 |
| `allreduce-4-b300x8-16-fabric.yaml` | MPIJob(第 3 章):4 worker x 8 GPU + 16 NAD 的 nccl-tests AllReduce |
| `allreduce-4-nodes.log` | 第 3 章测试的完整原始日志(launcher,4402 行) |

当前的 GPU 节点(节点名对应的物理 server 来自查询接口 `http://192.168.68.203:8000/fde_lookup?droplet=<节点名>`):

| 节点 | Server | 公网 IP | 内网 IP |
|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | mkc1node436 | 201.79.41.35 | 10.132.0.9 |
| rs-b300x8-gpu-pool-3o7tzg | mkc1node437 | 201.79.46.16 | 10.132.0.17 |
| rs-b300x8-gpu-pool-3o7wq3 | mkc1node431 | 165.245.197.47 | 10.132.0.5 |
| rs-b300x8-gpu-pool-3o7wq8 | mkc1node433 | 165.245.197.60 | 10.132.0.12 |


<a id="toc"></a>
## 目录

- [1. 创建 DOKS 集群和基础验证](#sec-1)
  - [1.1 DOKS Worker 基本检测](#sec-1-1)
  - [1.2 网关 Ping 测试](#sec-1-2)
  - [1.3 同节点 16x16 Ping](#sec-1-3)
  - [1.4 跨节点 16x16 Ping](#sec-1-4)
- [2. 业务测试](#sec-2)
  - [2.1 主机侧网卡移交验证](#sec-2-1)
  - [2.2 Pod 基本检测](#sec-2-2)
  - [2.3 跨 Pod 16x16 Ping](#sec-2-3)
  - [2.4 Pod 内 RDMA 带宽测试(ib_write_bw)](#sec-2-4)
  - [2.5 Pod 间 PyTorch GPU-to-GPU RDMA(NCCL)](#sec-2-5)
  - [2.6 Pod 间 PyTorch AllReduce(4 Pod x 8 GPU = 32 卡,双平面)](#sec-2-6)
  - [2.7 删除负载后主机侧恢复验证](#sec-2-7)
- [3. MPI Operator AllReduce 测试](#sec-3)

---

<a id="sec-1"></a>
## 1. 创建 DOKS 集群和基础验证
[↑ 回到目录](#toc)

``` bash
# 1. 创建集群(GPU 节点使用 fabric-contracted 规格)
$ doctl kubernetes cluster create rs-mkc1-unification \
  --region mkc1 \
  --version 1.36.0-do.2 \
  --node-pool "name=rs-cpu-pool;size=s-4vcpu-16gb-320gb-intel;count=1" \
  --node-pool "name=rs-gpu-pool;size=gpu-b300x8-2304gb-lc-fabric-contracted;count=4" \
  --tag "rs-test"

# 2. 等待 5 个节点全部 Ready
$ kubectl get nodes -o wide

# 3. 下载 kubeconfig
$ doctl kubernetes cluster kubeconfig save rs-mkc1-unification 
Notice: Adding cluster credentials to kubeconfig file found in "/root/.kube/config"
Notice: Setting current-context to do-mkc1-rs-mkc1-unification
```

<a id="sec-1-1"></a>
### 1.1 DOKS Worker 基本检测
[↑ 回到目录](#toc)

检查对象:4 个 GPU 节点(宿主机上,没有运行 Pod,网卡都在宿主机命名空间里)。每个节点应有:

| # | 检查项 | 期望 |
|---|---|---|
| 1 | GPU | 8 块 B300 SXM6 |
| 2 | fabric 网卡 | `fabric0..15` 共 16 块,`operstate=up`、`carrier=1`、MTU 4200 |
| 3 | VRF | 16 个 `vrf-fabricN`,`fabricN` 的 master 是 `vrf-fabricN`,路由表号 `100+N` |
| 4 | VRF 路由 | 每个 VRF 里有本接口 `/64` 直连路由,和一条 `fd02::/24 via <本接口 /64 的 ::2> onlink` |
| 5 | RDMA 设备 | `mlx5_N` 对应 `fabricN`(N=0..15),`ACTIVE` / `LINK_UP`,链路层 Ethernet(RoCE) |
| 6 | GID | `GID[3]` 类型为 RoCE v2,值等于该接口的 IPv6 地址,网络设备为 `fabricN` |
| 7 | 网关连通 | 每块网卡能 ping 通自己的网关(`::2`),邻居状态 `REACHABLE` |

关键命令(在每个 GPU 节点的宿主机上执行,`ssh root@<公网 IP>`):

```bash
nvidia-smi -L | wc -l                                  # 1. 期望 8
ip -br link | grep -c "^fabric.*UP"                    # 2. 期望 16
cat /sys/class/net/fabricN/{operstate,carrier,mtu}     # 2. up / 1 / 4200
ip -br link show type vrf | grep -c vrf-fabric         # 3. 期望 16
ip -d link show fabricN | grep -oE "master [^ ]+|vrf_slave table [0-9]+"   # 3. master vrf-fabricN, table 100+N
ip -6 route show vrf vrf-fabricN                       # 4. 见下
rdma link show | grep "mlx5_N/"                        # 5. ACTIVE / LINK_UP, netdev fabricN
ibv_devinfo -d mlx5_N -v | grep -E "state:|link_layer|GID"   # 5/6. PORT_ACTIVE、Ethernet、GID[3]
ping -6 -I fabricN -c 5 <网关>                          # 7. 必须带 -I(VRF)
```

样例输出(`rs-b300x8-gpu-pool-3o75ng`,fabric0):

```
$ nvidia-smi -L
GPU 0: NVIDIA B300 SXM6 PC (UUID: GPU-21c19f88-...)
GPU 1: NVIDIA B300 SXM6 PC (UUID: GPU-68bfe4c5-...)
...(共 8 块)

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

结果(4 个节点:每个节点 GPU 8 块;逐块网卡校验检查表第 2-7 项共 6 类条件,全部通过,没有失败项):

| 节点 | Server | GPU | 接口 UP | VRF | VRF 路由 | RDMA ACTIVE | GID[3] | 网关 ping |
|---|---|---|---|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | mkc1node436 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| rs-b300x8-gpu-pool-3o7tzg | mkc1node437 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| rs-b300x8-gpu-pool-3o7wq3 | mkc1node431 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| rs-b300x8-gpu-pool-3o7wq8 | mkc1node433 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |

网关 ping:每块网卡 5/5 收到,RTT 约 0.10-0.15 ms(快速粗测,含首包邻居发现;清邻居表后 20 包精测见 1.2 节,平均 0.074 - 0.106 ms),邻居状态都是 `REACHABLE`。

说明:

- **网络段**:这套集群里每个节点的 fabric 地址格式是 `fd02:<0|1>:<leaf>:<节点>::1/64`(`<0|1>` 偶数号网卡为 0,奇数号为 1),网关是同一 `/64` 里的 `::2`。
  每个 VRF 里的汇总路由是 `fd02::/24`,不是之前 lab guide 里的 `fd02::/32`。
- **GID**:`GID[3]`(RoCE v2)就是网卡的 IPv6 地址,做 RDMA 测试时用 `-x 3` / `NCCL_IB_GID_INDEX=3`。
- **设备数**:`ibv_devices` 共 20 个:`mlx5_0..15` 是 16 块 fabric 网卡,`mlx5_16..19` 是另外 4 个端口(链路层 InfiniBand,不属于 fabric)。
  做 NCCL 测试时 `NCCL_IB_HCA` 要用精确匹配(开头加一个 `=`,如 `NCCL_IB_HCA==mlx5_0,mlx5_1`),否则 `mlx5_1` 会前缀匹配到 `mlx5_10..19`。
- **VRF**:跨节点路由只在各自的 VRF 表里,不在 main 表,所以 `ping` 必须带 `-I fabricN`,不带会报 `Network is unreachable`。
- **接口状态的含义**:这些网卡是 SR-IOV VF,`UP` 和 `Link detected` 只代表 VF 的状态,不能证明到 leaf 的物理链路是通的,所以第 7 项网关 ping 不能省。

<a id="sec-1-2"></a>
### 1.2 网关 Ping 测试
[↑ 回到目录](#toc)

目的:每个 GPU 节点上,从每块 fabric 接口 ping 它自己的 leaf 网关,记录丢包和 RTT,确认每个接口到 leaf 的连通和时延。

方法(在每个 GPU 节点的宿主机上执行,没有运行 Pod;4 个节点同时测):

```bash
# 对 fabric0..15 逐块执行:先清邻居表,再 ping 20 个包(间隔 0.2 s)
for n in $(seq 0 15); do
  a=$(ip -6 -br addr show fabric$n scope global | awk '{print $3}' | cut -d/ -f1); gw=${a%::1}::2   # 网关 = 接口 /64 里的 ::2
  ip -6 neigh flush dev fabric$n
  ping -6 -I fabric$n -c 20 -i 0.2 -W 1 -q $gw          # 必须带 -I(每块网卡在各自的 VRF 里)
done
```

结果摘要:

- **丢包**:64 块接口(4 节点 x 16)全部 0% 丢包。
- **RTT**:最小 0.044 ms,最大 0.346 ms,64 块接口平均值的均值 0.088 ms(单个接口的平均值范围 0.074 - 0.106 ms)。
- **最大值**:单次 RTT 最大的是 3o7wq8 (mkc1node433) 的 fabric15,0.346 ms。其余接口的最大值都在 0.3 ms 以下;每个接口 20 个包的标准差(mdev)在 0.022 - 0.063 ms 之间,max 是个别包的抖动,平均值才反映常态。

| 节点 | Server | 最小 (ms) | 平均 (ms) | 最大 (ms) |
|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | mkc1node436 | 0.057 | 0.095 | 0.262 |
| rs-b300x8-gpu-pool-3o7tzg | mkc1node437 | 0.053 | 0.084 | 0.225 |
| rs-b300x8-gpu-pool-3o7wq3 | mkc1node431 | 0.044 | 0.083 | 0.227 |
| rs-b300x8-gpu-pool-3o7wq8 | mkc1node433 | 0.053 | 0.091 | 0.346 |

完整结果(只列 1 个节点 rs-b300x8-gpu-pool-3o75ng,每块接口 20 个包,RTT 单位 ms):

| 节点 | Server | 接口 | 本地地址 | 网关 | 丢包 | min | avg | max | mdev |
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
### 1.3 同节点 16x16 Ping
[↑ 回到目录](#toc)

目的:验证同一节点内 16 块 fabric 接口之间的连通性,这种情况下流量会通过 Spine Layer。Rail-Optimized fabric 采用 2 个独立的物理平面:
偶数号接口 `fabric0/2/4/6/8/10/12/14`(地址第 2 段为 `0`)和奇数号接口 `fabric1/3/5/7/9/11/13/15`(地址第 2 段为 `1`)分属两个平面,
**平面之间不互通,属于正常设计,不是故障**。只测 1 个节点(rs-b300x8-gpu-pool-3o75ng)。

方法(在该节点宿主机上执行;源和目的都是本节点的 16 块接口;`/tmp/local.txt` 是本节点 16 块接口的 `编号 地址`,每行一块):

```bash
for i in $(seq 0 15); do
  while read j addr; do
    [ "$i" = "$j" ] && continue               # 跳过自己 ping 自己,不测
    ping -6 -I fabric$i -c 1 -W 2 -q $addr   # 必须带 -I(源接口在各自的 VRF 里)
  done < /tmp/local.txt
done
```

结果:240 对(16x16 去掉自己 ping 自己的 16 对)中 112 对通、128 对不通:

- **通**:接口编号**奇偶相同**的 112 对(偶对偶、奇对奇)。同平面不同接口之间 RTT 约 0.060 - 0.150 ms,是网络往返的量级,说明跨 fabric 接口的流量是经 leaf 上 Spine Layer 绕回的,不是本机直通。
- **不通**:奇偶**不同**的 128 对,全部不通,没有一个例外。原因:fabric 的两个物理平面互相隔离,属正常。

表格:行是源接口,列是目的接口(都是本节点的接口),单元格是单个包的 RTT(ms);`X` 表示不通,`-` 表示自己 ping 自己(不测)。

| 源 \ 目的 | f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 | f8 | f9 | f10 | f11 | f12 | f13 | f14 | f15 |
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
### 1.4 跨节点 16x16 Ping
[↑ 回到目录](#toc)

目的:验证 fabric 接口之间的跨节点连通性。选 2 个节点:节点 A rs-b300x8-gpu-pool-3o75ng (mkc1node436),节点 B rs-b300x8-gpu-pool-3o7tzg (mkc1node437);
节点 A 的每块 fabric 接口(源,16 块)向节点 B 的每块 fabric 接口(目的,16 块)各 ping 1 次,共 256 对,方向 A 到 B。
跨节点没有自己 ping 自己,256 对全部有效。与 1.3 节相同,偶数/奇数接口分属两个物理平面,平面之间不互通。

方法(在节点 A 的宿主机上执行;`/tmp/dst.txt` 是节点 B 的 16 块接口的 `编号 地址`,每行一块):

```bash
for i in $(seq 0 15); do
  while read j addr; do
    ping -6 -I fabric$i -c 1 -W 2 -q $addr   # 必须带 -I(源接口在各自的 VRF 里)
  done < /tmp/dst.txt
done
```

结果:256 对中 128 对通、128 对不通,与同节点测试(1.3 节)规律完全一致:

- **通**:接口编号**奇偶相同**的 128 对(偶对偶、奇对奇)。包括同号(如 fabric0 到 fabric0,同一 rail)和同平面不同号(如 fabric0 到 fabric2),单个包 RTT:最小 0.075 ms,平均约 0.110 ms,最大 0.155 ms,与同节点跨接口(1.3 节)的量级相当。
- **不通**:奇偶**不同**的 128 对,全部不通,没有一个例外。原因同 1.3 节:fabric 的两个物理平面互相隔离,属正常设计。

表格:行是节点 A 的源接口,列是节点 B 的目的接口,单元格是单个包的 RTT(ms);`X` 表示不通。

| 源 \ 目的 | f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 | f8 | f9 | f10 | f11 | f12 | f13 | f14 | f15 |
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
## 2. 业务测试
[↑ 回到目录](#toc)

步骤:安装 Multus -> 安装 CNI 插件 -> 创建 NAD -> 部署负载 -> 进行测试。
顺序不能乱:NAD 依赖 Multus(CRD)和插件二进制,Pod 依赖 NAD。

``` bash
# 1. Multus(thick 版)- 负责挂载 NAD 定义的附加网卡
$ kubectl apply -f https://raw.githubusercontent.com/k8snetworkplumbingwg/multus-cni/master/deployments/multus-daemonset-thick.yml

# 2. CNI 插件:把 RDMA 网卡移入 Pod,并保留其 IPv6 ULA 地址和路由
$ kubectl apply -f daemonset.yaml

# 期望 DESIRED = READY = 5(所有节点,含 CPU 节点)
$ kubectl get ds -n kube-system ip-preserving-host-device-cni

# 3. NAD(期望 16 个:kubectl get net-attach-def)
$ kubectl apply -f network-attachments.yaml

# 4. 创建测试业务
$ kubectl apply -f test-workload.yaml

$ kubectl get pods -o wide
NAME                    READY   STATUS    RESTARTS   AGE     IP             NODE                        NOMINATED NODE   READINESS GATES
8-gpu-16-fabric-pod-0   1/1     Running   0          11m     10.154.7.232   rs-b300x8-gpu-pool-3o7tzg   <none>           <none>
8-gpu-16-fabric-pod-1   1/1     Running   0          8m46s   10.154.7.117   rs-b300x8-gpu-pool-3o7wq8   <none>           <none>
8-gpu-16-fabric-pod-2   1/1     Running   0          6m30s   10.154.8.78    rs-b300x8-gpu-pool-3o75ng   <none>           <none>
8-gpu-16-fabric-pod-3   1/1     Running   0          3m51s   10.154.5.167   rs-b300x8-gpu-pool-3o7wq3   <none>           <none>
```

<a id="sec-2-1"></a>
### 2.1 主机侧网卡移交验证
[↑ 回到目录](#toc)

目的:Pod 创建并挂载 16 个 NAD 后,验证 16 块 fabric 网卡连同 IPv6 地址、VRF 归属、VRF 路由一起从宿主机 netns 移入 Pod netns——
与「DOKS Worker 基本检测」(第 1.1 节)的部署前状态对照,宿主机只留下空壳的 `vrf-fabricN` 设备。

检查对象:4 个 GPU 节点的宿主机(`ssh root@<公网 IP>`)。每个节点应有:

| # | 检查项 | 期望 |
|---|---|---|
| 1 | fabric 接口 | `fabric0..15` 全部不在宿主机(`ip -br link` 无 fabric 输出) |
| 2 | VRF 设备 | 16 个 `vrf-fabricN` 仍存在,但均为空壳(无 slave 设备) |
| 3 | VRF 路由 | `ip -6 route show vrf vrf-fabricN` 为空(路由随网卡移入 Pod) |
| 4 | main 表 | 无任何 `fd02` 路由 |

关键命令(在每个 GPU 节点的宿主机上执行):

```bash
ip -br link | grep fabric                         # 1. 期望无输出
ip -br link show type vrf | grep -c vrf-fabric    # 2. 期望 16
ip -6 route show vrf vrf-fabricN                  # 3. 期望无输出
ip -6 route show | grep -c fd02                   # 4. 期望 0
```

样例输出(`rs-b300x8-gpu-pool-3o75ng`):

```
$ ip -br link | grep fabric
(无输出:16 块 fabric 网卡都已移入 Pod netns)

$ ip -br link show type vrf | head -2
vrf-fabric4      UP             22:8e:e9:09:fc:90 <NOARP,MASTER,UP,LOWER_UP>
vrf-fabric11     UP             a2:cb:f6:92:88:4c <NOARP,MASTER,UP,LOWER_UP>
...

$ ip -6 route show vrf vrf-fabric0
(无输出:VRF 路由表已随网卡一起移入 Pod)

$ ip -6 route show | grep -c fd02
0
```

结果:4 个节点全部通过,状态完全一致:

| 节点 | fabric 接口残留 | vrf-fabricN 设备 | VRF 路由残留 | main 表 fd02 路由 |
|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | 0 | 16(空壳) | 0 | 0 |
| rs-b300x8-gpu-pool-3o7tzg | 0 | 16(空壳) | 0 | 0 |
| rs-b300x8-gpu-pool-3o7wq3 | 0 | 16(空壳) | 0 | 0 |
| rs-b300x8-gpu-pool-3o7wq8 | 0 | 16(空壳) | 0 | 0 |

说明:

- **双向印证**:本节验证"宿主机侧移除",下一节「Pod 基本检测」验证"Pod 侧完整保留"(地址、MAC、VRF、路由、RDMA、GID),两侧合起来证明 `ip-preserving-host-device` 的行为:网卡连同网络身份整体搬迁。
- **vrf-fabricN 空壳**:VRF 主设备本体未移走(它不属于网卡),但已无 slave、无路由;Pod 删除后网卡归还宿主机,恢复到部署前状态。
- **RDMA verbs 层例外**:宿主机上 `ibv_devinfo` 仍能查到这些网卡的 GID(RDMA 子系统是 netns shared,不按 netns 隔离),但这不代表宿主机能用它们——网络层(netdevice/地址/路由)已完全属于 Pod。

<a id="sec-2-2"></a>
### 2.2 Pod 基本检测
[↑ 回到目录](#toc)

检查对象:4 个 Pod(每个 GPU 节点一个),在 Pod 内部完成(与 DOKS Worker 基本检测的测试例相同,检查 CNI 插件把网卡移入 Pod 后一切保留)。
每个 Pod 应有:

| # | 检查项 | 期望 |
|---|---|---|
| 1 | GPU | 8 块 B300 SXM6(Pod 内可见) |
| 2 | fabric 网卡 | `fabric0..15` 共 16 块,`UP`、MTU 4200,MAC 与宿主机一致 |
| 3 | VRF | 16 个 `vrf100..115`,`fabricN` 的 master 是 `vrf(100+N)`,路由表号 `100+N`(Pod 内 VRF 名与宿主机的 `vrf-fabricN` 不同) |
| 4 | VRF 路由 | 与宿主机相同:本接口 `/64` 直连路由 + `fd02::/24 via <本接口 /64 的 ::2> onlink` |
| 5 | RDMA 设备 | `rdma link show` 共 20 个设备,`mlx5_0..15` 对应 `fabricN`(N=0..15),`ACTIVE` / `LINK_UP` |
| 6 | GID | `GID[3]` 类型为 RoCE v2,值等于该接口的 IPv6 地址(与宿主机一致) |
| 7 | 网关连通 | 每块网卡能 ping 通自己的网关(`::2`),0% 丢包 |

关键命令(在 Pod 内执行,`kubectl exec <pod> -- ...`):

```bash
nvidia-smi -L | wc -l                                  # 1. 期望 8
ip -br link | grep -c "^fabric.*UP"                    # 2. 期望 16
cat /sys/class/net/fabricN/mtu                         # 2. 4200
ip -d link show fabricN | grep -oE "master [^ ]+|vrf_slave table [0-9]+"   # 3. master vrf100+N, table 100+N
ip -6 route show vrf vrf100+N                          # 4. 见下
rdma link show                                         # 5. 20 个设备,mlx5_N 对应 fabricN
ibv_devinfo -d mlx5_N -v | grep -E "state:|link_layer|GID"   # 5/6. PORT_ACTIVE、Ethernet、GID[3]
ping -6 -I fabricN -c 5 <网关>                          # 7. 必须带 -I(VRF)
```

样例输出(`8-gpu-16-fabric-pod-2`,fabric0):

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

结果(4 个 Pod,每个 Pod 逐块网卡校验检查表第 2-7 项共 6 类条件,全部通过,没有失败项):

| Pod | 节点 | GPU | 接口 UP | MTU 4200 | VRF | VRF 路由 | RDMA ACTIVE | netdev 映射 | GID[3] | 网关 ping |
|---|---|---|---|---|---|---|---|---|---|---|
| 8-gpu-16-fabric-pod-0 | rs-b300x8-gpu-pool-3o7tzg | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| 8-gpu-16-fabric-pod-1 | rs-b300x8-gpu-pool-3o7wq8 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| 8-gpu-16-fabric-pod-2 | rs-b300x8-gpu-pool-3o75ng | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |
| 8-gpu-16-fabric-pod-3 | rs-b300x8-gpu-pool-3o7wq3 | 8 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 | 16/16 |

网关 ping:每块网卡 5/5 收到,0% 丢包,RTT 平均 0.097 - 0.134 ms,比宿主机精测(0.074 - 0.106 ms)略高,含 Pod netns 的开销。

说明:

- **地址与 MAC 保留**:Pod 内 `fabricN` 的 IPv6 地址、MAC 都与宿主机一致(`ip-preserving` 插件把网卡连同地址一起移入 Pod)。
- **VRF 名变化**:宿主机是 `vrf-fabricN`,Pod 内是 `vrf(100+N)`(如 fabric0 -> vrf100),路由表号不变(100+N),VRF 里的路由内容一致。在 Pod 内操作时 VRF 名要用 `vrf100+N`。
- **RDMA**:`rdma link show` 共 20 个设备(16 个 fabric + 4 个 InfiniBand 端口),与宿主机相同;`mlx5_N` 与 `fabricN` 一一对应。
- **NCCL 注意事项**与宿主机相同:`NCCL_IB_GID_INDEX=3`,`NCCL_IB_HCA` 用 `=` 前缀精确匹配。

<a id="sec-2-3"></a>
### 2.3 跨 Pod 16x16 Ping
[↑ 回到目录](#toc)

目的:验证 fabric 接口之间的跨 Pod 连通性,测试例参照跨节点 16x16 Ping(第 1.4 节)。
选 2 个 Pod:Pod A `8-gpu-16-fabric-pod-0`(rs-b300x8-gpu-pool-3o7tzg / mkc1node437),Pod B `8-gpu-16-fabric-pod-1`(rs-b300x8-gpu-pool-3o7wq8 / mkc1node433);
Pod A 的每块 fabric 接口(源,16 块)向 Pod B 的每块 fabric 接口(目的,16 块)各 ping 1 次,共 256 对,方向 A 到 B。
两个 Pod 在不同节点上,所以这组测试同时覆盖跨 Pod 和跨节点路径。跨 Pod 没有自己 ping 自己,256 对全部有效。

方法(在 Pod A 内执行,`kubectl exec 8-gpu-16-fabric-pod-0 -- ...`;`/tmp/dst.txt` 是 Pod B 的 16 块接口的 `编号 地址`,每行一块):

```bash
for i in $(seq 0 15); do
  while read j addr; do
    ping -6 -I fabric$i -c 1 -W 2 -q $addr   # 必须带 -I(源接口在各自的 VRF 里)
  done < /tmp/dst.txt
done
```

结果:256 对中 128 对通、128 对不通,与跨节点测试(第 1.4 节)规律完全一致:

- **通**:接口编号**奇偶相同**的 128 对(偶对偶、奇对奇)。单个包 RTT:最小 0.080 ms,平均约 0.107 ms,最大 0.238 ms(f13 到 f7 的单包抖动,其余都在 0.14 ms 以下),与宿主机跨节点(0.075 - 0.155 ms)量级相当。
- **不通**:奇偶**不同**的 128 对,全部不通,没有一个例外。原因同第 1.3/1.4 节:fabric 的两个物理平面互相隔离,属正常设计。

表格:行是 Pod A 的源接口,列是 Pod B 的目的接口,单元格是单个包的 RTT(ms);`X` 表示不通。

| 源 \ 目的 | f0 | f1 | f2 | f3 | f4 | f5 | f6 | f7 | f8 | f9 | f10 | f11 | f12 | f13 | f14 | f15 |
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
### 2.4 Pod 内 RDMA 带宽测试(ib_write_bw)
[↑ 回到目录](#toc)

目的:验证 2 个 Pod 之间 RDMA 数据面可用并测量带宽。跨平面不互通是正常设计(第 1.3/1.4 节),不做 16x16 全矩阵,
改为按物理平面分 2 个 8x8 矩阵(各 64 对),QP 数用 4 保证结果稳定。
选 2 个 Pod:Pod A `8-gpu-16-fabric-pod-0`(rs-b300x8-gpu-pool-3o7tzg / mkc1node437),Pod B `8-gpu-16-fabric-pod-1`(rs-b300x8-gpu-pool-3o7wq8 / mkc1node433),
方向 A 写 B(Pod A 的 16 块网卡 -> Pod B 的 16 块网卡,按平面分 2 个 8x8)。

方法:

- **OOB 走 eth0**:`ib_write_bw` 的连接目标只是交换 QP 元数据的带外控制通道;fabric 地址因 VRF 隔离不能直接当目标(路由不在 main 表,报 `Network is unreachable`),目标填 Pod B 的 eth0 IP(`10.154.7.117`)。实际 RDMA 数据走 `-d` 指定设备的 GID(`-x 3`,RoCEv2 ULA 地址),二者分离。
- **QP 用 4**(`-q 4`):单 QP(默认)时带宽在 17 - 45 GB/s 之间波动(单线程轮询受 CPU 调度影响),4 QP 后稳定打满链路。
- **每对一个专用短命 server**:失败的测试会让 server 挂死等数据(跨平面不可达时尤甚),后续同端口的测试会超时,server 加 `timeout` 自动退出即可避免。
- 默认参数:65536B,每 QP 5000 iterations。`ib_write_bw` 在 `perftest` 包里(镜像只预装 `ibverbs-utils`,需 `apt install perftest`,本次用 6.20)。

```bash
# server(Pod B;每对一个专用短命 server,timeout 到期自动退出)
kubectl exec 8-gpu-16-fabric-pod-1 -- ib_write_bw -d mlx5_<j> -x 3 -q 4 -p <port>

# client(Pod A;目标写 Pod B 的 eth0 IP,不是 fabric 地址)
kubectl exec 8-gpu-16-fabric-pod-0 -- ib_write_bw -d mlx5_<i> -x 3 -q 4 -p <port> 10.154.7.117
```

样例输出(Pod A mlx5_0 -> Pod B mlx5_0,同 rail):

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
 GID: 253:02:00:00:04:00:05:32:00:00:00:00:00:00:00:01        # fd02:0:400:520::1,Pod A fabric0
 remote address: LID 0000 QPN 0x02ac PSN 0x540b9d RKey 0x021000 VAddr 0x007fc407b93000
 GID: 253:02:00:00:04:00:05:37:00:00:00:00:00:00:00:01        # fd02:0:400:525::1,Pod B fabric0
 ...(4 个 QP,每个 QP 一组 local/remote address,省略)
---------------------------------------------------------------------------------------
 #bytes     #iterations    BW peak[MB/sec]    BW average[MB/sec]   MsgRate[Mpps]
 65536      20000            46454.01            46450.27		   0.743204
```

注:perftest 打印 GID 用十进制字节(如 `05:32` = 0x20),`253:02:00:00:04:00:05:32` 即 `fd02:0:400:520::1`,与网卡地址一致。

结果:两个平面各 64 对,128 对全部成功,带宽稳定在 ~46 GB/s(接近 400G 链路有效上限),说明 RDMA 数据面(网卡 GID 寻址、经 leaf/Spine 转发)工作正常,同 rail 和跨 rail 同平面无差别。

| 平面 | 对数 | 带宽 (GB/s) | 平均 (GB/s) |
|---|---|---|---|
| 偶数平面(fabric0/2/4/6/8/10/12/14) | 64 | 45.8 - 46.5 | 46.3 |
| 奇数平面(fabric1/3/5/7/9/11/13/15) | 64 | 45.8 - 46.5 | 46.3 |

表格:行是 Pod A 的源接口,列是 Pod B 的目的接口,单元格是 BW average(GB/s)。

#### 偶数平面 8x8(fabric0/2/4/6/8/10/12/14)

| 源 \ 目的 | f0 | f2 | f4 | f6 | f8 | f10 | f12 | f14 |
|---|---|---|---|---|---|---|---|---|
| f0 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 45.8 | 46.4 | 45.8 |
| f2 | 46.4 | 46.5 | 46.4 | 45.8 | 46.4 | 45.8 | 46.4 | 46.0 |
| f4 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 45.8 | 46.4 | 46.0 |
| f6 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.0 | 46.4 | 46.4 |
| f8 | 46.4 | 46.4 | 46.4 | 46.0 | 46.4 | 45.8 | 46.4 | 46.1 |
| f10 | 46.4 | 46.4 | 46.4 | 46.1 | 46.4 | 45.8 | 46.4 | 46.0 |
| f12 | 46.4 | 46.4 | 46.4 | 46.0 | 46.4 | 46.1 | 46.4 | 46.0 |
| f14 | 46.4 | 46.4 | 46.4 | 45.8 | 46.4 | 46.0 | 46.4 | 45.8 |

#### 奇数平面 8x8(fabric1/3/5/7/9/11/13/15)

| 源 \ 目的 | f1 | f3 | f5 | f7 | f9 | f11 | f13 | f15 |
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
### 2.5 Pod 间 PyTorch GPU-to-GPU RDMA(NCCL)
[↑ 回到目录](#toc)

目的:验证 2 个 Pod 之间 GPU-to-GPU 的 GPUDirect RDMA 并测量带宽(GPU 显存直接收发,不经过主机内存)。
只用偶数平面;每个 GPU 就近使用 PCIe 同根的网卡(`GPU[n]` 与 `mlx5_[2n]` 同一个 Root Complex,即 GPU0->fabric0、GPU1->fabric2 ... GPU7->fabric14)。
选 2 个 Pod:Pod A `8-gpu-16-fabric-pod-0`(发送方),Pod B `8-gpu-16-fabric-pod-1`(接收方),8x8 = 64 对(Pod A GPU_i -> Pod B GPU_j),每对传 16 GB。

方法:

- PyTorch `torch.distributed` + NCCL backend,`world_size=2`,每对一个独立进程组(独立 `MASTER_PORT`)。
- **OOB 走 eth0**:`NCCL_SOCKET_IFNAME=eth0`,`MASTER_ADDR` 填 rank0(Pod A)的 eth0 IP(`10.154.7.232`)。
- **每个 GPU 只用就近网卡**:发送方 `NCCL_IB_HCA==mlx5_<2i>`,接收方 `NCCL_IB_HCA==mlx5_<2j>`(`=` 前缀精确匹配,防止 `mlx5_1` 前缀匹配到 `mlx5_10..19`)。
- `NCCL_IB_GID_INDEX=3`(RoCEv2 GID)。
- 16 GB/次,warmup 1 + 计时 3 次取平均。

测试脚本(`/root/g2g.py`,两个 Pod 相同):

```python
import os, time, torch
import torch.distributed as dist

SIZE_GB, WARMUP, ITERS = 16, 1, 3

rank = int(os.environ["RANK"])
dist.init_process_group(backend="nccl", rank=rank, world_size=2)
torch.cuda.set_device(0)          # CUDA_VISIBLE_DEVICES 已把目标 GPU 映射为 0 号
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

关键日志(确认走 GPUDirect RDMA 和就近网卡,以 GPU0->mlx5_0 为例):

```
NCCL INFO NCCL_IB_HCA set to =mlx5_0
NCCL INFO Bootstrap: Using eth0:10.154.7.232<0>
NCCL INFO NET/IB : Using [0]mlx5_0:1/RoCE [RO]; OOB eth0:10.154.7.232<0>
NCCL INFO DMA-BUF is available on GPU device 0
```

结果:64 对全部成功,带宽 43.4 - 48.6 GB/s,平均 47.9,绝大多数在 48.4 GB/s 上下——略高于 ib_write_bw 主机内存间的 46.4 GB/s(第 2.4 节),说明 GPUDirect 生效、GPU 显存直达网卡。GPU3 列(接收方 NIC `mlx5_6`)整体略低(约 46 GB/s),其余行列一致。

表格:行是 Pod A 的 GPU(源),列是 Pod B 的 GPU(目的),单元格是 16 GB 传输的平均带宽(GB/s)。

| 源 \ 目的 | GPU0 | GPU1 | GPU2 | GPU3 | GPU4 | GPU5 | GPU6 | GPU7 |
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
### 2.6 Pod 间 PyTorch AllReduce(4 Pod x 8 GPU = 32 卡,双平面)
[↑ 回到目录](#toc)

目的:4 个 Pod(每个 8 GPU + 16 NIC,每 GPU 有两条 PCIe 同根的 rail:`mlx5_[2n]` 偶数面 + `mlx5_[2n+1]` 奇数面)上做 AllReduce,
充分利用双平面(16 NIC 全部参与)的跨节点带宽。

前置检查:4 个节点两两偶数面连通(12 对 fabric0 ping 全部 OK);`/dev/shm` 内存盘已挂载。

方法:

- `torchrun --nnodes=4 --nproc_per_node=8`,`world_size=32`;OOB 走 eth0,`MASTER_ADDR` = node_rank 0(Pod-0)的 eth0 IP。
- 16 GB/次,warmup 2 + 计时 5 次取平均;按 nccl-tests 惯例报 `algbw`(= size/time)和 `busbw`(= algbw x 2(n-1)/n,n=32)。
- NCCL 版本 2.29.7+cuda13.2(镜像 pytorch 2.13.0 自带)。

环境变量(本节结果所用配置,也是推荐配置):

```bash
NCCL_SOCKET_IFNAME=eth0    # OOB(bootstrap/rendezvous)走 Pod 默认网络
NCCL_IB_GID_INDEX=3        # RoCEv2 GID(GID[3] = 网卡 ULA 地址)
NCCL_IB_TC=104             # 关键:fabric 的 QoS 依赖 RoCE 流量的 TC 标记
NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15
                           # 16 张全用(双平面),自然顺序;`=` 前缀精确匹配(防 mlx5_1 前缀匹配到 mlx5_10..19)
```

- **`NCCL_IB_TC=104` 是必要条件**:不设时 RoCE 流量按 best-effort 转发,高并发下触发交换机拥塞/丢包,RDMA 重传把有效带宽越拖越低,并发越高劣化越重。实测(设与不设对比):

  | 并发规模 | 不设 TC | 设 TC=104 | 恢复到平面上限 |
  |---|---|---|---|
  | 双平面 16 NIC(聚合上限 768 GB/s) | ~32 GB/s(4%) | 609 - 642 GB/s | 82 - 84% |
  | 单平面 8 NIC(聚合上限 384 GB/s) | 165 - 182 GB/s(约一半) | 351 GB/s | 91% |

  结论:任何规模都应设置;单平面只是劣化较轻,不是不受影响。
- **无需设置的**:`NCCL_CROSS_NIC`(默认 2,尽量让同一 ring/tree 用同一张 NIC,已适配 rail-optimized)和 `NCCL_NET_DISABLE_INTRA`(默认 0;节点内 NVLink P2P 总是快于 fabric 绕回,实测设 1 无变化)。两者默认值已核实 NCCL 2.29.7 源码:`NCCL_PARAM(CrossNic, "CROSS_NIC", 2)`(src/graph/search.cc)、`NCCL_PARAM(NetDisableIntra, "NET_DISABLE_INTRA", 0)`(src/graph/paths.cc)。

启动命令(4 个 Pod 各一条,`MASTER_ADDR` = Pod-0 的 eth0 IP `10.154.7.232`;先起 node_rank 1-3 后台,最后起 node_rank 0,RESULT 打在 node_rank 0 的前台):

```bash
# Pod-1(8-gpu-16-fabric-pod-1,node_rank=1,后台)
kubectl exec 8-gpu-16-fabric-pod-1 -- bash -c '
nohup env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=1 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py >/root/ar_node1.log 2>&1 &'

# Pod-2(8-gpu-16-fabric-pod-2,node_rank=2,后台)
kubectl exec 8-gpu-16-fabric-pod-2 -- bash -c '
nohup env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=2 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py >/root/ar_node2.log 2>&1 &'

# Pod-3(8-gpu-16-fabric-pod-3,node_rank=3,后台)
kubectl exec 8-gpu-16-fabric-pod-3 -- bash -c '
nohup env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=3 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py >/root/ar_node3.log 2>&1 &'

# Pod-0(8-gpu-16-fabric-pod-0,node_rank=0,前台,输出 RESULT)
kubectl exec 8-gpu-16-fabric-pod-0 -- bash -c '
env NCCL_SOCKET_IFNAME=eth0 NCCL_IB_GID_INDEX=3 \
    NCCL_IB_HCA==mlx5_0,mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_13,mlx5_14,mlx5_15 \
    NCCL_IB_TC=104 NCCL_DEBUG=INFO \
    torchrun --nnodes=4 --node_rank=0 --nproc_per_node=8 \
             --master_addr=10.154.7.232 --master_port=29519 /root/ar.py'
```

要点:`--master_addr/--master_port` 四条命令必须一致;`NCCL_DEBUG=INFO` 可去掉(只为采样日志);node_rank 1-3 的进程用 `nohup ... &` 放后台,跑完后 `pkill -f ar.py` 清理。

测试脚本(`/root/ar.py`,4 个 Pod 相同):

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

结果(16 HCA 双平面 + `NCCL_IB_TC=104`):

| 配置 | avg_time (ms) | algbw (GB/s) | busbw (GB/s) |
|---|---|---|---|
| 16 HCA + `NCCL_IB_TC=104` | 51.8 | 331.6 | **642.5** |

说明:

- busbw 609 - 642 GB/s(4 次运行,均值 ~627,单次波动约 5%),为双平面跨节点聚合理论上限(8 对 NIC x 96 GB/s = 768 GB/s)的 ~82 - 84%。
- 已尝试的调优均不超过本配置:`NCCL_CROSS_NIC=1`(623)/ `=0`(589)低于默认值 2;`NCCL_IB_FIFO_TC=192` 波动大(524 - 652,均值低于基线);单平面 8 HCA + TC 为 351 GB/s(达单平面上限 384 的 91%,但仅为双平面的一半多)。
- NCCL 把每 GPU 的两条跨平面 NIC 绑成复合虚拟设备(`NET/IB/16-23`,单对实测 96 GB/s,2x 叠加有效),channel 走复合设备。
- 全程 GPUDirect RDMA(`via NET/IB/*/GDRDMA`、`DMA-BUF is available`)。

样例日志(16 HCA + TC=104,channel 00 的环边,`0[0] -> 16[0]` 即 node0 GPU0 到 node2 GPU0):

```
NCCL INFO NCCL version 2.29.7+cuda13.2
NCCL INFO NET/IB : Using [0]mlx5_0:1/RoCE [1]mlx5_1:1/RoCE ... [15]mlx5_15:1/RoCE [RO]; OOB eth0:10.154.7.232<0>
NCCL INFO Channel 00/0 : 0[0] -> 16[0] [send] via NET/IB/16/GDRDMA
NCCL INFO Channel 00/0 : 1[1] -> 9[1] [send] via NET/IB/17/GDRDMA
NCCL INFO Connected all rings, use ring PXN 0 GDR 1
```

<a id="sec-2-7"></a>
### 2.7 删除负载后主机侧恢复验证
[↑ 回到目录](#toc)

目的:删除 `test-workload.yaml` 后,验证 fabric 网卡从 Pod netns 干净地归还宿主机——接口、VRF 挂载、IPv6 地址、VRF 路由全部恢复到「DOKS Worker 基本检测」(第 1.1 节)的部署前状态,与第 2.1 节(主机侧网卡移交验证)互为反向印证。

方法:

```bash
kubectl delete -f test-workload.yaml
kubectl get pods -l app=8-gpu-16-fabric-pod   # 期望 No resources found
```

然后在每个 GPU 节点的宿主机上检查(期望与第 1.1 节相同):

| # | 检查项 | 期望 |
|---|---|---|
| 1 | fabric 接口 | `fabric0..15` 回到宿主机,`UP`、MTU 4200 |
| 2 | VRF 挂载 | `fabricN` 的 master 是 `vrf-fabricN`,表号 `100+N` |
| 3 | IPv6 地址 | 与部署前一致(如 fabric0:3o75ng 为 `fd02:0:400:521::1`) |
| 4 | VRF 路由 | 本接口 `/64` 直连 + `fd02::/24 via ::2 onlink` |
| 5 | 网关连通 | `ping -6 -I fabricN` 通 |
| 6 | GPU | 8 块 |

关键命令(在每个 GPU 节点的宿主机上执行):

```bash
ip -br link | grep -c "^fabric.*UP"              # 1. 期望 16
cat /sys/class/net/fabricN/mtu                   # 1. 4200
ip -d link show fabricN | grep -oE "master [^ ]+|vrf_slave table [0-9]+"   # 2. master vrf-fabricN, table 100+N
ip -6 -br addr show fabricN scope global         # 3. 与部署前一致
ip -6 route show vrf vrf-fabricN                 # 4. /64 + fd02::/24 onlink
ping -6 -I fabricN -c 3 <网关>                    # 5.
nvidia-smi -L | wc -l                            # 6. 期望 8
```

结果:4 个节点全部恢复,逐块网卡校验(接口 UP + VRF 挂载 + 表号 + onlink 路由 + 地址)16/16 通过,fabric0 地址与部署前逐一核对一致,网关 ping 全通:

| 节点 | fabric UP | 逐网卡校验 | fabric0 地址(= 部署前) | 网关 ping | GPU |
|---|---|---|---|---|---|
| rs-b300x8-gpu-pool-3o75ng | 16/16 | 16/16 | `fd02:0:400:521::1` | 通 | 8 |
| rs-b300x8-gpu-pool-3o7tzg | 16/16 | 16/16 | `fd02:0:400:520::1` | 通 | 8 |
| rs-b300x8-gpu-pool-3o7wq3 | 16/16 | 16/16 | `fd02:0:400:527::1` | 通 | 8 |
| rs-b300x8-gpu-pool-3o7wq8 | 16/16 | 16/16 | `fd02:0:400:525::1` | 通 | 8 |

说明:

- **IP-preserving 双向生效**:分配进 Pod 时保留地址/路由(第 2.2 节),归还宿主机时同样保留——fabric0 的地址在"宿主机 -> Pod -> 宿主机"整个生命周期不变。
- 与第 2.1 节互为反向:第 2.1 节验证"移入 Pod 后宿主机清空",本节验证"Pod 删除后宿主机恢复",合起来是 CNI 插件完整生命周期的验证。
- 本节网关 ping 只发 3 个包、未清邻居表(含首包邻居发现),RTT 平均 0.156 - 0.165 ms,高于第 1.2 节清邻居后的 20 包精测(0.074 - 0.106 ms),属正常。


<a id="sec-3"></a>
## 3. MPI Operator AllReduce 测试
[↑ 回到目录](#toc)

目的:用社区标准的 MPI Operator + nccl-tests 官方 `all_reduce_perf` 复测 AllReduce,与 2.6 节(torchrun + PyTorch 脚本)在同一配置下对比。
前提:2.7 节已删除 `test-workload.yaml`,GPU 全部空闲(MPI Operator 实验必须先腾出 GPU)。

部署 MPI Operator(v0.4.0):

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
mpi-operator-65474ddc85-b2rdl   1/1     Running   0          2m16s    # 跑在 CPU 节点上
```

MPIJob 定义:本目录 `allreduce-4-b300x8-16-fabric.yaml`,要点:

- 4 worker x 8 GPU(`slotsPerWorker: 8`,`-np 32`),launcher 跑在 CPU 节点,经 SSH(端口 2222)拉起 worker 上的 `/opt/nccl-tests/build/all_reduce_perf`。
- worker 挂 16 个 NAD(`roce-net-fabricN@fabricN`),资源 `nvidia.com/gpu: 8` + `rdma/fabricN: 100`。
- **NCCL 环境与 2.6 节完全一致**:`NCCL_SOCKET_IFNAME=eth0`、`NCCL_IB_GID_INDEX=3`、`NCCL_IB_HCA==`(16 张自然顺序)、`NCCL_IB_TC=104`,其余默认。
- 测试参数:`all_reduce_perf -b 8 -e 16G -f 2 -g 1 -w 5 --iters 100`(尺寸 8B - 16G,步进 x2)。
- `cleanPodPolicy: Running`:worker 跑完自动清理,launcher 变 `Completed` 保留供回看日志。

关键命令:

```bash
# 创建测试任务
$ kubectl apply -f allreduce-4-b300x8-16-fabric.yaml
mpijob.kubeflow.org/mpi-multus-b300x8 created

# 期望 5 个 pod:launcher(CPU 节点)+ 4 worker(各占一个 GPU 节点)
$ kubectl get pods -l training.kubeflow.org/job-name=mpi-multus-b300x8 -o wide
NAME                               READY   STATUS    RESTARTS   AGE    IP            NODE
mpi-multus-b300x8-launcher-wk6sd   1/1     Running   0          117s   10.154.0.46   rs-cpu-pool-3xk0m8
mpi-multus-b300x8-worker-0         1/1     Running   0          117s   10.154.7.50   rs-b300x8-gpu-pool-3o7wq8
mpi-multus-b300x8-worker-1         1/1     Running   0          117s   10.154.5.161  rs-b300x8-gpu-pool-3o7wq3
mpi-multus-b300x8-worker-2         1/1     Running   0          117s   10.154.8.126  rs-b300x8-gpu-pool-3o75ng
mpi-multus-b300x8-worker-3         1/1     Running   0          117s   10.154.7.202  rs-b300x8-gpu-pool-3o7tzg

# 结果全部打在 launcher 日志(跑完 launcher 变 Completed 属正常,不是报错)
$ kubectl logs mpi-multus-b300x8-launcher-wk6sd

# 清理(重跑前必须先 delete 再 apply,不能对同名 MPIJob 直接重新 apply)
$ kubectl delete -f allreduce-4-b300x8-16-fabric.yaml
```

关键日志(launcher 日志中确认环境与双平面生效):

```
NCCL version 2.29.7+cuda13.2
NCCL INFO NET/IB : Using [0]mlx5_0:1/RoCE [1]mlx5_1:1/RoCE ... [15]mlx5_15:1/RoCE [RO]; OOB eth0:...
NCCL INFO TUNER/Plugin: Using SPCX (v5)          # 这个镜像的 NCCL 带 SPCX tuner
NCCL INFO 32 coll channels, 32 collnet channels, 32 nvls channels, 32 p2p channels, 8 p2p channels per peer
NCCL INFO Connected all trees
```

结果(out-of-place,32 rank,校验 `Out of bounds values : 0 OK`):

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

(完整输出含 8B - 16G 全部 32 个尺寸和 in-place 列;in-place 16G busbw 764.00,与 out-of-place 一致。本目录 `allreduce-4-nodes.log` 是复跑的完整原始日志,16G busbw 769.05,与本表一致。)

说明:

- **16G busbw 768.64 GB/s,达双平面跨节点聚合理论上限(8 对 NIC x ~96 GB/s = 768 GB/s)的 ~100%**——2 个平面、16 条 rail 的带宽被完整利用。
- **与 2.6 节对比**:同一 NCCL 环境下,nccl-tests 比 torchrun + PyTorch 脚本(642.5 GB/s)高约 20%。差异来自运行时:coreweave 镜像的 NCCL 构建启用了 **SPCX tuner(v5)和 NVLS**(32 个 nvls channels,节点内走 NVLink SHARP),PyTorch 镜像自带的 NCCL 构建没有。可见 2.6 节的 642 不是 fabric 上限,而是 PyTorch 镜像 NCCL 无 tuner 调优的结果。
- **SPCX = Spectrum-X**:镜像 `/opt/hpcx/nccl_spectrum-x_plugin/` 里的 NVIDIA 官方 NCCL 插件(Spectrum-X 是 NVIDIA 的自适应路由以太网交换平台)。它同时提供 net 插件和 tuner;NCCL 找不到外部 `libnccl-tuner.so` 时会从 net 插件库加载内置 tuner(日志里"Could not find ... Using SPCX"的顺序即此)。本次只用了它的 tuner,传输层仍是标准 NET/IB。
- `Avg bus bandwidth: 184.0` 是全部 32 个尺寸的平均值(被小尺寸拉低),无参考意义;对比要看大尺寸端点(16G)。
- worker 跑完被 `cleanPodPolicy: Running` 自动清理,launcher 保留 `Completed` 状态供 `kubectl logs` 回看。

