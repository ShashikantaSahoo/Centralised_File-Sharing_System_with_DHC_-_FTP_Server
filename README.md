# CN_Project3 – Campus Network (Cisco Packet Tracer)

A Cisco Packet Tracer simulation of a multi-department network. Each department (IT, HR, Finance) has its own router and LAN, connected to each other over serial WAN links. A central server in the IT LAN provides DHCP, HTTP, TFTP, NTP and Syslog.

> **File:** `CN_Project3.pkt` &nbsp;|&nbsp; **Packet Tracer version:** 8.2.2

---

## 1. Topology

```
                          R-HR  (192.168.20.1/24)
                         Gi0/0/0 ── HR-Switch ── PC1, PC2
                            │ Se0/1/0
                            │ 10.1.1.2/30
                            │
                            │ 10.1.1.1/30
   IT-Server ──┐         Se0/1/0
   PC0 ────────┼─ IT-Switch ── Gi0/0/0 ── R-IT (192.168.10.1/24)
 (192.168.10.0/24)          Se0/1/1
                            │ 10.2.2.1/30
                            │
                            │ 10.2.2.2/30
                            │ Se0/1/0
                         R-Finance (192.168.30.1/24)
                         Gi0/0/0 ── FI-Switch ── PC3, PC4
```

R-IT acts as the hub; R-HR and R-Finance are spokes. HR ↔ Finance traffic is routed through R-IT.

## 2. Devices

| Device | Model | Role |
|---|---|---|
| R-IT | ISR4321 | Hub router, gateway for IT LAN |
| R-HR | ISR4321 | Gateway for HR LAN |
| R-Finance | ISR4321 | Gateway for Finance LAN |
| IT-Switch | Catalyst 2960-24TT | Access switch (IT) |
| HR-Switch | Catalyst 2960-24TT | Access switch (HR) |
| FI-Switch | Catalyst 2960-24TT | Access switch (Finance) |
| IT-Server | Server-PT | DHCP / HTTP / TFTP / NTP / Syslog |
| PC0 | PC-PT | IT client |
| PC1, PC2 | PC-PT | HR clients |
| PC3, PC4 | PC-PT | Finance clients |

## 3. IP Addressing

### LANs

| Department | Network | Gateway | Notes |
|---|---|---|---|
| IT | 192.168.10.0/24 | 192.168.10.1 (R-IT Gi0/0/0) | IT-Server is statically `192.168.10.10` |
| HR | 192.168.20.0/24 | 192.168.20.1 (R-HR Gi0/0/0) | `ip helper-address 192.168.10.10` |
| Finance | 192.168.30.0/24 | 192.168.30.1 (R-Finance Gi0/0/0) | `ip helper-address 192.168.10.10` |

### Point-to-point WAN links

| Link | Subnet | R-IT side | Remote side |
|---|---|---|---|
| R-IT ↔ R-HR | 10.1.1.0/30 | 10.1.1.1 (Se0/1/0, DCE, clock rate 64000) | 10.1.1.2 (R-HR Se0/1/0) |
| R-IT ↔ R-Finance | 10.2.2.0/30 | 10.2.2.1 (Se0/1/1, DCE, clock rate 64000) | 10.2.2.2 (R-Finance Se0/1/0) |

## 4. Services (IT-Server, 192.168.10.10)

| Service | Status | Details |
|---|---|---|
| DHCP | Enabled | Three pools (below) |
| HTTP | Enabled | |
| TFTP | Enabled | |
| NTP | Enabled | |
| Syslog | Enabled | |
| DNS | **Disabled** | Service is off, no records defined |
| HTTPS | Disabled | |

### DHCP pools

| Pool | Network | Gateway | Range | DNS handed out |
|---|---|---|---|---|
| serverPool | 192.168.10.0/24 | 192.168.10.1 | .50 – .99 | 8.8.8.8 |
| HR_POOL | 192.168.20.0/24 | 192.168.20.1 | .50 – .99 | 8.8.8.8 |
| FINANCE_POOL | 192.168.30.0/24 | 192.168.30.1 | .50 – .99 | 8.8.8.8 |

