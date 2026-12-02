# BL cleanup via NDFC freeform

The BL11/BL21 configurations were cleaned through the NDFC policies:

- BL11: `POLICY-631330`
- BL21: `POLICY-631340`

## Removed

```text
feature dhcp
feature lacp
feature bfd
bfd interval 300 min_rx 300 multiplier 3

service dhcp
ip dhcp relay
ip dhcp relay information option
ip dhcp relay information option vpn
ipv6 dhcp relay

route-map RM-LEAK
route-map WAN-OUT
route-map extcon-rmap-filter*
route-map SRV6-TO-EVPN (BL11 only, unused)

ip prefix-list DEFAULT
ip prefix-list default-route
ip prefix-list host-route
ipv6 prefix-list default-route-v6
ipv6 prefix-list host-route-v6
ip as-path access-list 10

route-target export 65000:900
route-target export 65000:900 evpn
```

Unused ports `E1/2–E1/6` and `E1/8–E1/64` were shut down and their routed
interface settings were removed.

## Retained

- EVPN/VXLAN, NVE, PROD VRF/VNI, anycast gateway
- PIM RP/SSM and multicast VNI
- SRv6 locator and BL-PE static `/48` locator route
- SNMP/RMON where NDFC uses them

## NDFC generated policies

NDFC had generated feature/interface policies that could re-add the old
configuration. Those policies were marked deleted, and the remaining expected
config was recalculated without running `config-save`, which would otherwise
discover the current running config and recreate interface policies.

Final BL result:

```text
BL11: pendingConfig = 0, diff = 296 EQUAL
BL21: pendingConfig = 0, diff = 298 EQUAL
```
