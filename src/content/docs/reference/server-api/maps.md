---
title: Maps
description: "Battle maps and their tokens, tiles, lights, markers, measurements and area effects over the Encounter+ REST API."
---

Part of the [Server API](/reference/server-api/) — not a stable public interface yet; see the note there.

## Maps

`/api/maps` serves battle maps the same way, nested too, and in the tree like pages. The body is
the [Map](/reference/schema/map/) model exactly as archives carry it — the shape of the map in
[`GET /api`](/reference/server-api/game/#get-api) — with `moduleId` and `campaignId` added: its grid and background
settings, and its [tokens](/reference/schema/token/), tiles, lights, markers, measurements, area
effects, walls and drawings inline.

```json
{
  "id": "M1",
  "name": "Cragmaw Hideout",
  "slug": "cragmaw-hideout",
  "gridSize": 70,
  "image": "cragmaw-hideout.jpg",
  "width": 2800,
  "height": 2100,
  "tokens": [
    { "id": "T1", "name": "Goblin", "reference": "/monster/goblin", "x": 350, "y": 420, "role": "hostile" }
  ],
  "lights": [],
  "moduleId": "6F0A…"
}
```

- Paths — `image`, `video`, `floor`, an owned asset's `resource` — are the strings the app stores,
  sent and taken as they are. Upload files to [`files/image`, `files/video` and
  `files/floor`](/reference/server-api/files/) rather than writing them by hand.
- `gridType` and `gridStyle` must be values the app knows (`400`).
- A list the body sends replaces the stored one, matched by `id`: an object whose id is on this map
  is updated in place, any other is created with a new id, and one the list leaves out is deleted,
  its own artwork with it. Two entries with one id are `422`.
- A body without a list keeps it, and `[]` empties it. So `PATCH { "gridSize": 70 }` never touches
  the tokens, and a map read and sent back unchanged rewrites nothing. A merge patch's `null`
  removes the key, which keeps the list: empty it with `[]`.
- A list sent replaces everything on the map that moved since it was read. Send `If-Match` with
  the `ETag` you read: the map's version covers its tokens, so a token moved in the meantime makes
  the write `412` rather than moving it back. For a single object during play, use its own
  address ([Map objects](#map-objects)).
- Some fields are the server's, sent and never written: a token's `combatantId` (its combatant, at its own address,
  [Combatants](/reference/server-api/game/#combatants)) and `controlledBy`, an area effect's `source` (the id of the
  token it comes from), an area effect's and a measurement's `createdBy` (the player who placed it from the web
  client, [The map](/reference/server-api/websocket/#the-map)), and the map's `fog`, `canvas`, `snapshot` and `version`. A token's `image`, `entityId`, `player` and `path` and a
  light's `sight` are read-only views of other state.
- A token's, tile's, area effect's or aura's `asset` is that object's own copy: edit it inline
  (`type`, `parameters`, `components`, `resource`); it keeps its id across writes, and a copy
  replaced or left out is deleted with its file when nothing else draws it.

## Map objects

A map's tokens, tiles, lights, markers, measurements and area effects each have an address of
their own, for the edits a [whole-map write](#maps) is too coarse for — moving one token, adding
a light.

| | |
| --- | --- |
| `GET /api/maps/{id}/{collection}` | A page of the map's objects, whole |
| `POST /api/maps/{id}/{collection}` | Adds an object to the map: `201` + `Location` |
| `GET /api/{collection}/{id}` | The object, with an `ETag` |
| `PUT /api/{collection}/{id}` | Replaces it |
| `PATCH /api/{collection}/{id}` | A [merge patch](/reference/server-api/content/#patch-apicollectionid) |
| `DELETE /api/{collection}/{id}` | Deletes it, its own artwork with it: `204` |

The collections are `tokens`, `tiles`, `lights`, `markers`, `measurements` and `area-effects`.
There is no list of every map's objects: `GET /api/tokens` is a `404`. An object follows its map's
[visibility](/reference/server-api/content/#visibility): on a map the client may not see, it is a
`404` too.

The body is the object as the map's body carries it inline, and the same rules apply:

- The path's `id` is the object's; a new object always gets a new one.
- The server's fields are kept: a token's `combatantId` and `controlledBy`, an area effect's
  `source`. Read-only views — a token's `image`, `entityId`, `player`, `path`, `trackingId`, a
  light's `sight` — are ignored.
- A token's combatant follows its `label`, `role` and `hidden`.
- `combatantId` names the token's [combatant](/reference/server-api/game/#combatants), in combat or
  not. A new token of a character — an entity of a standalone type — shows the character's
  combatant at once, as placing one in the app does, and takes its label. Any other token goes into
  combat with [`POST /api/game/combatants { tokenId }`](/reference/server-api/game/#post-apigamecombatants).
  A token in a map created with its tokens (`POST /api/maps`) is never linked: add it afterwards.
- A tile's `light` is part of the tile, not a light of the map: it has no address of its own.
- A token's, tile's or area effect's `asset` is its own copy, edited inline. `assetId` takes an
  asset of a module, campaign or the library and copies it in, file included, as picking it in the
  app does; `null` clears the artwork. An id that names no such asset is `422`, and `assetId` on
  a light, marker or measurement is `400`. The file of the copy is uploaded to
  [`files/asset`](/reference/server-api/files/).

Lists answer `{ entries, total }` of whole objects in the map's order, narrowed by `ids` and paged
by `offset` and `limit`; `search`, `where`, `sort`, `keys` and `parentId` are `400`.

### Placing tokens

A new token whose `reference` names an entity starts as dropping that entity on the map in the app
does: its name, role and size (a Large creature covers 2 × 2 cells), the app's token style and its
*Hidden by Default* combat setting, and a character's vision. The body goes over that, so
`{ "reference": "/monster/ogre", "x": 700, "y": 700 }` is a whole token. `reference` is the
`reference` of the entity's list entry, or `/entity/{id}` for any entity by its id. A reference that
names nothing is kept, and the token starts blank. Only `POST /api/maps/{id}/tokens` does this; a
token added inside a map body starts from what the body sends.

`x` and `y` are the token's centre, in the map's pixels. On a square grid of `gridSize` pixels,
moved by `gridOffsetX` and `gridOffsetY`, a token of `width` × `height` cells whose top-left cell is
column `c`, row `r` (both from 0) is at

```
x = gridOffsetX + gridSize × (c + width / 2)
y = gridOffsetY + gridSize × (r + height / 2)
```

so a 1 × 1 token sits at the middle of its cell, and a 2 × 2 one on the corner its four cells share.
Read `gridSize` and the offsets from the [map](#maps); `GET /api/game` names the map open on the
game screen as `mapId`.

A GM names places, not cells — "in the guard room", "by the door", "next to Thorin". The map's
markers are its named places: `GET /api/maps/{id}/markers` lists them, each with a `name`, `label`
and `descr` for the spot at its `x` and `y`, and often a `reference` to the room's page in the
module. A keyed map with a marker per room turns "three goblins in the guard room" into cells around
that marker; a place relative to a creature is that token's position. Choose cells no other token
covers and no wall crosses (`walls` in the map body, each a line of `x`, `y` points).

For moving a token during play, prefer the `tokenMoved` WebSocket event — it animates on every
connected display and respects the host's remote-interaction setting, where a `PATCH` does not.
