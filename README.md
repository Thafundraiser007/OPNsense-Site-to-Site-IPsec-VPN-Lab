# OPNsense Site-to-Site IPsec VPN Lab

![Completed EVE-NG topology](images/topology/01-final-topology.png)

An EVE-NG network security lab demonstrating a **site-to-site IKEv2 IPsec VPN between two OPNsense firewalls**, connecting a POM LAN and an LAE LAN through Cisco routers.

The lab builds the network in stages: routed site connectivity, a dedicated IPsec WAN, firewall policy for IKE/NAT-T/ESP, mirrored OPNsense IPsec connections, protected LAN selectors, and end-to-end verification between hosts at both sites.

The final result was successful encrypted communication from **VPC5 (`192.168.10.10`)** at POM to **VPC6 (`192.168.20.10`)** at LAE, with the IKE and Child SAs installed on OPNsense.

## Lab Environment

| Component | Role |
|---|---|
| EVE-NG | Network emulation platform |
| OPNsense POM | POM firewall and IPsec peer |
| OPNsense LAE | LAE firewall and IPsec peer |
| Cisco 7206VXR3 | POM LAN router |
| Cisco 7206VXR4 | LAE LAN router |
| VPC5 | POM test endpoint |
| VPC6 | LAE test endpoint |
| IPsec | IKEv2 site-to-site VPN |
| IKE/ESP proposal | AES-256 / SHA-256 / DH14 |
| Authentication | Pre-Shared Key (redacted in repository) |

## Addressing Plan

| Device / Interface | Address | Purpose |
|---|---:|---|
| VPC5 | `192.168.10.10/24` | POM endpoint |
| R3 Ethernet1/0 | `192.168.10.1/24` | POM LAN gateway |
| R3 FastEthernet0/0 | `172.16.10.2/30` | POM transit toward OPNsense |
| OPNsense POM `POM_TRANSIT` / `vtnet1` | `172.16.10.1/30` | Transit toward R3 |
| OPNsense POM WAN / `vtnet2` | `10.0.0.1/30` | IPsec peer address |
| OPNsense POM management / `vtnet0` | `192.168.138.200/24` | Web management |
| OPNsense LAE WAN / `vtnet2` | `10.0.0.2/30` | IPsec peer address |
| OPNsense LAE `LAE_TRANSIT` / `vtnet1` | `172.16.20.1/30` | Transit toward R4 |
| OPNsense LAE management / `vtnet0` | `192.168.138.201/24` | Web management |
| R4 FastEthernet0/0 | `172.16.20.2/30` | LAE transit toward OPNsense |
| R4 Ethernet1/0 | `192.168.20.1/24` | LAE LAN gateway |
| VPC6 | `192.168.20.10/24` | LAE endpoint |

## Architecture

```mermaid
flowchart LR
    V5[VPC5\n192.168.10.10/24] --> R3[R3\n192.168.10.1\n172.16.10.2]
    R3 --> POM[OPNsense POM\nTransit 172.16.10.1\nWAN 10.0.0.1]
    POM == IKEv2 / IPsec ==> LAE[OPNsense LAE\nWAN 10.0.0.2\nTransit 172.16.20.1]
    LAE --> R4[R4\n172.16.20.2\n192.168.20.1]
    R4 --> V6[VPC6\n192.168.20.10/24]
```

The OPNsense `vtnet0` interfaces are attached to a separate management network and are not part of the protected site-to-site traffic path.

## Part 1 — Underlay Network and Routing

The first stage builds working routed connectivity before any encryption is introduced.

### Workflow

1. Build the POM and LAE LANs with a VPC, Cisco router, and OPNsense firewall at each site.
2. Assign the POM transit network `172.16.10.0/30` between R3 and OPNsense POM.
3. Assign the LAE transit network `172.16.20.0/30` between R4 and OPNsense LAE.
4. Create a dedicated EVE-NG network named `IPSEC-WAN` between the OPNsense `vtnet2` interfaces.
5. Configure the IPsec peer addresses as `10.0.0.1/30` and `10.0.0.2/30`.
6. Permit temporary ICMP between the WAN peers and verify bidirectional reachability.
7. Configure R3 and R4 default routes toward their local OPNsense transit IPs.
8. Configure VPC5 and VPC6 with their local router as the default gateway.
9. Add the required OPNsense routes toward each local LAN behind its Cisco router.

**Full screenshot walkthrough:** [Underlay network and routing](docs/01-UNDERLAY-AND-ROUTING.md)

### Key result

![LAE to POM WAN ping](images/underlay-routing/06-lae-to-pom-wan-ping.png)

## Part 2 — IKEv2 / IPsec Configuration

The second stage creates matching policy-based IPsec connections on both OPNsense firewalls.

### WAN firewall requirements

Each WAN permits the remote peer for:

- UDP `500` — IKE / ISAKMP
- UDP `4500` — IPsec NAT-T
- ESP — encrypted IPsec payload

### POM connection

```text
Connection: POM-to-LAE
IKE: IKEv2
Local peer: 10.0.0.1
Remote peer: 10.0.0.2
Proposal: aes256-sha256-modp2048 (DH14)
Local protected network: 192.168.10.0/24
Remote protected network: 192.168.20.0/24
Child ReqID: 1000
Start action: start
DPD action: clear
```

### LAE connection

The LAE configuration mirrors POM with the local/remote values reversed:

