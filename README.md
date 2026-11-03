# Rail-Optimized GPU Fabric

This repository documents the GPU RDMA fabric of B300x8 servers in the MKC1 region, and the upgrade from the **Rail-Only** architecture to the **Rail-Optimized** architecture.

## Rail-Only (current)

- The RDMA fabric is isolated within each SU (Scalable Unit), so RDMA communication is limited to a single SU.
- Each SU has two independent network planes, each containing eight isolated rails.
- Each rail is its own Layer 2 domain (eight isolated L2 domains per plane).
- RDMA NICs use IPv6 link-local addresses (`fe80::/10`) in DOKS; addresses can be customized for GPU Droplets.
- A single, flat network namespace with no hardware-enforced routing isolation.

## Rail-Optimized (target)

- A newly added spine layer interconnects the rail switches across all SUs in a non-blocking CLOS topology (1:1 subscription).
- A Layer 3 routed fabric with an EVPN/VXLAN overlay within each plane replaces the isolated L2 networks.
- RDMA works across SUs and across rails within each plane. RDMA between the two planes is not supported.
- RDMA NICs use infrastructure-assigned IPv6 Unique Local Addresses (ULAs, e.g. `fd02::/64`).
- Fully routed, with dedicated Layer 3 segments and VRF-based isolation between each NIC and its directly connected switch port.

## Comparison

| Aspect | Rail-Only | Rail-Optimized |
|---|---|---|
| Scope | Single SU | Across all SUs, within a plane |
| Topology | Isolated rails, no spine | Rail leaf + spine, non-blocking CLOS |
| Network | Layer 2 domains | Layer 3 routed, EVPN/VXLAN |
| RDMA addressing | IPv6 link-local | IPv6 ULA |
| Routing context | Flat namespace | VRF-based isolation |
| Cross-SU RDMA | No | Yes (within a plane) |
| Cross-rail RDMA | No | Yes (within a plane) |

## Impact of the upgrade

- Multi-node workloads on existing servers lose RDMA connectivity during the upgrade; single-node workloads are unaffected.
- After the upgrade, redeploy DOKS worker nodes or GPU Droplets that retain incompatible RDMA configurations, and update multi-node application settings (for NCCL, e.g. `NCCL_PXN_DISABLE`, `NCCL_CROSS_NIC`, `NCCL_IB_GID_INDEX`).

## Documents

- [gtm/migration.md](gtm/migration.md): migration guide and required actions
- [gtm/doks/doks.md](gtm/doks/doks.md): DOKS deployment examples
- [gtm/droplet/droplet.md](gtm/droplet/droplet.md): GPU Droplet deployment examples
