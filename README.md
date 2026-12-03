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

## Design idea

DC01 and DC02 remain independent EVPN/VXLAN fabrics. There is no MSD fabric
and no DCI.

- **EVPN/VXLAN** provides the DC tenant edge.
- **BL11/BL21** are the border leaves and SRv6 handoff points.
- **PE11/PE21** are the SRv6 L3VPN WAN edges.
- **P11/P12** provide SRv6 transit.
- The tenant stays in the same **PROD VRF** with the same **L3 VNI 50001**
  across both fabrics.
- No endpoint re-addressing and no separate MSD/DCI layer are required.

## EVPN-to-SRv6 handoff

| Function | DC01 | DC02 |
|---|---|---|
| EVPN/VXLAN border | BL11 | BL21 |
| SRv6 WAN edge | PE11 | PE21 |
| SRv6 transit | P11 / P12 | P11 / P12 |
| DC locator | `FC00:31:1::/64` | `FC00:41:1::/64` |
| PE locator | `FC00:11::/48` | `FC00:21::/48` |
| Tenant VRF / VNI | `PROD` / `50001` | `PROD` / `50001` |

BL11 maps the local EVPN/VXLAN PROD tenant into an SRv6 L3VPN handoff toward
PE11. BL21 performs the same function toward PE21. The WAN carries the tenant
as an SRv6 L3VPN, while P11/P12 only provide locator reachability and SRv6
transport.

The handoff is per-VRF at the BL/PE boundary, not a stretched EVPN fabric and
not a Multi-Site gateway.

## Seamless integration

The same tenant appears on both sides:

```text
Same PROD VRF
Same L3 VNI 50001
Same endpoint subnets and gateways
EVPN/VXLAN at the DC edges
SRv6 L3VPN across the WAN
```

This is what makes the integration seamless:

- EP11/EP12 keep their original `10.10.10.x` addressing and gateway.
- EP21/EP22 keep their original `10.20.10.x` addressing and gateway.
- The EVPN/VXLAN edge and SRv6 WAN are joined at BL/PE without re-IP or a
  separate tenant gateway.
- The return path is symmetric.

### NX-OS seamless integration feature

NX-OS implements the handoff at the border leaf with its seamless
EVPN/VXLAN-to-SRv6 integration. The tenant stays in one VRF while the border
leaf maps EVPN/VXLAN tenant routes into an SRv6 L3VPN. No MSD, DCI, or second
tenant gateway is introduced.

The relevant NX-OS behavior on BL11/BL21 is:

- `feature srv6` enables SRv6.
- The SRv6 locator is defined under `segment-routing srv6` and uses the
  loopback1 address:
  - BL11: `FC00:31:1::/64`
  - BL21: `FC00:41:1::/64`
- BGP enables `segment-routing srv6` with `alloc mode per-vrf`, so the PROD
  VRF receives its own SRv6 SID allocation.
- The border leaf re-originates local EVPN routes into VPNv4/VPNv6 with
  `import l2vpn evpn ... reoriginate`.
- The `EVPN-REORIG` route-map rewrites the WAN route target to
  `65100:50001`.
- `next-hop-self` toward PE11/PE21 makes the border leaf the SRv6 next hop
  for the re-originated tenant routes.

The control plane is deliberately split into two domains:

```text
DC01/DC02:  EVPN/VXLAN
WAN:        BGP VPNv4/VPNv6 over SRv6
```

In the data plane, the border leaf removes the local VXLAN encapsulation,
performs the PROD VRF lookup, and hands the tenant packet into the SRv6
L3VPN. The WAN routers forward SRv6; they do not carry tenant EVPN MAC/IP
state. At the remote border leaf, the process reverses and the packet enters
the remote VXLAN L3 VNI.

This is a per-VRF L3 handoff, not a stretched EVPN fabric:

- EVPN state is not extended across the WAN.
- VXLAN is not carried over SRv6.
- The WAN is not an MSD or DCI.
- Endpoint addressing, gateways, and VNI `50001` remain unchanged.

The deployed configuration is in
[BL11.cfg](configs/nxos/BL11.cfg) and
[BL21.cfg](configs/nxos/BL21.cfg).

## Platforms and versions

| Platform | Devices in lab | Version |
|---|---|---|
| Cisco Nexus 9000v | SPN11/SPN21, LF11/LF12/LF21/LF22, BL11/BL21 | NX-OS 10.6(3) |
| Cisco Catalyst 8000V | PE11/PE21, P11/P12 | IOS-XE 26.2 |
| EVE-NG Linux host | EP11/EP12/EP21/EP22 | Debian GNU/Linux 12 (bookworm) |
| Cisco Nexus Dashboard / NDFC | Lab controller `10.0.0.40` | NDFC 12.5 |
| EVE-NG | Lab server | 7.4.0-2-PRO |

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

## Topology animation

Animated topology: [topology.gif](topology/topology.gif)

## NDFC freeform configuration

BL11/BL21 freeform policy bodies:

- [`ndfc/freeform/BL11.cfg`](ndfc/freeform/BL11.cfg)
- [`ndfc/freeform/BL21.cfg`](ndfc/freeform/BL21.cfg)

How to find and import them in NDFC:
[NDFC freeform import](ndfc/FREEFORM_IMPORT.md).

## Documentation

- [Architecture](docs/architecture.md)
- [IP plan](docs/ip-plan.md)
- [Validation](docs/validation.md)
- [NDFC exports](ndfc/README.md)

## Repository layout

```text
.
├── README.md
├── topology/
│   ├── topology.png
│   └── topology.gif
├── configs/
│   ├── nxos/          # SPN, LF, BL
│   ├── iosxe/         # PE11/PE21, P11/P12
│   └── hosts/         # EP11/EP12/EP21/EP22
├── ndfc/              # NDFC exports + BL freeform configs
└── docs/
```

## Credentials

All credentials, password hashes, SNMP keys, and tokens have been redacted.
Replace the placeholders before rebuilding the lab.
