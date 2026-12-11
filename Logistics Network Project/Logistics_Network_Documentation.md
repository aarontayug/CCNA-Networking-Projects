# Logistics Network — Packet Tracer Documentation


---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Design Goals and Concepts](#2-design-goals-and-concepts)
3. [Device Inventory](#3-device-inventory)
4. [Topology](#4-topology)
5. [VLAN Plan](#5-vlan-plan)
6. [IPv4 Addressing and VLSM](#6-ipv4-addressing-and-vlsm)
7. [IPv6 Addressing](#7-ipv6-addressing)
8. [Interface Reference](#8-interface-reference)
9. [Switching: Trunks, Access Ports, EtherChannel, STP](#9-switching-trunks-access-ports-etherchannel-stp)
10. [First-Hop Redundancy (HSRP)](#10-first-hop-redundancy-hsrp)
11. [Routing: OSPFv2, OSPFv3, Static Routes](#11-routing-ospfv2-ospfv3-static-routes)
12. [DHCP, DNS, and Network Services](#12-dhcp-dns-and-network-services)
13. [NAT and the Internet Edge](#13-nat-and-the-internet-edge)
14. [ACLs and Security Policy](#14-acls-and-security-policy)
15. [Telephony](#15-telephony)
16. [Endpoint Inventory](#16-endpoint-inventory)
17. [Management and Monitoring](#17-management-and-monitoring)
18. [Traffic Flow Examples](#18-traffic-flow-examples)
19. [Verification and Troubleshooting](#19-verification-and-troubleshooting)
20. [What the Design Does Well](#20-what-the-design-does-well)
21. [Conclusion](#21-conclusion)
22. [Skills Acquired and Leveled Up](#22-skills-acquired-and-leveled-up)
- [Appendix A — VLAN Database by Switch](#appendix-a--vlan-database-by-switch)
- [Appendix B — Physical Link Table](#appendix-b--physical-link-table)
- [Appendix C — Full Running Configurations](#appendix-c--full-running-configurations)

---

## 1. Executive Summary

This project is a multi-site Cisco Packet Tracer network for a logistics company with:

- A **headquarters (HQ)** built on two Layer-3 distribution switches (`HQ-DSW-1`, `HQ-DSW-2`) and two access switches (`HQ-ASW1`, `HQ-ASW2`).
- Two **branch offices** (`Branch A` and `Branch B`), each with an ISR4331 router and a 2960 access switch.
- A simulated **ISP** and public web server.
- An **IP telephony service** router supporting ten 7960 IP phones.

The HQ uses eight VLANs (10, 20, 30, 40, 50, 60, 70, and native 999). Each branch uses a local data VLAN 10 and voice VLAN 20, giving **12 logical VLANs across the whole design**. Branch VLAN 10/20 are separate broadcast domains from HQ VLAN 10/20 because a router sits between them; VLAN IDs are locally significant.

The IPv4 design is a single `172.16.0.0/16` block subnetted with VLSM into `/25`, `/26`, `/27`, `/28`, and `/30` pieces. The IPv6 design uses `2001:DB8:ABCD::/48` with a `/64` per VLAN/transit link and OSPFv3.

Major design features:

| Feature | Implementation |
|---|---|
| Default gateway redundancy | HSRPv2 on all seven HQ user/server VLANs |
| IPv6 first-hop redundancy | HSRPv6 autoconfiguration on the same VLANs |
| Layer-2 redundancy | Rapid PVST+ on the DSWs and HQ-ASW1 (PVST+ on HQ-ASW2) with root priorities aligned to HSRP; LACP EtherChannels |
| Internal routing | Multi-area OSPFv2 and OSPFv3 (area 0 HQ, area 1 Branch A, area 2 Branch B) |
| Internet edge | Static default to ISP, NAT overload on HQ-R1 |
| Address assignment | DHCP on DSW1/DSW2 and both branch routers; DHCPv6 on DSW1/DSW2 |
| Name resolution | DNS on SRV1 (`172.16.1.228`) |
| Services | HTTP/HTTPS, FTP, TFTP, NTP, Syslog, email on servers |
| Voice | Cisco Call Manager Express-style `telephony-service` on a 2811, extensions 1001–1010 |
| Security | Source-based extended ACLs on selected SVIs, SSHv2 management on the two DSWs, ISP RFC1918 filter (matches destinations, see 13.4) |

The design is strong as a VLSM/OSPF/HSRP practice project, but several configuration inconsistencies affect failover, ACL enforcement, and IPv6 operation. The most important are: the HR ACL exists only on the standby DSW, guest IPv6 references a non-existent `CCC::/64`, branch WAN interfaces are not marked `ip nat inside`, and DHCP exclusions are large enough to make several pools smaller than the stated host requirement.

---

## 2. Design Goals and Concepts

### 2.1 Scenario

A logistics company has one headquarters and two branch offices. HQ contains Sales, Guest, HR, Voice, IT, Server, and Admin functions. Each branch has data users plus an IP phone. The company needs:

- A scalable, hierarchical campus design (core/distribution → access).
- VLSM-based IPv4 addressing from `172.16.0.0/16`.
- Redundant default gateways and Layer-2 paths at HQ.
- Dynamic routing between HQ and the branches.
- Centralized DNS and application services.
- Controlled access between user groups and the internet.
- IP telephony for ten handsets.
- An IPv6 addressing and routing plan for future use.

### 2.2 Design hierarchy

| Layer | Devices | Function |
|---|---|---|
| WAN/edge | `HQ-R1`, `ISP ROUTER` | Internet handoff, NAT, default route, inter-site routing |
| Distribution/core | `HQ-DSW-1`, `HQ-DSW-2` | Inter-VLAN routing, HSRP gateways, OSPF, DHCP, ACLs, aggregation |
| Access | `HQ-ASW1`, `HQ-ASW2`, branch 2960s | VLAN access ports, voice VLAN, trunk aggregation |
| Branch | `BR-A-R1`, `BRB-R1` | Router-on-a-stick for branch VLANs, DHCP, OSPF |
| Services | `SRV1`, `SRV2`, `WEBSERVER`, `TELEPHONY SERVICE` | DNS, web, FTP/TFTP, NTP, Syslog, voice call control |
| Endpoints | PCs, printers, IP phones | User devices |

### 2.3 Key concepts demonstrated

- **VLSM:** variable-length subnet masks sized to host requirements, allocated largest-first.
- **VLANs and 802.1Q trunks:** separate broadcast domains; native VLAN 999; voice VLAN carried on access ports.
- **Router-on-a-stick:** branch router subinterfaces (`G0/0/1.10`, `.20`) carry data and voice VLANs.
- **EtherChannel/LACP:** bundled links between distribution and access switches for bandwidth and redundancy.
- **Rapid PVST+:** per-VLAN root bridge placement aligned with HSRP active gateways.
- **HSRP/HSRPv6:** first-hop redundancy with priority and preempt.
- **Multi-area OSPF:** area 0 at HQ, area 1 at Branch A, area 2 at Branch B; HQ-R1 is the area border router.
- **DHCP relay/local pools:** centralized address management per VLAN, with option 150 for phones.
- **NAT overload:** many internal `172.16.x.x` hosts share the ISP-facing address `200.110.150.2`.
- **Extended ACLs:** source-subnet policy enforcement at the first Layer-3 hop.
- **Cisco IP telephony:** `telephony-service`, `ephone-dn`, and `ephone` MAC registration.

---

## 3. Device Inventory

The project contains **50 devices**: 12 Cisco IOS network devices, 3 servers, 20 PCs, 10 IP phones, 3 printers, and 2 power distribution devices. The PDUs are lab power objects and do not participate in network traffic.

### 3.1 Network infrastructure

| Hostname | Model | Role | IOS version | Management address |
|---|---|---|---|---|
| `HQ-R1` | ISR4331 | HQ WAN/edge router, NAT, OSPF ABR | 15.4 | `172.16.2.32/32` (Loopback0) |
| `HQ-DSW-1` | Catalyst 3650-24PS | HQ distribution, HSRP active for VLAN 10/20/30 | 16.3.2 | `172.16.1.162` (VLAN 50), `172.16.1.242` (VLAN 70) |
| `HQ-DSW-2` | Catalyst 3650-24PS | HQ distribution, HSRP active for VLAN 40/50/60/70 | 16.3.2 | `172.16.1.163` (VLAN 50), `172.16.1.243` (VLAN 70) |
| `HQ-ASW1` | Catalyst 2960-24TT | HQ access: Sales and Guest | 15.0 | None (VLAN 1 shut down) |
| `HQ-ASW2` | Catalyst 2960-24TT | HQ access: Admin, IT, HR, Servers | 15.0 | None (VLAN 1 shut down) |
| `BR-A-R1` | ISR4331 | Branch A router, DHCP, OSPF area 1 | 15.4 | None (no loopback) |
| `BR-A-SWITCH` | Catalyst 2960-24TT | Branch A access | 15.0 | None (VLAN 1 shut down) |
| `BRB-R1` | ISR4331 | Branch B router, DHCP, OSPF area 2 | 15.4 | `172.16.2.34/32` (Loopback0) |
| `BR-B-SWITCH` | Catalyst 2960-24TT | Branch B access | 15.0 | None (VLAN 1 shut down) |
| `ISP ROUTER` | ISR4331 | Simulated ISP, public web server gateway | 15.4 | None |
| `INTERNET-SWITCH` | Catalyst 2960-24TT | Connects ISP to public web server | 15.0 | None |
| `TELEPHONY SERVICE` | Cisco 2811 | Call control / TFTP source for IP phones | 15.1 | `172.16.2.37/30` |

### 3.2 Servers

| Hostname | Model | IPv4 | IPv6 | Role |
|---|---|---|---|---|
| `SRV1` | Server-PT | `172.16.1.228/28` | `2001:DB8:ABCD:60::10/64` | DNS, HTTP/HTTPS, FTP, TFTP, NTP, Syslog |
| `SRV2` | Server-PT | `172.16.1.229/28` | `2001:DB8:ABCD:60::11/64` | Internal web (SPLX), HTTP/HTTPS, FTP, TFTP, NTP, Syslog |
| `WEBSERVER` | Server-PT | `200.10.10.2/24` | `2001:DB8:ABCD:CC:20C:85FF:FE91:600E/64` | Public web, HTTP/HTTPS, FTP, TFTP, NTP, Syslog |

### 3.3 Endpoint counts

| Type | Count | Location |
|---|---:|---|
| PCs | 20 | 10 at HQ (2 each in Sales, Guest, Admin, IT, HR), 5 at Branch A, 5 at Branch B |
| IP phones | 10 | 8 at HQ (2 each in Sales, Admin, IT, HR), 1 at Branch A, 1 at Branch B |
| Printers | 3 | 1 at HQ (Admin VLAN 70), 1 at Branch A, 1 at Branch B |

See [Section 16](#16-endpoint-inventory) for the authoritative per-device list.

---

## 4. Topology

### 4.1 Logical topology

```text
                              +----------------------+
                              |     ISP ROUTER       |
                              | G0/0/0       G0/0/2  |
                              +---+--------------+---+
                                  |              |
                     +------------+--+           | 200.110.150.0/30
                     | INTERNET-SWITCH |         |
                     +--------+--------+         |
                              |                  |
                     +--------+--------+         |
                     |   WEBSERVER     |         |
                     |   200.10.10.2   |         |
                     +-----------------+         |
                                                 |
                                          +------+------+
                                          |    HQ-R1    |
                                          |  ISR4331    |
                                          +--+-------+--+
                              Serial0/1/0    |       |    Serial0/1/1
                        172.16.2.16/30      |       |      172.16.2.20/30
                              +--------------+       +--------------+
                              |                                    |
                       +------+------+                      +------+------+
                       |  BR-A-R1    |                      |   BRB-R1    |
                       +------+------+                      +------+------+
                              | G0/0/1 trunk                        | G0/0/1 trunk
                       +------+------+                      +------+------+
                       | BR-A-SWITCH |                      | BR-B-SWITCH |
                       +-------------+                      +-------------+
                        Branch A PCs/phone/printer           Branch B PCs/phone/printer

                    HQ-R1 G0/0/0 (.25)           HQ-R1 G0/0/1 (.29)
                    172.16.2.24/30               172.16.2.28/30
                         |                            |
                  +------+------+              +------+------+  G1/0/22  +-------------+
                  |  HQ-DSW-1   |==============|  HQ-DSW-2   |-----------|  TELEPHONY  |
                  |  3650       | Po1 (3 links)|  3650       |  routed   |  SERVICE    |
                  +------+------+              +------+------+           +-------------+
                         |                            |
                   Po2 to HQ-ASW1               Po3 to HQ-ASW1
                   Po4 to HQ-ASW2               Po5 to HQ-ASW2

                  +-------------+              +----------------+
                  |  HQ-ASW1    |              |    HQ-ASW2     |
                  | Sales/Guest |              | Admin/IT/HR/SRV|
                  +-------------+              +----------------+
```

### 4.2 Physical and logical link summary

| Path | Links | Type | Notes |
|---|---|---:|---|
| `HQ-DSW-1` ↔ `HQ-DSW-2` | 3 | LACP `Po1` | `G1/0/3-5` on both; native 999; all user VLANs allowed |
| `HQ-DSW-1` ↔ `HQ-ASW1` | 2 | LACP `Po2` | `G1/0/1-2` ↔ `G0/1-2` |
| `HQ-DSW-2` ↔ `HQ-ASW1` | 2 | LACP `Po3` | `G1/0/23-24` ↔ `Fa0/23-24` |
| `HQ-DSW-1` ↔ `HQ-ASW2` | 2 | LACP `Po4` | `G1/0/23-24` ↔ `Fa0/23-24` |
| `HQ-DSW-2` ↔ `HQ-ASW2` | 2 | LACP `Po5` | `G1/0/1-2` ↔ `G0/1-2` |
| `HQ-DSW-1` ↔ `HQ-R1` | 1 | Routed | `172.16.2.24/30`; DSW1 `.26`, HQ-R1 `.25` |
| `HQ-DSW-2` ↔ `HQ-R1` | 1 | Routed | `172.16.2.28/30`; DSW2 `.30`, HQ-R1 `.29` |
| `HQ-DSW-2` ↔ `TELEPHONY SERVICE` | 1 | Routed | `172.16.2.36/30`; DSW2 `.38`, telephony `.37` |
| `HQ-R1` ↔ `BR-A-R1` | 1 | Serial | `172.16.2.16/30`; HQ-R1 `.17`, BR-A `.18` |
| `HQ-R1` ↔ `BRB-R1` | 1 | Serial | `172.16.2.20/30`; HQ-R1 `.21`, BRB `.22` |
| `HQ-R1` ↔ `ISP ROUTER` | 1 | Fiber | `200.110.150.0/30`; HQ-R1 `.2`, ISP `.1` |
| `ISP ROUTER` ↔ `INTERNET-SWITCH` | 1 | Copper | `200.10.10.0/24`; ISP `.1`, web server `.2` |
| `BR-A-SWITCH` ↔ `BR-A-R1` | 1 active | Static `Po1` (switch side) | Only `G0/2` is cabled; router `G0/0/1` is a plain 802.1Q trunk with subinterfaces (no port-channel) |
| `BR-B-SWITCH` ↔ `BRB-R1` | 1 | Trunk | `G0/2` ↔ `G0/0/1`; native 999, VLAN 10/20 |

The full 56-link table is in [Appendix B](#appendix-b--physical-link-table).![alt text]()

### 4.3 Endpoint attachment style
![alt text](Logistics Network Topology.png)
- At HQ, the Sales, Admin, IT, and HR PCs are **daisy-chained behind 7960 IP phones**: PC → phone PC port → phone switch port. The switch port carries `switchport access vlan <data>` plus `switchport voice vlan 40`.
- Guest PCs connect directly to `HQ-ASW1 Fa0/3-4` in VLAN 20.
- The HQ core printer and servers connect directly to `HQ-ASW2` (VLAN 70 and VLAN 60).
- At Branch A, only the manager PC is behind the phone; the other four PCs and the printer connect directly to the 2960. All Branch A access ports are configured with voice VLAN 20.
- At Branch B, only the manager PC is behind the phone; the other PCs and printer connect directly. Only `Fa0/1` has voice VLAN 20.

### 4.4 Topology Diagrams

**Packet Tracer topology** (HQ in OSPF area 0, Branch A in area 1, Branch B in area 2):

![Packet Tracer logistics network topology][Logistics Network Topology.png]

**GNS3 topology** (routers, multilayer and access switches, and VPCS hosts):

![GNS3 logistics network topology][GNS3-TOPOLOGY.png]

The GNS3 build is a reduced version of the design and uses its own device and interface names. It also has an IPv6 subnet on the ISP link (`2001:DB8:ABCD:200::/64`), which the Packet Tracer configuration does not have.

---

## 5. VLAN Plan

### 5.1 HQ VLANs

| VLAN | Name | Purpose | Subnet | Default gateway | Configured on |
|---:|---|---|---|---|---|
| 1 | default | Unused default VLAN | — | — | All switches |
| 10 | HQ-SALES | Sales users and Sales phones' data | `172.16.0.0/25` | `172.16.0.1` | DSW1, DSW2, ASW1 |
| 20 | HQ-GUEST | Guest users | `172.16.0.128/26` | `172.16.0.129` | DSW1, DSW2, ASW1 |
| 30 | HQ-HR | HR users | `172.16.1.0/26` | `172.16.1.1` | DSW1, DSW2, ASW2 |
| 40 | HQ-VOIP | Voice for all HQ phones | `172.16.1.64/26` | `172.16.1.65` | DSW1, DSW2, ASW1, ASW2 |
| 50 | HQ-IT | IT users | `172.16.1.160/27` | `172.16.1.161` | DSW1, DSW2, ASW2 |
| 60 | HQ-SERVER | SRV1 and SRV2 | `172.16.1.224/28` | `172.16.1.225` | DSW1, DSW2, ASW2 |
| 70 | HQ-ADMIN | Admin users, phone data, core printer | `172.16.1.240/28` | `172.16.1.241` | DSW1, DSW2, ASW2 |
| 999 | Native/Unused | 802.1Q native VLAN; no hosts | — | — | Trunks on all switches |

> The native VLAN name is not consistent: `Unused/Native` on DSW1/ASW1/ASW2, `Unused_Native` on DSW2, `Native/Unused` on BR-A-SWITCH, and `UNUSED_NATIVE` on BR-B-SWITCH. The VLAN ID is the same (999), so this is cosmetic.

### 5.2 Branch VLANs

| Site | VLAN | Name | Purpose | Subnet | Gateway |
|---|---:|---|---|---|---|
| Branch A | 10 | data | Wired PCs and printer | `172.16.0.192/26` | `172.16.0.193` |
| Branch A | 20 | voice | IP phone | `172.16.1.192/27` | `172.16.1.193` |
| Branch B | 10 | data | Wired PCs and printer | `172.16.1.128/27` | `172.16.1.129` |
| Branch B | 20 | voice | IP phone | `172.16.2.0/28` | `172.16.2.1` |
| Both | 999 | native | Native trunk VLAN | — | — |

### 5.3 The "12 VLANs" explained

The design has **12 logical VLANs**:

- HQ: 10, 20, 30, 40, 50, 60, 70, 999 = 8.
- Branch A: 10, 20 = 2.
- Branch B: 10, 20 = 2.
- Total = 12. VLAN 999 is also used as the native VLAN on the branch trunks; it is counted once, under HQ.

Only **eight unique VLAN IDs** exist because both branches reuse IDs 10 and 20 locally. This is valid: VLAN IDs are significant only within a Layer-2 domain. HQ VLAN 10 (`172.16.0.0/25`), Branch A VLAN 10 (`172.16.0.192/26`), and Branch B VLAN 10 (`172.16.1.128/27`) are three different broadcast domains separated by routers.

### 5.4 VLAN database notes

- `HQ-ASW1` defines only VLANs 10, 20, 40, and 999; `HQ-ASW2` defines only 30, 40, 50, 60, 70, and 999. The trunks nonetheless allow 10,20,30,40,50,60,70. Undefined VLANs are not used on that access switch locally.
- No VTP domain is configured. VLANs are effectively local; VTP mode is the default.
- VLAN 1 is not used for management. All access switches have `interface Vlan1` shut down and no management address, so they cannot be reached by SSH/SNMP.
- VLAN 999 is the native VLAN on every trunk. It is **not included in the explicit allowed VLAN lists on the HQ trunks or the Branch B trunk**; only the Branch A trunk allows `10,20,999`.

---

## 6. IPv4 Addressing and VLSM

### 6.1 Base block and allocation rule

The entire campus is addressed from **`172.16.0.0/16`** (mask `255.255.0.0`, usable range `172.16.0.1`–`172.16.255.254`). The project uses only the first three `/24` equivalents (`172.16.0.0`–`172.16.2.255`); the rest of the `/16` is unused and available for growth.

VLSM allocation rule used here:

1. List every segment and its host requirement.
2. Sort largest requirement first.
3. Allocate the smallest prefix that fits, starting at the next free block boundary.
4. Reserve infrastructure addresses (gateway, HSRP virtual IP, router/switch SVIs) inside the same subnet.
5. Allocate point-to-point WAN links as `/30` and loopbacks as `/32`.

Prefix boundaries used:

| Prefix | Mask | Block size | Usable hosts | Start alignment |
|---|---|---:|---:|---|
| `/25` | `255.255.255.128` | 128 | 126 | multiple of 128 |
| `/26` | `255.255.255.192` | 64 | 62 | multiple of 64 |
| `/27` | `255.255.255.224` | 32 | 30 | multiple of 32 |
| `/28` | `255.255.255.240` | 16 | 14 | multiple of 16 |
| `/30` | `255.255.255.252` | 4 | 2 | multiple of 4 |
| `/32` | `255.255.255.255` | 1 | 1 (host route) | any |

### 6.2 VLSM allocation table

| # | Segment | Required hosts | Subnet | Mask | Usable | Usable range | Broadcast | Gateway / VIP |
|---:|---|---:|---|---|---:|---|---|---|
| 1 | HQ-SALES | 110 | `172.16.0.0/25` | `255.255.255.128` | 126 | `172.16.0.1`–`172.16.0.126` | `172.16.0.127` | `172.16.0.1` |
| 2 | HQ-GUEST | 60 | `172.16.0.128/26` | `255.255.255.192` | 62 | `172.16.0.129`–`172.16.0.190` | `172.16.0.191` | `172.16.0.129` |
| 3 | BRANCH-A-DATA | 60 | `172.16.0.192/26` | `255.255.255.192` | 62 | `172.16.0.193`–`172.16.0.254` | `172.16.0.255` | `172.16.0.193` |
| 4 | HQ-HR | 50 | `172.16.1.0/26` | `255.255.255.192` | 62 | `172.16.1.1`–`172.16.1.62` | `172.16.1.63` | `172.16.1.1` |
| 5 | HQ-VOIP | 40 | `172.16.1.64/26` | `255.255.255.192` | 62 | `172.16.1.65`–`172.16.1.126` | `172.16.1.127` | `172.16.1.65` |
| 6 | BRANCH-B-DATA | 30 | `172.16.1.128/27` | `255.255.255.224` | 30 | `172.16.1.129`–`172.16.1.158` | `172.16.1.159` | `172.16.1.129` |
| 7 | HQ-IT | 25 (design target) | `172.16.1.160/27` | `255.255.255.224` | 30 | `172.16.1.161`–`172.16.1.190` | `172.16.1.191` | `172.16.1.161` |
| 8 | BRANCH-A-VOICE | 20 | `172.16.1.192/27` | `255.255.255.224` | 30 | `172.16.1.193`–`172.16.1.222` | `172.16.1.223` | `172.16.1.193` |
| 9 | HQ-SERVER | 12 | `172.16.1.224/28` | `255.255.255.240` | 14 | `172.16.1.225`–`172.16.1.238` | `172.16.1.239` | `172.16.1.225` |
| 10 | HQ-ADMIN | 10 | `172.16.1.240/28` | `255.255.255.240` | 14 | `172.16.1.241`–`172.16.1.254` | `172.16.1.255` | `172.16.1.241` |
| 11 | BRANCH-B-VOICE | 10 | `172.16.2.0/28` | `255.255.255.240` | 14 | `172.16.2.1`–`172.16.2.14` | `172.16.2.15` | `172.16.2.1` |
| 12 | HQ–BR-A WAN | 2 | `172.16.2.16/30` | `255.255.255.252` | 2 | `172.16.2.17`–`172.16.2.18` | `172.16.2.19` | — |
| 13 | HQ–BR-B WAN | 2 | `172.16.2.20/30` | `255.255.255.252` | 2 | `172.16.2.21`–`172.16.2.22` | `172.16.2.23` | — |
| 14 | HQ–DSW1 WAN | 2 | `172.16.2.24/30` | `255.255.255.252` | 2 | `172.16.2.25`–`172.16.2.26` | `172.16.2.27` | — |
| 15 | HQ–DSW2 WAN | 2 | `172.16.2.28/30` | `255.255.255.252` | 2 | `172.16.2.29`–`172.16.2.30` | `172.16.2.31` | — |
| 16 | HQ-R1 Loopback0 | 1 | `172.16.2.32/32` | `255.255.255.255` | 1 | `172.16.2.32` | — | — |
| 17 | BR-A Loopback0 (planned) | 1 | `172.16.2.33/32` | `255.255.255.255` | 1 | `172.16.2.33` | — | — |
| 18 | BR-B Loopback0 | 1 | `172.16.2.34/32` | `255.255.255.255` | 1 | `172.16.2.34` | — | — |
| 19 | HQ–Telephony WAN | 2 | `172.16.2.36/30` | `255.255.255.252` | 2 | `172.16.2.37`–`172.16.2.38` | `172.16.2.39` | — |
| 20 | ISP–HQ-R1 WAN | 2 | `200.110.150.0/30` | `255.255.255.252` | 2 | `200.110.150.1`–`200.110.150.2` | `200.110.150.3` | — |
| 21 | ISP–Web server | 254 | `200.10.10.0/24` | `255.255.255.0` | 254 | `200.10.10.1`–`200.10.10.254` | `200.10.10.255` | `200.10.10.1` |

### 6.3 Infrastructure addresses inside each subnet

| Segment | HSRP VIP / gateway | DSW1 SVI | DSW2 SVI | Static servers | DHCP pool range (after exclusions) |
|---|---|---|---|---|---|
| HQ-SALES | `172.16.0.1` | `172.16.0.2` | `172.16.0.3` | — | `172.16.0.11`–`172.16.0.126` |
| HQ-GUEST | `172.16.0.129` | `172.16.0.130` | `172.16.0.131` | — | `172.16.0.139`–`172.16.0.190` |
| HQ-HR | `172.16.1.1` | `172.16.1.2` | `172.16.1.3` | — | `172.16.1.11`–`172.16.1.62` |
| HQ-VOIP | `172.16.1.65` | `172.16.1.66` | `172.16.1.67` | — | `172.16.1.75`–`172.16.1.126` |
| HQ-IT | `172.16.1.161` | `172.16.1.162` | `172.16.1.163` | — | `172.16.1.171`–`172.16.1.190` |
| HQ-SERVER | `172.16.1.225` | `172.16.1.226` | `172.16.1.227` | SRV1 `.228`, SRV2 `.229` | no DHCP pool |
| HQ-ADMIN | `172.16.1.241` | `172.16.1.242` | `172.16.1.243` | — | `172.16.1.251`–`172.16.1.254` |
| BRANCH-A-DATA | `172.16.0.193` (router) | — | — | — | `172.16.0.203`–`172.16.0.254` |
| BRANCH-A-VOICE | `172.16.1.193` (router) | — | — | — | `172.16.1.203`–`172.16.1.222` |
| BRANCH-B-DATA | `172.16.1.129` (router) | — | — | — | `172.16.1.139`–`172.16.1.158` |
| BRANCH-B-VOICE | `172.16.2.1` (router) | — | — | — | `172.16.2.2`–`172.16.2.14` |

### 6.4 VLSM capacity check (hosts plus infrastructure)

The requirement column in the project brief counts **end hosts**. A real subnet must also hold its gateway/HSRP addresses. Using three infrastructure addresses for an HQ VLAN (HSRP VIP + DSW1 SVI + DSW2 SVI) and one for a branch VLAN (router subinterface):

| Segment | Required hosts | Infrastructure | Total needed | Usable | Verdict |
|---|---:|---:|---:|---:|---|
| HQ-SALES | 110 | 3 | 113 | 126 | Fits (13 spare) |
| HQ-GUEST | 60 | 3 | 63 | 62 | **Short by 1** |
| BRANCH-A-DATA | 60 | 1 | 61 | 62 | Fits (1 spare) |
| HQ-HR | 50 | 3 | 53 | 62 | Fits |
| HQ-VOIP | 40 | 3 | 43 | 62 | Fits |
| BRANCH-B-DATA | 30 | 1 | 31 | 30 | **Short by 1** |
| HQ-IT | 25 | 3 | 28 | 30 | Fits (2 spare) |
| BRANCH-A-VOICE | 20 | 1 | 21 | 30 | Fits |
| HQ-SERVER | 12 | 3 | 15 | 14 | **Short by 1** |
| HQ-ADMIN | 10 | 3 | 13 | 14 | Fits (1 spare) |
| BRANCH-B-VOICE | 10 | 1 | 11 | 14 | Fits |

If the "required hosts" figure already includes the gateway, then GUEST, BRANCH-B-DATA, and HQ-SERVER fit exactly or with spare.

### 6.5 DHCP exclusion capacity check

The DHCP excluded ranges reserve more addresses than just the infrastructure. This reduces the number of leases each pool can actually offer:

| Pool | Subnet usable | Excluded addresses | Addresses excluded | Leases available | Stated requirement | Verdict |
|---|---:|---|---:|---:|---:|---|
| HQ-SALES | 126 | `.1`–`.10` | 10 | 116 | 110 | Fits |
| HQ-GUEST | 62 | `.129`–`.138` | 10 | 52 | 60 | **Short by 8** |
| HQ-HR | 62 | `.1`–`.10` | 10 | 52 | 50 | Fits |
| HQ-VOIP | 62 | `.65`–`.74` | 10 | 52 | 40 | Fits |
| HQ-IT | 30 | `.161`–`.170` | 10 | 20 | 25 | **Short by 5** |
| HQ-ADMIN | 14 | `.241`–`.250` | 10 | 4 | 10 | **Short by 6** |
| BRANCH-A-DATA | 62 | `.193`–`.202` | 10 | 52 | 60 | **Short by 8** |
| BRANCH-A-VOICE | 30 | `.193`–`.202` | 10 | 20 | 20 | Exactly fits |
| BRANCH-B-DATA | 30 | `.129`–`.138` | 10 | 20 | 30 | **Short by 10** |
| BRANCH-B-VOICE | 14 | `.1` | 1 | 13 | 10 | Fits |

These shortfalls do not break the current lab because only a few endpoints exist per VLAN, but they would break the stated design at scale.

### 6.6 Allocation order and free space

The plan is contiguous and non-overlapping:

- `172.16.0.0/24`: SALES `/25` + GUEST `/26` + Branch A data `/26` = full `/24`.
- `172.16.1.0/24`: HR `/26` + VOIP `/26` + Branch B data `/27` + IT `/27` + Branch A voice `/27` + SERVER `/28` + ADMIN `/28` = full `/24`.
- `172.16.2.0/27`: Branch B voice `/28` + the four WAN `/30`s, which exactly fills `.0`–`.31`. The next `/27` (`172.16.2.32/27`) holds the loopbacks (`/32`: two configured, one reserved for BR-A) and the telephony `/30` in `.32`–`.39`.

`172.16.0.64/26` is **not** a separate subnet; it is the upper half of the SALES `/25`. One OSPF network statement on the DSWs references `172.16.0.64 0.0.0.63`, which overlaps the SALES block; it matches no interface and is redundant (see 11.2).

Free space: `172.16.2.40` through `172.16.255.255`, plus all of `172.16.3.0/24` onward.

### 6.7 Public addressing

| Device / link | Address | Mask | Notes |
|---|---|---|---|
| `ISP ROUTER G0/0/2` | `200.110.150.1` | `/30` | Facing HQ-R1 |
| `HQ-R1 G0/0/2` | `200.110.150.2` | `/30` | NAT outside |
| `ISP ROUTER G0/0/0` | `200.10.10.1` | `/24` | Simulated internet / web server LAN |
| `WEBSERVER` | `200.10.10.2` | `/24` | Default gateway `200.10.10.1` |
| HQ-R1 PAT address (no NAT pool) | `200.110.150.2` | — | Interface overload (PAT) |

---

## 7. IPv6 Addressing

### 7.1 Base block

The IPv6 plan uses **`2001:DB8:ABCD::/48`**. The project uses `/64` for every VLAN and transit link, a `/128` for the Branch B loopback, and SLAAC/EUI-64 or static addresses for endpoints. `2001:DB8::/32` is the documentation prefix, so this is a lab-only plan.

### 7.2 IPv6 subnet table

| Block | Use | Assigned device addresses |
|---|---|---|
| `2001:DB8:ABCD:10::/64` | HQ SALES | DSW1 `::2`, DSW2 `::3`; PC1-SALES `::4`, PC2-SALES `::5` (static) |
| `2001:DB8:ABCD:20::/64` | HQ GUEST | DSW1 `::2`, DSW2 `::3`; guests SLAAC/DHCPv6 |
| `2001:DB8:ABCD:30::/64` | HQ HR | DSW1 `::2`, DSW2 `::3`; HR PCs SLAAC |
| `2001:DB8:ABCD:40::/64` | HQ VOIP | DSW1 `::2`, DSW2 `::3`; phones use IPv4 option 150, not IPv6 |
| `2001:DB8:ABCD:50::/64` | HQ IT | DSW1 `::2`, DSW2 `::3`; IT PCs SLAAC/DHCPv6 |
| `2001:DB8:ABCD:60::/64` | HQ SERVER | DSW1 `::2`, DSW2 `::3`; SRV1 `::10`, SRV2 `::11` |
| `2001:DB8:ABCD:70::/64` | HQ ADMIN | DSW1 `::2`, DSW2 `::3`; admin PCs SLAAC/DHCPv6 |
| `2001:DB8:ABCD:120::/64` | HQ-R1 ↔ DSW1 | HQ-R1 `::1`, DSW1 `::2` |
| `2001:DB8:ABCD:130::/64` | HQ-R1 ↔ DSW2 | HQ-R1 `::1`, DSW2 `::2` |
| `2001:DB8:ABCD:110::/64` | HQ-R1 ↔ BR-A-R1 | HQ-R1 `::1`, BR-A `::2` |
| `2001:DB8:ABCD:100::/64` | HQ-R1 ↔ BRB-R1 | HQ-R1 `::1`, BRB `::2` |
| `2001:DB8:ABCD:ABD::/64` | Branch A data | BR-A-R1 `::1`; PCs SLAAC |
| `2001:DB8:ABCD:ABB::/64` | Branch A voice | BR-A-R1 `::1` |
| `2001:DB8:ABCD:BBD::/64` | Branch B data | BRB-R1 `::1`; PCs SLAAC |
| `2001:DB8:ABCD:BBB::/64` | Branch B voice | BRB-R1 `::1` |
| `2001:DB8:ABCD:203::/128` | BRB Loopback0 | BRB-R1 `::1` |
| `2001:DB8:ABCD:CC::/64` | ISP / public web server | ISP `::1`; WEBSERVER EUI-64 `...:20C:85FF:FE91:600E` |
| `2001:DB8:ABCD:CCC::/64` | **Referenced by guest IPv6 ACL but not configured anywhere** | — |

### 7.3 IPv6 host addressing behavior

| Device | Behavior |
|---|---|
| PC1-SALES / PC2-SALES | Static IPv6 `2001:DB8:ABCD:10::4/64` and `::5/64` |
| Guest PCs | IPv6 enabled, autoconfig + DHCPv6; EUI-64 addresses in `:20::/64` |
| HR PCs | SLAAC EUI-64 in `:30::/64` |
| Admin and IT PCs | IPv6 enabled, autoconfig + DHCPv6; addresses are assigned at runtime and are not stored in the saved file |
| Branch PCs | SLAAC EUI-64 in `:ABD::/64` or `:BBD::/64` |
| Servers | Static `:60::10/64` and `:60::11/64`, gateway `2001:DB8:ABCD:60::1` |
| Web server | EUI-64 in `:CC::/64`, gateway `FE80::2D0:BAFF:FE78:3901` |
| Phones | IPv4 only for call control (option 150); no IPv6 phone configuration |

The default IPv6 gateway configured on the PCs is **`FE80::1`**. DSW1 explicitly assigns `FE80::1` as the link-local address on VLAN 10 and VLAN 20 only; the other VLANs rely on HSRPv6 autoconfiguration. The servers' configured gateway `2001:DB8:ABCD:60::1` is **not** an address explicitly configured on DSW1/DSW2.

### 7.4 IPv6 routing

- **OSPFv3 process 1** runs on HQ-R1, DSW1, DSW2, BR-A-R1, and BRB-R1.
- Areas mirror OSPFv2: area 0 = HQ VLANs and DSW/HQ-R1 links; area 1 = Branch A; area 2 = Branch B.
- HQ-R1 is the IPv6 area border router.
- VLAN SVIs are `passive-interface` in OSPFv3, so no OSPFv3 hellos are sent to hosts.
- OSPFv3 router IDs: HQ-R1 `9.9.9.6`, DSW1 `1.1.1.6`, DSW2 `1.1.6.6`, BR-A `2.2.2.6`, BRB `3.3.3.6`.
- There is **no `default-information originate` in OSPFv3**, no IPv6 static default route, and no IPv6 address/OSPFv3 on the ISP-facing link `HQ-R1 G0/0/2` or `ISP G0/0/2`.
- There is **no IPv6 NAT** (NPTv6/NAT66).
- SRV1 has no AAAA records, so IPv6 name resolution is also absent.

**Consequence:** IPv6 works inside the HQ and between HQ and the branches (OSPFv3 adjacencies over the serial and core links), but there is no IPv6 path to the simulated internet. The guest IPv6 ACL is the only IPv6 security policy, and it references the wrong external prefix.

---

## 8. Interface Reference

### 8.1 HQ-R1 routed interfaces

| Interface | IPv4 address | IPv6 address | Role | OSPF |
|---|---|---|---|---|
| `Loopback0` | `172.16.2.32/32` | — | Stable loopback (router ID is set manually to `9.9.9.9`) | Not advertised (no network statement) |
| `GigabitEthernet0/0/0` | `172.16.2.25/30` | `2001:DB8:ABCD:120::1/64` | To DSW1 `G1/0/6` | v2 area 0, v3 area 0; `ip nat inside`; OSPF priority 255 |
| `GigabitEthernet0/0/1` | `172.16.2.29/30` | `2001:DB8:ABCD:130::1/64` | To DSW2 `G1/0/6` | v2 area 0, v3 area 0; `ip nat inside`; OSPF priority 255 |
| `GigabitEthernet0/0/2` | `200.110.150.2/30` | — | To ISP `G0/0/2` | No OSPF; `ip nat outside`; static default out |
| `Serial0/1/0` | `172.16.2.17/30` | `2001:DB8:ABCD:110::1/64` | To BR-A-R1 | v2 area 1, v3 area 1; clock rate 2,000,000 |
| `Serial0/1/1` | `172.16.2.21/30` | `2001:DB8:ABCD:100::1/64` | To BRB-R1 | v2 area 2, v3 area 2; clock rate 2,000,000 |

### 8.2 HQ-DSW-1 SVIs and routed port

| Interface | IPv4 address | IPv6 address | VLAN / role | HSRP | ACL / DHCPv6 |
|---|---|---|---|---|---|
| `GigabitEthernet1/0/6` | `172.16.2.26/30` | `2001:DB8:ABCD:120::2/64` | To HQ-R1 | — | OSPF area 0 |
| `Vlan10` | `172.16.0.2/25` | `2001:DB8:ABCD:10::2/64` | HQ-SALES | Group 10 VIP `.1`, priority 200, preempt; group 11 IPv6 autoconfig, priority 200, preempt | `VLAN_10_SALES_ACCESS_LIST` in; helper `172.16.0.2` (self) |
| `Vlan20` | `172.16.0.130/26` | `2001:DB8:ABCD:20::2/64` | HQ-GUEST | Group 20 VIP `.129`, priority 200, preempt; group 21 IPv6 autoconfig, priority 200, preempt | `VLAN_20_GUEST_ACCESS_LIST` in; IPv6 ACL in (duplicated); DHCPv6 `HQ-GUEST_IPV6`; helper self |
| `Vlan30` | `172.16.1.2/26` | `2001:DB8:ABCD:30::2/64` | HQ-HR | Group 30 VIP `172.16.1.1`, priority 200, preempt; group 31 IPv6 autoconfig, priority 200, preempt | No IPv4 ACL; DHCPv6 `HQ-HR_IPV6`; helper self |
| `Vlan40` | `172.16.1.66/26` | `2001:DB8:ABCD:40::2/64` | HQ-VOIP | Group 40 VIP `172.16.1.65`, priority 90 (standby); group 41 IPv6 autoconfig, priority 90 | DHCPv6 reference `HQ-VOIP_IPV4` (pool does not exist); helper self |
| `Vlan50` | `172.16.1.162/27` | `2001:DB8:ABCD:50::2/64` | HQ-IT | Group 50 VIP `172.16.1.161`, priority 90; group 51 IPv6 autoconfig, priority 90 | No IPv4 ACL; DHCPv6 reference `HQ-IT_IPV6` (pool is on DSW2) |
| `Vlan60` | `172.16.1.226/28` | `2001:DB8:ABCD:60::2/64` | HQ-SERVER | Group 60 VIP `172.16.1.225`, priority 90; group 61 IPv6 autoconfig, priority 90 | No ACL; no DHCPv6 server |
| `Vlan70` | `172.16.1.242/28` | `2001:DB8:ABCD:70::2/64` | HQ-ADMIN | Group 70 VIP `172.16.1.241`, priority 90; group 71 IPv6 autoconfig, priority 90 | No IPv4 ACL; DHCPv6 reference `HQ-ADMIN_IPV6` (pool is on DSW2) |

### 8.3 HQ-DSW-2 SVIs and routed ports

| Interface | IPv4 address | IPv6 address | VLAN / role | HSRP | ACL / DHCPv6 |
|---|---|---|---|---|---|
| `GigabitEthernet1/0/6` | `172.16.2.30/30` | `2001:DB8:ABCD:130::2/64` | To HQ-R1 | — | OSPF area 0 |
| `GigabitEthernet1/0/22` | `172.16.2.38/30` | — | To telephony router | — | OSPF network `172.16.2.36/30` area 0 |
| `Vlan10` | `172.16.0.3/25` | `2001:DB8:ABCD:10::3/64` | HQ-SALES | Group 10 VIP `.1`, priority 90 (standby); group 11 IPv6 autoconfig, priority 90 | No ACL, no helper, no DHCPv6 |
| `Vlan20` | `172.16.0.131/26` | `2001:DB8:ABCD:20::3/64` | HQ-GUEST | Group 20 VIP `.129`, priority 90; group 21 IPv6 autoconfig, priority 90 | IPv6 ACL (duplicated); no helper, no DHCPv6 |
| `Vlan30` | `172.16.1.3/26` | `2001:DB8:ABCD:30::3/64` | HQ-HR | Group 30 VIP `172.16.1.1`, priority 90; group 31 IPv6 autoconfig, priority 90 | `VLAN_30_HR_ACCESS_LIST` in; no helper, no DHCPv6 |
| `Vlan40` | `172.16.1.67/26` | `2001:DB8:ABCD:40::3/64` | HQ-VOIP | Group 40 VIP `172.16.1.65`, priority 200, preempt (active); group 41 IPv6 autoconfig, priority 200, preempt | No ACL; no DHCPv6/helper |
| `Vlan50` | `172.16.1.163/27` | `2001:DB8:ABCD:50::3/64` | HQ-IT | Group 50 VIP `172.16.1.161`, priority 200, preempt (active); group 51 IPv6 autoconfig, priority 200, preempt | `VLAN_50_IT_ACCESS_LIST` in; helper self; DHCPv6 `HQ-IT_IPV6` |
| `Vlan60` | `172.16.1.227/28` | `2001:DB8:ABCD:60::3/64` | HQ-SERVER | Group 60 VIP `172.16.1.225`, priority 200, preempt (active); group 61 IPv6 autoconfig, priority 200, preempt | No ACL; no DHCPv6 |
| `Vlan70` | `172.16.1.243/28` | `2001:DB8:ABCD:70::3/64` | HQ-ADMIN | Group 70 VIP `172.16.1.241`, priority 200, preempt (active); group 71 IPv6 autoconfig, priority 200, preempt | `VLAN_70_ADMIN_ACCESS_LIST` in; helper self; DHCPv6 `HQ-ADMIN_IPV6` |

### 8.4 Branch routers

| Device | Interface | IPv4 | IPv6 | Role / OSPF |
|---|---|---|---|---|
| `BR-A-R1` | `GigabitEthernet0/0/1.10` | `172.16.0.193/26` | `2001:DB8:ABCD:ABD::1/64` | Branch A data; OSPFv2/v3 area 1; passive |
| `BR-A-R1` | `GigabitEthernet0/0/1.20` | `172.16.1.193/27` | `2001:DB8:ABCD:ABB::1/64` | Branch A voice; OSPFv2/v3 area 1; passive |
| `BR-A-R1` | `Serial0/1/0` | `172.16.2.18/30` | `2001:DB8:ABCD:110::2/64` | WAN to HQ-R1; OSPFv2/v3 area 1 |
| `BRB-R1` | `Loopback0` | `172.16.2.34/32` | `2001:DB8:ABCD:203::1/128` | Loopback (router ID is set manually to `3.3.3.3`); IPv4 OSPF area 2; no OSPFv3 statement |
| `BRB-R1` | `GigabitEthernet0/0/1.10` | `172.16.1.129/27` | `2001:DB8:ABCD:BBD::1/64` | Branch B data; OSPFv2/v3 area 2; passive |
| `BRB-R1` | `GigabitEthernet0/0/1.20` | `172.16.2.1/28` | `2001:DB8:ABCD:BBB::1/64` | Branch B voice; OSPFv2/v3 area 2; passive |
| `BRB-R1` | `Serial0/1/0` | `172.16.2.22/30` | `2001:DB8:ABCD:100::2/64` | WAN to HQ-R1; OSPFv2/v3 area 2 |

`BR-A-R1 G0/0/2`, `S0/1/1`; `BRB-R1 G0/0/0`, `G0/0/2`, `S0/1/1` are shut down and unaddressed. `BR-A-R1 G0/0/0` is unaddressed but has no `shutdown` command.

### 8.5 ISP and telephony

| Device | Interface | IPv4 | IPv6 | Notes |
|---|---|---|---|---|
| `ISP ROUTER` | `G0/0/0` | `200.10.10.1/24` | `2001:DB8:ABCD:CC::1/64` | To INTERNET-SWITCH; `ip nat inside` (no NAT rules) |
| `ISP ROUTER` | `G0/0/2` | `200.110.150.1/30` | — | To HQ-R1; `ip nat outside`; `BLOCK_RFC_ADDRESS` inbound |
| `TELEPHONY SERVICE` | `Fa0/0` | `172.16.2.37/30` | — | To DSW2 `G1/0/22`; default route to `172.16.2.38` |

---

## 9. Switching: Trunks, Access Ports, EtherChannel, STP

### 9.1 Access port map

#### HQ-ASW1 (Sales and Guest)

| Port(s) | Mode | Access VLAN | Voice VLAN | Connected device | Notes |
|---|---|---|---|---|---|
| `Fa0/1` | access | 10 | 40 | SALES-IP-PHONE1 → PC1-SALES | PortFast |
| `Fa0/2` | access | 10 | 40 | SALES-IP-PHONE2 → PC2-SALES | PortFast |
| `Fa0/3` | access | 20 | — | PC1-GUEST | PortFast |
| `Fa0/4` | access | 20 | — | PC2-GUEST | PortFast |
| `Fa0/5`–`Fa0/22` | access | 999 | — | — | Shutdown |
| `Fa0/23`–`Fa0/24` | trunk | — | — | DSW2 `G1/0/23-24` | `Po3`, LACP active |
| `G0/1`–`G0/2` | trunk | — | — | DSW1 `G1/0/1-2` | `Po2`, LACP active |

#### HQ-ASW2 (Admin, IT, HR, Servers)

| Port(s) | Mode | Access VLAN | Voice VLAN | Connected device | Notes |
|---|---|---|---|---|---|
| `Fa0/1` | access | 70 | 40 | ADMIN-PHONE1 → PC1-ADMIN | PortFast |
| `Fa0/2` | access | 70 | 40 | ADMIN-PHONE2 → PC2-ADMIN | PortFast |
| `Fa0/3` | access | 70 | — | PRINTER-CORE | PortFast |
| `Fa0/4` | access | 50 | 40 | IT-PHONE1 → PC1-IT | PortFast |
| `Fa0/5` | access | 50 | 40 | IT-PHONE2 → PC2-IT | PortFast |
| `Fa0/6` | access | 30 | 40 | HR-PHONE1 → PC1-HR | PortFast |
| `Fa0/7` | access | 30 | 40 | HR-PHONE2 → PC2-HR | PortFast |
| `Fa0/8` | access | 60 | — | SRV1 | PortFast |
| `Fa0/9` | access | 60 | — | SRV2 | PortFast |
| `Fa0/10`–`Fa0/22` | access | 999 | — | — | Shutdown |
| `Fa0/23`–`Fa0/24` | trunk | — | — | DSW1 `G1/0/23-24` | `Po4`, LACP active |
| `G0/1`–`G0/2` | trunk | — | — | DSW2 `G1/0/1-2` | `Po5`, LACP active |

#### BR-A-SWITCH

| Port(s) | Mode | Access VLAN | Voice VLAN | Connected device |
|---|---|---|---|---|
| `Fa0/1` | access | 10 | 20 | BR-A-PHONE → PC-A-BRANCH MANAGER'S PC |
| `Fa0/2` | access | 10 | 20 | PC-A-DISPATCH |
| `Fa0/3` | access | 10 | 20 | PC-A-INVENTORY |
| `Fa0/4` | access | 10 | 20 | PC-A-CUSTOMER-HOTLINE |
| `Fa0/5` | access | 10 | 20 | PC-A-WAREHOUSE |
| `Fa0/6` | access | 10 | 20 | BR-A-PRINTER |
| `Fa0/7`–`Fa0/24` | access | 999 | — | Shutdown |
| `G0/1`–`G0/2` | trunk | — | — | `Po1` (only `G0/2` has a physical link to BR-A-R1) |

#### BR-B-SWITCH

| Port(s) | Mode | Access VLAN | Voice VLAN | Connected device |
|---|---|---|---|---|
| `Fa0/1` | access | 10 | 20 | BR-B-PHONE → PC-B-BRANCH MANAGER'S PC |
| `Fa0/2` | access | 10 | — | PC-B-DISPATCH |
| `Fa0/3` | access | 10 | — | PC-B-WAREHOUSE PC |
| `Fa0/4` | access | 10 | — | PC-B-INVENTORY |
| `Fa0/5` | access | 10 | — | PC-B-CUSTOMER'S HOTLINE |
| `Fa0/6` | access | 10 | — | BR-B-PRINTER |
| `Fa0/7`–`Fa0/24` | access | 999 | — | Shutdown |
| `G0/1` | access | 999 | — | Shutdown |
| `G0/2` | trunk | — | — | To BRB-R1 `G0/0/1` |

`INTERNET-SWITCH` is unconfigured: all ports are in VLAN 1, with `Fa0/1` to WEBSERVER and `G0/1` to ISP.

### 9.2 Trunk map

| Trunk | Encapsulation | Native VLAN | Allowed VLANs | Negotiation |
|---|---|---|---|---|
| DSW1 `Po1` ↔ DSW2 `Po1` | 802.1Q | 999 | 10,20,30,40,50,60,70 | LACP active/active |
| DSW1 `Po2` ↔ ASW1 `Po2` | 802.1Q | 999 | 10,20,30,40,50,60,70 | LACP active/active |
| DSW2 `Po3` ↔ ASW1 `Po3` | 802.1Q | 999 | 10,20,30,40,50,60,70 | LACP active/active |
| DSW1 `Po4` ↔ ASW2 `Po4` | 802.1Q | 999 | 10,20,30,40,50,60,70 | LACP active/active |
| DSW2 `Po5` ↔ ASW2 `Po5` | 802.1Q | 999 | 10,20,30,40,50,60,70 | LACP active/active |
| BR-A-SWITCH `Po1` (member `G0/2`) ↔ BR-A-R1 `G0/0/1` | 802.1Q | 999 | 10,20,999 | Static `mode on` on switch; router side is a plain trunk with subinterfaces |
| BR-B-SWITCH `G0/2` ↔ BRB-R1 `G0/0/1` | 802.1Q | 999 | 10,20 | Default (DTP) |

All HQ trunks carry the same seven user VLANs in their allowed lists; native VLAN 999 is configured but is not in the allowed list. Branch A allows `10,20,999`; Branch B allows `10,20` only.

### 9.3 EtherChannel summary

| Bundle | Members | Protocol | Status in saved config | Notes |
|---|---|---|---|---|
| `Po1` (DSW1 ↔ DSW2) | 3 × 1 Gbps (`G1/0/3-5`) | LACP | Active on both | 3 Gbps logical core link |
| `Po2` (DSW1 ↔ ASW1) | 2 × 1 Gbps (`G1/0/1-2` ↔ `G0/1-2`) | LACP | Active on both | 2 Gbps access uplink |
| `Po3` (DSW2 ↔ ASW1) | 2 × 100 Mbps (`G1/0/23-24` ↔ `Fa0/23-24`) | LACP | Active on both | 200 Mbps access uplink (FastEthernet members) |
| `Po4` (DSW1 ↔ ASW2) | 2 × 100 Mbps (`G1/0/23-24` ↔ `Fa0/23-24`) | LACP | Active on both | 200 Mbps access uplink (FastEthernet members) |
| `Po5` (DSW2 ↔ ASW2) | 2 × 1 Gbps (`G1/0/1-2` ↔ `G0/1-2`) | LACP | Active on both | 2 Gbps access uplink |
| `Po1` (BR-A-SWITCH) | 2 × 1 Gbps (`G0/1-2`) | Static `on` | Only `G0/2` cabled | Single-member bundle; `G0/1` has no link |

LACP uses the default system priority and port priority. There is no `lacp fast-switchover`, no `min-links`, and no load-balancing configuration (default `src-dst-ip` on the 3650 platform for L3; Packet Tracer behavior is simplified).

### 9.4 Spanning tree

| Switch | STP mode | VLAN 10/20/30 priority | VLAN 40/50/60/70 priority |
|---|---|---:|---:|
| `HQ-DSW-1` | Rapid PVST+ | 24576 (root) | 28672 (secondary) |
| `HQ-DSW-2` | Rapid PVST+ | 28672 (secondary) | 24576 (root) |
| `HQ-ASW1` | Rapid PVST+ | default 32768 | default 32768 |
| `HQ-ASW2` | PVST+ (default) | default 32768 | default 32768 |
| `BR-A-SWITCH` | PVST+ (default) | default 32768 | default 32768 |
| `BR-B-SWITCH` | PVST+ (default) | default 32768 | default 32768 |

The root bridge for each VLAN is aligned with the HSRP active gateway:

- VLAN 10/20/30: DSW1 is root **and** HSRP active.
- VLAN 40/50/60/70: DSW2 is root **and** HSRP active.

With this alignment, Layer-2 traffic and the Layer-3 gateway use the same distribution switch, so a packet does not cross the core twice.

PortFast is enabled on all HQ access ports. There is **no BPDU guard, root guard, loop guard, or storm control** configured. `HQ-ASW2` runs default PVST+ rather than Rapid PVST+, so it converges more slowly than the rest of the HQ access layer. The branch switches also run default PVST+.

### 9.5 Layer-2 observations

- The native VLAN 999 is not in the explicit allowed VLAN lists on the HQ trunks or the Branch B trunk (Branch A includes it).
- `BR-A-SWITCH` builds `Po1` with `channel-group 1 mode on` on `G0/1` and `G0/2`, but only `G0/2` is connected to the router. A static port-channel with one active member still forwards, but it provides no redundancy.
- No access port has port security, DHCP snooping, Dynamic ARP Inspection, or IP Source Guard. A rogue device can spoof MAC/IP addresses or run a rogue DHCP server.
- No management VLAN/SVI exists on the access switches; `Vlan1` is shut down. Remote management is limited to the two DSWs.

---

## 10. First-Hop Redundancy (HSRP)

### 10.1 HSRPv2 groups

All HQ SVIs run HSRP version 2. Priorities are 200 for the active router and 90 for the standby. Preempt is configured on the active side of each group.

| VLAN | Virtual IP (gateway) | DSW1 priority / role | DSW1 preempt | DSW2 priority / role | DSW2 preempt |
|---|---|---:|---|---:|---|
| 10 | `172.16.0.1` | 200 / Active | Yes | 90 / Standby | No |
| 20 | `172.16.0.129` | 200 / Active | Yes | 90 / Standby | No |
| 30 | `172.16.1.1` | 200 / Active | Yes | 90 / Standby | No |
| 40 | `172.16.1.65` | 90 / Standby | No | 200 / Active | Yes |
| 50 | `172.16.1.161` | 90 / Standby | No | 200 / Active | Yes |
| 60 | `172.16.1.225` | 90 / Standby | No | 200 / Active | Yes |
| 70 | `172.16.1.241` | 90 / Standby | No | 200 / Active | Yes |

Default HSRP timers are used: hello 3 seconds, hold 10 seconds. There is no HSRP authentication, no group name, and no interface tracking.

### 10.2 HSRPv6 groups

| VLAN | HSRPv6 group | DSW1 priority | DSW2 priority | Virtual behavior |
|---|---:|---:|---:|---|
| 10 | 11 | 200 | 90 | `standby 11 ipv6 autoconfig` |
| 20 | 21 | 200 | 90 | `standby 21 ipv6 autoconfig` |
| 30 | 31 | 200 | 90 | `standby 31 ipv6 autoconfig` |
| 40 | 41 | 90 | 200 | `standby 41 ipv6 autoconfig` |
| 50 | 51 | 90 | 200 | `standby 51 ipv6 autoconfig` |
| 60 | 61 | 90 | 200 | `standby 61 ipv6 autoconfig` |
| 70 | 71 | 90 | 200 | `standby 71 ipv6 autoconfig` |

`autoconfig` lets HSRPv6 derive the virtual MAC/link-local behavior automatically. There is no explicit global virtual IPv6 address on any group. `FE80::1` is manually assigned as the link-local address on DSW1 `Vlan10` and `Vlan20` only, yet all PCs use `FE80::1` as their IPv6 gateway.

### 10.3 Failover behavior and gaps

**If DSW1 fails:**

- DSW2 becomes HSRP active for VLAN 10, 20, and 30 (it is already active for 40–70). When DSW1 recovers, preempt lets it reclaim 10, 20, and 30.
- Existing DHCP leases in VLAN 10/20/30 keep working until renewal.
- DSW2 has **no DHCP pools and no `ip helper-address`** for VLAN 10/20/30, so new DHCP clients cannot get an address.
- DSW2 has no DHCPv6 server for VLAN 10/20/30 either.

**If DSW2 fails:**

- DSW1 becomes HSRP active for VLAN 40, 50, 60, and 70.
- DSW1 has a VOIP pool but its VLAN 40 DHCPv6 reference is broken; DSW1 has no IT/ADMIN IPv4 pools and no helpers for VLAN 50/70.
- New DHCP clients in VLAN 50/70 fail; VLAN 40 IPv4 may still work from the local pool, but IPv6 does not.

**Uplink failure:** Neither DSW tracks `G1/0/6` or the EtherChannels. If the active DSW loses its uplink to HQ-R1, it stays HSRP active and blackholes traffic.

**Preempt asymmetry:** Only the intended active router has `preempt`. It reclaims its groups after recovering; the standby router does not preempt.

**ECMP and ACL placement:** Both DSWs advertise every VLAN subnet into OSPF with the same cost, so HQ-R1 and the branches can load-balance traffic to a VLAN across both DSWs. Source-VLAN ACLs are applied inbound on an SVI and therefore only filter traffic that the local switch routes from that VLAN; they do not filter traffic destined *to* the VLAN. Because several ACLs exist on only one DSW, policy enforcement also depends on which DSW is the active gateway (for example, HR is unfiltered while DSW1 is active). See Sections 14.9 and 14.10.

---

## 11. Routing: OSPFv2, OSPFv3, Static Routes

### 11.1 OSPFv2 areas

| Area | Devices | Interfaces / networks |
|---|---|---|
| 0 (backbone) | HQ-R1, DSW1, DSW2 | HQ VLANs 10–70; DSW1–HQ-R1 `172.16.2.24/30`; DSW2–HQ-R1 `172.16.2.28/30`; DSW2–telephony `172.16.2.36/30` |
| 1 | HQ-R1, BR-A-R1 | HQ-R1–BR-A `172.16.2.16/30`; Branch A data `172.16.0.192/26`; Branch A voice `172.16.1.192/27` |
| 2 | HQ-R1, BRB-R1 | HQ-R1–BRB `172.16.2.20/30`; Branch B data `172.16.1.128/27`; Branch B voice `172.16.2.0/28`; BRB loopback `172.16.2.34/32` |

`HQ-R1` is the only area border router. `DSW1` and `DSW2` are internal routers in area 0. `BR-A-R1` and `BRB-R1` are internal routers in their respective areas; they do not have an area 0 interface.

OSPFv2 router IDs:

| Device | Router ID |
|---|---|
| HQ-R1 | `9.9.9.9` |
| HQ-DSW-1 | `1.1.1.1` |
| HQ-DSW-2 | `1.1.1.2` |
| BR-A-R1 | `2.2.2.2` |
| BRB-R1 | `3.3.3.3` |
| ISP ROUTER | not running OSPF |
| TELEPHONY SERVICE | `router ospf 1` exists but has no `network` statements |

### 11.2 OSPFv2 network statements

**HQ-R1:**

```text
network 172.16.2.24 0.0.0.3 area 0
network 172.16.2.28 0.0.0.3 area 0
network 172.16.2.16 0.0.0.3 area 1
network 172.16.2.20 0.0.0.3 area 2
default-information originate
```

**DSW1 and DSW2** (identical except the WAN /30 and the telephony /30 on DSW2):

```text
network 172.16.0.0 0.0.0.127 area 0
network 172.16.0.64 0.0.0.63 area 0
network 172.16.1.0 0.0.0.63 area 0
network 172.16.1.64 0.0.0.63 area 0
network 172.16.1.160 0.0.0.31 area 0
network 172.16.1.224 0.0.0.15 area 0
network 172.16.1.240 0.0.0.15 area 0
network 172.16.0.128 0.0.0.63 area 0
```

DSW1 adds `network 172.16.2.24 0.0.0.3 area 0`; DSW2 adds `network 172.16.2.28 0.0.0.3 area 0` and `network 172.16.2.36 0.0.0.3 area 0`.

The `network 172.16.0.64 0.0.0.63` statement is redundant: it overlaps the SALES `/25` but matches no interface address. It does not create a separate route.

**BR-A-R1:**

```text
network 172.16.0.192 0.0.0.63 area 1
network 172.16.1.192 0.0.0.31 area 1
network 172.16.2.16 0.0.0.3 area 1
```

**BRB-R1:**

```text
network 172.16.1.128 0.0.0.31 area 2
network 172.16.2.0 0.0.0.15 area 2
network 172.16.2.20 0.0.0.3 area 2
network 172.16.2.34 0.0.0.0 area 2
```

### 11.3 OSPFv3

OSPFv3 is enabled per interface with `ipv6 ospf 1 area <n>` rather than with `network` statements.

| Device | OSPFv3 interfaces | Passive interfaces |
|---|---|---|
| HQ-R1 | `G0/0/0`, `G0/0/1` (area 0); `S0/1/0` (area 1); `S0/1/1` (area 2) | None |
| DSW1 | `G1/0/6` (area 0); VLAN 10–70 (area 0) | VLAN 10–70 |
| DSW2 | `G1/0/6` (area 0); VLAN 10–70 (area 0) | VLAN 10–70 |
| BR-A-R1 | `G0/0/1.10`, `.20`, `S0/1/0` (area 1) | `G0/0/1.10`, `.20` |
| BRB-R1 | `G0/0/1.10`, `.20`, `S0/1/0` (area 2) | `G0/0/1.10`, `.20` |

OSPFv3 router IDs: HQ-R1 `9.9.9.6`, DSW1 `1.1.1.6`, DSW2 `1.1.6.6`, BR-A `2.2.2.6`, BRB `3.3.3.6`.

There is no OSPFv3 `default-information originate`, no IPv6 static default, and no IPv6 on `HQ-R1 G0/0/2` or `ISP G0/0/2`. IPv6 routing therefore stops at HQ-R1.

### 11.4 Static routes and defaults

| Device | Static route | Purpose |
|---|---|---|
| `HQ-R1` | `ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/2` | Default to ISP |
| `ISP ROUTER` | `ip route 172.16.0.0 255.255.0.0 200.110.150.2` | Return route to the internal network |
| `TELEPHONY SERVICE` | `ip route 0.0.0.0 0.0.0.0 172.16.2.38` | Default to DSW2 |

HQ-R1 injects its default into OSPFv2 with `default-information originate`. Because the static default exists, OSPF advertises `0.0.0.0/0` as an external type-2 route to DSW1, DSW2, BR-A-R1, and BRB-R1.

### 11.5 Expected routing behavior

- HQ VLANs are connected on both DSWs and advertised into OSPF area 0. HQ-R1, BR-A-R1, and BRB-R1 learn each VLAN subnet via OSPF.
- Branch data/voice subnets are advertised from BR-A-R1 (area 1) and BRB-R1 (area 2) as inter-area routes at HQ-R1, then as OSPF routes at the DSWs.
- HQ-R1 has a static default to ISP and injects it; the DSWs and branches use HQ-R1 as their gateway to the internet.
- The ISP has only a static route back to `172.16.0.0/16`; it does not run OSPF.
- The telephony router is a stub: it has a connected `172.16.2.36/30` and a static default to DSW2, but it does not exchange OSPF routes.
- Because both DSWs advertise the same VLAN subnets with equal cost, expect **equal-cost multipath** from HQ-R1 to each VLAN (one path via DSW1, one via DSW2). This is visible in `show ip route` as two next hops for the same prefix.

### 11.6 OSPF cost and timers

- `auto-cost reference-bandwidth 10000` is set on HQ-R1, DSW1, DSW2, BR-A-R1, and BRB-R1, i.e. a 10 Gbps reference. Cost is `10000 / interface bandwidth in Mbps`: a 1 Gbps link has cost 10, a 100 Mbps link has cost 100, and a serial interface using the IOS default 1544 kbps bandwidth has cost about 6476. The configured `clock rate` does not change the bandwidth used for OSPF cost; verify with `show ip ospf interface`.
- Default OSPF hello/dead timers are used: 10/40 seconds on Ethernet and serial.
- No OSPF authentication, no stub/NSSA areas, no summarization, and no `passive-interface default`.
- `log-adjacency-changes` is enabled on all OSPF processes.

---

## 12. DHCP, DNS, and Network Services

### 12.1 DHCPv4 pools

| Device | Pool | Network / mask | Default router | DNS | Option 150 | Excluded |
|---|---|---|---|---|---|---|
| DSW1 | `HQ-SALES_DHCP` | `172.16.0.0 255.255.255.128` | `172.16.0.1` | `172.16.1.228` | — | `172.16.0.1`–`.10` |
| DSW1 | `HQ-GUEST_IPV4` | `172.16.0.128 255.255.255.192` | `172.16.0.129` | `172.16.1.228` | — | `172.16.0.129`–`.138` |
| DSW1 | `HQ-HR_IPV4` | `172.16.1.0 255.255.255.192` | `172.16.1.1` | `172.16.1.228` | — | `172.16.1.1`–`.10` |
| DSW1 | `HQ-VOIP_IPV4` | `172.16.1.64 255.255.255.192` | `172.16.1.65` | `172.16.1.228` | `172.16.2.37` | `172.16.1.65`–`.74` |
| DSW2 | `HQ-IT_IPV4` | `172.16.1.160 255.255.255.224` | `172.16.1.161` | `172.16.1.228` | — | `172.16.1.161`–`.170` |
| DSW2 | `HQ-ADMIN_IPV4` | `172.16.1.240 255.255.255.240` | `172.16.1.241` | `172.16.1.228` | — | `172.16.1.241`–`.250` |
| BR-A-R1 | `BRANCH-A-IPV4` | `172.16.0.192 255.255.255.192` | `172.16.0.193` | `172.16.1.228` | — | `172.16.0.193`–`.202` |
| BR-A-R1 | `BRANCH-A-VOICE` | `172.16.1.192 255.255.255.224` | `172.16.1.193` | `172.16.1.228` | `172.16.2.37` | `172.16.1.193`–`.202` |
| BRB-R1 | `BRANCH-B-DATA` | `172.16.1.128 255.255.255.224` | `172.16.1.129` | `172.16.1.228` | — | `172.16.1.129`–`.138` |
| BRB-R1 | `BRANCH-B-VOICE` | `172.16.2.0 255.255.255.240` | `172.16.2.1` | `172.16.1.228` | `172.16.2.37` | `172.16.2.1` |

Domain name `logistics.net` is configured on the HQ SALES, GUEST, HR, IT, and ADMIN pools and on `BRANCH-A-IPV4`. It is missing from `HQ-VOIP_IPV4` (which has the apparent typo **`wr`**), `BRANCH-A-VOICE`, `BRANCH-B-VOICE`, and `BRANCH-B-DATA`. Lease time is the IOS default (one day). There are no static DHCP reservations; servers are manually addressed.

### 12.2 DHCPv6 pools

| Device | Pool | Prefix(es) | DNS | Applied to |
|---|---|---|---|---|
| DSW1 | `HQ-SALES_DHCP_IPV6` | `2001:db8:abcd:10::/64` | `2001:DB8:ABCD:60::10` | Not applied to VLAN 10 (no `ipv6 dhcp server` command) |
| DSW1 | `HQ-GUEST_IPV6` | `2001:db8:abcd:20::/64` | `2001:DB8:ABCD:60::10` | VLAN 20 |
| DSW1 | `HQ-HR_IPV6` | `2001:db8:abcd:30::/64` | `2001:DB8:ABCD:60::10` | VLAN 30 |
| DSW1 | `HQ-VOIP_IPV6` | `2001:db8:abcd:40::/64` | `2001:DB8:ABCD:60::10` | Not applied: VLAN 40 references `HQ-VOIP_IPV4`, which does not exist |
| DSW2 | `HQ-IT_IPV6` | `2001:db8:abcd:50::/64` and `2001:db8:abcd:60::/64` | `2001:DB8:ABCD:60::10` | VLAN 50 |
| DSW2 | `HQ-ADMIN_IPV6` | `2001:db8:abcd:70::/64` | `2001:DB8:ABCD:60::10` | VLAN 70 |

`ipv6 nd managed-config-flag` is set on DSW1 VLAN 20/30/40/50/70 and on DSW2 VLAN 50/70. It is not set on DSW1 VLAN 10/60 or DSW2 VLAN 10/20/30/40/60. This means clients in some VLANs are told to use DHCPv6 while clients in others use SLAAC; the behavior is inconsistent.

The `HQ-IT_IPV6` pool contains both the IT (`:50::/64`) and Server (`:60::/64`) prefixes, but it is only applied to VLAN 50. VLAN 60 has no DHCPv6 server on either DSW, which is fine because the servers are static.

### 12.3 DHCP relay behavior

The DHCP relay configuration is unusual:

- DSW1 has `ip helper-address 172.16.0.2` on VLAN 10, `172.16.0.130` on VLAN 20, `172.16.1.2` on VLAN 30, and `172.16.1.66` on VLAN 40. Each helper points to **the SVI's own address**, not to a remote DHCP server.
- DSW2 has `ip helper-address 172.16.1.163` on VLAN 50 and `172.16.1.243` on VLAN 70, again pointing to itself.
- DSW2 has no helpers for VLAN 10/20/30; DSW1 has no helpers for VLAN 50/70.

Because the DHCP pools are local to the same switch, the helpers are unnecessary for normal operation. The danger is failover: if the HSRP active router changes, the new active router does not have the pool or a helper for the other side's VLANs. New clients then fail to obtain a lease.

### 12.4 DNS

`SRV1` is the only DNS server (`172.16.1.228`). It is enabled with two A records:

| Name | Address | Points to |
|---|---|---|
| `logistics.net` | `172.16.1.229` | SRV2 internal web server |
| `google.com` | `200.10.10.2` | WEBSERVER public page |

All DHCP scopes hand out `172.16.1.228` as DNS. SRV1 itself uses `172.16.1.228`; SRV2 uses the same. There are **no AAAA records**, so IPv6-only name resolution is unavailable. SRV2's DNS service is disabled.

### 12.5 Server services

| Server | HTTP | HTTPS | DNS | FTP | TFTP | NTP | Syslog | DHCP | Email |
|---|---|---|---|---|---|---|---|---|---|
| `SRV1` | On | On | **On** | On | On | On | On | Off | SMTP/POP3 on, no users |
| `SRV2` | On | On | Off | On | On | On | On | Off | SMTP/POP3 on, no users |
| `WEBSERVER` | On | On | Off | On | On | On | On | Off | SMTP/POP3 on, no users |

FTP credentials on all three servers are `cisco` / `cisco`, permission `RWDNL`. TFTP, NTP, and Syslog services are enabled, but **no network device is configured to use them** (no `logging host`, `ntp server`, `snmp-server`, or `archive` statements).

HTTP content:

- `SRV2` serves an internal page titled **“SPLX LOGISTICS INTERNAL WEBSITE”**, with the text “Welcome Home, USER.” and links to the default Packet Tracer pages.
- `WEBSERVER` serves a public page titled **“Cisco Packet Tracer”** with the text “Welcome to the Public Internet. Beware of Scammers”.
- `SRV1` has HTTP enabled but its role in this project is DNS/services rather than a custom intranet page.

The email servers are enabled (SMTP/POP3) but have no configured users. There is no AAA/RADIUS and no SNMP agent configuration. The syslog service is enabled on the servers, but no network device sends logs to it.

---

## 13. NAT and the Internet Edge

### 13.1 NAT configuration

`HQ-R1` is the only NAT device:

```text
ip nat inside source list 1 interface GigabitEthernet0/0/2 overload
!
interface GigabitEthernet0/0/0
 ip nat inside
interface GigabitEthernet0/0/1
 ip nat inside
interface GigabitEthernet0/0/2
 ip nat outside
!
access-list 1 permit 172.16.0.0 0.0.255.255
```

| Interface | NAT role | Connects to |
|---|---|---|
| `G0/0/0` | inside | DSW1 `G1/0/6` |
| `G0/0/1` | inside | DSW2 `G1/0/6` |
| `G0/0/2` | outside | ISP `G0/0/2` |
| `S0/1/0` | **not configured** | Branch A |
| `S0/1/1` | **not configured** | Branch B |

All HQ traffic that enters `G0/0/0` or `G0/0/1` and leaves `G0/0/2` is translated to the outside interface address `200.110.150.2` using PAT. A typical translation:

```text
Inside local:   172.16.1.228:49152
Inside global:  200.110.150.2:1024
Outside global: 200.10.10.2:80
```

### 13.2 Branch traffic and NAT

Branch traffic arrives at HQ-R1 on `Serial0/1/0` or `Serial0/1/1`, which are **not** marked `ip nat inside`. It therefore leaves `G0/0/2` untranslated, with a private source address such as `172.16.0.203`.

In this simulated network, that can still work because the ISP has a static route for `172.16.0.0/16` back to HQ-R1:

```text
ISP ROUTER: ip route 172.16.0.0 255.255.0.0 200.110.150.2
```

The web server replies to the private address, the ISP routes the reply back to HQ-R1, and HQ-R1 routes it to the branch. In a real ISP environment, the private source would be dropped. The NAT ACL (`172.16.0.0/16`) already covers the branch subnets.

### 13.3 ISP edge

`ISP ROUTER` has:

- `G0/0/0` `200.10.10.1/24` toward the public web server, marked `ip nat inside` but with no NAT rules.
- `G0/0/2` `200.110.150.1/30` toward HQ-R1, marked `ip nat outside`, with `ip access-group BLOCK_RFC_ADDRESS in`.
- Static route `ip route 172.16.0.0 255.255.0.0 200.110.150.2`.

There is no second ISP uplink, no BGP, no failover, and no public DNS. The “internet” is a single web server on the ISP's inside LAN.

### 13.4 `BLOCK_RFC_ADDRESS` ACL

```text
ip access-list extended BLOCK_RFC_ADDRESS
 deny ip any 10.0.0.0 0.255.255.255
 deny ip any 172.16.0.0 0.15.255.255
 deny ip any 192.168.0.0 0.0.255.255
 permit ip any any
```

This ACL is applied **inbound on `G0/0/2`**, the interface facing HQ-R1. The `deny ip any <private>` entries match packets whose **destination** is a private address. In other words, it blocks HQ traffic trying to reach a private destination through the ISP; it does not block internet-originated packets with a private **source** from entering the internal network.

The stated intent was to block incoming RFC 1918 addresses. As written, the ACL is not an anti-spoofing filter for inbound internet traffic because it matches private destinations rather than private sources.

### 13.5 IPv6 edge

There is no IPv6 NAT and no IPv6 default route. `HQ-R1 G0/0/2` and `ISP G0/0/2` have no IPv6 addresses. The public web server has an IPv6 address in `2001:DB8:ABCD:CC::/64`, and the ISP `G0/0/0` is `...:CC::1`, but there is no path from HQ IPv6 hosts to that network.

---

## 14. ACLs and Security Policy

### 14.1 Stated policy vs. implementation

| # | Stated requirement | Implemented? | Notes |
|---:|---|---|---|
| 1 | Guest only internet and DHCP services | Partial | DHCP, DNS, and HTTP/HTTPS to `200.10.10.0/26` are permitted. General internet (ICMP, other TCP/UDP) is denied. Guest cannot reach internal VLANs, except DNS queries to SRV1. |
| 2 | Sales allowed web server, internal web server, DHCP | Yes | DHCP, DNS, external web (80/443), and all IP to the server subnet `172.16.1.224/28` (which contains SRV1/SRV2) are permitted. |
| 3 | IT allowed SSH into devices, internet, servers, other PCs | Partial | SSH is permitted only to `172.16.1.162` and `172.16.1.163` (the DSW SVIs). Internet is web-only. Servers are fully permitted. Other PCs are ICMP-only (Guest is not permitted at all), not general TCP/UDP. No SSH to routers or access switches. |
| 4 | Admin access to everyone | Partial | `permit ip any any` on VLAN 70, but the stateless Sales, Guest, and IT source ACLs drop most TCP/UDP replies from those VLANs back to Admin. |
| 5 | HR same as Sales | Yes, but misplaced | The HR ACL matches the Sales intent, but it is applied only on DSW2, which is the **standby** gateway for VLAN 30. DSW1 (active) has no HR ACL. |
| 6 | Inbound ACL on internet blocks incoming RFC addresses | Not as stated | `BLOCK_RFC_ADDRESS` exists on the ISP, but it is inbound on the HQ-facing link and matches private **destinations**, not private sources. |
| 8 | IPv6 ACL blocks guest from internal network | Partial | The guest IPv6 ACL permits only TCP/80 to `2001:DB8:ABCD:CCC::/64` and then denies everything. That prefix does not exist; the real web server is in `CC::/64`. DHCPv6, DNS, and ICMPv6 are also denied, so guest IPv6 is effectively unusable. |

### 14.2 Guest IPv4 ACL

Applied inbound on DSW1 `Vlan20` (`VLAN_20_GUEST_ACCESS_LIST`):

```text
permit udp any eq bootpc any eq bootps
permit udp any eq bootps any eq bootpc
permit udp 172.16.0.128 0.0.0.63 any eq domain
permit tcp 172.16.0.128 0.0.0.63 200.10.10.0 0.0.0.63 eq www
permit tcp 172.16.0.128 0.0.0.63 200.10.10.0 0.0.0.63 eq 443
permit icmp 172.16.0.128 0.0.0.63 any echo-reply
```

- Lines 1–2 allow DHCP client/server traffic in both directions (the ACL is stateless, so both directions are listed).
- Line 3 allows DNS queries to any server (only SRV1 is reachable internally).
- Lines 4–5 allow HTTP/HTTPS to `200.10.10.0/26`, which includes the public web server `.2`.
- Line 6 allows guest hosts to reply to pings initiated from elsewhere.
- Everything else is implicitly denied, including guest-to-guest? No: guest-to-guest traffic is switched at Layer 2 within VLAN 20 and never enters the SVI, so the ACL does not block it. It blocks guest-to-other-VLAN and guest-to-internet traffic that is routed.

### 14.3 Sales IPv4 ACL

Applied inbound on DSW1 `Vlan10` (`VLAN_10_SALES_ACCESS_LIST`):

```text
permit udp any eq bootpc any eq bootps
permit udp any eq bootps any eq bootpc
permit udp 172.16.0.0 0.0.0.127 any eq domain
permit tcp 172.16.0.0 0.0.0.127 200.10.10.0 0.0.0.63 eq www
permit tcp 172.16.0.0 0.0.0.127 200.10.10.0 0.0.0.63 eq 443
permit ip 172.16.0.0 0.0.0.127 172.16.1.224 0.0.0.15
permit icmp 172.16.0.0 0.0.0.127 any echo-reply
```

Sales can reach the entire server subnet (`172.16.1.225`–`.238`) on any IP protocol, including SRV1, SRV2, and the HSRP gateway. Sales cannot reach HR, IT, Admin, VOIP, or Guest, and cannot browse arbitrary internet sites.

### 14.4 HR IPv4 ACL

Defined on DSW2 and applied inbound on DSW2 `Vlan30` (`VLAN_30_HR_ACCESS_LIST`):

```text
permit udp any eq bootpc any eq bootps
permit udp any eq bootps any eq bootpc
permit udp 172.16.1.0 0.0.0.63 any eq domain
permit tcp 172.16.1.0 0.0.0.63 200.10.10.0 0.0.0.255 eq www
permit tcp 172.16.1.0 0.0.0.63 200.10.10.0 0.0.0.255 eq 443
permit ip 172.16.1.0 0.0.0.63 172.16.1.224 0.0.0.15
permit icmp 172.16.1.0 0.0.0.63 any echo-reply
```

This is functionally the Sales policy, with a wider external web subnet (`/24` instead of `/26`). The critical problem is **location**: DSW1 is the HSRP active gateway for VLAN 30 and has no `ip access-group` on `Vlan30`. Normal HR traffic is therefore routed by DSW1 without any ACL. The ACL only takes effect if DSW2 becomes active.

### 14.5 IT IPv4 ACL

Applied inbound on DSW2 `Vlan50` (`VLAN_50_IT_ACCESS_LIST`):

```text
permit udp any eq bootpc any eq bootps
permit udp any eq bootps any eq bootpc
permit tcp 172.16.1.160 0.0.0.31 host 172.16.1.162 eq 22
permit tcp 172.16.1.160 0.0.0.31 host 172.16.1.163 eq 22
permit udp 172.16.1.160 0.0.0.31 any eq domain
permit tcp 172.16.1.160 0.0.0.31 200.10.10.0 0.0.0.255 eq www
permit tcp 172.16.1.160 0.0.0.31 200.10.10.0 0.0.0.255 eq 443
permit icmp 172.16.1.160 0.0.0.31 200.10.10.0 0.0.0.255
permit ip 172.16.1.160 0.0.0.31 172.16.1.224 0.0.0.15
permit icmp 172.16.1.160 0.0.0.31 172.16.0.0 0.0.0.127
permit icmp 172.16.1.160 0.0.0.31 172.16.0.192 0.0.0.63
permit icmp 172.16.1.160 0.0.0.31 172.16.1.0 0.0.0.63
permit icmp 172.16.1.160 0.0.0.31 172.16.1.64 0.0.0.63
permit icmp 172.16.1.160 0.0.0.31 172.16.1.128 0.0.0.31
permit icmp 172.16.1.160 0.0.0.31 172.16.1.160 0.0.0.31
permit icmp 172.16.1.160 0.0.0.31 172.16.1.192 0.0.0.31
permit icmp 172.16.1.160 0.0.0.31 172.16.1.224 0.0.0.15
permit icmp 172.16.1.160 0.0.0.31 172.16.1.240 0.0.0.15
permit icmp 172.16.1.160 0.0.0.31 172.16.2.0 0.0.0.15
```

Key points:

- SSH is permitted only to the two DSW management addresses, not to HQ-R1, the branches, or the access switches.
- Internet access is HTTP/HTTPS plus ICMP; IT cannot use SSH, FTP, or arbitrary TCP to the internet.
- “Other PCs” is implemented as ICMP only, not general access.
- The server subnet is fully permitted.
- There is no explicit deny; the implicit deny covers everything else.
- Because the ACL is inbound on VLAN 50, it filters IT-originated traffic only. Traffic from other VLANs **to** IT is not filtered by this ACL.

### 14.6 Admin IPv4 ACL

Applied inbound on DSW2 `Vlan70` (`VLAN_70_ADMIN_ACCESS_LIST`):

```text
permit ip any any
```

This is a deliberate “admin can reach everything” policy. It is applied only on DSW2, which is the active gateway for VLAN 70, so it is effective for normal traffic. It does not filter traffic destined **to** VLAN 70 from other VLANs.

### 14.7 Guest IPv6 ACL

Defined on both DSWs and applied inbound on `Vlan20` (`VLAN_20_GUEST_IPV6_ACL`):

```text
permit tcp 2001:DB8:ABCD:20::/64 2001:DB8:ABCD:CCC::/64 eq www
deny ipv6 any any
```

DSW1 has the explicit `deny ipv6 any any`; DSW2 relies on the implicit deny. The ACL has three problems:

1. The external web server is in `2001:DB8:ABCD:CC::/64`, not `CCC::/64`, so the single permit matches no real destination.
2. DHCPv6 (UDP 546/547), DNS (UDP 53), and ICMPv6 (including neighbor discovery and router advertisements) are not permitted. Blocking ICMPv6 at the SVI can break IPv6 neighbor discovery and SLAAC for guest hosts.
3. There is no IPv6 ACL on any other VLAN, so IPv6 traffic between internal VLANs is unfiltered.

### 14.8 ACL application points

| Device | Interface | Direction | ACL |
|---|---|---|---|
| DSW1 | `Vlan10` | in | `VLAN_10_SALES_ACCESS_LIST` |
| DSW1 | `Vlan20` | in | `VLAN_20_GUEST_ACCESS_LIST` and `VLAN_20_GUEST_IPV6_ACL` (the IPv6 filter is listed twice) |
| DSW1 | `Vlan30` | — | **No ACL** (HR policy missing on active gateway) |
| DSW1 | `Vlan40`–`Vlan70` | — | No ACL |
| DSW2 | `Vlan20` | in | `VLAN_20_GUEST_IPV6_ACL` (listed twice); no IPv4 ACL |
| DSW2 | `Vlan30` | in | `VLAN_30_HR_ACCESS_LIST` (standby gateway only) |
| DSW2 | `Vlan50` | in | `VLAN_50_IT_ACCESS_LIST` |
| DSW2 | `Vlan70` | in | `VLAN_70_ADMIN_ACCESS_LIST` |
| DSW2 | `Vlan10`, `Vlan40`, `Vlan60` | — | No ACL |
| ISP | `G0/0/2` | in | `BLOCK_RFC_ADDRESS` |
| HQ-R1 | — | — | Only `access-list 1` for NAT; no traffic-filtering ACL |

### 14.9 Policy matrix (configured intent)

| Source → Destination | Guest | Sales | HR | IT | Admin | Server | VOIP | Internet (web) | Other internal |
|---|---|---|---|---|---|---|---|---|---|
| Guest | L2 only | Deny | Deny | Deny | Deny | DNS only | Deny | HTTP/HTTPS | Deny |
| Sales | Deny | L2 only | Deny | Deny | Deny | Allow all IP | Deny | HTTP/HTTPS | Deny |
| HR | Deny | Deny | L2 only | Deny | Deny | Allow all IP | Deny | HTTP/HTTPS | Deny |
| IT | Deny | ICMP only | ICMP only | L2 only | ICMP only | Allow all IP | ICMP only | HTTP/HTTPS + ICMP | ICMP only |
| Admin | Allow* | Allow* | Allow | Allow* | L2 only | Allow | Allow | Allow | Allow |
| Server | No ACL | No ACL | No ACL | No ACL | No ACL | L2 only | No ACL | No ACL | No ACL |
| VOIP | No ACL | No ACL | No ACL | No ACL | No ACL | No ACL | L2 only | No ACL | No ACL |
| Branch users | Routed, no ACL | Routed, no ACL | Routed, no ACL | Routed, no ACL | Routed, no ACL | Routed, no ACL | Routed, no ACL | Routed (NAT caveat) | Routed, no ACL |

\* Admin traffic is permitted outbound, but TCP/UDP replies from Guest, Sales, and IT are filtered by their source ACLs. Ping works.

“L2 only” means the ACL is not consulted for same-VLAN switching. “No ACL” means the VLAN has no inbound IPv4 ACL, so traffic is routed according to routing tables only.

> **Enforcement caveat:** the HR row shows the ACL as defined on DSW2. DSW1 is the HSRP active gateway for VLAN 30 and has no HR ACL, so in normal operation HR traffic is not filtered internally. The other restricted rows reflect the ACLs on the active gateway (Sales/Guest on DSW1; IT/Admin on DSW2).

### 14.10 ACL design gaps

1. **HR ACL on the wrong DSW.** DSW1 `Vlan30` has no `ip access-group`.
2. **Single-DSW ACLs.** Each ACL is applied on only one DSW. The HSRP active gateway enforces it, but after a failover the new active DSW may have no matching ACL (HR already has this problem). Because both DSWs route the same subnets, traffic can also enter a VLAN through either DSW.
3. **Direction is source-based.** ACLs inbound on a VLAN filter traffic **from** that VLAN. They do not protect the VLAN from inbound traffic originated elsewhere. If the intent is “only Admin can reach HR,” an ACL on the HR SVI inbound does not implement that.
4. **No ACL on Server or VOIP VLANs.** Servers and phones can initiate connections to any routable network.
5. **Guest IPv6 is broken.** It permits `CCC::/64` instead of `CC::/64` and does not permit DHCPv6, DNS, or ICMPv6.
6. **No IPv6 ACLs elsewhere.** IPv6 inter-VLAN traffic is open.
7. **ISP ACL is inverted.** It filters private destinations on the HQ-facing link instead of private sources on the internet-facing link.
8. **No stateful inspection.** All ACLs are stateless; return traffic must be permitted explicitly or must enter through an interface without an ACL (which is the case for most return paths here).

---

## 15. Telephony

### 15.1 Call-control configuration

`TELEPHONY SERVICE` (Cisco 2811) runs a basic Cisco Call Manager Express-style service:

```text
telephony-service
 max-ephones 10
 max-dn 10
 ip source-address 172.16.2.37 port 2000
 auto assign 1 to 10
!
ephone-dn 1
 number 1001
...
ephone-dn 10
 number 1010
```

Each phone is statically registered by MAC address with `ephone 1`–`ephone 10` and a `button 1:<dn>` mapping. The router has a static default route to DSW2 `172.16.2.38`; DSW2 has a connected route to `172.16.2.36/30` and advertises it into OSPF.

### 15.2 Extension map

| Phone | MAC (phone) | Switch port | Data / voice VLAN | Extension |
|---|---|---|---|---|
| HR-PHONE1 | `0001.64EB.4655` | HQ-ASW2 `Fa0/6` | 30 / 40 | **1002** |
| SALES-IP-PHONE1 | `00E0.8FB5.E748` | HQ-ASW1 `Fa0/1` | 10 / 40 | **1007** |
| SALES-IP-PHONE2 | `0001.64E6.69CA` | HQ-ASW1 `Fa0/2` | 10 / 40 | **1008** |
| ADMIN-PHONE1 | `000A.F355.7757` | HQ-ASW2 `Fa0/1` | 70 / 40 | **1009** |
| ADMIN-PHONE2 | `0001.6330.110A` | HQ-ASW2 `Fa0/2` | 70 / 40 | **1001** |
| BR-B-PHONE | `0060.2F9C.0895` | BR-B-SWITCH `Fa0/1` | 10 / 20 | **1004** |
| IT-PHONE2 | `0007.ECEC.359A` | HQ-ASW2 `Fa0/5` | 50 / 40 | **1003** |
| IT-PHONE1 | `0002.4A80.B3CE` | HQ-ASW2 `Fa0/4` | 50 / 40 | **1005** |
| HR-PHONE2 | `0002.1637.6A5D` | HQ-ASW2 `Fa0/7` | 30 / 40 | **1006** |
| BR-A-PHONE | `0006.2AC7.C064` | BR-A-SWITCH `Fa0/1` | 10 / 20 | **1010** |

The extension numbers are not sequential by location; this is a cosmetic design choice, not a functional problem. All phones are 7960 models.

### 15.3 Phone boot and registration flow

1. The phone powers up on the access port. The switch advertises the voice VLAN (40 at HQ, 20 at branch) via CDP/LLDP.
2. The phone obtains an IPv4 address from the voice DHCP pool:
   - HQ: DSW1 `HQ-VOIP_IPV4` (`172.16.1.64/26`), option 150 `172.16.2.37`.
   - Branch A: `BRANCH-A-VOICE` (`172.16.1.192/27`), option 150 `172.16.2.37`.
   - Branch B: `BRANCH-B-VOICE` (`172.16.2.0/28`), option 150 `172.16.2.37`.
3. The phone contacts the TFTP server at `172.16.2.37` for its configuration file.
4. The phone registers with the telephony service at `172.16.2.37:2000`.
5. The service maps the phone MAC to an `ephone` entry and assigns the configured directory number.

The PC behind the phone remains in the data VLAN (10/30/50/70), so voice and data are separated by VLAN even though they share the same physical access port.

### 15.4 Voice limitations

- No PSTN gateway, SIP trunk, or dial peers; calls are internal extensions only.
- No QoS/trust configuration (`mls qos`, `auto qos voip cisco-phone`) on the access switches.
- No voice VLAN on the branch router's WAN or telephony router; call control is centralized at HQ.
- No SRST (survivable remote site telephony) at either branch. If the WAN or HQ telephony router fails, branch phones lose call control.
- The telephony router's `router ospf 1` is empty; it relies entirely on a static default. It does not advertise the `172.16.2.36/30` link, but DSW2 has a connected route, so HQ and branch devices can reach it.

---

## 16. Endpoint Inventory

The table below lists every PC, server, printer, and IP phone, its switch attachment, VLAN, addressing mode, and (for phones) extension. Addresses marked `DHCP` are learned at runtime; the saved file does not store leases.

| Endpoint | Type | MAC | Switch port | VLAN | IPv4 | IPv6 | Gateway / ext. |
|---|---|---|---|---|---|---|---|
| PC1-SALES | Pc | 000A.F36E.5282 | via SALES-IP-PHONE1 -> HQ-ASW1 FastEthernet0/1 | 10 (voice 40) | DHCP | 2001:DB8:ABCD:10::4/64 | - |
| PC2-SALES | Pc | 0001.9670.9E55 | via SALES-IP-PHONE2 -> HQ-ASW1 FastEthernet0/2 | 10 (voice 40) | DHCP | 2001:DB8:ABCD:10::5/64 | - |
| PC1-GUEST | Pc | 000B.BE15.ADC6 | HQ-ASW1 FastEthernet0/3 | 20 | DHCP | 2001:DB8:ABCD:20:20B:BEFF:FE15:ADC6/64 | - |
| PC2-GUEST | Pc | 000C.856B.A483 | HQ-ASW1 FastEthernet0/4 | 20 | DHCP | 2001:DB8:ABCD:20:20C:85FF:FE6B:A483/64 | - |
| SALES-IP-PHONE1 | IpPhone | 00E0.8FB5.E748 | HQ-ASW1 FastEthernet0/1 | 10 (voice 40) | DHCP (voice VLAN) | - | 1007 |
| SALES-IP-PHONE2 | IpPhone | 0001.64E6.69CA | HQ-ASW1 FastEthernet0/2 | 10 (voice 40) | DHCP (voice VLAN) | - | 1008 |
| PC1-ADMIN | Pc | 0060.47D0.D4DB | via ADMIN-PHONE1 -> HQ-ASW2 FastEthernet0/1 | 70 (voice 40) | DHCP | - | - |
| PC2-ADMIN | Pc | 0050.0FDA.3EEA | via ADMIN-PHONE2 -> HQ-ASW2 FastEthernet0/2 | 70 (voice 40) | DHCP | - | - |
| PC1-IT | Pc | 000B.BE4B.CDC7 | via IT-PHONE1 -> HQ-ASW2 FastEthernet0/4 | 50 (voice 40) | DHCP | - | - |
| PC2-IT | Pc | 0000.0C07.1CBA | via IT-PHONE2 -> HQ-ASW2 FastEthernet0/5 | 50 (voice 40) | DHCP | - | - |
| PC1-HR | Pc | 00D0.BADD.86C1 | via HR-PHONE1 -> HQ-ASW2 FastEthernet0/6 | 30 (voice 40) | DHCP | 2001:DB8:ABCD:30:2D0:BAFF:FEDD:86C1/64 | - |
| PC2-HR | Pc | 0090.0C9D.D1D4 | via HR-PHONE2 -> HQ-ASW2 FastEthernet0/7 | 30 (voice 40) | DHCP | 2001:DB8:ABCD:30:290:CFF:FE9D:D1D4/64 | - |
| IT-PHONE1 | IpPhone | 0002.4A80.B3CE | HQ-ASW2 FastEthernet0/4 | 50 (voice 40) | DHCP (voice VLAN) | - | 1005 |
| ADMIN-PHONE1 | IpPhone | 000A.F355.7757 | HQ-ASW2 FastEthernet0/1 | 70 (voice 40) | DHCP (voice VLAN) | - | 1009 |
| IT-PHONE2 | IpPhone | 0007.ECEC.359A | HQ-ASW2 FastEthernet0/5 | 50 (voice 40) | DHCP (voice VLAN) | - | 1003 |
| PRINTER-CORE | Printer | 0001.64ED.84E2 | HQ-ASW2 FastEthernet0/3 | 70 | DHCP | - | - |
| ADMIN-PHONE2 | IpPhone | 0001.6330.110A | HQ-ASW2 FastEthernet0/2 | 70 (voice 40) | DHCP (voice VLAN) | - | 1001 |
| HR-PHONE1 | IpPhone | 0001.64EB.4655 | HQ-ASW2 FastEthernet0/6 | 30 (voice 40) | DHCP (voice VLAN) | - | 1002 |
| HR-PHONE2 | IpPhone | 0002.1637.6A5D | HQ-ASW2 FastEthernet0/7 | 30 (voice 40) | DHCP (voice VLAN) | - | 1006 |
| WEBSERVER | Server | 000C.8591.600E | INTERNET-SWITCH FastEthernet0/1 | Internet VLAN (untagged) | 200.10.10.2 255.255.255.0 | 2001:DB8:ABCD:CC:20C:85FF:FE91:600E/64 | 200.10.10.1 |
| BR-A-PHONE | IpPhone | 0006.2AC7.C064 | BR-A-SWITCH FastEthernet0/1 | 10 (voice 20) | DHCP (voice VLAN) | - | 1010 |
| PC-A-BRANCH MANAGER'S PC | Pc | 0090.0C0C.773C | via BR-A-PHONE -> BR-A-SWITCH FastEthernet0/1 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:ABD:290:CFF:FE0C:773C/64 | - |
| PC-A-DISPATCH | Pc | 0060.2FA5.050E | BR-A-SWITCH FastEthernet0/2 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:ABD:260:2FFF:FEA5:50E/64 | - |
| PC-A-INVENTORY | Pc | 0060.3EEB.D856 | BR-A-SWITCH FastEthernet0/3 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:ABD:260:3EFF:FEEB:D856/64 | - |
| PC-A-CUSTOMER-HOTLINE | Pc | 000A.F31D.16B3 | BR-A-SWITCH FastEthernet0/4 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:ABD:20A:F3FF:FE1D:16B3/64 | - |
| PC-A-WAREHOUSE | Pc | 000A.41DD.A84A | BR-A-SWITCH FastEthernet0/5 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:ABD:20A:41FF:FEDD:A84A/64 | - |
| BR-B-PHONE | IpPhone | 0060.2F9C.0895 | BR-B-SWITCH FastEthernet0/1 | 10 (voice 20) | DHCP (voice VLAN) | - | 1004 |
| PC-B-BRANCH MANAGER'S PC | Pc | 0004.9A38.0180 | via BR-B-PHONE -> BR-B-SWITCH FastEthernet0/1 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:BBD:204:9AFF:FE38:180/64 | - |
| PC-B-DISPATCH | Pc | 0090.2170.9700 | BR-B-SWITCH FastEthernet0/2 | 10 | DHCP | 2001:DB8:ABCD:BBD:290:21FF:FE70:9700/64 | - |
| PC-B-WAREHOUSE PC | Pc | 0040.0B2E.1300 | BR-B-SWITCH FastEthernet0/3 | 10 | DHCP | 2001:DB8:ABCD:BBD:240:BFF:FE2E:1300/64 | - |
| PC-B-INVENTORY | Pc | 000A.F329.7C21 | BR-B-SWITCH FastEthernet0/4 | 10 | DHCP | 2001:DB8:ABCD:BBD:20A:F3FF:FE29:7C21/64 | - |
| PC-B-CUSTOMER'S HOTLINE | Pc | 0010.1104.EB62 | BR-B-SWITCH FastEthernet0/5 | 10 | DHCP | 2001:DB8:ABCD:BBD:210:11FF:FE04:EB62/64 | - |
| BR-B-PRINTER | Printer | 00E0.B020.A803 | BR-B-SWITCH FastEthernet0/6 | 10 | DHCP | 2001:DB8:ABCD:BBD:2E0:B0FF:FE20:A803/64 | - |
| BR-A-PRINTER | Printer | 0001.C958.8800 | BR-A-SWITCH FastEthernet0/6 | 10 (voice 20) | DHCP | 2001:DB8:ABCD:ABD:201:C9FF:FE58:8800/64 | - |
| SRV1 | Server | 0030.A36B.C69A | HQ-ASW2 FastEthernet0/8 | 60 | 172.16.1.228 255.255.255.240 | 2001:DB8:ABCD:60::10/64 | 172.16.1.225 |
| SRV2 | Server | 0001.96B9.E9A9 | HQ-ASW2 FastEthernet0/9 | 60 | 172.16.1.229 255.255.255.240 | 2001:DB8:ABCD:60::11/64 | 172.16.1.225 |

### 16.1 Endpoint notes

- The MAC column for IP phones is the **phone MAC** (`BUILD_IN_ADDR`), which is what the telephony service registers. The switch port also has a separate MAC for the phone's internal switch; do not confuse the two when configuring `ephone`.
- All DHCP PCs use the HSRP virtual IP of their VLAN as the default gateway: Sales `.1`, Guest `.129`, HR `.1`, VOIP `.65`, IT `.161`, Admin `.241`, Branch A data `.193`, Branch A voice `.193`, Branch B data `.129`, Branch B voice `.1`.
- The IPv6 addresses shown for Guest, HR, and branch PCs are EUI-64 addresses generated from the MAC; they are saved in the file because autoconfiguration produced them. Admin and IT PCs have IPv6 enabled but no stored global address; they obtain one at runtime via SLAAC/DHCPv6.
- PC1-SALES and PC2-SALES are the only hosts with **static** IPv6 addresses (`::4` and `::5`); their IPv4 is still DHCP.
- The Branch A printer is on a port configured with a voice VLAN although it is a data device. The HQ and Branch B printer ports have no voice VLAN.
- The WEBSERVER is on an untagged Layer-2 switch (`INTERNET-SWITCH`) in the `200.10.10.0/24` network. It is not in a VLAN that is trunked to the HQ.

---

## 17. Management and Monitoring

### 17.1 Device access

| Device | Enable secret | Console | VTY | SSH | Notes |
|---|---|---|---|---|---|
| HQ-DSW-1 | Yes (type 5) | Password (type 7) | `login local`, SSH only | v2 | `username admin privilege 15`, domain `logistics.net`, banner |
| HQ-DSW-2 | Yes (type 5) | Password (type 7) | `login local`, SSH only | v2 | Same credentials, banner |
| HQ-R1 | No | No password | `login` only | Not restricted | Telnet possible; no local user |
| BR-A-R1 | No | No password | `login` only | Not restricted | Telnet possible; no local user |
| BRB-R1 | No | No password | `login` only | Not restricted | Telnet possible; no local user |
| ISP ROUTER | No | No password | `login` only | Not restricted | Telnet possible; no local user |
| TELEPHONY SERVICE | No | No password | `login` only | Not restricted | Telnet possible; no local user |
| Access switches | No | No password | `login` only | Not restricted | No management IP |

The DSW1/DSW2 credentials are:

```text
username admin privilege 15 secret <type-5 hash>
enable secret <type-5 hash>
ip domain-name logistics.net
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
```

The actual type-5 hashes are in [Appendix C](#appendix-c--full-running-configurations). Type 5 is MD5-based and weak by current standards.

### 17.2 Management addressing

There is no dedicated management VLAN. The DSWs are managed on the user VLANs:

- DSW1: `172.16.1.162` (VLAN 50), `172.16.1.242` (VLAN 70)
- DSW2: `172.16.1.163` (VLAN 50), `172.16.1.243` (VLAN 70)

This mixes management traffic with user traffic and means an ACL that blocks a user VLAN can also block management. The access switches and branch switches have no management address at all, so they cannot be reached by SSH/SNMP.

### 17.3 Monitoring

- `ip flow-export version 9` is configured on HQ-R1, both DSWs, both branch routers, the ISP, and the telephony router, but **no `ip flow-export destination`** is configured. No NetFlow collector receives data.
- No `logging host`, `ntp server`, `snmp-server`, or `archive` statements exist on any network device.
- SRV1 provides NTP and Syslog services; they are unused.
- The DSWs have a login banner: `Unauthorized Access is Prohibited`.
- No configuration backups or archive paths are configured.

---

## 18. Traffic Flow Examples

### 18.1 Sales PC to the public web server

1. PC1-SALES sends an HTTP request to `200.10.10.2`. Its default gateway is the HSRP VIP `172.16.0.1`.
2. The frame goes to `HQ-ASW1 Fa0/1`, is tagged VLAN 10 on `Po2`, and reaches DSW1 `Vlan10`.
3. DSW1 routes the packet. The inbound `VLAN_10_SALES_ACCESS_LIST` permits TCP/80 to `200.10.10.0/26`.
4. DSW1 forwards to HQ-R1 `172.16.2.25` over OSPF.
5. HQ-R1 routes out `G0/0/2`, applying NAT overload to `200.110.150.2`.
6. The ISP receives the packet on `G0/0/2`, routes it to `200.10.10.0/24`, and the web server replies to `200.110.150.2`.
7. HQ-R1 reverses the NAT translation and routes the reply back through DSW1 or DSW2 (equal-cost paths), then to the PC.

### 18.2 Guest PC to an internal server

1. PC1-GUEST sends a packet to `172.16.1.228`.
2. The frame reaches DSW1 `Vlan20`; the inbound `VLAN_20_GUEST_ACCESS_LIST` has no permit for `172.16.1.0/24`.
3. The packet is dropped by the implicit deny. The guest can still use DHCP, DNS, and HTTP/HTTPS to the public web server.

### 18.3 HR PC to an internal server

1. PC1-HR sends a packet to `172.16.1.228`; its gateway is `172.16.1.1` (HSRP VIP on DSW1).
2. DSW1 `Vlan30` has **no ACL**, so the packet is routed normally to the server VLAN.
3. The HR ACL that should enforce the policy exists only on DSW2 `Vlan30` (standby), so it is not consulted. This is the main policy gap in the design.

### 18.4 IT PC SSH to a DSW

1. PC1-IT opens SSH to `172.16.1.163` (DSW2). Its gateway is `172.16.1.161` (HSRP VIP on DSW2).
2. The packet enters DSW2 `Vlan50`; `VLAN_50_IT_ACCESS_LIST` permits TCP/22 from `172.16.1.160/27` to host `172.16.1.163`.
3. DSW2 accepts the SSH session (username `admin`, privilege 15).
4. SSH to DSW1 `172.16.1.162` also works: DSW2's VLAN 50 ACL permits it, and DSW1 has no VLAN 50 ACL.
5. SSH to HQ-R1, the branches, or the access switches is not permitted by the IT ACL and/or has no management address.

### 18.5 Branch A PC to an HQ server

1. PC-A-DISPATCH sends traffic to `172.16.1.228`; its gateway is `172.16.0.193` on BR-A-R1.
2. BR-A-R1 routes via OSPF area 1 to HQ-R1, which routes via area 0 to DSW1/DSW2.
3. The server VLAN has no ACL, so the packet reaches SRV1.
4. Return traffic follows the reverse path. Branch traffic is not NATed, but internal routing does not require NAT.

### 18.6 Branch A PC to the internet

1. The PC sends traffic to `200.10.10.2`; BR-A-R1 uses its OSPF default route (injected by HQ-R1).
2. HQ-R1 receives the packet on `Serial0/1/0`. That interface is **not** `ip nat inside`.
3. HQ-R1 forwards the packet out `G0/0/2` with the original private source `172.16.0.203`.
4. The ISP routes to `200.10.10.0/24`; the web server replies to `172.16.0.203`.
5. The ISP's static route `172.16.0.0/16` sends the reply back to HQ-R1, which routes it to Branch A.
6. This works only because the simulated ISP has a return route for the private block. On a real internet link, the private source would be dropped.

### 18.7 DHCP process

1. A PC broadcasts a DHCP Discover in its access VLAN.
2. The router/switch SVI receives the broadcast. DSW1 has local pools for VLAN 10/20/30/40; DSW2 has local pools for VLAN 50/70; each branch router has local pools for its data/voice VLANs.
3. The server offers an address from the pool, excluding the configured infrastructure range.
4. The client accepts and configures the address, mask, gateway (HSRP VIP), DNS `172.16.1.228`, and domain `logistics.net`.
5. A phone additionally receives option 150 `172.16.2.37`, contacts the TFTP server, and registers with the telephony service.

### 18.8 HSRP failover

1. DSW1 fails. DSW2 stops receiving hello messages for groups 10/20/30 and takes over after the hold time (10 seconds by default).
2. DSW2 sends gratuitous ARP for the virtual IPs; hosts update their ARP caches.
3. Spanning tree reconverges on the Layer-2 side. Because DSW2 was already root for VLAN 40–70, only the 10/20/30 topology changes.
4. Existing TCP sessions through DSW1 break; new sessions use DSW2.
5. New DHCP clients in VLAN 10/20/30 fail because DSW2 has no pools or helpers for those VLANs. This is the most important failover gap.

### 18.9 DNS and internal web

1. A user enters `logistics.net`. The PC queries `172.16.1.228` (SRV1).
2. SRV1 returns `172.16.1.229` (SRV2).
3. The PC opens HTTP to SRV2 and receives the “SPLX LOGISTICS INTERNAL WEBSITE” page.
4. `google.com` resolves to `200.10.10.2` (WEBSERVER); the user reaches the simulated public page through NAT.

---

## 19. Verification and Troubleshooting

### 19.1 Baseline verification commands

| Area | Command | What to check |
|---|---|---|
| VLANs | `show vlan brief` | VLANs 10–70 and 999 active; access ports in the correct VLAN |
| Trunks | `show interfaces trunk` | Native VLAN 999; allowed VLANs; trunking status |
| EtherChannel | `show etherchannel summary` | `Po1`–`Po5` bundled (`SU`), member ports `P` |
| STP | `show spanning-tree root`; `show spanning-tree vlan 10` | DSW1 root for 10/20/30; DSW2 root for 40–70 |
| HSRP | `show standby brief` | Active/Standby state, VIP, priority, preempt |
| OSPFv2 | `show ip ospf neighbor`; `show ip route ospf` | Four neighbors on HQ-R1; `O IA` branch routes; `O*E2 0.0.0.0/0` |
| OSPFv3 | `show ipv6 ospf neighbor`; `show ipv6 route ospf` | IPv6 adjacencies on core/serial links |
| DHCPv4 | `show ip dhcp pool`; `show ip dhcp binding` | Correct network, gateway, DNS, option 150; active leases |
| DHCPv6 | `show ipv6 dhcp pool`; `show ipv6 dhcp binding` | Correct prefixes; note the broken VLAN 40 reference |
| ACLs | `show access-lists`; `show ip interfaces` | ACL applied inbound on the expected SVIs; match counters increment |
| NAT | `show ip nat translations`; `show ip nat statistics` | PAT entries for HQ clients; no branch entries |
| Interfaces | `show ip interface brief`; `show ipv6 interface brief` | All planned interfaces up/up; shutdown ports as expected |
| Neighbors | `show cdp neighbors` | Phones, access switches, routers |
| Telephony | `show telephony-service`; `show ephone` | 10 DNs, 10 ephones, registered phones |
| Config | `show running-config` | Compare with Appendix C |

### 19.2 Expected OSPFv2 neighbors

| Router | Expected neighbors |
|---|---|
| HQ-R1 | DSW1 (`172.16.2.26`), DSW2 (`172.16.2.30`), BR-A (`172.16.2.18`), BRB (`172.16.2.22`) |
| DSW1 | HQ-R1 (`172.16.2.25`) |
| DSW2 | HQ-R1 (`172.16.2.29`) |
| BR-A-R1 | HQ-R1 (`172.16.2.17`) |
| BRB-R1 | HQ-R1 (`172.16.2.21`) |

DSW1 and DSW2 do **not** form an OSPF adjacency with each other: their connection is a Layer-2 EtherChannel (`Po1`) carrying VLANs, and OSPF is enabled on the SVIs (passive) and on the routed `G1/0/6` links, not on `Po1`. Their mutual reachability is Layer 2; inter-VLAN routing is local.

### 19.3 Expected HSRP state

| VLAN | Active | Standby |
|---|---|---|
| 10, 20, 30 | DSW1 | DSW2 |
| 40, 50, 60, 70 | DSW2 | DSW1 |

`show standby brief` should show the VIP and the local state. Priorities should be 200/90. If both routers show Active, the Layer-2 path or the HSRP hello path is broken; if both show Standby, the VIP is not being advertised.

### 19.4 Test matrix

| # | Test | Expected result | Why |
|---:|---|---|---|
| 1 | Sales PC `ipconfig` | DHCP address in `172.16.0.11`–`.126` | DSW1 SALES pool |
| 2 | Guest PC `ipconfig` | DHCP address in `172.16.0.139`–`.190` | DSW1 GUEST pool |
| 3 | HR PC `ipconfig` | DHCP address in `172.16.1.11`–`.62` | DSW1 HR pool |
| 4 | IT PC `ipconfig` | DHCP address in `172.16.1.171`–`.190` | DSW2 IT pool |
| 5 | Admin PC `ipconfig` | DHCP address in `172.16.1.251`–`.254` | DSW2 ADMIN pool (only 4 leases) |
| 6 | Branch A PC `ipconfig` | DHCP address in `172.16.0.203`–`.254` | BR-A `BRANCH-A-IPV4` |
| 7 | Branch B PC `ipconfig` | DHCP address in `172.16.1.139`–`.158` | BRB `BRANCH-B-DATA` |
| 8 | Phone registration | All 10 phones register with extensions 1001–1010 | DHCP option 150 + telephony service |
| 9 | Sales ping gateway `172.16.0.1` | Success | HSRP VIP reachable |
| 10 | Guest ping `172.16.1.228` | Fail | Guest ACL implicit deny |
| 11 | Guest browse `http://200.10.10.2` | Success | Guest ACL permits TCP/80 |
| 12 | Sales browse `http://200.10.10.2` | Success | Sales ACL permits TCP/80 |
| 13 | Sales browse `http://172.16.1.229` | Success | Sales ACL permits all IP to server subnet |
| 14 | HR browse `http://172.16.1.229` | Success | HR is routed via DSW1 (no ACL), so it works even though the HR ACL is misplaced |
| 15 | IT SSH to `172.16.1.162` / `.163` | Success with `admin` credentials | IT ACL permits TCP/22 to those hosts; SSHv2 on DSWs |
| 16 | IT SSH to `172.16.2.32` (HQ-R1 loopback) | Fail | IT ACL does not permit it; HQ-R1 has no SSH/local user |
| 17 | Admin ping any internal host | Success | Admin ACL `permit ip any any` |
| 18 | Branch A ping `172.16.1.228` | Success | OSPF route to server VLAN; no branch ACL |
| 19 | Branch A browse `200.10.10.2` | Success in this simulation | No NAT, but ISP has a static return route for `172.16.0.0/16` |
| 20 | Guest IPv6 browse `http://[2001:DB8:ABCD:CC:...]` | Fail | ACL permits `CCC::/64`, not `CC::/64` |
| 21 | Guest IPv6 ping internal | Fail | `deny ipv6 any any` |
| 22 | IPv6 OSPFv3 neighbors | HQ-R1 sees DSW1, DSW2, BR-A, BRB | OSPFv3 areas 0/1/2 |
| 23 | IPv6 internet | Fail | No IPv6 default route or ISP link |
| 24 | DSW1 power-off / failover | DSW2 becomes active for 10/20/30; new DHCP in those VLANs fails | No DSW2 pools/helpers for 10/20/30 |
| 25 | STP root check | DSW1 root 10/20/30; DSW2 root 40–70 | Priorities 24576/28672 |
| 26 | EtherChannel summary | Po1–Po5 bundled; BR-A Po1 up with one member | LACP/static configuration |
| 27 | `show ip nat translations` after HQ web access | PAT entry for `200.110.150.2` | NAT overload on HQ-R1 |
| 28 | `nslookup logistics.net` | `172.16.1.229` | SRV1 DNS record |
| 29 | FTP to `172.16.1.228` | Login `cisco` / `cisco` | FTP service enabled |
| 30 | NTP/Syslog | No data | Devices are not configured to use the servers |

### 19.5 Troubleshooting flow

1. **Physical/L2:** `show ip interface brief`, `show interfaces status`, `show vlan brief`, `show interfaces trunk`, `show etherchannel summary`.
2. **STP:** `show spanning-tree vlan <id>`; confirm the expected root and no blocked uplink on the active path.
3. **First hop:** `show standby brief`; confirm one Active and one Standby per VLAN.
4. **DHCP:** `show ip dhcp pool`, `show ip dhcp binding`, `show ip dhcp server statistics`; on the client, release/renew. Check the SVI helper and the excluded range.
5. **Routing:** `show ip route`, `show ip ospf neighbor`, `show ip ospf database`, `show ipv6 route`, `show ipv6 ospf neighbor`.
6. **Policy:** `show access-lists`, `show ip interface <intf>`, `show ipv6 access-list` (PT may not support all show commands); use `ping`/`traceroute` from the source.
7. **NAT:** `show ip nat translations`, `debug ip nat` (use cautiously in PT).
8. **DNS/services:** `nslookup`, browser to `http://172.16.1.229`, FTP/TFTP from a PC.
9. **Voice:** `show ephone`, `show telephony-service`, check option 150 and reachability to `172.16.2.37`.

### 19.6 Packet Tracer caveats

- Packet Tracer's `show` command set is a subset of real IOS. Some commands (`show ip ospf database`, `show ipv6 dhcp binding`, `show access-lists` counters) may be limited or simplified.
- HSRPv6 autoconfig behavior can differ from real IOS.
- The saved file stores only the startup/running configuration, not dynamic ARP/MAC/lease tables. This document cannot show the runtime lease assignments.
- Re-saving the `.pkt` after changing device names or links can change the XML structure; the extracted configs in Appendix C are a snapshot of the 2026-12-09 file.

### 19.7 Troubleshooting Encountered

| # | Problem | Cause / observation | Resolution |
|---:|---|---|---|
| 1 | EtherChannel trunking problem | The allowed VLAN lists did not match. Port-channel trunking requires the same allowed VLANs on the bundle. | Made the allowed VLAN lists the same for the port-channel trunks. |
| 2 | HSRP configuration problem | IPv4 and IPv6 were being placed in one standby group. | Used separate standby groups for IPv4 and IPv6 (for example, group 10 for IPv4 and group 11 for IPv6 on VLAN 10). |
| 3 | Port channels going on and off, HSRP standby malfunctioning, and the STP root bridge role being taken by another switch | Observed as unstable Layer-2 and first-hop behavior. | Re-linked each cable and restarted the nodes. |
| 4 | GNS3 Layer-3 image error | The error came from the IOS image, not from the configuration. | Removed `ipv6 cef`. |

### 19.8 OSPFv3 Practice in GNS3

GNS3 was used to configure and troubleshoot OSPFv3 in the modern style (`router ospfv3` with address families, enabled on interfaces with `ospfv3 <process-id> ipv6 area <area-id>`). The Packet Tracer configurations in Appendix C use the traditional `ipv6 router ospf 1` and `ipv6 ospf 1 area` syntax.

### 19.9 OSPFv3 Route Verification (GNS3)

Output of `show ipv6 route ospf` from the GNS3 build.

**HQ-R1**

![HQ-R1 OSPFv3 routes][HQ-R1 IPV6 OSPF ROUTE.png]

**HQ-DSW-1**

![HQ-DSW-1 OSPFv3 routes][HQ-DSW-1 IPV6 OSPF ROUTE.png]

**BR-A-R1**

![BR-A-R1 OSPFv3 routes][BR-A IPV6 OSPF ROUTE.png]

**BR-B-R1**

![BR-B-R1 OSPFv3 routes][BR-B IPV6 OSPF ROUTE.png]

Observations from these captures:

- HQ-R1 learns the HQ VLAN prefixes (`:10` to `:70`) and both branch data prefixes.
- Both branch routers learn the HQ VLAN prefixes and the other branch's data prefix as inter-area (`OI`) routes.
- HQ-R1 learns the HQ VLAN prefixes only through `FastEthernet0/0`, toward HQ-DSW-1.
- The HQ-R1 to HQ-DSW-2 prefix (`2001:DB8:ABCD:130::/64`) does not appear on HQ-DSW-1 or either branch router.
- The ISP link prefix (`:200::/64`) appears as intra-area (`O`) on BR-A-R1 and inter-area (`OI`) on BR-B-R1.
- Route costs from BR-B-R1 (for example `174` to the HQ VLANs) are much lower than from BR-A-R1 (`6586`).

---

## 20. What the Design Does Well

- The VLSM plan is contiguous and sized for the stated host counts, except that Guest, Branch B data, and Server are one address short once infrastructure addresses are counted (see 6.4).
- HSRP active/standby roles and STP root priorities are aligned per VLAN.
- The core uses a 3-link LACP bundle and dual-homed access switches, avoiding a single Layer-2 path.
- Multi-area OSPF cleanly separates HQ, Branch A, and Branch B; HQ-R1 is the single ABR.
- NAT overload, DHCP option 150, DNS, HTTP, and telephony are all integrated and functional in the lab.
- The ACL intent is clear and follows a source-based security model.

---

## 21. Conclusion

This project delivered a multi-site logistics network covering a headquarters and two branches, with VLSM addressing, VLAN segmentation, EtherChannel, Rapid PVST+, HSRP, multi-area OSPFv2 and OSPFv3, DHCP, DNS, NAT, ACLs, and IP telephony.

Troubleshooting showed how closely these layers depend on each other: a mismatched trunk setting or an unstable link can surface as an EtherChannel, spanning-tree, or HSRP fault. It also showed the value of separating configuration errors from software image limitations. The remaining behaviors, including the HR ACL placement, the guest IPv6 prefix, untranslated branch internet traffic, and DHCP failover coverage, are recorded in this document as observed limitations of the saved configuration.

---

## 22. Skills Acquired and Leveled Up

- **Subnetting (mastery):** VLSM planning and IPv4/IPv6 address allocation across HQ, branch, and WAN segments.
- **Access control lists (mastery):** building and analyzing extended IPv4 and IPv6 ACLs, including placement and direction.
- **Routing and troubleshooting (mastery):** OSPFv2 and OSPFv3 configuration, verification, and fault isolation.
- **Modern OSPFv3 in GNS3:** configuring OSPFv3 with the `router ospfv3` method.

---

## Appendix A — VLAN Database by Switch

All switches also have VLAN 1 (`default`) and the reserved VLANs 1002–1005. Only VLANs below 1000 are shown.

| Switch | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 999 |
|---|---|---|---|---|---|---|---|---|
| HQ-DSW-1 | HQ-SALES | HQ-GUEST | HQ-HR | HQ-VOIP | HQ-IT | HQ-SERVER | HQ-ADMIN | Unused/Native |
| HQ-DSW-2 | HQ-SALES | HQ-GUEST | HQ-HR | HQ-VOIP | HQ-IT | HQ-SERVER | HQ-ADMIN | Unused_Native |
| HQ-ASW1 | HQ-SALES | HQ-GUEST | — | HQ-VOIP | — | — | — | Unused/Native |
| HQ-ASW2 | — | — | HQ-HR | HQ-VOIP | HQ-IT | HQ-SERVER | HQ-ADMIN | Unused/Native |
| BR-A-SWITCH | data | voice | — | — | — | — | — | Native/Unused |
| BR-B-SWITCH | data | voice | — | — | — | — | — | UNUSED_NATIVE |
| INTERNET-SWITCH | — | — | — | — | — | — | — | — |

Notes:

- `HQ-ASW1` only needs VLANs 10, 20, and 40; `HQ-ASW2` only needs 30, 40, 50, 60, and 70. The unused VLANs are absent from those local databases, but the trunks still allow them. This is normal for a trimmed access-switch VLAN database, though pruning the allowed list would be cleaner.
- `INTERNET-SWITCH` is an unconfigured Layer-2 switch; all ports are in VLAN 1.
- VLAN name inconsistencies are cosmetic; the IDs are what matter.

---

## Appendix B — Physical Link Table

All 56 cable links in the saved project. “Switch” and “PC” are the two ports on an IP phone (uplink to the switch and downlink to the PC).

| # | Device A | Port A | Device B | Port B | Cable |
|---:|---|---|---|---|---|
| 1 | SALES-IP-PHONE1 | Switch | HQ-ASW1 | FastEthernet0/1 | Copper straight-through |
| 2 | SALES-IP-PHONE1 | PC | PC1-SALES | FastEthernet0 | Copper straight-through |
| 3 | PC2-SALES | FastEthernet0 | SALES-IP-PHONE2 | PC | Copper straight-through |
| 4 | SALES-IP-PHONE2 | Switch | HQ-ASW1 | FastEthernet0/2 | Copper straight-through |
| 5 | HQ-ASW1 | FastEthernet0/3 | PC1-GUEST | FastEthernet0 | Copper straight-through |
| 6 | HQ-ASW1 | FastEthernet0/4 | PC2-GUEST | FastEthernet0 | Copper straight-through |
| 7 | HQ-ASW2 | FastEthernet0/1 | ADMIN-PHONE1 | Switch | Copper straight-through |
| 8 | ADMIN-PHONE1 | PC | PC1-ADMIN | FastEthernet0 | Copper straight-through |
| 9 | HQ-ASW2 | FastEthernet0/2 | ADMIN-PHONE2 | Switch | Copper straight-through |
| 10 | ADMIN-PHONE2 | PC | PC2-ADMIN | FastEthernet0 | Copper straight-through |
| 11 | PRINTER-CORE | FastEthernet0 | HQ-ASW2 | FastEthernet0/3 | Copper straight-through |
| 12 | HQ-ASW2 | FastEthernet0/4 | IT-PHONE1 | Switch | Copper straight-through |
| 13 | IT-PHONE1 | PC | PC1-IT | FastEthernet0 | Copper straight-through |
| 14 | HQ-ASW2 | FastEthernet0/5 | IT-PHONE2 | Switch | Copper straight-through |
| 15 | IT-PHONE2 | PC | PC2-IT | FastEthernet0 | Copper straight-through |
| 16 | HQ-ASW2 | FastEthernet0/6 | HR-PHONE1 | Switch | Copper straight-through |
| 17 | HR-PHONE1 | PC | PC1-HR | FastEthernet0 | Copper straight-through |
| 18 | HQ-ASW2 | FastEthernet0/7 | HR-PHONE2 | Switch | Copper straight-through |
| 19 | HR-PHONE2 | PC | PC2-HR | FastEthernet0 | Copper straight-through |
| 20 | HQ-DSW-1 | GigabitEthernet1/0/3 | HQ-DSW-2 | GigabitEthernet1/0/3 | Copper straight-through |
| 21 | HQ-DSW-1 | GigabitEthernet1/0/4 | HQ-DSW-2 | GigabitEthernet1/0/4 | Copper straight-through |
| 22 | HQ-DSW-1 | GigabitEthernet1/0/5 | HQ-DSW-2 | GigabitEthernet1/0/5 | Copper straight-through |
| 23 | HQ-DSW-2 | GigabitEthernet1/0/6 | HQ-R1 | GigabitEthernet0/0/1 | Copper straight-through |
| 24 | INTERNET-SWITCH | FastEthernet0/1 | WEBSERVER | FastEthernet0 | Copper straight-through |
| 25 | HQ-R1 | Serial0/1/0 | BR-A-R1 | Serial0/1/0 | Serial |
| 26 | BR-A-SWITCH | FastEthernet0/1 | BR-A-PHONE | Switch | Copper straight-through |
| 27 | BR-A-SWITCH | FastEthernet0/2 | PC-A-DISPATCH | FastEthernet0 | Copper straight-through |
| 28 | BR-A-SWITCH | FastEthernet0/3 | PC-A-INVENTORY | FastEthernet0 | Copper straight-through |
| 29 | BR-A-SWITCH | FastEthernet0/4 | PC-A-CUSTOMER-HOTLINE | FastEthernet0 | Copper straight-through |
| 30 | BR-A-SWITCH | FastEthernet0/5 | PC-A-WAREHOUSE | FastEthernet0 | Copper straight-through |
| 31 | BR-A-PHONE | PC | PC-A-BRANCH MANAGER'S PC | FastEthernet0 | Copper straight-through |
| 32 | BR-A-SWITCH | GigabitEthernet0/2 | BR-A-R1 | GigabitEthernet0/0/1 | Copper straight-through |
| 33 | BR-A-SWITCH | FastEthernet0/6 | BR-A-PRINTER | FastEthernet0 | Copper straight-through |
| 34 | BRB-R1 | GigabitEthernet0/0/1 | BR-B-SWITCH | GigabitEthernet0/2 | Copper straight-through |
| 35 | BR-B-SWITCH | FastEthernet0/1 | BR-B-PHONE | Switch | Copper straight-through |
| 36 | BR-B-PHONE | PC | PC-B-BRANCH MANAGER'S PC | FastEthernet0 | Copper straight-through |
| 37 | BR-B-SWITCH | FastEthernet0/2 | PC-B-DISPATCH | FastEthernet0 | Copper straight-through |
| 38 | BR-B-SWITCH | FastEthernet0/3 | PC-B-WAREHOUSE PC | FastEthernet0 | Copper straight-through |
| 39 | BR-B-SWITCH | FastEthernet0/4 | PC-B-INVENTORY | FastEthernet0 | Copper straight-through |
| 40 | BR-B-SWITCH | FastEthernet0/5 | PC-B-CUSTOMER'S HOTLINE | FastEthernet0 | Copper straight-through |
| 41 | BR-B-SWITCH | FastEthernet0/6 | BR-B-PRINTER | FastEthernet0 | Copper straight-through |
| 42 | HQ-ASW2 | FastEthernet0/8 | SRV1 | FastEthernet0 | Copper straight-through |
| 43 | HQ-ASW2 | FastEthernet0/9 | SRV2 | FastEthernet0 | Copper straight-through |
| 44 | HQ-DSW-1 | GigabitEthernet1/0/1 | HQ-ASW1 | GigabitEthernet0/1 | Copper straight-through |
| 45 | HQ-DSW-1 | GigabitEthernet1/0/2 | HQ-ASW1 | GigabitEthernet0/2 | Copper straight-through |
| 46 | HQ-DSW-2 | GigabitEthernet1/0/23 | HQ-ASW1 | FastEthernet0/23 | Copper straight-through |
| 47 | HQ-DSW-2 | GigabitEthernet1/0/24 | HQ-ASW1 | FastEthernet0/24 | Copper straight-through |
| 48 | HQ-DSW-1 | GigabitEthernet1/0/23 | HQ-ASW2 | FastEthernet0/23 | Copper straight-through |
| 49 | HQ-DSW-1 | GigabitEthernet1/0/24 | HQ-ASW2 | FastEthernet0/24 | Copper straight-through |
| 50 | HQ-DSW-2 | GigabitEthernet1/0/1 | HQ-ASW2 | GigabitEthernet0/1 | Copper straight-through |
| 51 | HQ-DSW-2 | GigabitEthernet1/0/2 | HQ-ASW2 | GigabitEthernet0/2 | Copper straight-through |
| 52 | HQ-DSW-1 | GigabitEthernet1/0/6 | HQ-R1 | GigabitEthernet0/0/0 | Copper straight-through |
| 53 | ISP ROUTER | GigabitEthernet0/0/2 | HQ-R1 | GigabitEthernet0/0/2 | Fiber multimode |
| 54 | ISP ROUTER | GigabitEthernet0/0/0 | INTERNET-SWITCH | GigabitEthernet0/1 | Copper straight-through |
| 55 | TELEPHONY SERVICE | FastEthernet0/0 | HQ-DSW-2 | GigabitEthernet1/0/22 | Copper straight-through |
| 56 | HQ-R1 | Serial0/1/1 | BRB-R1 | Serial0/1/0 | Serial |

---

## Appendix C — Full Running Configurations

The following 12 configurations were extracted verbatim from the saved `.pkt` file. They are the device running configurations, not separate startup configurations. Lines are reproduced exactly, including password hashes, `shutdown` states, and any typos or duplicate commands.

> **Reading note:** Packet Tracer stores VLAN definitions and some platform data outside the IOS running-config text. A config may therefore appear to lack `vlan 10` definitions even though the VLAN database in Appendix A contains them. The `interface Vlan` and `switchport` commands are the authoritative Layer-3/VLAN membership configuration.

### Configuration index

| # | Device | Config file |
|---:|---|---|
| C.1 | HQ-R1 | `HQ-R1.cfg` |
| C.2 | HQ-DSW-1 | `HQ-DSW-1.cfg` |
| C.3 | HQ-DSW-2 | `HQ-DSW-2.cfg` |
| C.4 | HQ-ASW1 | `HQ-ASW1.cfg` |
| C.5 | HQ-ASW2 | `HQ-ASW2.cfg` |
| C.6 | BR-A-R1 | `BR-A-R1.cfg` |
| C.7 | BR-A-SWITCH | `BR-A-SWITCH.cfg` |
| C.8 | BRB-R1 | `BRB-R1.cfg` |
| C.9 | BR-B-SWITCH | `BR-B-SWITCH.cfg` |
| C.10 | ISP ROUTER | `ISP_ROUTER.cfg` |
| C.11 | INTERNET-SWITCH | `INTERNET-SWITCH.cfg` |
| C.12 | TELEPHONY SERVICE | `TELEPHONY_SERVICE.cfg` |

### C.1 HQ-R1

```text
!
version 15.4
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname HQ-R1
!
!
!
!
!
!
!
!
no ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
!
!
!
!
!
!
!
!
!
no ip domain-lookup
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface Loopback0
 ip address 172.16.2.32 255.255.255.255
!
interface GigabitEthernet0/0/0
 ip address 172.16.2.25 255.255.255.252
 ip ospf priority 255
 ip nat inside
 duplex auto
 speed auto
 ipv6 address 2001:DB8:ABCD:120::1/64
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/0/1
 ip address 172.16.2.29 255.255.255.252
 ip ospf priority 255
 ip nat inside
 duplex auto
 speed auto
 ipv6 address 2001:DB8:ABCD:130::1/64
 ipv6 ospf 1 area 0
!
interface GigabitEthernet0/0/2
 ip address 200.110.150.2 255.255.255.252
 ip nat outside
!
interface Serial0/1/0
 ip address 172.16.2.17 255.255.255.252
 ipv6 address 2001:DB8:ABCD:110::1/64
 ipv6 ospf 1 area 1
 clock rate 2000000
!
interface Serial0/1/1
 ip address 172.16.2.21 255.255.255.252
 ipv6 address 2001:DB8:ABCD:100::1/64
 ipv6 ospf 1 area 2
 clock rate 2000000
!
router ospf 1
 router-id 9.9.9.9
 log-adjacency-changes
 auto-cost reference-bandwidth 10000
 network 172.16.2.24 0.0.0.3 area 0
 network 172.16.2.28 0.0.0.3 area 0
 network 172.16.2.16 0.0.0.3 area 1
 network 172.16.2.20 0.0.0.3 area 2
 default-information originate
!
ipv6 router ospf 1
 router-id 9.9.9.6
 log-adjacency-changes
!
ip nat inside source list 1 interface GigabitEthernet0/0/2 overload
ip classless
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0/2 
!
ip flow-export version 9
!
!
access-list 1 permit 172.16.0.0 0.0.255.255
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```

### C.2 HQ-DSW-1

```text
!
version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname HQ-DSW-1
!
!
no profinet
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
ip dhcp excluded-address 172.16.0.1 172.16.0.10
ip dhcp excluded-address 172.16.0.129 172.16.0.138
ip dhcp excluded-address 172.16.1.1 172.16.1.10
ip dhcp excluded-address 172.16.1.65 172.16.1.74
!
ip dhcp pool HQ-SALES_DHCP
 network 172.16.0.0 255.255.255.128
 default-router 172.16.0.1
 dns-server 172.16.1.228
 domain-name logistics.net
ip dhcp pool HQ-GUEST_IPV4
 network 172.16.0.128 255.255.255.192
 default-router 172.16.0.129
 dns-server 172.16.1.228
 domain-name logistics.net
ip dhcp pool HQ-HR_IPV4
 network 172.16.1.0 255.255.255.192
 default-router 172.16.1.1
 dns-server 172.16.1.228
 domain-name logistics.net
ip dhcp pool HQ-VOIP_IPV4
 network 172.16.1.64 255.255.255.192
 default-router 172.16.1.65
 option 150 ip 172.16.2.37
 dns-server 172.16.1.228
 domain-name wr
!
!
!
ip cef
ip routing
!
ipv6 unicast-routing
!
no ipv6 cef
!
ipv6 dhcp pool HQ-SALES_DHCP_IPV6
 address prefix 2001:db8:abcd:10::/64 lifetime 172800 86400
 dns-server 2001:DB8:ABCD:60::10
 domain-name logistics.net
!
ipv6 dhcp pool HQ-GUEST_IPV6
 address prefix 2001:db8:abcd:20::/64 lifetime 172800 86400
 dns-server 2001:DB8:ABCD:60::10
 domain-name logistics.net
!
ipv6 dhcp pool HQ-HR_IPV6
 address prefix 2001:db8:abcd:30::/64 lifetime 172800 86400
 dns-server 2001:DB8:ABCD:60::10
 domain-name logistics.net
!
ipv6 dhcp pool HQ-VOIP_IPV6
 address prefix 2001:db8:abcd:40::/64 lifetime 172800 86400
 dns-server 2001:DB8:ABCD:60::10
 domain-name logistics.net
!
!
!
username admin privilege 15 secret 5 $1$mERr$AFX/pZT1Lh7NP3Dp3P/qq/
!
!
!
!
!
!
!
!
!
!
ip ssh version 2
no ip domain-lookup
ip domain-name logistics.net
!
!
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30 priority 24576
spanning-tree vlan 40,50,60,70 priority 28672
!
!
!
!
!
!
interface Port-channel1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface Port-channel2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface Port-channel4
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface GigabitEthernet1/0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 2 mode active
!
interface GigabitEthernet1/0/2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 2 mode active
!
interface GigabitEthernet1/0/3
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/4
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/5
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/6
 no switchport
 ip address 172.16.2.26 255.255.255.252
 duplex auto
 speed auto
 ipv6 address 2001:DB8:ABCD:120::2/64
 ipv6 ospf 1 area 0
!
interface GigabitEthernet1/0/7
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/8
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/9
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/10
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/11
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/12
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/13
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/14
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/15
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/16
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/17
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/18
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/19
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/20
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/21
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/22
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/0/23
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 4 mode active
!
interface GigabitEthernet1/0/24
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 4 mode active
!
interface GigabitEthernet1/1/1
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/1/2
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/1/3
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet1/1/4
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan10
 mac-address 00d0.ba36.ee01
 ip address 172.16.0.2 255.255.255.128
 ip helper-address 172.16.0.2
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:ABCD:10::2/64
 ipv6 enable
 ipv6 ospf 1 area 0
 ip access-group VLAN_10_SALES_ACCESS_LIST in
 standby version 2
 standby 10 ip 172.16.0.1
 standby 10 priority 200
 standby 10 preempt
 standby 11 ipv6 autoconfig 
 standby 11 priority 200
 standby 11 preempt
!
interface Vlan20
 mac-address 00d0.ba36.ee02
 ip address 172.16.0.130 255.255.255.192
 ip helper-address 172.16.0.130
 ipv6 traffic-filter VLAN_20_GUEST_IPV6_ACL in
 ipv6 address FE80::1 link-local
 ipv6 address 2001:DB8:ABCD:20::2/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-GUEST_IPV6
 ip access-group VLAN_20_GUEST_ACCESS_LIST in
 ipv6 traffic-filter VLAN_20_GUEST_IPV6_ACL in
 standby version 2
 standby 20 ip 172.16.0.129
 standby 20 priority 200
 standby 20 preempt
 standby 21 ipv6 autoconfig 
 standby 21 priority 200
 standby 21 preempt
!
interface Vlan30
 mac-address 00d0.ba36.ee03
 ip address 172.16.1.2 255.255.255.192
 ip helper-address 172.16.1.2
 ipv6 address 2001:DB8:ABCD:30::2/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-HR_IPV6
 standby version 2
 standby 30 ip 172.16.1.1
 standby 30 priority 200
 standby 30 preempt
 standby 31 ipv6 autoconfig 
 standby 31 priority 200
 standby 31 preempt
!
interface Vlan40
 mac-address 00d0.ba36.ee04
 ip address 172.16.1.66 255.255.255.192
 ip helper-address 172.16.1.66
 ipv6 address 2001:DB8:ABCD:40::2/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-VOIP_IPV4
 standby version 2
 standby 40 ip 172.16.1.65
 standby 40 priority 90
 standby 41 ipv6 autoconfig 
 standby 41 priority 90
!
interface Vlan50
 mac-address 00d0.ba36.ee05
 ip address 172.16.1.162 255.255.255.224
 ipv6 address 2001:DB8:ABCD:50::2/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-IT_IPV6
 standby version 2
 standby 50 ip 172.16.1.161
 standby 50 priority 90
 standby 51 ipv6 autoconfig 
 standby 51 priority 90
!
interface Vlan60
 mac-address 00d0.ba36.ee06
 ip address 172.16.1.226 255.255.255.240
 ipv6 address 2001:DB8:ABCD:60::2/64
 ipv6 ospf 1 area 0
 standby version 2
 standby 60 ip 172.16.1.225
 standby 60 priority 90
 standby 61 ipv6 autoconfig 
 standby 61 priority 90
!
interface Vlan70
 mac-address 00d0.ba36.ee07
 ip address 172.16.1.242 255.255.255.240
 ipv6 address 2001:DB8:ABCD:70::2/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-ADMIN_IPV6
 standby version 2
 standby 70 ip 172.16.1.241
 standby 70 priority 90
 standby 71 ipv6 autoconfig 
 standby 71 priority 90
!
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 passive-interface GigabitEthernet1/0/1
 passive-interface GigabitEthernet1/0/2
 passive-interface GigabitEthernet1/0/23
 passive-interface GigabitEthernet1/0/24
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
 passive-interface Vlan70
 auto-cost reference-bandwidth 10000
 network 172.16.0.0 0.0.0.127 area 0
 network 172.16.0.64 0.0.0.63 area 0
 network 172.16.1.0 0.0.0.63 area 0
 network 172.16.1.64 0.0.0.63 area 0
 network 172.16.1.160 0.0.0.31 area 0
 network 172.16.1.224 0.0.0.15 area 0
 network 172.16.1.240 0.0.0.15 area 0
 network 172.16.2.24 0.0.0.3 area 0
 network 172.16.0.128 0.0.0.63 area 0
!
ipv6 router ospf 1
 router-id 1.1.1.6
 log-adjacency-changes
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
 passive-interface Vlan70
!
ip classless
!
ip flow-export version 9
!
!
ip access-list extended VLAN_20_GUEST_ACCESS_LIST
 permit udp any eq bootpc any eq bootps
 permit udp any eq bootps any eq bootpc
 permit udp 172.16.0.128 0.0.0.63 any eq domain
 permit tcp 172.16.0.128 0.0.0.63 200.10.10.0 0.0.0.63 eq www
 permit tcp 172.16.0.128 0.0.0.63 200.10.10.0 0.0.0.63 eq 443
 permit icmp 172.16.0.128 0.0.0.63 any echo-reply
ip access-list extended VLAN_10_SALES_ACCESS_LIST
 permit udp any eq bootpc any eq bootps
 permit udp any eq bootps any eq bootpc
 permit udp 172.16.0.0 0.0.0.127 any eq domain
 permit tcp 172.16.0.0 0.0.0.127 200.10.10.0 0.0.0.63 eq www
 permit tcp 172.16.0.0 0.0.0.127 200.10.10.0 0.0.0.63 eq 443
 permit ip 172.16.0.0 0.0.0.127 172.16.1.224 0.0.0.15
 permit icmp 172.16.0.0 0.0.0.127 any echo-reply
ipv6 access-list VLAN_20_GUEST_IPV6_ACL
 permit tcp 2001:DB8:ABCD:20::/64 2001:DB8:ABCD:CCC::/64 eq www
 deny ipv6 any any
!
banner motd &Unauthorized Access is Prohibited&
!
!
!
!
line con 0
 password 7 082048430017
!
line aux 0
!
line vty 0 4
 login local
 transport input ssh
line vty 5 15
 login local
 transport input ssh
!
!
!
!
end
```

### C.3 HQ-DSW-2

```text
!
version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname HQ-DSW-2
!
!
no profinet
enable secret 5 $1$mERr$9cTjUIEqNGurQiFU.ZeCi1
!
!
ip dhcp excluded-address 172.16.1.161 172.16.1.170
ip dhcp excluded-address 172.16.1.241 172.16.1.250
!
ip dhcp pool HQ-IT_IPV4
 network 172.16.1.160 255.255.255.224
 default-router 172.16.1.161
 dns-server 172.16.1.228
 domain-name logistics.net
ip dhcp pool HQ-ADMIN_IPV4
 network 172.16.1.240 255.255.255.240
 default-router 172.16.1.241
 dns-server 172.16.1.228
 domain-name logistics.net
!
!
!
no ip cef
ip routing
!
ipv6 unicast-routing
!
no ipv6 cef
!
ipv6 dhcp pool HQ-IT_IPV6
 address prefix 2001:db8:abcd:50::/64 lifetime 172800 86400
 address prefix 2001:db8:abcd:60::/64 lifetime 172800 86400
 dns-server 2001:DB8:ABCD:60::10
 domain-name logistics.net
!
ipv6 dhcp pool HQ-ADMIN_IPV6
 address prefix 2001:db8:abcd:70::/64 lifetime 172800 86400
 dns-server 2001:DB8:ABCD:60::10
 domain-name logistics.net
!
!
!
username admin privilege 15 secret 5 $1$mERr$AFX/pZT1Lh7NP3Dp3P/qq/
!
!
!
!
!
!
!
!
!
!
ip ssh version 2
ip domain-name logistics.net
!
!
spanning-tree mode rapid-pvst
spanning-tree vlan 40,50,60,70 priority 24576
spanning-tree vlan 10,20,30 priority 28672
!
!
!
!
!
!
interface Port-channel1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface Port-channel3
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface Port-channel5
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface GigabitEthernet1/0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 5 mode active
!
interface GigabitEthernet1/0/2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 5 mode active
!
interface GigabitEthernet1/0/3
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/4
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/5
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/6
 no switchport
 ip address 172.16.2.30 255.255.255.252
 duplex auto
 speed auto
 ipv6 address 2001:DB8:ABCD:130::2/64
 ipv6 ospf 1 area 0
!
interface GigabitEthernet1/0/7
!
interface GigabitEthernet1/0/8
!
interface GigabitEthernet1/0/9
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
!
interface GigabitEthernet1/0/12
!
interface GigabitEthernet1/0/13
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
 no switchport
 ip address 172.16.2.38 255.255.255.252
 duplex auto
 speed auto
!
interface GigabitEthernet1/0/23
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 3 mode active
!
interface GigabitEthernet1/0/24
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 3 mode active
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan10
 mac-address 0060.2f87.6601
 ip address 172.16.0.3 255.255.255.128
 ipv6 address 2001:DB8:ABCD:10::3/64
 ipv6 ospf 1 area 0
 standby version 2
 standby 10 ip 172.16.0.1
 standby 10 priority 90
 standby 11 ipv6 autoconfig 
 standby 11 priority 90
!
interface Vlan20
 mac-address 0060.2f87.6602
 ip address 172.16.0.131 255.255.255.192
 ipv6 traffic-filter VLAN_20_GUEST_IPV6_ACL in
 ipv6 address 2001:DB8:ABCD:20::3/64
 ipv6 ospf 1 area 0
 ipv6 traffic-filter VLAN_20_GUEST_IPV6_ACL in
 standby version 2
 standby 20 ip 172.16.0.129
 standby 20 priority 90
 standby 21 ipv6 autoconfig 
 standby 21 priority 90
!
interface Vlan30
 mac-address 0060.2f87.6603
 ip address 172.16.1.3 255.255.255.192
 ipv6 address 2001:DB8:ABCD:30::3/64
 ipv6 ospf 1 area 0
 ip access-group VLAN_30_HR_ACCESS_LIST in
 standby version 2
 standby 30 ip 172.16.1.1
 standby 30 priority 90
 standby 31 ipv6 autoconfig 
 standby 31 priority 90
!
interface Vlan40
 mac-address 0060.2f87.6604
 ip address 172.16.1.67 255.255.255.192
 ipv6 address 2001:DB8:ABCD:40::3/64
 ipv6 ospf 1 area 0
 standby version 2
 standby 40 ip 172.16.1.65
 standby 40 priority 200
 standby 40 preempt
 standby 41 ipv6 autoconfig 
 standby 41 priority 200
 standby 41 preempt
!
interface Vlan50
 mac-address 0060.2f87.6605
 ip address 172.16.1.163 255.255.255.224
 ip helper-address 172.16.1.163
 ipv6 address 2001:DB8:ABCD:50::3/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-IT_IPV6
 ip access-group VLAN_50_IT_ACCESS_LIST in
 standby version 2
 standby 50 ip 172.16.1.161
 standby 50 priority 200
 standby 50 preempt
 standby 51 ipv6 autoconfig 
 standby 51 priority 200
 standby 51 preempt
!
interface Vlan60
 mac-address 0060.2f87.6606
 ip address 172.16.1.227 255.255.255.240
 ipv6 address 2001:DB8:ABCD:60::3/64
 ipv6 ospf 1 area 0
 standby version 2
 standby 60 ip 172.16.1.225
 standby 60 priority 200
 standby 60 preempt
 standby 61 ipv6 autoconfig 
 standby 61 priority 200
 standby 61 preempt
!
interface Vlan70
 mac-address 0060.2f87.6607
 ip address 172.16.1.243 255.255.255.240
 ip helper-address 172.16.1.243
 ipv6 address 2001:DB8:ABCD:70::3/64
 ipv6 nd managed-config-flag
 ipv6 enable
 ipv6 ospf 1 area 0
 ipv6 dhcp server HQ-ADMIN_IPV6
 ip access-group VLAN_70_ADMIN_ACCESS_LIST in
 standby version 2
 standby 70 ip 172.16.1.241
 standby 70 priority 200
 standby 70 preempt
 standby 71 ipv6 autoconfig 
 standby 71 priority 200
 standby 71 preempt
!
router ospf 1
 router-id 1.1.1.2
 log-adjacency-changes
 passive-interface GigabitEthernet1/0/1
 passive-interface GigabitEthernet1/0/2
 passive-interface GigabitEthernet1/0/23
 passive-interface GigabitEthernet1/0/24
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
 passive-interface Vlan70
 auto-cost reference-bandwidth 10000
 network 172.16.0.0 0.0.0.127 area 0
 network 172.16.0.64 0.0.0.63 area 0
 network 172.16.1.0 0.0.0.63 area 0
 network 172.16.1.64 0.0.0.63 area 0
 network 172.16.1.160 0.0.0.31 area 0
 network 172.16.1.224 0.0.0.15 area 0
 network 172.16.1.240 0.0.0.15 area 0
 network 172.16.2.28 0.0.0.3 area 0
 network 172.16.0.128 0.0.0.63 area 0
 network 172.16.2.36 0.0.0.3 area 0
!
ipv6 router ospf 1
 router-id 1.1.6.6
 log-adjacency-changes
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan50
 passive-interface Vlan60
 passive-interface Vlan70
!
ip classless
!
ip flow-export version 9
!
!
ip access-list extended VLAN_50_IT_ACCESS_LIST
 permit udp any eq bootpc any eq bootps
 permit udp any eq bootps any eq bootpc
 permit tcp 172.16.1.160 0.0.0.31 host 172.16.1.162 eq 22
 permit tcp 172.16.1.160 0.0.0.31 host 172.16.1.163 eq 22
 permit udp 172.16.1.160 0.0.0.31 any eq domain
 permit tcp 172.16.1.160 0.0.0.31 200.10.10.0 0.0.0.255 eq www
 permit tcp 172.16.1.160 0.0.0.31 200.10.10.0 0.0.0.255 eq 443
 permit icmp 172.16.1.160 0.0.0.31 200.10.10.0 0.0.0.255
 permit ip 172.16.1.160 0.0.0.31 172.16.1.224 0.0.0.15
 permit icmp 172.16.1.160 0.0.0.31 172.16.0.0 0.0.0.127
 permit icmp 172.16.1.160 0.0.0.31 172.16.0.192 0.0.0.63
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.0 0.0.0.63
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.64 0.0.0.63
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.128 0.0.0.31
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.160 0.0.0.31
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.192 0.0.0.31
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.224 0.0.0.15
 permit icmp 172.16.1.160 0.0.0.31 172.16.1.240 0.0.0.15
 permit icmp 172.16.1.160 0.0.0.31 172.16.2.0 0.0.0.15
ip access-list extended VLAN_70_ADMIN_ACCESS_LIST
 permit ip any any
ip access-list extended VLAN_30_HR_ACCESS_LIST
 permit udp any eq bootpc any eq bootps
 permit udp any eq bootps any eq bootpc
 permit udp 172.16.1.0 0.0.0.63 any eq domain
 permit tcp 172.16.1.0 0.0.0.63 200.10.10.0 0.0.0.255 eq www
 permit tcp 172.16.1.0 0.0.0.63 200.10.10.0 0.0.0.255 eq 443
 permit ip 172.16.1.0 0.0.0.63 172.16.1.224 0.0.0.15
 permit icmp 172.16.1.0 0.0.0.63 any echo-reply
ipv6 access-list VLAN_20_GUEST_IPV6_ACL
 permit tcp 2001:DB8:ABCD:20::/64 2001:DB8:ABCD:CCC::/64 eq www
!
banner motd &Unauthorized Access is Prohibited&
!
!
!
!
line con 0
 password 7 0822455D0A16
!
line aux 0
!
line vty 0 4
 login local
 transport input ssh
line vty 5 15
 login local
 transport input ssh
!
!
!
!
end
```

### C.4 HQ-ASW1

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname HQ-ASW1
!
!
!
!
!
!
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
interface Port-channel2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface Port-channel3
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/4
 switchport access vlan 20
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/5
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/6
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/7
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/8
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/9
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/10
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/11
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/12
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/13
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/14
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/15
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/16
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/17
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/18
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/19
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/20
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/21
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/22
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/23
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 3 mode active
!
interface FastEthernet0/24
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 3 mode active
!
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 2 mode active
!
interface GigabitEthernet0/2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 2 mode active
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### C.5 HQ-ASW2

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname HQ-ASW2
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface Port-channel4
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface Port-channel5
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
!
interface FastEthernet0/1
 switchport access vlan 70
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/2
 switchport access vlan 70
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/3
 switchport access vlan 70
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/4
 switchport access vlan 50
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/5
 switchport access vlan 50
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/6
 switchport access vlan 30
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/7
 switchport access vlan 30
 switchport mode access
 switchport voice vlan 40
 spanning-tree portfast
!
interface FastEthernet0/8
 switchport access vlan 60
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/9
 switchport access vlan 60
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/10
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/11
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/12
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/13
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/14
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/15
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/16
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/17
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/18
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/19
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/20
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/21
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/22
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/23
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 4 mode active
!
interface FastEthernet0/24
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 4 mode active
!
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 5 mode active
!
interface GigabitEthernet0/2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40,50,60,70
 switchport mode trunk
 channel-group 5 mode active
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### C.6 BR-A-R1

```text
!
version 15.4
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname BR-A-R1
!
!
!
!
ip dhcp excluded-address 172.16.0.193 172.16.0.202
ip dhcp excluded-address 172.16.1.193 172.16.1.202
!
ip dhcp pool BRANCH-A-IPV4
 network 172.16.0.192 255.255.255.192
 default-router 172.16.0.193
 dns-server 172.16.1.228
 domain-name logistics.net
ip dhcp pool BRANCH-A-VOICE
 network 172.16.1.192 255.255.255.224
 default-router 172.16.1.193
 option 150 ip 172.16.2.37
 dns-server 172.16.1.228
!
!
!
no ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0/0
 no ip address
 duplex auto
 speed auto
!
interface GigabitEthernet0/0/1
 no ip address
 duplex auto
 speed auto
!
interface GigabitEthernet0/0/1.10
 description BRANCH-A-DATA
 encapsulation dot1Q 10
 ip address 172.16.0.193 255.255.255.192
 ipv6 address 2001:DB8:ABCD:ABD::1/64
 ipv6 ospf 1 area 1
!
interface GigabitEthernet0/0/1.20
 description BRANCH-A-VOICE
 encapsulation dot1Q 20
 ip address 172.16.1.193 255.255.255.224
 ipv6 address 2001:DB8:ABCD:ABB::1/64
 ipv6 ospf 1 area 1
!
interface GigabitEthernet0/0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/1/0
 ip address 172.16.2.18 255.255.255.252
 ipv6 address 2001:DB8:ABCD:110::2/64
 ipv6 ospf 1 area 1
!
interface Serial0/1/1
 no ip address
 clock rate 2000000
 shutdown
!
router ospf 1
 router-id 2.2.2.2
 log-adjacency-changes
 passive-interface GigabitEthernet0/0/1.10
 passive-interface GigabitEthernet0/0/1.20
 auto-cost reference-bandwidth 10000
 network 172.16.0.192 0.0.0.63 area 1
 network 172.16.1.192 0.0.0.31 area 1
 network 172.16.2.16 0.0.0.3 area 1
!
ipv6 router ospf 1
 router-id 2.2.2.6
 log-adjacency-changes
 passive-interface GigabitEthernet0/0/1.10
 passive-interface GigabitEthernet0/0/1.20
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```

### C.7 BR-A-SWITCH

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname BR-A-SWITCH
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface Port-channel1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,999
 switchport mode trunk
!
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/2
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/3
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/4
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/5
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/6
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/7
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/8
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/9
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/10
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/11
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/12
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/13
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/14
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/15
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/16
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/17
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/18
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/19
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/20
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/21
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/22
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/23
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/24
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,999
 switchport mode trunk
 channel-group 1 mode on
!
interface GigabitEthernet0/2
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,999
 switchport mode trunk
 channel-group 1 mode on
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan999
 no ip address
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### C.8 BRB-R1

```text
!
version 15.4
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname BRB-R1
!
!
!
!
ip dhcp excluded-address 172.16.1.129 172.16.1.138
ip dhcp excluded-address 172.16.2.1
!
ip dhcp pool BRANCH-B-VOICE
 network 172.16.2.0 255.255.255.240
 default-router 172.16.2.1
 option 150 ip 172.16.2.37
 dns-server 172.16.1.228
ip dhcp pool BRANCH-B-DATA
 network 172.16.1.128 255.255.255.224
 default-router 172.16.1.129
 dns-server 172.16.1.228
!
!
!
no ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface Loopback0
 ip address 172.16.2.34 255.255.255.255
 ipv6 address 2001:DB8:ABCD:203::1/128
!
interface GigabitEthernet0/0/0
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/0/1
 no ip address
 duplex auto
 speed auto
!
interface GigabitEthernet0/0/1.10
 encapsulation dot1Q 10
 ip address 172.16.1.129 255.255.255.224
 ipv6 address 2001:DB8:ABCD:BBD::1/64
 ipv6 enable
 ipv6 ospf 1 area 2
!
interface GigabitEthernet0/0/1.20
 encapsulation dot1Q 20
 ip address 172.16.2.1 255.255.255.240
 ipv6 address 2001:DB8:ABCD:BBB::1/64
 ipv6 enable
 ipv6 ospf 1 area 2
!
interface GigabitEthernet0/0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Serial0/1/0
 ip address 172.16.2.22 255.255.255.252
 ipv6 address 2001:DB8:ABCD:100::2/64
 ipv6 ospf 1 area 2
!
interface Serial0/1/1
 no ip address
 clock rate 2000000
 shutdown
!
router ospf 1
 router-id 3.3.3.3
 log-adjacency-changes
 auto-cost reference-bandwidth 10000
 network 172.16.1.128 0.0.0.31 area 2
 network 172.16.2.0 0.0.0.15 area 2
 network 172.16.2.20 0.0.0.3 area 2
 network 172.16.2.34 0.0.0.0 area 2
!
ipv6 router ospf 1
 router-id 3.3.3.6
 log-adjacency-changes
 passive-interface GigabitEthernet0/0/1.10
 passive-interface GigabitEthernet0/0/1.20
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```

### C.9 BR-B-SWITCH

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname BR-B-SWITCH
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 switchport access vlan 10
 switchport mode access
 switchport voice vlan 20
!
interface FastEthernet0/2
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/3
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/4
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/5
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/6
 switchport access vlan 10
 switchport mode access
!
interface FastEthernet0/7
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/8
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/9
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/10
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/11
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/12
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/13
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/14
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/15
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/16
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/17
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/18
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/19
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/20
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/21
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/22
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/23
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface FastEthernet0/24
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet0/1
 switchport access vlan 999
 switchport mode access
 shutdown
!
interface GigabitEthernet0/2
 switchport access vlan 999
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20
 switchport mode trunk
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### C.10 ISP ROUTER

```text
!
version 15.4
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname ISP-ROUTER
!
!
!
!
!
!
!
!
no ip cef
ipv6 unicast-routing
!
no ipv6 cef
!
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0/0
 ip address 200.10.10.1 255.255.255.0
 ip nat inside
 duplex auto
 speed auto
 ipv6 address 2001:DB8:ABCD:CC::1/64
!
interface GigabitEthernet0/0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/0/2
 ip address 200.110.150.1 255.255.255.252
 ip nat outside
 ip access-group BLOCK_RFC_ADDRESS in
!
ip classless
ip route 172.16.0.0 255.255.0.0 200.110.150.2 
!
ip flow-export version 9
!
!
ip access-list extended BLOCK_RFC_ADDRESS
 deny ip any 10.0.0.0 0.255.255.255
 deny ip any 172.16.0.0 0.15.255.255
 deny ip any 192.168.0.0 0.0.255.255
 permit ip any any
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```

### C.11 INTERNET-SWITCH

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Switch
!
!
!
!
!
!
spanning-tree mode pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
!
interface FastEthernet0/2
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
!
interface GigabitEthernet0/2
!
interface Vlan1
 no ip address
 shutdown
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### C.12 TELEPHONY SERVICE

```text
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname TELEPHONY
!
!
!
!
!
!
!
!
ip cef
no ipv6 cef
!
!
!
!
license udi pid CISCO2811/K9 sn FTX1017BCHP-
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface FastEthernet0/0
 ip address 172.16.2.37 255.255.255.252
 duplex auto
 speed auto
!
interface FastEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
router ospf 1
 log-adjacency-changes
!
ip classless
ip route 0.0.0.0 0.0.0.0 172.16.2.38 
!
ip flow-export version 9
!
!
!
!
!
!
!
telephony-service
 max-ephones 10
 max-dn 10
 ip source-address 172.16.2.37 port 2000
 auto assign 1 to 10
!
ephone-dn 1
 number 1001
!
ephone-dn 2
 number 1002
!
ephone-dn 3
 number 1003
!
ephone-dn 4
 number 1004
!
ephone-dn 5
 number 1005
!
ephone-dn 6
 number 1006
!
ephone-dn 7
 number 1007
!
ephone-dn 8
 number 1008
!
ephone-dn 9
 number 1009
!
ephone-dn 10
 number 1010
!
ephone 1
 device-security-mode none
 mac-address 0001.64EB.4655
 type 7960
 button 1:2
!
ephone 2
 device-security-mode none
 mac-address 00E0.8FB5.E748
 type 7960
 button 1:7
!
ephone 3
 device-security-mode none
 mac-address 0001.64E6.69CA
 type 7960
 button 1:8
!
ephone 4
 device-security-mode none
 mac-address 000A.F355.7757
 type 7960
 button 1:9
!
ephone 5
 device-security-mode none
 mac-address 0001.6330.110A
 type 7960
 button 1:1
!
ephone 6
 device-security-mode none
 mac-address 0060.2F9C.0895
 type 7960
 button 1:4
!
ephone 7
 device-security-mode none
 mac-address 0007.ECEC.359A
 type 7960
 button 1:3
!
ephone 8
 device-security-mode none
 mac-address 0002.4A80.B3CE
 type 7960
 button 1:5
!
ephone 9
 device-security-mode none
 mac-address 0002.1637.6A5D
 type 7960
 button 1:6
!
ephone 10
 device-security-mode none
 mac-address 0006.2AC7.C064
 type 7960
 button 1:10
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```