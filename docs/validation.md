# Validation

## Endpoint reachability

All tests were run from the Linux endpoints after the BL cleanup and NDFC
deployment.

```text
EP11 → EP22 : 0% packet loss
EP12 → EP22 : 0% packet loss
EP21 → EP11 : 0% packet loss
EP22 → EP11 : 0% packet loss
```

## Locator routing

P11/P12 have no static locator routes:

```text
show ipv6 route static
→ no FC00:31:1::/64 or FC00:41:1::/64 statics
```

The locators are learned via IS-IS:

```text
show ipv6 route FC00:31:1::/64
→ Known via "isis CORE", distance 115, metric 10

show ipv6 route FC00:41:1::/64
→ Known via "isis CORE", distance 115, metric 10
```

PE11/PE21 retain only their local BL locator static and redistribute it into
IS-IS.

## NDFC

```text
BL11 pendingConfig = 0
BL11 diff = 296 EQUAL

BL21 pendingConfig = 0
BL21 diff = 298 EQUAL
```

The leaf access ports (LF11/LF21/LF22) show a small NDFC access-policy delta
caused by overlapping `int_access_host`, network-profile, and endpoint freeform
policies. The access VLANs are correct and the endpoint data plane is working.
