# LinkedIn topology

EVE-NG-style dark lab canvas with a faint topology grid.

- `linkedin_lab_topology.drawio` — editable draw.io source using
  `mxgraph.cisco19.rect` with `prIcon`
- `linkedin_lab_topology.gif` — 1200×627, 40 frames, 2-second loop
- `linkedin_lab_topology.svg` — animated vector SVG; packets follow the
  rendered draw.io edge paths
- `linkedin_lab_topology.png` — static preview

Icons used:

```text
nexus_9300   → Nexus 9000v switches
router       → Catalyst 8000V routers
server       → Linux server endpoints
```

The Cisco stencils use neutral white/black rendering without colored fills or
extra border containers. The packet dots are placed on the rendered edge paths
rather than on hand-coded node coordinates.
