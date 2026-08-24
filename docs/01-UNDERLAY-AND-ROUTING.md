# Underlay Network and Routing Walkthrough

This section documents the routed network that was built before IPsec was configured.

## 1. Build the two-site topology

The lab uses a POM site on the left and an LAE site on the right. Each site has a VPC endpoint, Cisco 7206 router and OPNsense firewall.

![Initial topology](../images/underlay-routing/01-initial-topology.png)

The finished topology also includes a dedicated `IPSEC-WAN` network between the OPNsense WAN interfaces.

![IPsec WAN added](../images/underlay-routing/05-ipsec-wan-added.png)

## 2. Configure POM routing

R3 uses:

```text
Ethernet1/0      192.168.10.1/24
FastEthernet0/0  172.16.10.2/30
Default route    172.16.10.1
```

![R3 routing configuration](../images/underlay-routing/02-r3-routing-config.png)

![R3 interface status](../images/underlay-routing/03-r3-interface-status.png)

## 3. Assign OPNsense interfaces

The firewalls use separate management, transit and IPsec-WAN interfaces.

![OPNsense interface assignments](../images/underlay-routing/04-opnsense-interface-assignments.png)

POM:

```text
vtnet0  192.168.138.200/24  Management
vtnet1  172.16.10.1/30     POM_TRANSIT
vtnet2  10.0.0.1/30        WAN / IPsec peer
```

LAE:

```text
vtnet0  192.168.138.201/24  Management
vtnet1  172.16.20.1/30     LAE_TRANSIT
vtnet2  10.0.0.2/30        WAN / IPsec peer
```

## 4. Verify the IPsec WAN before encryption

A temporary ICMP rule on each WAN was used to prove the two peers could communicate directly.

![LAE to POM WAN ping](../images/underlay-routing/06-lae-to-pom-wan-ping.png)

![POM to LAE WAN ping](../images/underlay-routing/07-pom-to-lae-wan-ping.png)

This validated the underlay `10.0.0.0/30` network before troubleshooting IKE.

## 5. Verify POM transit routing

POM OPNsense successfully reached R3 at `172.16.10.2`.

![POM to R3 transit ping](../images/underlay-routing/08-pom-to-r3-transit-ping.png)

A gateway object for R3 was created at `172.16.10.2`.

![POM R3 gateway](../images/underlay-routing/09-pom-r3-gateway.png)

The route used in the working lab was:

```sh
route add -net 192.168.10.0/24 172.16.10.2
```

## 6. Troubleshoot and configure the LAE router

R4 initially had unassigned/shutdown interfaces, which prevented OPNsense from reaching `172.16.20.2`.

![R4 transit troubleshooting](../images/underlay-routing/10-r4-transit-troubleshooting.png)

The final R4 addressing was:

```text
FastEthernet0/0  172.16.20.2/30
Ethernet1/0      192.168.20.1/24
Default route    172.16.20.1
```

![R4 final interface status](../images/underlay-routing/11-r4-final-interface-status.png)

The LAE OPNsense runtime route was:

```sh
route add -net 192.168.20.0/24 172.16.20.2
```

## 7. Configure VPC6

VPC6 was configured as:

```text
IP:      192.168.20.10/24
Gateway: 192.168.20.1
```

![VPC6 IP configuration](../images/underlay-routing/12-vpc6-ip-config.png)

The local gateway test succeeded.

![VPC6 gateway ping](../images/underlay-routing/13-vpc6-gateway-ping.png)

## Underlay result

At this point both LANs, both transit links and the OPNsense WAN peers were reachable. That provided a clean foundation for the VPN configuration.

> **Persistence note:** The OPNsense `route add` commands above create runtime routes. They are documented because they were part of the successful lab, but they need to be recreated persistently for a reboot-safe deployment.
