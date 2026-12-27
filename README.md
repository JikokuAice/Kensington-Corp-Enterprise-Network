# Kensington Corp Enterprise Network

> **Status:** In progress | **Platform:** Cisco Packet Tracer | **Architecture:** Two-site enterprise network (HQ + Branch)

## 1. Project Overview

This project models an enterprise network connecting Kensington Corp headquarters and a branch office. It is designed to demonstrate network segmentation, dynamic routing, automated IP addressing, controlled access, Internet connectivity, and gateway redundancy.

**Implementation note:** The topology screenshot shows one router and one access switch at each site, with IT, Sales, and Management endpoint groups. The final design must add the infrastructure required for HSRP redundancy, DHCP services, and simulated Internet access. Features are **planned**, not claimed as completed.

### Project Objectives

- [ ] Build and save the HQ and Branch topology in Cisco Packet Tracer.
- [ ] Create IT, Sales, and Management VLANs.
- [ ] Configure 802.1Q trunks and inter-VLAN routing.
- [ ] Configure single-area OSPF between sites.
- [ ] Configure DHCP and DHCP relay.
- [ ] Configure NAT/PAT for simulated Internet access.
- [ ] Configure extended ACLs for Management VLAN access control.
- [ ] Configure HSRP gateway redundancy at HQ.
- [ ] Export device running configurations to `.txt` files.
- [ ] Create a clean topology diagram.
- [ ] Document connectivity and failover tests.
- [ ] Publish the project to a public GitHub repository.

## 2. Network Topology

![Kensington Corp topology](docs/images/topology.png)

**Sites:** Headquarters (HQ) and Branch. Each site has endpoint groups for IT, Sales, and Management. The screenshot depicts a router-to-router WAN connection and a switch at each site.

### Device Inventory

| Site | Device / role | Hostname | Model | Management IP | Status |
|---|---|---|---|---|---|
| HQ | Primary router | `HQ-R1` | Cisco 2911 (shown) | TBD | Planned |
| HQ | Secondary HSRP router | `HQ-R2` | TBD | TBD | To add |
| HQ | Access switch | `HQ-SW1` | TBD | TBD | Planned |
| Branch | Router | `BR-R1` | Cisco 2911 (shown) | TBD | Planned |
| Branch | Access switch | `BR-SW1` | Cisco 2960 (shown) | TBD | Planned |
| Shared / HQ | DHCP server | `DHCP-SRV` | TBD | TBD | To add / designate |
| Edge | Internet / ISP router | `ISP-R1` | TBD | TBD | To add |

> **Design decision:** For HSRP, both HQ routers need interfaces in the relevant HQ VLANs and a shared virtual default gateway. Add `HQ-R2` and ensure the HQ switching/trunk layout supports both routers. If using router-on-a-stick, confirm HSRP support on the selected Packet Tracer devices and IOS images.

## 3. VLAN and IP Addressing Plan

**Choose unique subnets for each VLAN at each site.** VLAN IDs may be reused across sites, but routed VLAN subnets must not overlap.

### HQ VLANs

| VLAN ID | VLAN name | Purpose | Network / CIDR | Subnet mask | HSRP virtual gateway | DHCP range | Reserved/static IPs |
|---|---|---|---|---|---|---|---|
| TBD | IT | IT workstations | TBD | TBD | TBD | TBD | TBD |
| TBD | SALES | Sales workstations | TBD | TBD | TBD | TBD | TBD |
| TBD | MANAGEMENT | Management workstations | TBD | TBD | TBD | TBD | TBD |

### Branch VLANs

| VLAN ID | VLAN name | Purpose | Network / CIDR | Subnet mask | Default gateway | DHCP range | Reserved/static IPs |
|---|---|---|---|---|---|---|---|
| TBD | IT | IT workstations | TBD | TBD | TBD | TBD | TBD |
| TBD | SALES | Sales workstations | TBD | TBD | TBD | TBD | TBD |
| TBD | MANAGEMENT | Management workstations | TBD | TBD | TBD | TBD | TBD |

### WAN and Transit Networks

| Link | Network / CIDR | Local interface/IP | Remote interface/IP | Purpose |
|---|---|---|---|---|
| HQ-R1 ↔ BR-R1 | TBD | TBD | TBD | Inter-site OSPF |
| HQ-R2 ↔ upstream/transit | TBD | TBD | TBD | Redundancy design (if needed) |
| HQ edge ↔ ISP | TBD | TBD | TBD | Simulated Internet |

### Addressing Decisions

- **Subnet sizing:** TBD (based on host counts and future growth).
- **Gateway convention:** TBD (for example, first usable address or an HSRP virtual IP).
- **DNS server(s):** TBD.
- **DHCP server address:** TBD.
- **Excluded DHCP addresses:** TBD (routers, switches, servers, HSRP virtual IPs).
- **IPv4 addressing rationale:** TBD.

## 4. Switch Port and Trunk Map

Fill in the **actual** port assignments from Packet Tracer; screenshot labels are not a substitute for verified interface settings.

| Switch | Interface | Connected device | Mode (access/trunk) | Access VLAN / allowed VLANs | Status |
|---|---|---|---|---|---|
| HQ-SW1 | TBD | HQ-R1 | Trunk | TBD | TBD |
| HQ-SW1 | TBD | HQ-R2 | Trunk | TBD | TBD |
| HQ-SW1 | TBD | IT PCs | Access | TBD | TBD |
| HQ-SW1 | TBD | Sales PCs | Access | TBD | TBD |
| HQ-SW1 | TBD | Management PCs | Access | TBD | TBD |
| BR-SW1 | TBD | BR-R1 | Trunk | TBD | TBD |
| BR-SW1 | TBD | IT PCs | Access | TBD | TBD |
| BR-SW1 | TBD | Sales PCs | Access | TBD | TBD |
| BR-SW1 | TBD | Management PCs | Access | TBD | TBD |

