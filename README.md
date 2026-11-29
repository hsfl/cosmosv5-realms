# cosmosv5-realms

Example COSMOS v5 realms, distributed as a submodule of the
[cosmosv5](https://github.com/hsfl/cosmosv5) workspace (`realms/`).

`cmake --install` copies each realm here to `<prefix>/realms/<realm>` (e.g.
`~/cosmos/realms/sttr`) **only if that realm does not already exist there**, so
local edits to an installed realm are never overwritten. To pick up a newer
version of an example, delete or rename your installed copy and install again.

## Realms

| Realm | Description |
|-------|-------------|
| `sttr` | Earth-orbit string of pearls: `mother` (HEX65W80H, LWIR) leading four `child_0N` (U12, VIS/MWIR) at 2 km in-track spacing; six ground stations (`awaru`, `paren`, `pearl`, `puert`, `svalb`, `troll`) and a set of ground targets. |

## Realm layout

```
<realm>/
  orbit.dat        initial orbit of the lead node (one JSON object)
  sats.dat         one JSON object per node: name, limits, RIC offset, detector
  targets.json     JSON array of targets
  nodes/<name>.json  per-node description (type, stype, location for ground stations)
  realm.json       optional: node id table ({"name": ..., "node_ids": {...}})
```

Run e.g. `propagatorv3 '{"realmname":"sttr"}'` to propagate the realm.
