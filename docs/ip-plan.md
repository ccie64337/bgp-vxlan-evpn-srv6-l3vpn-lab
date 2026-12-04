# IP plan

## ASNs

| Device | AS |
|---|---|
| DC01 fabric | 65001 |
| DC02 fabric | 65002 |
| PE11 / PE21 | 65100 |

P11/P12 use IS-IS CORE and do not need a tenant BGP ASN.

## Management

| Device | Address |
|---|---|
| NDFC | `10.0.0.40` |
| SPN11 | `10.0.0.10` |
| LF11 | `10.0.0.11` |
| LF12 | `10.0.0.12` |
| BL11 | `10.0.0.13` |
| SPN21 | `10.0.0.20` |
| LF21 | `10.0.0.21` |
| LF22 | `10.0.0.22` |
| BL21 | `10.0.0.23` |

## Hosts

| Host | Subnet | Gateway | Leaf port | VLAN |
|---|---|---|---|---|
| EP11 | `10.10.10.11/24` | `10.10.10.254` | LF11 E1/1 | 2301 |
| EP12 | `10.10.10.12/24` | `10.10.10.254` | LF12 E1/1 | 2301 |
| EP21 | `10.20.10.21/24` | `10.20.10.254` | LF21 E1/1 | 2311 |
| EP22 | `10.20.10.22/24` | `10.20.10.254` | LF22 E1/2 | 2311 |

## VXLAN / VRF

| Item | Value |
|---|---|
| PROD VRF | `prod` |
| L3 VNI | `50001` |
| L2 VNI | `30001` |
| DC1 L2 VLAN | `2301` |
| DC2 L2 VLAN | `2311` |
| Anycast gateway MAC | `2020.0000.00aa` |

## WAN core links

| Link | IPv6 subnet | Endpoints |
|---|---|---|
| PE11 Gi1 ↔ P11 Gi1 | `2001:DB8:101::/64` | `::1` / `::2` |
| PE11 Gi2 ↔ P12 Gi1 | `2001:DB8:102::/64` | `::1` / `::2` |
| PE21 Gi1 ↔ P11 Gi2 | `2001:DB8:103::/64` | `::1` / `::2` |
| PE21 Gi2 ↔ P12 Gi2 | `2001:DB8:104::/64` | `::1` / `::2` |
| P11 Gi3 ↔ P12 Gi3 | `2001:DB8:105::/64` | `::1` / `::2` |

The P11↔P12 Gi3 link is a direct IS-IS CORE path between the two SRv6
transit routers.

## SRv6 locators

| Device | Locator |
|---|---|
| BL11 | `FC00:31:1::/64` |
| BL21 | `FC00:41:1::/64` |
| PE11 | `FC00:11::/48` |
| PE21 | `FC00:21::/48` |