```text
Connection: LAE-to-POM
Local peer: 10.0.0.2
Remote peer: 10.0.0.1
Local protected network: 192.168.20.0/24
Remote protected network: 192.168.10.0/24
```

The pre-shared key is intentionally redacted from all public configuration files.

**Full screenshot walkthrough:** [IKEv2 / IPsec configuration](docs/02-IPSEC-IKEV2-CONFIGURATION.md)

### Key result

![IPsec status established](images/verification/01-ipsec-status-established.png)

## Part 3 — Firewall Policy and End-to-End Verification

After the IKE and Child SAs were installed, firewall rules were added for decrypted IPsec traffic and for traffic entering from each site transit network.

### Protected traffic policy

```text
POM IPsec rule:
192.168.20.0/24 -> 192.168.10.0/24

LAE IPsec rule:
192.168.10.0/24 -> 192.168.20.0/24

POM_TRANSIT:
192.168.10.0/24 -> 192.168.20.0/24

LAE_TRANSIT:
192.168.20.0/24 -> 192.168.10.0/24
```

The final test from VPC5 successfully reached VPC6 across the site-to-site tunnel.

**Full screenshot walkthrough:** [Firewall policy and verification](docs/03-FIREWALL-AND-VERIFICATION.md)

### Final result

![Successful POM to LAE ping](images/verification/06-end-to-end-vpc-ping.png)

## Useful Commands

Cisco router interface verification:

```cisco
show ip interface brief
show ip route
show running-config
```

VPCS addressing:

```text
# POM
ip 192.168.10.10/24 192.168.10.1

# LAE
ip 192.168.20.10/24 192.168.20.1
```

OPNsense route verification:

```sh
netstat -rn -f inet
```

Runtime routes used during the completed lab:

```sh
# POM OPNsense
route add -net 192.168.10.0/24 172.16.10.2

# LAE OPNsense
route add -net 192.168.20.0/24 172.16.20.2
```

## What This Lab Demonstrates

- Multi-site network design in EVE-NG
- OPNsense interface assignment and firewall policy
- Cisco routed LAN/transit configuration
- Static and default routing between routers and firewalls
- Dedicated IPsec WAN design
- IKEv2 site-to-site VPN configuration
- Pre-shared-key peer authentication
- AES-256 / SHA-256 / DH14 proposals
- Child SA traffic selectors
- UDP 500, UDP 4500 and ESP firewall requirements
- IPsec/decrypted traffic filtering
- Troubleshooting with ping, interface status and routing tables
- Mirrored VPN configuration between two sites
- End-to-end verification between separate protected LANs
- Sanitized configuration documentation for a public portfolio

## Design and Troubleshooting Notes

- The VPN underlay was validated first with direct `10.0.0.1 <-> 10.0.0.2` ICMP testing before IPsec configuration.
- R4 initially had unconfigured/shutdown interfaces; fixing `FastEthernet0/0` and `Ethernet1/0` restored LAE transit/LAN connectivity.
- OPNsense firewall rules were required not only for IKE/NAT-T/ESP on the WAN, but also for decrypted IPsec traffic and traffic entering the site transit interfaces.
- The LAE firewall retained a broad `LAE_TRANSIT net -> any` troubleshooting rule alongside the final tighter site-to-site rule. In a production-style cleanup, the broader temporary rule should be removed after validation.
- The OPNsense routes toward the local LANs were added from the shell during the lab. These runtime routes are not persistent in the exported OPNsense backups and must be recreated persistently if the appliances are rebooted.
- Raw OPNsense XML backups are not included because they can contain password hashes, certificates and VPN secrets.

## Repository Structure

```text
OPNsense-Site-to-Site-IPsec-VPN-Lab/
├── README.md
├── .gitignore
├── configs/
│   ├── README.md
│   ├── routers/
│   │   ├── R3-POM-running-config.txt
│   │   └── R4-LAE-final-config-documentation.txt
│   └── firewalls/
│       ├── OPNsense-POM-sanitized-config.txt
│       └── OPNsense-LAE-sanitized-config.txt
├── docs/
│   ├── 01-UNDERLAY-AND-ROUTING.md
│   ├── 02-IPSEC-IKEV2-CONFIGURATION.md
│   ├── 03-FIREWALL-AND-VERIFICATION.md
│   └── SCREENSHOT-INDEX.md
└── images/
    ├── topology/
    ├── underlay-routing/
    ├── pom-ipsec/
    ├── lae-ipsec/
    └── verification/
```

## Outcome

The completed lab established an IKEv2 site-to-site IPsec tunnel between the POM and LAE OPNsense firewalls and successfully carried traffic between two independent LANs:

```text
192.168.10.0/24
      |
     POM
      |
10.0.0.1 === IKEv2 / IPsec === 10.0.0.2
                                      |
                                     LAE
                                      |
                               192.168.20.0/24
```

A successful ping from `192.168.10.10` to `192.168.20.10` confirmed end-to-end routing, firewall policy, IPsec negotiation and encrypted site-to-site connectivity.







Production Considerations, this lab demonstrates a fully functional site-to-site IPsec VPN in an EVE-NG environment. In a real-world deployment, each firewall would connect to managed Layer 2 switches to provide LAN connectivity, with VLAN segmentation and support for multiple endpoints. Additional considerations would include centralized monitoring and logging, high availability, secure key management, and least-privilege firewall policies. While this repository focuses on validating IPSec connectivity in a lab, the same design can be expanded for enterprise branch-to-branch networking.