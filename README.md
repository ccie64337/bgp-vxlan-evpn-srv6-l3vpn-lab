# BGP VXLAN EVPN → SRv6 L3VPN Lab

Two standalone Cisco EVPN/VXLAN fabrics connected by an **SRv6 L3VPN WAN**.
There is no MSD and no DCI.

The design goal is to prove seamless integration:

```text
EP11/EP12
   │  access VLAN 2301
LF11/LF12
   │
SPN11
   │
BL11  ── EVPN/VXLAN border
   │      VNI 50001 / PROD VRF
PE11  ── SRv6 L3VPN
   │
P11/P12  ── SRv6 transit
   │
PE21  ── SRv6 L3VPN
   │
BL21  ── EVPN/VXLAN border
   │
SPN21
   ├── LF21 ── EP21 10.20.10.21
   └── LF22 ── EP22 10.20.10.22
```

![EVE-NG topology](topology/topology.png)

## Lab summary

| Site | Role | Devices | AS |
|---|---|---|---|
| DC01 | Standalone EVPN/VXLAN | SPN11, LF11, LF12, BL11 | 65001 |
| DC02 | Standalone EVPN/VXLAN | SPN21, LF21, LF22, BL21 | 65002 |
| WAN | SRv6 L3VPN transit | PE11, P11, P12, PE21 | 65100 |

- **PROD VRF / L3 VNI:** `50001`
- **PROD L2 VNI:** `30001`
- **Anycast gateway:** `10.10.10.254` / `10.20.10.254`
- **DC1 SRv6 locator:** `FC00:31:1::/64` (BL11)
- **DC2 SRv6 locator:** `FC00:41:1::/64` (BL21)
- **PE11 locator:** `FC00:11::/48`
- **PE21 locator:** `FC00:21::/48`

## Hosts

| Host | IP | Gateway | Leaf / port | VLAN |
|---|---|---|---|---|
| EP11 | `10.10.10.11/24` | `10.10.10.254` | LF11 E1/1 | 2301 |
| EP12 | `10.10.10.12/24` | `10.10.10.254` | LF12 E1/1 | 2301 |
| EP21 | `10.20.10.21/24` | `10.20.10.254` | LF21 E1/1 | 2311 |
| EP22 | `10.20.10.22/24` | `10.20.10.254` | LF22 E1/2 | 2311 |

## Validation

```text
EP11 ↔ EP22 : 0% loss
EP12 ↔ EP22 : 0% loss
EP21 ↔ EP11 : 0% loss
EP22 ↔ EP11 : 0% loss
```

NDFC BL status:

```text
BL11 pendingConfig = 0, diff = 296 EQUAL
BL21 pendingConfig = 0, diff = 298 EQUAL
```

The leaf access ports still show a small NDFC access-policy normalization delta
(`pendingConfig = 11` on LF11/LF21/LF22), but the access VLANs are correct and
the endpoint data plane is validated. See [NDFC notes](ndfc/README.md).

## Key changes documented here

- [Architecture](docs/architecture.md)
- [IP plan](docs/ip-plan.md)
- [IS-IS locator conversion](docs/isis-srv6-conversion.md)
- [BL cleanup via NDFC freeform](docs/bl-cleanup.md)
- [Validation](docs/validation.md)
- [NDFC exports](ndfc/README.md)

## Repository layout

```text
.
├── README.md
├── topology/
│   ├── topology.png
│   └── BGP_VXLAN_EVPN_1795427500574.unl
├── configs/
│   ├── nxos/          # SPN, LF, BL
│   ├── iosxe/         # PE11/PE21, P11/P12
│   └── hosts/         # EP11/EP12/EP21/EP22
├── ndfc/              # sanitized NDFC fabric/VRF/network/policy exports
└── docs/
```

## Credentials

All credentials, password hashes, SNMP keys, and tokens have been redacted.
Replace the placeholders before rebuilding the lab.
