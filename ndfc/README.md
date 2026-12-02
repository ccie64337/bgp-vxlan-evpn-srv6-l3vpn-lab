# NDFC exports

These are sanitized exports from the live NDFC at `10.0.0.40`.

- `fabrics.json` — DC01/DC02 fabric objects
- `DC01_*.json`, `DC02_*.json` — VRF, network, and attachment state
- `policies_*.json` — per-switch policies (credentials redacted)
- `sync_summary.json` — pending config and diff status at capture time

## Sync status

BL11 and BL21 are fully in sync:

```text
BL11 pendingCount = 0
BL21 pendingCount = 0
```

LF11/LF21/LF22 still show `pendingCount = 11` for access-port normalization.
The delta is from overlapping NDFC access policies:

1. `int_access_host` interface policy
2. network-profile VLAN attachment
3. legacy `switch_freeform_config` endpoint access policy

NX-OS normalizes trunk-related commands on an access port, so NDFC keeps
re-adding them as missing. The effective access VLANs and endpoint forwarding
are correct. The clean fix is to remove the redundant freeform endpoint policies
and keep only `int_access_host` + the network profile.
