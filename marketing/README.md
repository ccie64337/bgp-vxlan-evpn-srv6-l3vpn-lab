# LinkedIn topology

Official Cisco 19 stencils on a light canvas.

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

The icon shapes use coordinated blue, amber and violet fills with no extra
border container, keeping the official stencil geometry clean. The packet dots
are placed on the rendered edge paths, not on hand-coded node coordinates.
