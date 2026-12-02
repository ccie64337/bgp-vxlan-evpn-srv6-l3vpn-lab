# LinkedIn topology

Official Cisco 19 stencils, monochrome on neutral tiles, rendered from draw.io.

- `linkedin_lab_topology.drawio` — editable draw.io source using
  `mxgraph.cisco19.rect` with `prIcon`
- `linkedin_lab_topology.gif` — 1200×627, 50 frames, 6-second loop
- `linkedin_lab_topology.svg` — animated vector SVG; packets follow the
  rendered draw.io edge paths
- `linkedin_lab_topology.png` — static preview

Icons used:

```text
nexus_9300   → Nexus 9000v switches
router       → Catalyst 8000V routers
workstation  → Linux endpoints
```

The icons use light neutral tiles with no extra border, so the official stencil
shape stays aligned to its geometry. The packet dots are placed on the actual
rendered edge paths rather than on hand-coded node coordinates.
