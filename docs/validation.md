# Validation

## Endpoint reachability

All endpoint pairs were tested after the P11↔P12 Gi3 link was enabled and the
P11/P12 nodes were restarted.

```text
EP11 ↔ EP12 : 0% loss
EP11 ↔ EP21 : 0% loss
EP11 ↔ EP22 : 0% loss
EP12 ↔ EP21 : 0% loss
EP12 ↔ EP22 : 0% loss
EP21 ↔ EP22 : 0% loss
```

All 12 directional tests passed.

## P11↔P12 core link

```text
P11 Gi3: 2001:DB8:105::1/64, up/up
P12 Gi3: 2001:DB8:105::2/64, up/up

P11 IS-IS neighbor P12 via Gi3: UP
P12 IS-IS neighbor P11 via Gi3: UP

P11 ping 2001:DB8:105::2: 100%
P12 ping 2001:DB8:105::1: 100%
```
