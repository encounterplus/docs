---
title: Game
description: "The live game over the Encounter+ REST API: the web client state, the combat being played, combatants and messages."
---

Part of the [Server API](/reference/server-api/) — not a stable public interface yet; see the note there.

## Game state

### `GET /api`

A snapshot of everything the player display needs: the current game, the loaded map, the player
screen configuration, recent chat, and any tracked physical objects. This is what the web client
fetches on load, before it starts following [WebSocket events](/reference/server-api/websocket/).

```json
{
  "version": "5.0",
  "build": 4212,
  "game": { "round": 3, "turn": 1, "started": true, "combatantId": "…", "initiativeId": "…", "resources": [ { "…": "…" } ] },
  "map": { "id": "…", "name": "Goblin Cave", "…": "…" },
  "screen": { "mapId": "…", "overlayType": "…", "…": "…" },
  "messages": [ { "…": "…" } ],
  "trackedObjects": [],
  "paused": false
}
```

| Field | Notes |
| --- | --- |
| `version`, `build` | The running app's version and build number |
| `game` | The primary campaign's [Game](/reference/schema/game/) — initiative order and combat state |
| `map` | The [Map](/reference/schema/map/) currently on the player screen, absent if none is loaded |
| `screen` | Player-screen configuration — overlay, fog, table-top mode, remote interaction |
| `messages` | The 30 most recent [Messages](/reference/schema/message/), oldest first |
| `trackedObjects` | Objects reported by object tracking |
| `paused` | Whether the campaign is paused |

Returns `404` when there is no primary campaign for the loaded system.

