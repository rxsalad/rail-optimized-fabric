# How to Configure Multi-Node GPU Droplets (B300x8, MKC1)


This guide applies exclusively to the RDMA/RoCE network configuration of B300x8 GPU Droplets in the MKC1 region.

The GPU fabric in MKC1 uses a rail-optimized Layer 3 architecture, organized into two independent network planes. Each Droplet has eight fabric interfaces per plane, which are mapped as follows:

- Plane 0: even-numbered interfaces (eth2, eth4, eth6, eth8, eth10, eth12, eth14, eth16)
- Plane 1: odd-numbered interfaces (eth3, eth5, eth7, eth9, eth11, eth13, eth15, eth17)

Each GPU is connected to one fabric NIC on each network plane, with PCI affinity maintained according to the following mapping:

- GPU i (where i = 0–7) is connected to eth(2i+2) on Plane 0 and eth(2i+3) on Plane 1.

Within each network plane, communication is supported between any two Droplets across all rails in the MKC1 region. However, communication between Plane 0 and Plane 1 is not supported.


## Configure the RDMA NICs

RDMA NICs on GPU Droplets are assigned infrastructure-managed IPv6 Unique Local Addresses (ULAs, one /64 per interface in the fd02::/24 space) and routing information. This information can be retrieved by querying the metadata service endpoint (http://169.254.169.254/v1/gpu-fabric-nics) from within the Droplet.

The network interfaces and routes can be configured by running the DigitalOcean-provided `gen-netplan.sh` script, either through User Data during Droplet creation or manually after the Droplet has been provisioned. The script queries the metadata service to retrieve the RDMA NIC configuration and automatically configures each interface with its assigned IPv6 address, dedicated virtual routing and forwarding (VRF) instance, and routing table, providing an isolated routing context for IP-based connectivity and path selection.

The script can be further customized to better integrate with your applications and deployment workflows.

### Deployment Example: With User Data

``` bash
# Get the Image ID - NVIDIA AI/ML Ready with NVLink 
doctl compute image list --public | grep NVIDIA | grep base

# Select the target VPC ID 
doctl vpcs list | grep mkc1

# Select SSH Key IDs
doctl compute ssh-key list

# Token for API access
DIGITALOCEAN_ACCESS_TOKEN=**********

# Replace IMAGE_ID, VPC_ID, and SSH_KEY_ID with the actual values obtained above
# Provision GPU Droplet - "rail-optimized-demo"
jq -n \
 --arg name "rail-optimized-demo" \
 --arg tags "demo" \
 --arg region "mkc1" \
 --arg size "gpu-b300x8-2304gb-lc-fabric-contracted" \
 --argjson image IMAGE_ID \
 --arg vpc_uuid "VPC_ID" \
 --argjson ssh_keys '[SSH_KEY_ID]' \
 --rawfile script ./gen-netplan.sh \
 '{
   name:$name, tags:$tags, region:$region, size:$size, image:$image, vpc_uuid:$vpc_uuid, ssh_keys:$ssh_keys, 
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
```


### Deployment Example: At Runtime


``` bash
# Copy the script into the Droplet
scp gen-netplan.sh root@<DROPLET_IP>:/root/

# Install the script's dependencies (jq, curl), then run it
ssh root@<DROPLET_IP> 'apt-get update -y && apt-get install -y jq curl && chmod +x /root/gen-netplan.sh && /root/gen-netplan.sh'
```


## Verify Configuration and Connectivity

After deployment, SSH into the Droplet and check the IP addresses and VRFs assigned to the fabric NICs. In both planes, every fabric interface must be UP and carry two IPv6 addresses: the ULA address reported by the metadata service, and an automatically configured link-local address, which can be ignored. The second hextet of the ULA address identifies the plane: 0 for Plane 0, 1 for Plane 1. A corresponding VRF device (vrf-eth2 through vrf-eth17) must exist and be UP.


``` bash
ip -br a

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

The routing table of each VRF contains the directly connected /64 route for its fabric interface and a summary route to `fd02::/24` pointing to the leaf switch (the ::2 address).


``` bash
ip -6 route show vrf vrf-eth2

fd02:0:400:527::/64 dev eth2 proto kernel metric 256 pref medium
fd02::/24 via fd02:0:400:527::2 dev eth2 proto static metric 1024 onlink pref medium
fe80::/64 dev eth2 proto kernel metric 256 pref medium
multicast ff00::/8 dev eth2 proto kernel metric 256 pref medium
```

For connectivity, first verify that every RDMA NIC can reach its gateway — the leaf switch, i.e. the ::2 address on the same /64. Run a ping from inside the corresponding VRF, once for each of the 16 fabric interfaces (eth2 through eth17); all 16 pings should be successful.

``` bash
# Gateway connectivity: eth2 (Plane 0)
ip vrf exec vrf-eth2 ping -c3 fd02:0:400:527::2

# Gateway connectivity: for each of the 16 fabric interfaces
for i in $(seq 2 17); do
  gw=$(ip -6 route show vrf vrf-eth$i | awk '/via/ {print $3; exit}')
  ip vrf exec vrf-eth$i ping -c3 "$gw"
done
```

Second, verify connectivity across rails and Droplets within each plane. From each fabric NIC of this Droplet, ping the ULA addresses (::1) of the eight fabric NICs on a peer Droplet in the same plane — 8 × 8 pings per plane. All in-plane pings should be successful.

``` bash
# In-plane connectivity: from eth2 (Plane 0) to a peer Droplet's fabric NIC
ip vrf exec vrf-eth2 ping -c3 <PEER_PLANE0_NIC_ULA>

# In-plane connectivity: from eth17 (Plane 1) to a peer Droplet's fabric NIC
ip vrf exec vrf-eth17 ping -c3 <PEER_PLANE1_NIC_ULA>
```

**Note:** RDMA NICs are assigned to dedicated VRFs and are not directly reachable through the default IP routing table. RDMA applications should use the out-of-band network interface (eth1 on GPU Droplets) for connection establishment, or explicitly specify the source interface or VRF when establishing connections.