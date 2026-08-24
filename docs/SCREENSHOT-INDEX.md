# Screenshot Index

Only curated screenshots are included. Screens that exposed the pre-shared key or showed superseded/duplicate rules were intentionally excluded from the public repository.

## Topology

| File | Description |
|---|---|
| `images/topology/01-final-topology.png` | Final EVE-NG POM–LAE topology with the dedicated IPSEC-WAN network. |

## Underlay and Routing

| File | Description |
|---|---|
| `images/underlay-routing/01-initial-topology.png` | Initial two-site topology. |
| `images/underlay-routing/02-r3-routing-config.png` | R3 interface/default-route configuration. |
| `images/underlay-routing/03-r3-interface-status.png` | R3 interface status verification. |
| `images/underlay-routing/04-opnsense-interface-assignments.png` | OPNsense interface assignment view. |
| `images/underlay-routing/05-ipsec-wan-added.png` | Dedicated EVE-NG IPSEC-WAN network in the topology. |
| `images/underlay-routing/06-lae-to-pom-wan-ping.png` | Successful LAE-to-POM underlay ping to 10.0.0.1. |
| `images/underlay-routing/07-pom-to-lae-wan-ping.png` | Successful POM-to-LAE underlay ping to 10.0.0.2. |
| `images/underlay-routing/08-pom-to-r3-transit-ping.png` | POM OPNsense reaching R3 transit IP 172.16.10.2. |
| `images/underlay-routing/09-pom-r3-gateway.png` | POM gateway object for R3. |
| `images/underlay-routing/10-r4-transit-troubleshooting.png` | R4 transit configuration/troubleshooting. |
| `images/underlay-routing/11-r4-final-interface-status.png` | Final R4 interface status. |
| `images/underlay-routing/12-vpc6-ip-config.png` | VPC6 IP and default gateway. |
| `images/underlay-routing/13-vpc6-gateway-ping.png` | Successful VPC6-to-R4 gateway ping. |

## POM IPsec

| File | Description |
|---|---|
| `images/pom-ipsec/01-pom-connection.png` | POM IKEv2 connection parameters. |
| `images/pom-ipsec/02-pom-local-auth.png` | POM local PSK authentication ID. |
| `images/pom-ipsec/03-pom-remote-auth.png` | POM remote PSK authentication ID. |
| `images/pom-ipsec/04-pom-child-sa.png` | POM Child SA/traffic selectors. |
| `images/pom-ipsec/05-pom-connection-summary.png` | POM connection/authentication/Child summary. |

## LAE IPsec

| File | Description |
|---|---|
| `images/lae-ipsec/01-lae-wan-rules.png` | Final LAE WAN rules for ICMP, IKE, NAT-T and ESP. |
| `images/lae-ipsec/02-lae-connection.png` | LAE mirrored IKEv2 connection. |
| `images/lae-ipsec/03-lae-local-auth.png` | LAE local PSK authentication ID. |
| `images/lae-ipsec/04-lae-remote-auth.png` | LAE remote PSK authentication ID. |
| `images/lae-ipsec/05-lae-child-sa.png` | LAE Child SA/traffic selectors. |
| `images/lae-ipsec/06-lae-connection-summary.png` | LAE connection/authentication/Child summary. |

## Verification

| File | Description |
|---|---|
| `images/verification/01-ipsec-status-established.png` | IKEv2 Phase 1 and installed Child SAs. |
| `images/verification/02-lae-ipsec-policy-rule.png` | LAE decrypted IPsec traffic rule. |
| `images/verification/03-pom-ipsec-policy-rule.png` | POM decrypted IPsec traffic rule. |
| `images/verification/04-pom-transit-rule.png` | POM transit site-to-site firewall rule. |
| `images/verification/05-lae-transit-rule.png` | LAE transit firewall rules. |
| `images/verification/06-end-to-end-vpc-ping.png` | Successful VPC5-to-VPC6 end-to-end ping. |
