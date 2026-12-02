# Configurations

Configurations were captured from the live EVE-NG lab after the final changes.

- `nxos/` — NX-OS SPN, leaf, and border-leaf running-configs
- `iosxe/` — c8000v PE/P running-configs
- `hosts/` — hostname, IPv4 address, default route, and `/etc/hosts` from EP11/EP12/EP21/EP22

## Sanitization

The following were replaced with `<REDACTED>`:

- local usernames/password hashes
- SNMP user/auth/priv keys
- SNMP community strings
- enable secrets

No API tokens or EVE-NG/NDFC credentials are stored in this repository.
