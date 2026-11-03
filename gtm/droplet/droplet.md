# Migration Guide: Rail-Optimized GPU Fabric with GPU Droplets

## Table of Contents

- [Overview](#overview)
- [Impact and Required Actions](#impact-and-required-actions)
- [Deployment of GPU Droplets](#deployment-of-gpu-droplets)
  - [SU-Aware Deployment](#su-aware-deployment)
  - [SU-Agnostic Deployment](#su-agnostic-deployment)
- [Droplet Validation](#droplet-validation)
- [GPU Fabric Test](#gpu-fabric-test)
- [Documentation and Resources](#documentation-and-resources)

## Overview

The rail-only GPU fabric in the MKC1 region will be upgraded to a rail-optimized architecture: the isolated Layer 2 networks are replaced by a Layer 3 routed fabric, organized into two independent network planes, each comprising eight fabric interfaces per B300x8 server:

- **Plane 0**: even-numbered interfaces (`eth2`, `eth4`, `eth6`, `eth8`, `eth10`, `eth12`, `eth14`, `eth16`)
- **Plane 1**: odd-numbered interfaces (`eth3`, `eth5`, `eth7`, `eth9`, `eth11`, `eth13`, `eth15`, `eth17`)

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

- Redeploy GPU Droplets: existing Droplets retain their old RDMA network configurations and are incompatible with the new architecture.
- Update multi-node application configurations as needed to take advantage of the upgraded GPU fabric.

## Deployment of GPU Droplets

[↑ Back to Table of Contents](#table-of-contents)

You must delete existing Droplets first to release the servers.

During deployment, you can run the DigitalOcean-provided `gen-netplan.sh` script either through User Data during Droplet creation, or after the Droplet is running. The script queries the metadata service endpoint inside the Droplet (`http://169.254.169.254/v1/gpu-fabric-nics`) and configures the RDMA NICs and their routing.

Once you understand how the script works, you can modify or rewrite it to better integrate with your applications and deployment workflows.

### SU-Aware Deployment

[↑ Back to Table of Contents](#table-of-contents)

SU-aware deployment is no longer strictly required with the rail-optimized architecture, as the GPU servers across different SUs can share a unified RDMA backend after the upgrade. However, for large clusters spanning multiple SUs, SU-aware deployment can still be beneficial when applications have visibility into the underlying infrastructure, since routine maintenance activities — such as firmware and hardware upgrades — are typically performed on an SU basis.

**SU-aware Droplet deployment is currently supported only through the API.**

The following example demonstrates an SU-aware deployment: the `gpu_network_uuid` parameter restricts server selection to a specific SU for Droplet provisioning, and User Data configures the RDMA NICs and their routing during Droplet creation. Replace the example parameters with your own values before running the commands below (if your contracted servers span multiple SUs, you would receive the corresponding `gpu_network_uuid` values).

```bash
# Get the AI/ML Image ID for NVIDIA GPUs
doctl compute image list --public | grep NVIDIA | grep base

# Show VPCs
doctl vpcs list | grep mkc1

# Show SSH Key IDs
doctl compute ssh-key list

# Token for API access
DIGITALOCEAN_ACCESS_TOKEN=**********

# Provision GPU Droplet - rs-mkc1-su6-rail-optimized-demo1
# For SU-agnostic deployment, omit the gpu_network_uuid parameter.
jq -n \
 --arg name "rs-mkc1-su6-rail-optimized-demo1" \
 --arg tags "network-fde-su-6" \
 --arg region "mkc1" \
 --arg size "gpu-b300x8-2304gb-lc-fabric-contracted" \
 --argjson image 241105730 \
 --arg vpc_uuid "7ab3c1c0-364c-43cc-a708-e757dec1376f" \
 --argjson ssh_keys '[55531023]' \
 --arg gpu_network_uuid "11f17ee5-b409-9047-b5e3-4eb79cae99cd" \
 --rawfile script ./gen-netplan.sh \
 '{
   name:$name, tags:$tags, region:$region, size:$size, image:$image, vpc_uuid:$vpc_uuid, ssh_keys:$ssh_keys, gpu_network_uuid:$gpu_network_uuid,
   user_data: (
     "#cloud-config\n" +
     "package_update: true\n" +
     "packages:\n  - jq\n  - curl\n" +
     "write_files:\n" +
     "- path: /usr/local/bin/gen-netplan.sh\n" +
     "  encoding: b64\n" +
     "  permissions: \"0755\"\n" +
     "  content: " + ($script|@base64) + "\n" +
     "runcmd:\n" +
     "  - [/usr/local/bin/gen-netplan.sh]\n"
   )
 }' | curl -ifsS -X POST "https://api.digitalocean.com/v2/droplets" \
 -H "Authorization: Bearer ${DIGITALOCEAN_ACCESS_TOKEN}" \
 -H "Content-Type: application/json" \
 -d @-

# Provision GPU Droplet - rs-mkc1-su6-rail-optimized-demo2
# For SU-agnostic deployment, omit the gpu_network_uuid parameter.
jq -n \
 --arg name "rs-mkc1-su6-rail-optimized-demo2" \
 --arg tags "network-fde-su-6" \
 --arg region "mkc1" \
 --arg size "gpu-b300x8-2304gb-lc-fabric-contracted" \
 --argjson image 241105730 \
 --arg vpc_uuid "7ab3c1c0-364c-43cc-a708-e757dec1376f" \
 --argjson ssh_keys '[55531023]' \
 --arg gpu_network_uuid "11f17ee5-b409-9047-b5e3-4eb79cae99cd" \
 --rawfile script ./gen-netplan.sh \
 '{
   name:$name, tags:$tags, region:$region, size:$size, image:$image, vpc_uuid:$vpc_uuid, ssh_keys:$ssh_keys, gpu_network_uuid:$gpu_network_uuid,
   user_data: (
     "#cloud-config\n" +
     "package_update: true\n" +
     "packages:\n  - jq\n  - curl\n" +
     "write_files:\n" +
     "- path: /usr/local/bin/gen-netplan.sh\n" +
     "  encoding: b64\n" +
     "  permissions: \"0755\"\n" +
     "  content: " + ($script|@base64) + "\n" +
     "runcmd:\n" +
     "  - [/usr/local/bin/gen-netplan.sh]\n"
   )
 }' | curl -ifsS -X POST "https://api.digitalocean.com/v2/droplets" \
 -H "Authorization: Bearer ${DIGITALOCEAN_ACCESS_TOKEN}" \
 -H "Content-Type: application/json" \
 -d @-

# Show the provisioned GPU Droplets
doctl compute droplet list | grep demo
613321130    rs-mkc1-su6-rail-optimized-demo1                          201.79.43.85       10.132.0.37                                3670016    224      2046    mkc1      Ubuntu NVIDIA AI/ML Ready with NVLink    7ab3c1c0-364c-43cc-a708-e757dec1376f    active    network-fde-su-6                                         droplet_agent,private_networking
613323634    rs-mkc1-su6-rail-optimized-demo2                          165.245.192.52     10.132.0.39                                3670016    224      2046    mkc1      Ubuntu NVIDIA AI/ML Ready with NVLink    7ab3c1c0-364c-43cc-a708-e757dec1376f    active    network-fde-su-6                                         droplet_agent,private_networking
```

### SU-Agnostic Deployment

[↑ Back to Table of Contents](#table-of-contents)

If all your contracted servers belong to a single SU, an SU-agnostic deployment is sufficient; you can provision GPU Droplets through the DigitalOcean UI, the DOCTL CLI, or the API.

The following example creates a GPU Droplet on any available B300x8 server across all SUs in your team account, without specifying User Data:

```bash
# Provision a GPU Droplet using the API
curl -ifsS -X POST "https://api.digitalocean.com/v2/droplets" \
  -H "Authorization: Bearer ${DIGITALOCEAN_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @- <<JSON
{
  "name": "rs-rail-optimized-demo",
  "region": "mkc1",
  "size": "gpu-b300x8-2304gb-lc-fabric-contracted",
  "image": 241105730,
  "vpc_uuid": "7ab3c1c0-364c-43cc-a708-e757dec1376f",
  "ssh_keys": [55531023]
}
JSON

# Or provision a GPU Droplet using the CLI
doctl compute droplet create rs-rail-optimized-demo \
  --region mkc1 \
  --size gpu-b300x8-2304gb-lc-fabric-contracted \
  --image 241105730 \
  --vpc-uuid 7ab3c1c0-364c-43cc-a708-e757dec1376f \
  --ssh-keys 55531023

# Show the provisioned GPU Droplet
doctl compute droplet list | grep rs-rail-optimized-demo
613363141    rs-rail-optimized-demo                 165.245.192.103    10.132.0.36                                3670016    224      2046    mkc1      Ubuntu NVIDIA AI/ML Ready with NVLink    7ab3c1c0-364c-43cc-a708-e757dec1376f    active                                                               droplet_agent,private_networking
```

Once the Droplet is `active`, copy `gen-netplan.sh` into it and execute the script to configure the RDMA NICs and their routing:

```bash
# Copy the script into the Droplet
scp gen-netplan.sh root@165.245.192.103:/root/

# Install the script's dependencies (jq, curl), then run it
ssh root@165.245.192.103 'apt-get update -y && apt-get install -y jq curl && chmod +x /root/gen-netplan.sh && /root/gen-netplan.sh'
```

On success, the script prints `wrote /etc/netplan/90-rdma.yaml` followed by `applying netplan`.

## Droplet Validation

[↑ Back to Table of Contents](#table-of-contents)

After deploying a Droplet on the rail-optimized GPU fabric, verify from within the Droplet that the RDMA NICs and their routing were configured correctly. The validation consists of six checks:

1. The fabric metadata is reachable and lists every RDMA NIC.
2. Every fabric interface is UP with its ULA address assigned, and every VRF device exists.
3. Every VRF routing table contains the connected route and the summary route.
4. Every RDMA device is active and bound to the expected netdev.
5. Every RDMA device exposes the expected GIDs.
6. The fabric data path is reachable via a VRF ping (see the *GPU Fabric Test* section below).

First, confirm that the metadata service endpoint is reachable from within the Droplet. On a successful deployment, it returns the fabric metadata: one IPv6 ULA address per RDMA NIC (16 NICs on a B300x8 Droplet), each with a /64 prefix, together with the summary route (`fd02::/24`).

```bash
root@rs-mkc1-su6-rail-optimized-demo1:~# curl http://169.254.169.254/v1/gpu-fabric-nics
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

Next, verify the interface and VRF configuration. Confirm that `gen-netplan.sh` ran: the script writes its configuration to `/etc/netplan/90-rdma.yaml` and applies it.

```bash
root@rs-mkc1-su6-rail-optimized-demo1:~# ls /etc/netplan/ -ls
total 12
4 -rw------- 1 root root  574 Oct 27 23:33 50-cloud-init.yaml
8 -rw-r--r-- 1 root root 4240 Oct 27 23:34 90-rdma.yaml
```

Then check the interfaces: in the output, `eth0` is the public interface for Internet access and `eth1` is the VPC interface; neither is part of the GPU fabric. The 16 fabric NICs are named `eth2` through `eth17`. The fabric interfaces are organized into two independent network planes: Plane 0 uses the even-numbered interfaces (`eth2`, `eth4`, `eth6`, `eth8`, `eth10`, `eth12`, `eth14`, `eth16`) and Plane 1 uses the odd-numbered interfaces (`eth3`, `eth5`, `eth7`, `eth9`, `eth11`, `eth13`, `eth15`, `eth17`).

Each GPU has one fabric NIC per plane with PCI affinity: GPU *i* (for *i* = 0–7) is attached to `eth(2i+2)` on Plane 0 and `eth(2i+3)` on Plane 1. For example, GPU 0 uses `eth2`/`eth3` and GPU 7 uses `eth16`/`eth17`.

In both planes, every fabric interface must be UP and carry two IPv6 addresses: the ULA address reported by the metadata service, and an automatically configured link-local address, which can be ignored. The second hextet of the ULA address identifies the plane: `0` for Plane 0, `1` for Plane 1. A corresponding VRF device (`vrf-eth2` through `vrf-eth17`) must exist and be UP:

```bash
root@rs-mkc1-su6-rail-optimized-demo1:~# ip -br a
eth0             UP             201.79.43.85/20 10.52.0.8/16 fe80::a077:4bff:fe76:1835/64
eth1             UP             10.132.0.37/20 fe80::f810:96ff:fe8d:4ad6/64
eth2             UP             fd02:0:400:527::1/64 fe80::ac3a:e2ff:fecf:d75e/64
eth3             UP             fd02:1:400:527::1/64 fe80::ac3a:e2ff:fecf:d75f/64
eth4             UP             fd02:0:500:527::1/64 fe80::ac3a:e2ff:fecf:d77e/64
eth5             UP             fd02:1:500:527::1/64 fe80::ac3a:e2ff:fecf:d77f/64
eth6             UP             fd02:0:600:527::1/64 fe80::ac3a:e2ff:fecf:d78e/64
eth7             UP             fd02:1:600:527::1/64 fe80::ac3a:e2ff:fecf:d78f/64
eth8             UP             fd02:0:700:527::1/64 fe80::ac3a:e2ff:fecf:d76e/64
eth9             UP             fd02:1:700:527::1/64 fe80::ac3a:e2ff:fecf:d76f/64
eth10            UP             fd02:0:300:527::1/64 fe80::ac3a:e2ff:fecf:d7ce/64
eth11            UP             fd02:1:300:527::1/64 fe80::ac3a:e2ff:fecf:d7cf/64
eth12            UP             fd02:0:200:527::1/64 fe80::ac3a:e2ff:fecf:d7ae/64
eth13            UP             fd02:1:200:527::1/64 fe80::ac3a:e2ff:fecf:d7af/64
eth14            UP             fd02:0:100:527::1/64 fe80::ac3a:e2ff:fecf:d79e/64
eth15            UP             fd02:1:100:527::1/64 fe80::ac3a:e2ff:fecf:d79f/64
eth16            UP             fd02:0:0:527::1/64 fe80::ac3a:e2ff:fecf:d7be/64
eth17            UP             fd02:1:0:527::1/64 fe80::ac3a:e2ff:fecf:d7bf/64
......
vrf-eth10        UP
vrf-eth11        UP
vrf-eth12        UP
vrf-eth13        UP
vrf-eth14        UP
vrf-eth15        UP
vrf-eth16        UP
vrf-eth17        UP
vrf-eth2         UP
vrf-eth3         UP
vrf-eth4         UP
vrf-eth5         UP
vrf-eth6         UP
vrf-eth7         UP
vrf-eth8         UP
vrf-eth9         UP
```

Then, confirm that the routing table of each VRF contains the directly connected `/64` route for its fabric interface and the summary route pointing to the leaf-side next hop (the `::2` address), marked `onlink`:

```bash
root@rs-mkc1-su6-rail-optimized-demo1:~# ip -6 route show vrf vrf-eth2
fd02:0:400:527::/64 dev eth2 proto kernel metric 256 pref medium
fd02::/24 via fd02:0:400:527::2 dev eth2 proto static metric 1024 onlink pref medium
fe80::/64 dev eth2 proto kernel metric 256 pref medium
multicast ff00::/8 dev eth2 proto kernel metric 256 pref medium
```

Then, verify that every fabric RDMA device is active. Each `mlx5` device must report `state ACTIVE` and `physical_state LINK_UP`, and be bound to the expected netdev:

```bash
root@rs-mkc1-su6-rail-optimized-demo1:~# rdma link
link mlx5_0/1 state ACTIVE physical_state LINK_UP netdev eth2
link mlx5_1/1 state ACTIVE physical_state LINK_UP netdev eth3
link mlx5_2/1 state ACTIVE physical_state LINK_UP netdev eth4
link mlx5_3/1 state ACTIVE physical_state LINK_UP netdev eth5
link mlx5_4/1 state ACTIVE physical_state LINK_UP netdev eth6
link mlx5_5/1 state ACTIVE physical_state LINK_UP netdev eth7
link mlx5_6/1 state ACTIVE physical_state LINK_UP netdev eth8
link mlx5_7/1 state ACTIVE physical_state LINK_UP netdev eth9
link mlx5_8/1 state ACTIVE physical_state LINK_UP netdev eth10
link mlx5_9/1 state ACTIVE physical_state LINK_UP netdev eth11
link mlx5_10/1 state ACTIVE physical_state LINK_UP netdev eth12
link mlx5_11/1 state ACTIVE physical_state LINK_UP netdev eth13
link mlx5_12/1 state ACTIVE physical_state LINK_UP netdev eth14
link mlx5_13/1 state ACTIVE physical_state LINK_UP netdev eth15
link mlx5_14/1 state ACTIVE physical_state LINK_UP netdev eth16
link mlx5_15/1 state ACTIVE physical_state LINK_UP netdev eth17
```

Finally, inspect the GID table of each RDMA device. Every fabric NIC must expose both its link-local GID and its ULA GID, each in RoCE v1 and v2 form, and all GIDs must be bound to the correct netdev:

```bash
root@rs-mkc1-su6-rail-optimized-demo1:~# show_gids

DEV	PORT	INDEX	GID					IPv4  		VER	DEV
---	----	-----	---					------------  	---	---
mlx5_0	1	0	fe80:0000:0000:0000:ac3a:e2ff:fecf:d75e			v1	eth2
mlx5_0	1	1	fe80:0000:0000:0000:ac3a:e2ff:fecf:d75e			v2	eth2
mlx5_0	1	2	fd02:0000:0400:0527:0000:0000:0000:0001			v1	eth2
mlx5_0	1	3	fd02:0000:0400:0527:0000:0000:0000:0001			v2	eth2
......
mlx5_15	1	0	fe80:0000:0000:0000:ac3a:e2ff:fecf:d7bf			v1	eth17
mlx5_15	1	1	fe80:0000:0000:0000:ac3a:e2ff:fecf:d7bf			v2	eth17
mlx5_15	1	2	fd02:0001:0000:0527:0000:0000:0000:0001			v1	eth17
mlx5_15	1	3	fd02:0001:0000:0527:0000:0000:0000:0001			v2	eth17
```

## GPU Fabric Test

[↑ Back to Table of Contents](#table-of-contents)

This section performs the final check from the validation list above: end-to-end reachability of the fabric data path. The examples use the two demo Droplets, whose interface IP addresses are listed below (IPv6 link-local addresses, `fe80::/64`, are omitted):

| Interface | Plane | rs-mkc1-su6-rail-optimized-demo1 | rs-mkc1-su6-rail-optimized-demo2 |
| --------- | ----- | -------------------------------- | -------------------------------- |
| eth0 | — | 201.79.43.85/20 | 165.245.192.52/21 |
| eth1 | — | 10.132.0.37/20 | 10.132.0.39/20 |
| eth2 | 0 | fd02:0:400:527::1/64 | fd02:0:400:52e::1/64 |
| eth3 | 1 | fd02:1:400:527::1/64 | fd02:1:400:52e::1/64 |
| eth4 | 0 | fd02:0:500:527::1/64 | fd02:0:500:52e::1/64 |
| eth5 | 1 | fd02:1:500:527::1/64 | fd02:1:500:52e::1/64 |
| eth6 | 0 | fd02:0:600:527::1/64 | fd02:0:600:52e::1/64 |
| eth7 | 1 | fd02:1:600:527::1/64 | fd02:1:600:52e::1/64 |
| eth8 | 0 | fd02:0:700:527::1/64 | fd02:0:700:52e::1/64 |
| eth9 | 1 | fd02:1:700:527::1/64 | fd02:1:700:52e::1/64 |
| eth10 | 0 | fd02:0:300:527::1/64 | fd02:0:300:52e::1/64 |
| eth11 | 1 | fd02:1:300:527::1/64 | fd02:1:300:52e::1/64 |
| eth12 | 0 | fd02:0:200:527::1/64 | fd02:0:200:52e::1/64 |
| eth13 | 1 | fd02:1:200:527::1/64 | fd02:1:200:52e::1/64 |
| eth14 | 0 | fd02:0:100:527::1/64 | fd02:0:100:52e::1/64 |
| eth15 | 1 | fd02:1:100:527::1/64 | fd02:1:100:52e::1/64 |
| eth16 | 0 | fd02:0:0:527::1/64 | fd02:0:0:52e::1/64 |
| eth17 | 1 | fd02:1:0:527::1/64 | fd02:1:0:52e::1/64 |

**First**, verify that every RDMA NIC can reach its gateway — the leaf switch, i.e. the `::2` address on the same /64. Run the ping from inside the corresponding VRF, once for each of the 16 fabric interfaces (`eth2` through `eth17`); all 16 pings should be successful.

```bash
# Gateway connectivity: leaf-side next hop of eth2 (Plane 0)
root@rs-mkc1-su6-rail-optimized-demo1:~# ip vrf exec vrf-eth2 ping -c3 fd02:0:400:527::2

# Gateway connectivity: leaf-side next hop of eth17 (Plane 1)
root@rs-mkc1-su6-rail-optimized-demo1:~# ip vrf exec vrf-eth17 ping -c3 fd02:1:0:527::2
```

**Second**, verify connectivity across rails, nodes, and SUs within each plane. From each fabric NIC of this Droplet, ping the ULA addresses (`::1`) of the 8 fabric NICs on a peer Droplet in the same plane — 8 × 8 pings per plane. All in-plane pings should be successful.

```bash
# Cross-SU/node/rail connectivity: from demo1's eth2 (Plane 0) to demo2's eth16 (Plane 0)
root@rs-mkc1-su6-rail-optimized-demo1:~# ip vrf exec vrf-eth2 ping -c3 fd02:0:0:52e::1
```

Note that the two planes are independent networks: a ping from a Plane 0 VRF to a Plane 1 address (for example `ip vrf exec vrf-eth2 ping -c2 -W2 fd02:1:0:52e::1`) is expected to fail.

If all checks pass, the Droplet is ready for cross-SU and cross-rail RDMA communication within each network plane.

## Documentation and Resources

[↑ Back to Table of Contents](#table-of-contents)

- [How to Configure Multi-Node GPU Droplets](https://docs.digitalocean.com/products/droplets/how-to/gpu/configure-multi-node/)