`game.resources` lists the loaded system's [game
resources](/system-development/config/#game-resources) that are visible to players, each with its
current value. The definition is resolved in, so a client never needs the system's `config.json`:

```json
"resources": [
  { "id": "fear", "type": "counter", "label": "Fear", "icon": "gi-burning-skull", "min": 0, "max": 12, "value": 5 }
]
```

`max` and `icon` are absent when the system leaves them out. An image `icon` is a path on this
server. Resources with `gm` visibility are never sent, and neither is a `countdown` at `0`. `type`
is `counter` or `countdown`; a client should skip a type it does not know, since later types will
share the list. The list is empty, not absent, when
the system declares no player-visible resources; older app builds leave it out entirely.

### `GET /api/system`

The loaded game system, with every definition a client needs to render its content: entity
definitions, type tables, configuration and settings. This is the largest response the API
produces and is meant to be fetched once per session.

```json
{
  "id": "dnd5e",
  "name": "D&D 5th Edition",
  "config": { "…": "…" },
  "settings": { "…": "…" },
  "definitions": {
    "entities": { "monster": { "…": "…" }, "spell": { "…": "…" } },
    "types": { "size": [ { "…": "…" } ] }
  }
}
```

See [System](/reference/schema/system/) and
[Entity Definition](/reference/schema/entity-definition/).

### `GET /api/clients`

The clients currently connected over WebSocket, with their addresses, so it needs `write` on
everything: the GM and API keys with `write`.

```json
[
  { "channel": 3, "address": "192.168.1.51", "name": "Ellie", "color": "#4caf50",
    "screenWidth": 1180, "screenHeight": 820, "runMode": "normal", "device": "iPad",
    "mapCenterX": 1200, "mapCenterY": 900, "mapZoom": 1.4 }
]
```

`runMode` is `normal` for a player browser; anything else marks the client as a player display,
which gets its own viewport in the app.

## The game

The game being played — the loaded system's primary campaign has one at a time, so it has no id.

### `GET /api/game`

```json
{
  "campaignId": "5d1e…", "mapId": "a364…", "started": true, "round": 2, "turn": 3,
  "combatantId": "c41a…", "initiativeId": "9f20…",
  "combatants": [{ "id": "c41a…", "name": "Goblin", "label": "G1", "data": { "hp": { "current": 3, "maximum": 7 } }, "initiative": [{ "id": "9f20…", "value": 14, "order": 1 }] }],
  "resources": [{ "id": "fear", "type": "counter", "label": "Fear", "min": 0, "max": 12, "value": 4 }]
}
```

`combatants` are [Combatants](/reference/schema/combatant/), hidden ones included, with
`hidden: true` — hiding is what the table shows, not access (see
[Visibility](/reference/server-api/content/#visibility)). `resources` are the
[game resources](/reference/server-api/websocket/#game-resources) with their values: every one for
the GM and API keys, and only `players` resources for anyone else. With an `ETag`;
`404` when no campaign is being played.

`mapId` is the map open on the game screen — where the GM places tokens, so add one there with
[`POST /api/maps/{mapId}/tokens`](/reference/server-api/maps/#map-objects). The players' screen may
show another map while the GM prepares the next one. It's left out when no map is open, and for a
client that may not see the map.

Starting combat, the next turn and the round are actions with consequences, not fields to write:
see [Running the combat](#running-the-combat). [`GET /api`](#get-api) is still the web client's
whole snapshot.

### `POST /api/game/combatants`

Brings a creature into the combat: an entity, `{ "entityId": "…" }`, or a token already on a
map, `{ "tokenId": "…" }` — one of the two, never both (`400`). Any other
[combatant fields](#combatants) are set over what it starts with — its name, ranges at their
start, a label (`G1`):

```bash
curl -X POST http://192.168.1.42:8080/api/game/combatants \
  -H 'Authorization: Bearer epk_…' -H 'Content-Type: application/json' \
  -d '{"entityId": "2f1c…", "hidden": true, "initiative": [{"value": 17}]}'
```

`201` with the combatant, its address in `Location`.

**From an entity.** The combatant has no token. A character — an entity of a standalone type —
has one combatant that keeps its state between combats, so it can be added once; a second time is
`409`. Anything else gets a new combatant each time.

**From a token.** The token is linked to its combatant, so the map shows its label, ranges and
status effects, and the token's [`combatantId`](/reference/server-api/maps/#map-objects) names it.
This is how a token placed with [`POST /api/maps/{id}/tokens`](/reference/server-api/maps/#map-objects)
goes into combat, a token with no entity behind it included.

```bash
curl -X POST http://192.168.1.42:8080/api/game/combatants \
  -H 'Authorization: Bearer epk_…' -H 'Content-Type: application/json' \
  -d '{"tokenId": "7b3e…"}'
```

- A token that has a combatant joins with it: one taken out of combat with
  [`DELETE`](#combatants) keeps its combatant, damage and effects included, and comes back with it.
  One already in combat is `409`.
- A character's token joins with the character's combatant, which every token of it shares. When
  the character is already in this combat, the token only gains it: `200` with the combatant.
- Any other token gets a new combatant, made from the token — its name, label, role and `hidden`.
- The combatant's label (`G1`) becomes the token's.
- The token must be on a map the client may see, else `404`.

### Running the combat

| | |
| --- | --- |
| `POST /api/game/start` | Starts combat, putting the turn order straight |
| `POST /api/game/stop` | Stops it |
| `POST /api/game/next` | The next combatant's turn |
| `POST /api/game/previous` | The previous combatant's turn |
| `POST /api/game/roll-initiative` | Rolls initiative for the combatants not in the turn order yet |

They do what the game screen's buttons do, through the same code, and answer `200` with the
game, as [`GET /api/game`](#get-apigame) does, and its `ETag`. No body is needed.

```bash
curl -X POST http://192.168.1.42:8080/api/game/next -H 'Authorization: Bearer epk_…'
```

- `start` and `stop` are idempotent: starting a running combat changes nothing.
- `next` skips defeated combatants, and after the last one starts a new round — re-rolling
  initiative when the system rolls it every round. Status effects whose duration ended with the
  turn expire, as in the app.
- In a system that [draws initiative](/system-development/config/#drawing-cards) every round, a new
  round first waits when someone draws their own cards: the answer has `turn` `0`, no
  `combatantId`, and nobody has `initiative`. Set it for them (`PATCH /api/combatants/{id}`) and
  send `next` again, which draws for the rest and starts the round. `previous` is `409` meanwhile.
- `previous` goes back a turn, into the round before at its first; never before the first turn of
  round 1. Effects that expired stay gone.
- Moving the turn of a combat that hasn't started, or with nobody in the turn order, is `409`.
- Send `If-Match` with the `ETag` you last read to move the turn once even if a request is sent
  twice — a button pressed twice, a retry: the second one is `412`.
- They need `write` access. Resetting the encounter, which removes combatants and their tokens, is
  only in the app.

### `POST /api/game/end-turn`

Ends one combatant's turn: whoever plays it saying they are done. The body names whose turn ends:

```bash
curl -X POST http://192.168.1.42:8080/api/game/end-turn \
  -H 'Authorization: Bearer ept_…' -H 'Content-Type: application/json' \
  -d '{"combatantId": "c41a…"}'
```

`200` with the game, as `next` answers it. The app decides what comes after: today the next
combatant's turn, exactly as `next`.

- Only while that combatant is acting. A turn that already ended — the request sent twice, or the
  GM moved the turn meanwhile — is `409`, and nobody is skipped. Before combat starts it is `409`
  too.
- `combatantId` is required, and the only key; a combatant not in the game is `404`.
- A player may end their own character's turn — the same rule as changing the combatant over the
  [WebSocket](/reference/server-api/websocket/#running-the-combat). A combatant with no entity, a
  monster, needs `write` on everything. A guest can't.

## Combatants

| | |
| --- | --- |
| `GET /api/combatants/{id}` | The [Combatant](/reference/schema/combatant/), with an `ETag` |
| `PUT /api/combatants/{id}` | Replaces what can be written |
| `PATCH /api/combatants/{id}` | A [merge patch](/reference/server-api/content/#patch-apicollectionid) |
| `DELETE /api/combatants/{id}` | Takes it out of combat: `204` |

There is no list: the [game](#get-apigame) holds them, and a character's entity names its own as
[`combatantId`](/reference/server-api/content/#the-body), in combat or not. The same rules as for entities apply — the
body read can be sent back, `If-Match` protects a write, errors are problems — with these:

- `id` and `reference` (the entity the combatant stands for) are the server's, and so are the
  derived keys of the body: `bloodied`, `defeated`, `player`, `image`, `entityId`, `entityType`,
  `tokenId`.
- `data` holds the ranges the entity type declares — `hp` unless the system says otherwise — and
  nothing else. A range holds whole numbers under `current`, `maximum`, `temporary` and `minimum`.
  A change outside them is a `422`; what is stored and sent back unchanged always passes.
- Effects are matched by `id`: one left out is removed, one with a new or no `id` added, and one
  that changed replaced. [Linked condition flags](/system-development/config/#linked-status-effects)
  on the entity follow.
- Changing `initiative` reorders the combat. In a system that draws cards an entry also has the
  card's name, `{ "value": 47, "label": "K♥" }`; `label` is read-only.
- A character's ranges are its entity's too: a write passes them on, through the entity's
  [model schema](/system-development/schemas/) when it has one.
- `DELETE` removes a combatant from the order. A character's combatant, or one with a token on a
  map, stays, detached; anything else is deleted. One not in combat is a `404`. A token's
  combatant comes back with [`POST /api/game/combatants { tokenId }`](#post-apigamecombatants).

Any client that may read reads every combatant, hidden ones too. Writes need `write` on
everything. A player changes their own character's combatant over the WebSocket instead, with
[`updateCombatant`](/reference/server-api/websocket/#events-a-client-can-send): the same merge
patch, checked by the same rules. They end its turn with [`end-turn`](#post-apigameend-turn).

## Messages

### `POST /api/messages`

Posts a message to the shared log. The body is a [Message](/reference/schema/message/); dice
expressions in it are rolled, and the stored message — with its results and campaign attached —
comes back in the response.

```bash
curl -X POST http://192.168.1.42:8080/api/messages \
  -H 'Authorization: Bearer <api-key>' \
  -H 'Content-Type: application/json' \
  -d '{"type": "chat", "source": "Narrator", "content": "The door creaks open."}'
```

Posting needs `write`. `source` is who the message is from: send it to name the sender, or leave it
out and the message carries the API key's name (the GM's, for a GM sign-in). `creature`, who the
message speaks for, is always yours to set. A player never names the sender: their messages carry
their own name, over this route and the WebSocket alike.

A `400` means the body did not parse as a message.