**802.1Q trunk decisions**

- Allowed VLAN IDs: TBD.
- Native VLAN: TBD.
- Trunk endpoints: TBD.
- Inter-VLAN routing method: Router-on-a-stick (proposed; verify final topology).
- Subinterface-to-VLAN mappings: TBD.

**Verification:** `show vlan brief`, `show interfaces trunk`, `show ip interface brief`.

## 5. Inter-VLAN Routing

Document each router subinterface and its VLAN gateway IP.

| Router | Physical interface | Subinterface | VLAN tag | Gateway IP / CIDR | Status |
|---|---|---|---|---|---|
| HQ-R1 | TBD | TBD | TBD | TBD | TBD |
| HQ-R2 | TBD | TBD | TBD | TBD | TBD |
| BR-R1 | TBD | TBD | TBD | TBD | TBD |

**Verification:** Ping the local VLAN gateway, then test traffic between VLANs where policy permits it. Record whether any ACL intentionally blocks a test.

## 6. Single-Area OSPF

| Setting | Value |
|---|---|
| OSPF process ID | TBD (locally significant) |
| Area | `0` (proposed single area) |
| HQ-R1 router ID | TBD |
| HQ-R2 router ID | TBD |
| BR-R1 router ID | TBD |
| Advertised HQ networks | TBD |
| Advertised Branch networks | TBD |
| WAN adjacency interface(s) | TBD |
| Passive LAN interfaces | TBD |
| Default route advertisement | TBD |

**Design rationale:** OSPF dynamically exchanges routes between HQ and Branch. Keep user-facing LAN interfaces passive where appropriate and form adjacencies on intended router links.

**Verification:** `show ip ospf neighbor`, `show ip route ospf`, `show ip protocols`; ping a remote-site host.

## 7. DHCP and DHCP Relay

| Item | Value |
|---|---|
| DHCP server device | TBD |
| DHCP server IP | TBD |
| DHCP pool per VLAN | TBD |
| Default router option per pool | TBD |
| DNS option | TBD |
| Lease duration | TBD |
| Excluded/reserved addresses | TBD |
| Relay interface(s) | TBD |
| `ip helper-address` target | TBD |

**Design rationale:** Centralize DHCP on a designated server/router and configure DHCP relay on routed VLAN interfaces that are not local to the DHCP service. Ensure DHCP pools use the correct gateway, including the HSRP virtual gateway at HQ.

**Verification:** On PCs, request DHCP addresses and inspect IP, mask, gateway, and DNS; verify cross-subnet relay works.

## 8. NAT/PAT and Simulated Internet

| Item | Value |
|---|---|
| NAT edge router | TBD |
| Inside interfaces | TBD |
| Outside interface | TBD |
| Inside subnet ACL / match rule | TBD |
| Public/ISP-facing address | TBD |
| Default route | TBD |
| PAT overload configuration | TBD |
| Simulated Internet test target | TBD |

**Design rationale:** Use PAT at the selected Internet edge to translate multiple internal private addresses through the outside address. Document whether Branch traffic exits through HQ or a separate edge.

**Verification:** `show ip nat translations`, `show ip nat statistics`, `show ip route`; test a permitted inside host reaching the simulated outside network.

## 9. Extended ACL Security Policy

> **Important:** Define the policy precisely before writing ACL rules. “Restricting the Management VLAN” could mean limiting who can reach it, limiting where its users can go, or both.

| Rule order | Source VLAN/subnet | Destination VLAN/subnet | Protocol / port | Permit / deny | Business reason |
|---|---|---|---|---|---|
| 10 | TBD | TBD | TBD | TBD | TBD |
| 20 | TBD | TBD | TBD | TBD | TBD |
| 30 | TBD | TBD | TBD | TBD | TBD |

- ACL name/number: TBD.
- Applied device/interface: TBD.
- Direction (`in`/`out`): TBD.
- Explicit required exceptions (DHCP, DNS, management access, etc.): TBD.
- Expected behavior for blocked traffic: TBD.

**Verification:** `show access-lists`, `show ip interface <interface>`; test both permitted and denied source/destination pairs.

## 10. HSRP at HQ

| HQ VLAN | HSRP group | Virtual IP | HQ-R1 real IP | HQ-R2 real IP | Active router | Priority | Preempt | Tracking |
|---|---|---|---|---|---|---|---|---|
| IT | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| Sales | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| Management | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

**Design rationale:** Two HQ routers share virtual gateway addresses, allowing hosts to keep the same default gateway during a supported router/interface failure. **Note:** A second HQ router alone does not guarantee WAN redundancy; document alternate upstream connectivity and routing if full site failover is required.

**Verification:** `show standby brief`; identify active/standby devices, simulate a gateway failure, and retest connectivity. Restore the device and document behavior.

## 11. Configuration Files

Export the final configuration from each device into the repository, for example:

```text
configs/
├── HQ-R1.txt
├── HQ-R2.txt
├── HQ-SW1.txt
├── BR-R1.txt
├── BR-SW1.txt
└── ISP-R1.txt
