# LinkedIn topology

EVE-NG-style dark lab canvas with separate DC01, WAN, and DC02 blocks.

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

Role colors:

```text
border  → gold
spine   → cyan
leaf    → lime
sp      → lavender
server  → coral
```

The Cisco stencils are unfilled outlines. Packet colour is cyan on the DC side
and gold inside the SRv6 WAN. On the BL11→PE11 handoff the packet changes
cyan→gold; on the PE21→BL21 return it changes gold→cyan. The server stencil
uses a taller cell so the official server shape is not compressed.
