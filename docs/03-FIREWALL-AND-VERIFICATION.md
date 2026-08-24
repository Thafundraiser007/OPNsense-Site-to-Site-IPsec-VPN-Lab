# Firewall Policy and Verification Walkthrough

The VPN negotiation alone is not enough; OPNsense also needs policy permitting the protected traffic after decryption and as it enters from the site transit interfaces.

## 1. Confirm IKE and Child SAs

The IPsec Status Overview showed the `LAE-to-POM` IKEv2 connection and installed Phase 2 / Child SAs.

![IPsec status established](../images/verification/01-ipsec-status-established.png)

This confirmed that the peer addresses, authentication IDs, PSK, IKE proposal and Child traffic selectors matched.

## 2. Allow decrypted IPsec traffic

LAE permits traffic arriving through IPsec from the POM protected LAN:

```text
Source:      192.168.10.0/24
Destination: 192.168.20.0/24
Action:      Pass
```

![LAE IPsec policy](../images/verification/02-lae-ipsec-policy-rule.png)

POM mirrors the rule:

```text
Source:      192.168.20.0/24
Destination: 192.168.10.0/24
Action:      Pass
```

![POM IPsec policy](../images/verification/03-pom-ipsec-policy-rule.png)

## 3. Allow traffic entering each site transit interface

POM transit rule:

```text
192.168.10.0/24 -> 192.168.20.0/24
```

![POM transit rule](../images/verification/04-pom-transit-rule.png)

LAE transit rule:

```text
192.168.20.0/24 -> 192.168.10.0/24
```

![LAE transit rule](../images/verification/05-lae-transit-rule.png)

The LAE screenshot also shows a broader `LAE_TRANSIT net -> any` rule that was used during troubleshooting. The tighter site-to-site rule is the preferred documented policy; the broad temporary rule should be removed in a cleanup pass.

## 4. End-to-end test

The final validation originated from VPC5 at POM:

```text
VPC5> ping 192.168.20.10
```

VPC6 replied successfully across the tunnel.

![End-to-end VPC ping](../images/verification/06-end-to-end-vpc-ping.png)

Traffic path:

```text
VPC5 192.168.10.10
        |
R3 192.168.10.1 / 172.16.10.2
        |
OPNsense POM 172.16.10.1 / 10.0.0.1
        |
      IPsec
        |
OPNsense LAE 10.0.0.2 / 172.16.20.1
        |
R4 172.16.20.2 / 192.168.20.1
        |
VPC6 192.168.20.10
```

## Result

The successful ping verified all of the following together:

- local LAN addressing
- router forwarding
- transit routing
- OPNsense firewall policy
- IKEv2 peer negotiation
- PSK authentication
- Child SA selectors
- encrypted IPsec transport
- decrypted return-path forwarding
