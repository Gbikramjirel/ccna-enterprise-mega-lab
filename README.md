# CCNA Enterprise Mega Lab

> A full-scale, multi-site enterprise network simulation built in Cisco Packet Tracer, covering 9 domains of the CCNA 200-301 exam. This lab mirrors real-world enterprise design principles including redundancy, security hardening, network services, and wireless infrastructure.

---

## Table of Contents

- [Topology Overview](#topology-overview)
- [Technologies Implemented](#technologies-implemented)
- [IP Addressing Table](#ip-addressing-table)
- [VLAN Table](#vlan-table)
- [Lab Structure — Part by Part](#lab-structure--part-by-part)
- [Key Design Decisions](#key-design-decisions)
- [Verification Commands](#verification-commands)
- [Challenges & Lessons Learned](#challenges--lessons-learned)
- [How to Open This Lab](#how-to-open-this-lab)
- [Author](#author)

---

## Topology Overview

The network simulates a dual-office enterprise environment (Office A and Office B) connected through a core layer, with an edge router (R1) providing dual-ISP Internet connectivity.



> **Topology screenshot:** Screenshot is in the folder outside

## Technologies Implemented

| Domain | Technologies |
|---|---|
| **Switching** | VLANs, VTP v2, Trunking (802.1Q), DTP disabled, Native VLAN hardening |
| **EtherChannel** | Layer-2 PAgP (Office A DSW), LACP (Office B DSW), Layer-3 PAgP (CSW1–CSW2) |
| **Spanning Tree** | Rapid PVST+, Root Bridge alignment with HSRP, PortFast, BPDU Guard |
| **Routing** | OSPF (Area 0, point-to-point links, passive interfaces, ASBR), Floating Static Routes, Inter-VLAN routing via SVIs |
| **First-Hop Redundancy** | HSRPv2 (per-VLAN, priority tuning, preemption) |
| **Network Services** | DHCP (server + relay via ip helper-address), DNS, NTP (stratum hierarchy + MD5 auth), SNMP, Syslog, FTP |
| **NAT** | Static NAT (SRV1 public access), Pool-based Dynamic PAT with ACL |
| **Security** | Extended ACLs, Standard ACLs, SSH v2 hardening (RSA 2048, VTY ACL), Port Security (sticky MAC), DHCP Snooping, Dynamic ARP Inspection (DAI) |
| **IPv6** | EUI-64 address generation, IPv6 static default routes, floating IPv6 routes |
| **Wireless** | WLC1 GUI configuration, Dynamic Interface (VLAN 40), WPA2/AES PSK WLAN, LWAP association |
| **Discovery Protocols** | CDP disabled globally, LLDP enabled, LLDP Tx disabled on access ports |

---

## IP Addressing Table

### Core / Distribution Layer

| Device | Interface | IP Address | Subnet | Connected To |
|---|---|---|---|---|
| R1 | G0/0/0 | DHCP | — | ISP-A |
| R1 | G0/1/0 | DHCP | — | ISP-B |
| R1 | G0/0 | 10.0.0.33/30 | 10.0.0.32/30 | CSW1 G1/0/1 |
| R1 | G0/1 | 10.0.0.37/30 | 10.0.0.36/30 | CSW2 G1/0/1 |
| R1 | Loopback0 | 10.0.0.76/32 | — | NTP/DHCP relay target |
| CSW1 | G1/0/1 | 10.0.0.34/30 | 10.0.0.32/30 | R1 G0/0 |
| CSW1 | Po1 | 10.0.0.41/30 | 10.0.0.40/30 | CSW2 Po1 |
| CSW1 | G1/1/1 | 10.0.0.45/30 | 10.0.0.44/30 | DSW-A1 G1/1/1 |
| CSW1 | G1/1/2 | 10.0.0.49/30 | 10.0.0.48/30 | DSW-A2 G1/1/1 |
| CSW1 | G1/1/3 | 10.0.0.53/30 | 10.0.0.52/30 | DSW-B1 G1/1/1 |
| CSW1 | G1/1/4 | 10.0.0.57/30 | 10.0.0.56/30 | DSW-B2 G1/1/1 |
| CSW1 | Loopback0 | 10.0.0.77/32 | — | OSPF RID |
| CSW2 | G1/0/1 | 10.0.0.38/30 | 10.0.0.36/30 | R1 G0/1 |
| CSW2 | Po1 | 10.0.0.42/30 | 10.0.0.40/30 | CSW1 Po1 |
| CSW2 | G1/1/1 | 10.0.0.61/30 | 10.0.0.60/30 | DSW-A1 G1/1/2 |
| CSW2 | G1/1/2 | 10.0.0.65/30 | 10.0.0.64/30 | DSW-A2 G1/1/2 |
| CSW2 | G1/1/3 | 10.0.0.69/30 | 10.0.0.68/30 | DSW-B1 G1/1/2 |
| CSW2 | G1/1/4 | 10.0.0.73/30 | 10.0.0.72/30 | DSW-B2 G1/1/2 |
| CSW2 | Loopback0 | 10.0.0.78/32 | — | OSPF RID |
| DSW-A1 | G1/1/1 | 10.0.0.46/30 | 10.0.0.44/30 | CSW1 G1/1/1 |
| DSW-A1 | G1/1/2 | 10.0.0.62/30 | 10.0.0.60/30 | CSW2 G1/1/1 |
| DSW-A1 | Loopback0 | 10.0.0.79/32 | — | OSPF RID |
| DSW-A2 | G1/1/1 | 10.0.0.50/30 | 10.0.0.48/30 | CSW1 G1/1/2 |
| DSW-A2 | G1/1/2 | 10.0.0.66/30 | 10.0.0.64/30 | CSW2 G1/1/2 |
| DSW-A2 | Loopback0 | 10.0.0.80/32 | — | OSPF RID |
| DSW-B1 | G1/1/1 | 10.0.0.54/30 | 10.0.0.52/30 | CSW1 G1/1/3 |
| DSW-B1 | G1/1/2 | 10.0.0.70/30 | 10.0.0.68/30 | CSW2 G1/1/3 |
| DSW-B1 | Loopback0 | 10.0.0.81/32 | — | OSPF RID |
| DSW-B2 | G1/1/1 | 10.0.0.58/30 | 10.0.0.56/30 | CSW1 G1/1/4 |
| DSW-B2 | G1/1/2 | 10.0.0.74/30 | 10.0.0.72/30 | CSW2 G1/1/4 |
| DSW-B2 | Loopback0 | 10.0.0.82/32 | — | OSPF RID |

### Access Layer — Management IPs (VLAN 99)

| Device | Interface VLAN 99 | Default Gateway |
|---|---|---|
| ASW-A1 | 10.0.0.4/28 | 10.0.0.1 |
| ASW-A2 | 10.0.0.5/28 | 10.0.0.1 |
| ASW-A3 | 10.0.0.6/28 | 10.0.0.1 |
| ASW-B1 | 10.0.0.20/28 | 10.0.0.17 |
| ASW-B2 | 10.0.0.21/28 | 10.0.0.17 |
| ASW-B3 | 10.0.0.22/28 | 10.0.0.17 |

### HSRP Virtual IPs

| Office | VLAN | Subnet | VIP | Active (Priority 110) | Standby (Priority 100) |
|---|---|---|---|---|---|
| A | 99 – Mgmt | 10.0.0.0/28 | 10.0.0.1 | DSW-A1 (10.0.0.2) | DSW-A2 (10.0.0.3) |
| A | 10 – PCs | 10.1.0.0/24 | 10.1.0.1 | DSW-A1 (10.1.0.2) | DSW-A2 (10.1.0.3) |
| A | 20 – Phones | 10.2.0.0/24 | 10.2.0.1 | DSW-A2 (10.2.0.3) | DSW-A1 (10.2.0.2) |
| A | 40 – Wi-Fi | 10.6.0.0/24 | 10.6.0.1 | DSW-A2 (10.6.0.3) | DSW-A1 (10.6.0.2) |
| B | 99 – Mgmt | 10.0.0.16/28 | 10.0.0.17 | DSW-B1 (10.0.0.18) | DSW-B2 (10.0.0.19) |
| B | 10 – PCs | 10.3.0.0/24 | 10.3.0.1 | DSW-B1 (10.3.0.2) | DSW-B2 (10.3.0.3) |
| B | 20 – Phones | 10.4.0.0/24 | 10.4.0.1 | DSW-B2 (10.4.0.3) | DSW-B1 (10.4.0.2) |
| B | 30 – Servers | 10.5.0.0/24 | 10.5.0.1 | DSW-B2 (10.5.0.3) | DSW-B1 (10.5.0.2) |

---

## VLAN Table

| VLAN ID | Name | Office | Subnet |
|---|---|---|---|
| 10 | PCs | A & B | 10.1.0.0/24 (A), 10.3.0.0/24 (B) |
| 20 | Phones | A & B | 10.2.0.0/24 (A), 10.4.0.0/24 (B) |
| 30 | Servers | B | 10.5.0.0/24 |
| 40 | Wi-Fi | A | 10.6.0.0/24 |
| 99 | Management | A & B | 10.0.0.0/28 (A), 10.0.0.16/28 (B) |
| 1000 | Native (unused) | All | — |

---

## Lab Structure — Part by Part

### Part 1 — Initial Setup
- Hostnames, enable secret (`jeremysitlab`) using **Type 9 scrypt hashing** (most secure; Type 5 MD5 only as fallback)
- Local user `cisco` with secret `ccna` (Type 9/5)
- Console line: local login required, 30-minute inactivity timeout, synchronous logging enabled

### Part 2 — VLANs, Trunking, and EtherChannel
- VTP v2: one Distribution switch per office configured as server; Access switches as clients
- 802.1Q trunks with native VLAN 1000 (unused — security hardening against VLAN hopping)
- DTP explicitly disabled on all trunk ports (`switchport nonegotiate`)
- Layer-2 EtherChannel: PAgP desirable (Office A), LACP active (Office B)
- Layer-3 EtherChannel: PAgP desirable between CSW1–CSW2 with routed PortChannel IPs

### Part 3 — IP Addressing
- All /30 point-to-point links between core and distribution devices
- Loopback0 /32 addresses used as stable OSPF Router IDs on every L3 device
- Access switches: management via VLAN 99 SVI only

### Part 4 — Rapid PVST+
- Rapid PVST+ configured on all Access and Distribution switches
- Root Bridge priority set to **0** (lowest possible) on HSRP Active router per VLAN
- Standby router set to **4096** (one increment above lowest)
- PortFast + BPDU Guard enabled on all end-host-facing ports (including WLC1 uplink)

### Part 5 — Routing
- OSPF process 1, Area 0, all L3 devices
- Router IDs manually set to match Loopback0 IP on each device
- Point-to-point network type on all physical L3 links (eliminates unnecessary DR/BDR election)
- Loopback and SVI interfaces (except Mgmt VLAN) configured as passive
- Dual default static routes on R1: primary via G0/0/0 (AD 1), floating via G0/1/0 (AD 2)
- R1 configured as ASBR with `default-information originate` to propagate default route into OSPF

### Part 6 — Network Services
- DHCP: 7 pools on R1; first 10 addresses excluded per pool; relay via `ip helper-address 10.0.0.76` on Distribution SVIs
- DNS: SRV1 (10.5.0.4) hosts A-records and CNAME for jeremysitlab.com
- NTP: R1 as stratum 5 server, syncs from 216.239.35.0; all switches authenticate to R1 (key 1, password `ccna`)
- SNMP: read-only community string `SNMPSTRING` (no SET permitted)
- Syslog: all severity levels sent to SRV1; local buffer 8192 bytes
- FTP: downloaded new IOS `c2900-universalk9-mz.SPA.155-3.M4a.bin` to R1 flash; rebooted with new image; deleted old image
- SSH: RSA 4096-bit keys, SSHv2 only, VTY restricted via Standard ACL 1 (Office A PCs only), local login required, synchronous logging
- Static NAT: SRV1 ↔ 203.0.113.113 (public IP)
- Dynamic PAT: ACL 2 matching 5 internal subnets → POOL1 (203.0.113.200–203.0.113.207/29)
- CDP: disabled globally; LLDP enabled globally; LLDP Tx disabled on access ports (F0/1)

### Part 7 — Security
- Extended ACL `OfficeA_to_OfficeB`: permits ICMP A-PCs → B-PCs; denies all other A-PCs → B-PCs traffic; permits everything else. Applied closest to source (DSW-A1/A2 VLAN 10 SVI — inbound)
- Port Security on F0/1 of all Access switches: sticky MAC learning, violation mode `restrict` (drops invalid traffic, sends notification, does not shut port), minimum MAC count per port
- DHCP Snooping: enabled per active VLAN; uplinks to Distribution trusted; Option 82 disabled; rate limit 15 pps on untrusted ports, 100 pps on ASW-A1 → WLC1
- DAI: enabled per active VLAN; uplinks to Distribution trusted; all optional validation checks enabled (src-mac, dst-mac, ip)

### Part 8 — IPv6
- IPv6 routing enabled on R1, CSW1, CSW2
- EUI-64 addressing on R1 G0/0, R1 G0/1, CSW1 G1/0/1, CSW2 G1/0/1
- IPv6 enabled on PortChannel interfaces (link-local only, no `ipv6 address` command)
- Dual IPv6 default static routes: recursive (next-hop `2001:db8:a::1`) and fully-specified floating (via G0/1/0, AD +1)

### Part 9 — Wireless
- WLC1 accessed via HTTPS GUI (10.0.0.7) from Office A PC
- Dynamic interface created: name `Wi-Fi`, VLAN 40, IP 10.6.0.4/24, gateway 10.6.0.1, DHCP server R1 Loopback0
- WLAN configured: SSID `Wi-Fi`, ID 1, WPA2 + AES, PSK `cisco123`
- Both LWAPs verified as associated with WLC1

---

## Key Design Decisions

### 1. HSRP–STP Alignment
DSW-A1 is the HSRP Active router for VLANs 10 and 99, and simultaneously the STP Root Bridge for those same VLANs (priority 0). DSW-A2 is HSRP Active and STP Root for VLANs 20 and 40. This alignment is deliberate — if they were misaligned, Layer-2 traffic would take a different physical path than Layer-3 routed traffic, creating suboptimal traffic flows and wasting uplink bandwidth. The STP topology must mirror the HSRP topology, not contradict it.

### 2. Loopback0 as DHCP Relay Target
The DHCP relay (`ip helper-address`) on all Distribution SVIs points to R1's **Loopback0** (10.0.0.76), not a physical interface. A physical interface can go down if the attached link fails. Loopback0 is always up as long as the device is running, making it the correct target for any critical service reference (DHCP relay, NTP server, OSPF RID). This is standard enterprise practice.

### 3. Floating Static Route for ISP Failover
R1 has two default static routes: one via G0/0/0 (AD 1 — primary) and one via G0/1/0 (AD 2 — floating). The floating route only enters the routing table if the primary route disappears. When combined with `default-information originate`, R1 re-advertises whichever default route is currently active into the OSPF domain, giving all downstream devices automatic failover without any configuration change on their part.

### 4. Point-to-Point OSPF Network Type on Physical Links
All physical L3 links between OSPF neighbors were configured with `ip ospf network point-to-point`. On Ethernet segments with only two routers, the default broadcast network type triggers a DR/BDR election — a completely unnecessary process that adds convergence delay and complexity. Point-to-point eliminates the election, forms adjacencies directly, and is the correct design for /30 links. Note: this was not applied to the CSW1–CSW2 Layer-3 PortChannel due to Packet Tracer limitations.

### 5. DHCP Snooping as Prerequisite for DAI
DHCP Snooping must be configured before DAI because DAI relies on the DHCP Snooping binding table to validate ARP packets. The binding table maps IP addresses to MAC addresses, switch ports, and VLANs based on observed DHCP exchanges. Without a populated binding table, DAI has no reference data and will drop legitimate ARP traffic. The dependency chain is: DHCP Snooping → binding table → DAI validation.

### 6. Restrict vs. Shutdown for Port Security Violation Mode
`violation restrict` was chosen over `shutdown` on all access ports. In an enterprise environment, a single rogue device (or a user plugging in a personal switch) should not cause a full port shutdown requiring IT intervention to bring it back up. `restrict` drops the violating frames and generates a syslog/SNMP notification — the port remains operational for legitimate MAC addresses. `shutdown` is appropriate for highly sensitive environments; `restrict` is appropriate for general office use.

### 7. Native VLAN 1000 (Unused)
All trunks use VLAN 1000 as the native VLAN — a VLAN that does not exist and carries no traffic. This is a Layer-2 security hardening measure against VLAN hopping attacks, which exploit the default native VLAN 1. By assigning a non-existent VLAN as native, any untagged frames that arrive on a trunk have nowhere to go.

---

## Verification Commands

```bash
# EtherChannel
show etherchannel summary
show interfaces port-channel 1

# HSRP
show standby brief
show standby vlan 10

# OSPF
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf

# Routing
show ip route
show ip route static

# NAT
show ip nat translations
show ip nat statistics

# DHCP
show ip dhcp pool
show ip dhcp binding
show ip dhcp snooping binding

# STP
show spanning-tree vlan 10
show spanning-tree summary

# Security
show port-security interface f0/1
show port-security address
show ip dhcp snooping
show ip arp inspection vlan 10
show ip arp inspection statistics

# NTP
show ntp status
show ntp associations

# SSH / Access
show ip ssh
show access-lists

# IPv6
show ipv6 interface brief
show ipv6 route static

# LLDP
show lldp neighbors
show cdp neighbors    # should show nothing (CDP disabled)
```

---

## Challenges & Lessons Learned

**1. Point-to-Point Not Supported on Layer-3 PortChannel in Packet Tracer**
The CSW1–CSW2 Layer-3 EtherChannel (Po1) could not be set to `ip ospf network point-to-point` in Packet Tracer. This is a simulator limitation — in a real Cisco environment, this would be valid and preferred. The workaround was leaving the interface at the default broadcast type, which triggers DR/BDR election even on a /30 link. In production, point-to-point would be the correct configuration.

**2. NAT Failover Requires Manual Intervention in Packet Tracer**
In a real Cisco router, `default-information originate always` allows OSPF to always advertise a default route regardless of whether one exists in the routing table, which supports clean ISP failover with NAT. Packet Tracer does not support the `always` keyword. The workaround was manually removing and re-adding `default-information originate` after toggling the primary interface — a simulation artifact, not a real-world procedure.

**3. DHCP Relay Troubleshooting — Pool Network Mismatch**
During initial testing, DHCP clients were not receiving addresses despite the relay being configured. Root cause: the DHCP pool `network` statement must exactly match the subnet of the incoming DHCP request as seen by R1 after relaying. The `giaddr` field in the relayed packet tells R1 which pool to assign from — if the pool's network statement doesn't cover that address, the request is silently dropped. Ensuring the pool subnets matched the SVI subnets on the Distribution switches resolved the issue.

**4. STP Priority Values Are Multiples of 4096**
Cisco's STP implementation stores priority in a 4-bit field, meaning valid priority values are multiples of 4096 (0, 4096, 8192, ..., 61440). The default is 32768. Setting the Root Bridge to priority 0 gives the absolute lowest value. The Standby router was set to 4096 (one increment above). Attempting to set non-multiple values causes Packet Tracer to reject the command or round down — something to be aware of in both lab and exam scenarios.

**5. EUI-64 Address Calculation**
EUI-64 derives a 64-bit interface ID from the interface's 48-bit MAC address by: splitting the MAC in half, inserting `FF:FE` in the middle, and flipping the 7th bit (U/L bit) of the first byte. The resulting address must be verified against the actual MAC addresses in the topology — a common mistake is applying the wrong MAC or forgetting the bit flip. Loopback interfaces do not have MAC addresses and cannot use EUI-64.

---

## How to Open This Lab

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (version 8.2+ recommended)
2. Clone this repository:
   ```bash
   git clone https://github.com/Gbikramjirel/ccna-mega-lab.git
   cd ccna-mega-lab
   ```
3. Open `packet-tracer/mega-lab-final.pkt` in Packet Tracer
4. Device running configs are available in the `/configs` directory for reference without needing Packet Tracer

---

## Author

**G. Bikram Jirel**
IT Support Technician | CCNA Candidate (Target: July 2026)
M.S. Computer Information Technology — Elmhurst University

- GitHub: [github.com/Gbikramjirel](https://github.com/Gbikramjirel)
- LinkedIn: [linkedin.com/in/g-bikram-jirel](https://linkedin.com/in/g-bikram-jirel)
- Email: bikramjirel1997@gmail.com

---

*Built as part of the Jeremy's IT Lab CCNA 200-301 course — Mega Lab *
