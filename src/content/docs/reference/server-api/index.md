---
title: Server API
description: "The HTTP and WebSocket API of the Encounter+ built-in web server: getting started, conventions, and every endpoint at a glance."
---

:::caution[Not a stable public interface yet]
Nothing in the Server API is a stable public interface yet. The REST endpoints, the map and game-client
events, the broadcasts and the payloads that carry the app's own models exist to serve the
built-in web client and the player display.

[Character sheets](/system-development/sheets/) are a **preview**, and so is everything they use:
the sheet protocol ([entity subscriptions](/reference/server-api/websocket/#entity-subscriptions),
[listing and picking entries](/reference/server-api/websocket/#listing-entries), [rolling dice](/reference/server-api/websocket/#rolling-dice) and the
`requestFailed` codes they share), the [sheet SDK](/system-development/sheets/),
`sheet.json` and [model schemas](/system-development/schemas/). The protocol and the SDK carry a
version, and the [compatibility rules](/reference/server-api/websocket/#compatibility) are the ones they will keep once sheets
leave the preview. Until then they can change between releases, without a new version.

All of it can change without a deprecation period, and these pages document only what is
currently implemented. Build against it if you like, but expect to adjust when the app updates.
:::


Encounter+ runs a small HTTP + WebSocket server inside the app. Its main job is to serve the
browser [web client](/guides/remote-play/) and push live game state to it, but everything it does
is plain HTTP and JSON, so any tool on the same network can talk to it. [Endpoints](#endpoints)
lists everything it answers, with a page for each part.

## Getting started

The server is off by default and is part of the Premium subscription. Turn it on in
[Remote Play settings](/settings/remote-play/); the app shows the address it is listening on.

| | |
| --- | --- |
| **Base URL** | `http://<device-ip>:<port>` |
| **Default port** | `8080` |
| **Protocol** | HTTP/1.1, plus a WebSocket upgrade on the same port |
| **Content type** | `application/json` under `/api`; errors are `application/problem+json`, and files keep their own type |
| **Dates** | ISO 8601 |

```bash
curl http://192.168.1.42:8080/api
```

:::caution[Plain HTTP]
Clients [sign in](/reference/server-api/authentication/) with a code or an API key, and by default a client that hasn't
can only watch. The server speaks plain HTTP, though, so codes, access tokens and keys cross the
network unencrypted. Sign-in keeps out people who find the address, not someone who can read your
network traffic. On a network you don't trust, or with the port forwarded to the internet, treat
anything a client can see as visible to others.
:::

### Errors

The REST resources — everything listed under [Endpoints](#endpoints) from entities to combatants,
files and the game's actions included — answer a failure with an
[RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem, `application/problem+json`, whose
`detail` says what went wrong and what to do, whose `code` names the failure as the WebSocket's
[`requestFailed`](/reference/server-api/websocket/) does, and whose `errors` list what a model schema refused:

```json
{ "type": "about:blank", "title": "Unprocessable Entity", "status": 422,
  "detail": "The entity type's schema refused the data.", "code": "refused",
  "errors": ["data.hp: expected an integer"] }
```

The older endpoints — [`GET /api`](/reference/server-api/game/#get-api), [`GET /api/system`](/reference/server-api/game/#get-apisystem),
[`POST /api/messages`](/reference/server-api/game/#post-apimessages) and [`POST /api/import`](/reference/server-api/content/#post-apiimport) — still answer
with a status and a one-key body, `{ "message": "Not Found" }`.

| Status | Meaning |
| --- | --- |
| `400 Bad Request` | The body could not be parsed, a value isn't one the field takes, or a parameter doesn't apply to this list |
| `401 Unauthorized` | Sign in first, or the access token or API key sent isn't valid; see [Authentication](/reference/server-api/authentication/) |
| `403 Forbidden` | Signed in, but not allowed to do this |
| `404 Not Found` | No item with that id the client may see, no collection by that name, or no campaign being played |
| `405 Method Not Allowed` | The path doesn't take this method; `Allow` lists the ones it does |
| `409 Conflict` | The item is in a state that refuses this: a group or container that still holds items, a character already in combat, a taken file path, a turn that can't move |
| `412 Precondition Failed` | The item changed since the version `If-Match` names; see [Writing safely](/reference/server-api/content/#writing-safely) |
| `415 Unsupported Media Type` | An upload isn't a file the field or folder takes; see [Files](/reference/server-api/files/) |
| `422 Unprocessable Entity` | The body is well formed but refused: a model schema (`errors` says why), a path outside the container, an image too large, two list entries with one id |
| `429 Too Many Requests` | Too many wrong codes; `Retry-After` says when to try again |
| `201 Created` | An item was created; `Location` is its address |
| `204 No Content` | An item was deleted |
| `304 Not Modified` | The item is the version `If-None-Match` names |
| `202 Accepted` | Used only by `/api/import` — the request was handed to the app, not completed |

### CORS

`Access-Control-Allow-Origin` is `*`. Browsers may send `Authorization`, `Content-Type`,
`Content-Disposition`, `If-Match` and `If-None-Match`, and read `WWW-Authenticate`, `Retry-After`,
`ETag` and `Location`. Preflight responses advertise every method the API uses under `/api` —
`GET, POST, DELETE, OPTIONS` on [`/api/session`](/reference/server-api/authentication/) — and
`GET, OPTIONS` outside it, so a page served from elsewhere can read and write the API like any
other client.

A page from another origin writes with the [access token or API key](/reference/server-api/authentication/#credentials)
it was given. A write without one, from a guest, is accepted only from a page on the app's network,
by the same rule as [the WebSocket](/reference/server-api/websocket/#who-can-connect); from
anywhere else it is `401` — see [Writes from other sites](/reference/server-api/authentication/#writes-from-other-sites).
Same-origin callers and non-browser clients are unaffected.

## Endpoints

### Authentication

Roles, codes, access tokens, API keys, and what a request needs. [More](/reference/server-api/authentication/)

| Endpoint | |
| --- | --- |
| `GET /api/server` | The server's id and version, and whether guests may connect — [more](/reference/server-api/authentication/#get-apiserver) |
| `GET`, `POST`, `DELETE /api/session` | Who is signed in; sign in with a code; sign out — [more](/reference/server-api/authentication/#get-apisession) |

### Content

Entities, modules and campaigns, and everything in them. [More](/reference/server-api/content/)

| Endpoint | |
| --- | --- |
| `/api/{collection}`, `/api/{collection}/{id}` | Entities, by the system's collection labels — [more](/reference/server-api/content/#entities) |
| `/api/modules`, `/api/campaigns` | Modules and campaigns, created and changed — [more](/reference/server-api/content/#modules-and-campaigns) |
| `/api/{modules\|campaigns}/{id}/{collection}` | Content inside a module or campaign — [more](/reference/server-api/content/#entities) |
| `GET /api/{modules\|campaigns}/{id}/contents`, `GET /api/contents` | A container's or the library's whole tree — [more](/reference/server-api/content/#contents) |
| `/api/pages`, `/api/groups`, `/api/encounters`, `/api/references` | The tree's items — [more](/reference/server-api/content/#pages-groups-encounters-and-references) |
| `/api/assets` | Map artwork — [more](/reference/server-api/content/#assets) |
| `/api/tables` | Roll tables — [more](/reference/server-api/content/#tables) |
| `POST /api/import` | Hands a file to the app to import — [more](/reference/server-api/content/#post-apiimport) |

### Maps

Battle maps, and their tokens, tiles, lights, markers, measurements and area effects. [More](/reference/server-api/maps/)

| Endpoint | |
| --- | --- |
| `/api/maps` | Battle maps, their objects inline — [more](/reference/server-api/maps/#maps) |
| `/api/maps/{id}/{collection}`, `/api/{collection}/{id}` | A map's tokens, tiles, lights, markers, measurements, area effects — [more](/reference/server-api/maps/#map-objects) |

### Files

Uploading and serving the files items hold, and the files in a module's or campaign's folder. [More](/reference/server-api/files/)

| Endpoint | |
| --- | --- |
| `GET`, `PUT`, `DELETE /api/{collection}/{id}/files/{field}` | The file a field holds: read, upload, clear |
| `GET`, `PUT /api/{modules\|campaigns}/{id}/files` | The files pages and entities link to: list, upload — [more](/reference/server-api/files/#a-containers-folder) |

### Game

The web client's state, the combat being played, combatants, messages. [More](/reference/server-api/game/)

| Endpoint | |
| --- | --- |
| `GET /api` | Everything a web client draws: the map, the game, the screen — [more](/reference/server-api/game/#get-api) |
| `GET /api/system` | The loaded game system — [more](/reference/server-api/game/#get-apisystem) |
| `GET /api/clients` | The connected web clients — [more](/reference/server-api/game/#get-apiclients) |
| `GET /api/game` | The combat being played — [more](/reference/server-api/game/#get-apigame) |
| `POST /api/game/combatants` | Adds an entity to it — [more](/reference/server-api/game/#post-apigamecombatants) |
| `POST /api/game/{start\|stop\|next\|previous\|roll-initiative}` | Runs it — [more](/reference/server-api/game/#running-the-combat) |
| `/api/combatants/{id}` | One combatant — [more](/reference/server-api/game/#combatants) |
| `POST /api/messages` | Posts to the log — [more](/reference/server-api/game/#post-apimessages) |

### WebSocket

Live events, signing in, game resources, and the sheet protocol. [More](/reference/server-api/websocket/)

| Endpoint | |
| --- | --- |
| WebSocket upgrade, any path | One connection for every live event, in both directions |

### Static content

What the server serves outside the API. [More](/reference/server-api/static-content/)

| Endpoint | |
| --- | --- |
| `GET /` and the rest outside `/api` | The landing page, the web client, content files, pages, entity views, sheets |

### MCP

A [Model Context Protocol](https://modelcontextprotocol.io) server for AI agents such as Claude:
tools to describe the game system, to list, read, create, change and delete what the REST
resources hold, and to run the combat. It takes API keys only, and answers JSON, one request at a
time. [More](/reference/mcp/)

| Endpoint | |
| --- | --- |
| `POST /mcp` | The MCP endpoint — [more](/reference/mcp/) |

## Known gaps

- No TLS: codes, access tokens and API keys cross the network in plain text.
- Files outside `/api` are served like any web server's, without signing in and whatever the
  guest setting: anyone who can reach the port and knows a path can download the file — module,
  campaign and system files, `/others/`, sheets' files — including those of hidden content. The
  rendered pages, tables and entities are checked. See
  [Static content](/reference/server-api/static-content/#who-can-fetch-it).
- An item is either hidden from players or not; you can't hide just part of it. If players may
  see a monster, they can read everything about it over the API — including the GM's `notes`.
  See [Visibility](/reference/server-api/content/#visibility).
- No list can be filtered by `visibility`: `where` doesn't match on it. Every entry shows the
  item's own setting, so a client can filter what it gets.
- Files in a module's or campaign's folder can be uploaded and listed but not deleted: nothing
  records which page or entity text links a file. Delete them in the Files app. See
  [A container's folder](/reference/server-api/files/#a-containers-folder).
- Over the WebSocket nothing creates or deletes an entity or a combatant: `createEntity`,
  `createCombatant`, `deleteEntity` and `deleteCombatant` are accepted and parsed, but no handler
  acts on them yet. REST does both.
- `getAttribute` and `setAttribute` are deprecated and will be removed.
