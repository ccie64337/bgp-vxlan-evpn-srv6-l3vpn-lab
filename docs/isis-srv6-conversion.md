# Static locator routes to IS-IS

## Goal

The P routers originally used static IPv6 routes for the remote DC locators:

```text
P11/P12:
ipv6 route FC00:31:1::/64 2001:DB8:255::11
ipv6 route FC00:41:1::/64 2001:DB8:255::21
```

These were replaced by dynamic IS-IS locator advertisement.

## Conversion

On PE11, only the local DC1 locator is redistributed:

```text
ipv6 prefix-list DC1-LOCATOR seq 5 permit FC00:31:1::/64
route-map ISIS-DC-LOCATOR permit 10
 match ipv6 address prefix-list DC1-LOCATOR

router isis CORE
 address-family ipv6
  redistribute static route-map ISIS-DC-LOCATOR
```

On PE21, only the local DC2 locator is redistributed:

```text
ipv6 prefix-list DC2-LOCATOR seq 5 permit FC00:41:1::/64
route-map ISIS-DC-LOCATOR permit 10
 match ipv6 address prefix-list DC2-LOCATOR

router isis CORE
 address-family ipv6
  redistribute static route-map ISIS-DC-LOCATOR
```

The remote locator statics were then removed from PE11/PE21, and the P11/P12
statics were removed after IS-IS learned the prefixes.

## Verification

```text
P11/P12 show ipv6 route static
→ no locator statics

P11/P12 show ipv6 route FC00:31:1::/64
P11/P12 show ipv6 route FC00:41:1::/64
→ Known via "isis CORE", distance 115, metric 10
```

## Important

The BL-to-PE locator routes remain static because the BL-PE link is not an
IS-IS link. The BL `/48` route is intentionally retained.
