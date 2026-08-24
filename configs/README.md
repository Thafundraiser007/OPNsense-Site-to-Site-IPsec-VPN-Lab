# Configuration Files

This directory contains the public-safe configuration material for the lab.

## Routers

- `R3-POM-running-config.txt` — EVE-NG exported Cisco R3 configuration.
- `R4-LAE-final-config-documentation.txt` — final verified R4 routing state documented from the completed lab.

The source archive's EVE-NG export for R4 contained the same addressing as R3 and did not reflect the final LAE configuration that was verified during the lab. Rather than silently presenting the stale export as correct, the final documented state is kept separately here.

## OPNsense

- `OPNsense-POM-sanitized-config.txt`
- `OPNsense-LAE-sanitized-config.txt`

These are human-readable sanitized summaries. Raw OPNsense XML backups are intentionally **not** included because they contain password hashes, certificates, and the IPsec pre-shared key.

## Routing persistence note

The completed lab used these OPNsense runtime routes:

```text
POM: 192.168.10.0/24 -> 172.16.10.2
LAE: 192.168.20.0/24 -> 172.16.20.2
```

They were added from the OPNsense shell during troubleshooting and are not persistent in the exported XML backups. For a reboot-persistent version of the lab, recreate them as persistent static routes using the relevant OPNsense routing mechanism for the installed version.
