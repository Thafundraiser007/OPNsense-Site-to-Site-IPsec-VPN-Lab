# IKEv2 / IPsec Configuration Walkthrough

This section documents the mirrored OPNsense site-to-site IPsec configuration.

## 1. WAN firewall requirements

Each OPNsense WAN permits the remote peer for:

| Protocol | Port | Purpose |
|---|---:|---|
| UDP | 500 | IKE / ISAKMP negotiation |
| UDP | 4500 | IPsec NAT-T |
| ESP | N/A | Encrypted IPsec payload |

The LAE final WAN rules are shown below.

![LAE WAN IPsec rules](../images/lae-ipsec/01-lae-wan-rules.png)

The POM firewall used the same rules with source `10.0.0.2`; LAE used source `10.0.0.1`.

## 2. Configure the POM connection

POM connection parameters:

```text
Description: POM-to-LAE
IKE version: IKEv2
Proposal: aes256-sha256-modp2048 [DH14]
MOBIKE: disabled
Local address: 10.0.0.1
Remote address: 10.0.0.2
```

![POM IPsec connection](../images/pom-ipsec/01-pom-connection.png)

### Local authentication

```text
Authentication: PSK
ID: 10.0.0.1
```

![POM local authentication](../images/pom-ipsec/02-pom-local-auth.png)

### Remote authentication

```text
Authentication: PSK
ID: 10.0.0.2
```

![POM remote authentication](../images/pom-ipsec/03-pom-remote-auth.png)

### Child SA

```text
Mode: Tunnel
Policies: enabled
Start action: Start
DPD action: Clear
ReqID: 1000
ESP proposal: aes256-sha256-modp2048 [DH14]
Local: 192.168.10.0/24
Remote: 192.168.20.0/24
```

![POM Child SA](../images/pom-ipsec/04-pom-child-sa.png)

![POM connection summary](../images/pom-ipsec/05-pom-connection-summary.png)

## 3. Mirror the configuration on LAE

LAE uses the same cryptographic settings with peer and protected networks reversed:

```text
Description: LAE-to-POM
Local address: 10.0.0.2
Remote address: 10.0.0.1
Local protected network: 192.168.20.0/24
Remote protected network: 192.168.10.0/24
```

![LAE connection](../images/lae-ipsec/02-lae-connection.png)

### LAE local authentication

![LAE local authentication](../images/lae-ipsec/03-lae-local-auth.png)

### LAE remote authentication

![LAE remote authentication](../images/lae-ipsec/04-lae-remote-auth.png)

### LAE Child SA

![LAE Child SA](../images/lae-ipsec/05-lae-child-sa.png)

![LAE connection summary](../images/lae-ipsec/06-lae-connection-summary.png)

## 4. Pre-shared key handling

Both peers use the same PSK, with identifiers mirrored between local and remote peer IDs.

The secret value is intentionally **not** included in this repository. Public documentation retains the PSK type and peer identifiers while replacing the key with `[REDACTED]`.

## IPsec result

After both connections were applied and IPsec was enabled, OPNsense established the IKEv2 SA and installed the Child SAs for `192.168.10.0/24 <-> 192.168.20.0/24`.