HR and Finance clients reach the DHCP server through DHCP relay (`ip helper-address`) configured on their gateways.

## 5. Routing

Static routing only.

| Router | Routes |
|---|---|
| R-IT | `192.168.20.0/24 → 10.1.1.2`, `192.168.30.0/24 → 10.2.2.2` |
| R-HR | `0.0.0.0/0 → 10.1.1.1` |
| R-Finance | `0.0.0.0/0 → 10.2.2.1` |

## 6. How to Run

1. Install Cisco Packet Tracer 8.2 or newer.
2. Open `CN_Project3.pkt`.
3. Wait for the links to turn green (serial links can take a few seconds).
4. On each PC: **Desktop → IP Configuration → DHCP**. Each PC should get an address in the `.50–.99` range of its LAN.

## 7. Verification

| Test | Expected result |
|---|---|
| PC in HR/Finance requests DHCP | Receives lease from 192.168.10.10 |
| `ping 192.168.10.10` from any PC | Success |
| PC1 → PC3 (HR → Finance) | Success, via R-IT |
| `show ip route` on R-IT | Two static routes, three connected networks |
| `show ip interface brief` | Gi0/0/0 and the in-use serial ports up/up |
| Browser on a PC → `http://192.168.10.10` | Default Packet Tracer web page |

## 8. Coverage vs. Project Requirements

The project brief asks for a full three-tier campus design. The current `.pkt` is a **smaller, working foundation**: it covers inter-department routing, DHCP with relay, and basic server services. The table is an honest summary of what is and isn't in the file today.

| Requirement | Status | Notes |
|---|---|---|
| Hierarchical three-tier design | Not yet | Currently router-per-department with access switches only; no distribution or core layer |
| VLAN segmentation | Not yet | Switches use default VLAN 1; separation is by router interface/subnet |
| Inter-VLAN routing (L3 switch / router-on-a-stick) | Not yet | Inter-subnet routing is done by the three routers |
| DHCP | Done | Central server with relay |
| DNS | Partial | Server present, service disabled, no records |
| Web (intranet) | Partial | HTTP enabled |
| FTP | Not yet | Service not configured |
| Email | Not yet | Service not configured |
| NTP | Partial | Enabled on server; no device is configured to sync to it |
| OSPF | Not yet | Static routes in use |
| NAT / PAT and edge router | Not yet | No internet edge |
| STP redundancy | Minimal | PVST is the default mode, but there are no redundant switch links, so STP has nothing to block |
| ACLs for Administration / server VLANs | Not yet | No access lists configured |
| Departments from the brief (CSE, ECE, Mech, Civil, Admin, Library) | Not yet | Current departments are IT, HR, Finance |

## 9. Suggested Next Steps

1. **Add core and distribution layers**, with two L3 switches at the core and dual-homed distribution switches.
2. **Create VLANs** (e.g. CSE 10, ECE 20, Mech 30, Civil 40, Admin 50, Library 60, Servers 100) and trunk them; add SVIs on the L3 switches.
3. **Replace static routes with OSPF** (area 0) across core, distribution and the edge router.
4. **Add an edge router** with `ip nat inside/outside`, a PAT overload rule and a default route towards an ISP cloud.
5. **Server farm VLAN:** enable DNS with A records, FTP, Email (SMTP/POP3) and point DHCP option DNS at the internal server instead of 8.8.8.8.
6. **Add redundant switch uplinks** and set a deterministic STP root (`spanning-tree vlan X root primary/secondary`), plus PortFast/BPDU Guard on access ports.
7. **ACLs:** deny user VLANs → Admin VLAN, permit only required ports (DNS, HTTP, FTP, SMTP) to the server VLAN.
8. **Security hygiene:** set `enable secret`, console/VTY passwords and `service password-encryption`; none are configured now.

## 10. Notes

- All router and switch configs are the in-file running configs; none need to be pasted in manually.
- Switch hostnames are all `Switch` inside the config; the labels (IT-Switch, HR-Switch, FI-Switch) exist only in the Packet Tracer workspace. Consider setting `hostname` on each.
