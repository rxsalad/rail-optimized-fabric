# Migration Guide: Rail-Optimized GPU Fabric

The rail-only GPU fabric in the MKC1 region will be upgraded to a rail-optimized architecture: the isolated Layer 2 networks are replaced by a Layer 3 routed fabric, organized into two independent network planes, each comprising eight fabric interfaces per B300x8 server.

After the fabric upgrade and the required application configuration changes, distributed AI workloads — model training, inference, and other GPU-intensive applications — running on B300x8 servers across multiple SUs will be able to use RDMA for cross-SU and cross-rail communication within each network plane. RDMA communication between the two planes is not supported.

## Current and Target Architecture

| **Aspect** | **Current State: Rail-Only** | **Target State: Rail-Optimized** |
|---|---|---|
| **Fabric Scope** | The RDMA fabric is isolated within each SU, restricting communication to a single SU. Each SU has two independent planes, each containing eight isolated rails. | A newly added spine layer interconnects the rail switches across all SUs in a non-blocking CLOS topology, enabling RDMA communication across SUs and rails within each plane. |
| **Network Architecture** | Rail-only topology with eight isolated Layer 2 domains per plane. | Rail-optimized Layer 3 CLOS fabric with an EVPN/VXLAN overlay within each plane. |
| **IP Addressing** | RDMA NICs use IPv6 link-local addresses (`fe80::/10`) in DOKS, while addresses can be customized for GPU Droplets. | RDMA NICs use infrastructure-assigned IPv6 Unique Local Addresses (ULAs, e.g., `fd02::/64`). |
| **Routing Context** | A single, flat network namespace with no hardware-enforced routing isolation. | Fully routed architecture with dedicated Layer 3 segments and VRF-based isolation between each NIC and its directly connected switch port. |

![Rail-optimized GPU fabric architecture: two network planes, each with a spine layer and rail leaf switches interconnecting SU 1 through SU 8](arch.png)

## Impact and Required Actions

**Upgrade impact on existing workloads:**

- Multi-node applications running on existing servers will lose RDMA connectivity during the upgrade.
- Single-node workloads remain unaffected.

**Required actions before the upgrade:**

- Plan workload scheduling and operations around the expected maintenance window.
- Understand the target network architecture.
- Identify the application and communication-library settings that may need to change to support the upgraded GPU fabric.

**Required actions after the upgrade:**

- Redeploy DOKS worker nodes or GPU Droplets that retain RDMA network configurations incompatible with the new architecture.
- Update multi-node application configurations as needed to take advantage of the upgraded GPU fabric.

## Migration Strategy

Customers should plan for the expected downtime, review the architectural changes, and implement any required application configuration updates in advance to ensure a smooth transition to the rail-optimized GPU fabric.

With the rail-optimized architecture, SU-aware deployment is no longer strictly required for redeployment, as GPU servers across different SUs can share a unified RDMA backend after the upgrade. However, for large clusters spanning multiple SUs, SU-aware deployment may still be beneficial when applications are aware of the underlying infrastructure, since routine maintenance activities — such as firmware and hardware upgrades — are typically performed on an SU basis. If all your contracted servers belong to a single SU, an SU-agnostic deployment is sufficient.

To keep things simple, customers can retain their existing deployment strategy for redeployment.

### Customers using DOKS

- Newly provisioned DOKS worker nodes after the network upgrade will be automatically configured to support the target network architecture. No additional DOKS version upgrades or networking configuration are required on the customer side.
- Customers can redeploy DOKS worker nodes by either creating a new DOKS cluster or scaling an existing cluster’s node pool from N → 0 → N, replacing the existing workers.
- On DOKS worker nodes, 16 RDMA NICs are exposed, identified as fabrics 0–15. The odd- and even-numbered fabrics belong to two separate, isolated network planes. Cross-rail and cross-SU communication are supported within each plane, while communication between the two planes is not supported.
- To expose RDMA NICs to pods, customers can use the DigitalOcean-provided ip-preserving-host-device CNI plugin. It extends the standard Host-Device CNI plugin to attach an existing RDMA NIC directly to a pod while preserving its network configuration, including IPv6 ULA addresses, associated IPv6 routes, and the VRF.
- Alternatively, host networking (sharing the node's network namespace with pods) or other approaches may be considered depending on application requirements.

Refer to [doks/doks.md](doks/doks.md) for deployment examples and configuration details.

### Customers using GPU Droplets

- Customers can run the DigitalOcean-provided `gen-netplan.sh` script either through User Data during Droplet creation, or after the Droplet is running. The script queries the metadata service endpoint inside the Droplet and configures the RDMA NICs and their routing.
- On GPU Droplets, 16 RDMA NICs are exposed, identified as eths 2–17. The odd- and even-numbered fabrics belong to two separate, isolated network planes. Cross-rail and cross-SU communication are supported within each plane, while communication between the two planes is not supported.
- For self-managed Kubernetes clusters running on top of GPU Droplets, the DigitalOcean-provided ip-preserving-host-device CNI plugin could also be used to expose RDMA NICs to pods.

Refer to [droplet/droplet.md](droplet/droplet.md) for deployment examples and configuration details.

### Application Configuration Changes

RDMA NICs are bound to dedicated VRFs and may not be directly reachable through the default IP routing context. Applications should use the out-of-band network interface for connection establishment (eth1 on GPU Droplets and DOKS worker nodes, and eth0 for pods) or explicitly specify the source interface or VRF for communication.

Application environment variables may need to be adjusted to enable cross-rail communication. For NCCL, relevant settings may include NCCL_PXN_DISABLE, NCCL_CROSS_NIC and NCCL_IB_GID_INDEX, depending on the workload and configuration.
