# Architecture

## Standalone DC fabrics

DC01 and DC02 are independent EVPN/VXLAN fabrics. There is no MSD fabric and
no DCI.

- DC01: SPN11, LF11, LF12, BL11, AS 65001
- DC02: SPN21, LF21, LF22, BL21, AS 65002

BL11 and BL21 are the border leaves. They map the PROD VRF/L3 VNI 50001 into an
SRv6 L3VPN handoff toward PE11/PE21.

## WAN / SRv6 L3VPN

PE11 and PE21 are the WAN edge routers. P11 and P12 provide SRv6 transit.

```text
BL11 ─ PE11 ─ P11 ── P12 ─ PE21 ─ BL21
              └───────────────┘
```

P11 and P12 are also connected directly on Gi3 using
`2001:DB8:105::/64`, providing an alternate IS-IS CORE path between the two
transit routers.

- PE11 / PE21: AS 65100
- BL11 locator: `FC00:31:1::/64`
- BL21 locator: `FC00:41:1::/64`
- PE11 locator: `FC00:11::/48`
- PE21 locator: `FC00:21::/48`

Remote BL locator prefixes are reachable through IS-IS across the WAN.

## Seamless path

```text
EP11/EP12
  → LF11/LF12
  → SPN11
  → BL11
  → PE11
  → P11/P12
  → PE21
  → BL21
  → SPN21
  → LF21/LF22
  → EP21/EP22
```

The tenant remains in the **same PROD VRF/VNI 50001** end to end. There is no
tenant re-addressing and no separate MSD/DCI layer.
