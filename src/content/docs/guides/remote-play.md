---
title: Remote Play
description: Running a game for players who are not in the room — the built-in web server, the browser web client, and how to get players connected locally or over the internet.
---

Encounter+ can serve the game to your players' browsers. The device running the app starts a small
web server, your players open a page in any modern browser, and they see the map, the initiative
order and the shared log — and, if you allow it, move their own tokens.

There is nothing for players to install and nothing to sign up for. They do not need Encounter+, an
Apple device or an account: a browser, a link and a short code from you is all it takes.

:::note
Remote play is part of the **Premium subscription**. Without it the Remote Play section is not shown.
See [Purchases](/settings/purchases/).
:::

:::tip
For what every individual row on these screens does, see
[Remote Play Settings](/settings/remote-play/).
:::

## How it works

Three pieces have to line up:

| Piece | Where it lives |
| --- | --- |
| **The web server** | Built into the app, off by default |
| **The web client** | A copy of the player page, installed into the app and served by that server |
| **The address** | An `http://<ip>:<port>/client/` URL your players open |

The important part is that **everything is served by your own device**. Older versions of Encounter+
pointed players at a hosted page at `client.encounter.plus` with a `?remoteHost=` parameter. That is
gone — the app now serves the client itself, so the address you hand out is your device's address
and nothing else is involved.

## Setting up

### 1. Install the web client

**Settings → Remote Play → Web Client.**

The client is versioned separately from the app and downloaded on demand, so the row reads *None*
until you install it. Open it and pick the release at the top — that is the newest one. When an
update appears later, the same screen offers it under **Update Available**.

This is the one step that needs an internet connection. Do it before the session, not during it.

### 2. Start the server

**Settings → Remote Play → Web Server → Enabled.**

While the server runs, the screen grows a **Local Access** and a **Public Access** section, and the
device is kept awake so the game does not drop out from under your players.

### 3. Share the address

Open **Local Access** and you get the IP address, the server URL, the **client URL** — the one your
players want — and a QR code. Tap the QR code to share the link through Messages, Discord, mail, or
whatever your table uses.

The client URL looks like this:

```
http://192.168.1.42:8080/client/
```

That address only works for people on the same network as you. For players elsewhere, see
[Playing over the internet](#playing-over-the-internet).

### 4. Add your players

**Settings → Remote Play → Access → Add Player.** Each player gets a name, a
colour and a code like `FLK-DRP`. See [Players](#players).

### 5. Assign player characters

A player with a code can sign in, but plays nobody yet: until you give them a character, they can't
change a sheet or move a token. Characters are given per campaign:

1. Open **Settings → Current Campaign → Campaign Settings**.
2. Under **Party**, tap **Add Party Member** and pick the player characters, if they aren't there yet.
3. Beside each member, open the menu showing **No Player** and pick who plays them.
4. Tap **Save**.

See [Player characters](#player-characters) for the details.

### 6. Have players join

Each player opens the link and types their code once. The device stays signed in from then on, so
next session they just open the link. Their messages, rolls, pointer, measurements and area effects carry their name and colour, they can
change their own characters' sheets, and — with interactions set to *Token* — move their own tokens.
From then on their moves show up on your map, and yours on theirs.

Players who'd rather just watch, or a TV showing the map, can tap **Continue as Guest** — or, once
you turn on the [guest code](#guests), sign in with it.

## What players see

The web client mirrors the **player screen**, the same view Encounter+ sends to an external display:
the map you have shared, the initiative order, and whatever overlay or handout you are showing. Your
notes and the DM layer stay on your device, and hidden tokens and combatants aren't shown.

Hiding a token or a combatant is for the table, not a secret: the web client leaves it out, but
the connection still carries it, so a player who goes looking can find it. What a hidden monster
*is* — its stat block and description — stays private when you hide its
[entry](/guides/library/#hiding-entries-from-players), as pages do when you
[hide them](/guides/campaigns-and-modules/#hiding-content-from-players).

- The map shown is the one you shared to the player screen, and line of sight follows
  [Shared Party Vision](/settings/external-screen/#shared-party-vision).
- Markers placed on the DM layer are not sent. Pen and highlighter drawings are, whichever layer
  they were made on.
- Whether a stat block, spell or character opens in the browser depends on the game system. If the
  system draws that type only in the app, the player sees a message that the renderer isn't available
  for it. System authors can fix that with an
  [HTML template](/system-development/views/#which-renderer).
- The log is shared both ways: players can chat and roll dice with `/roll 2d6+3` (or `/r`), and
  their rolls appear on your device. The web client shows them as [3D dice](#rolling-dice).

### What players may touch

**Settings → Remote Play → Interactions** decides that, for players who signed in:

| Option | Effect |
| --- | --- |
| **All** | Anyone can move anything |
| **Token** | Each player moves only their own characters' tokens, and tokens you [give them](#giving-tokens-to-players) |
| **None** | View only |

*Token* is the usual choice. Note that tokens can be moved through walls unless the map has
restricted movement enabled. [Guests](#guests) only ever watch.

### Measuring and area effects

While players may touch the map — Interactions set to *Token* or *All* — the web client's toolbar
has two more tools beside Move and Pointer:

| Tool | What it does |
| --- | --- |
| **Measure** (ruler) | Drag to measure. Each point after the first shows the distance so far, counted as the app counts it: **Grid** counts the cells crossed, **Precise** the straight distance. |
| **Area Effect** (its shape) | Drag from the point of origin to place a **sphere**, **cone**, **line**, **cube** or **square**, its size shown as it grows. The button shows the shape it places. |

A tap takes a tool up; a tap on the tool in use opens its menu, with the choices above and
**Snap to Grid** — a small mark in the button's corner says it has one. With snapping on, points
land on the nearest corner, edge middle or cell centre (hex centres on a hex grid), and an area
effect's size grows in whole cells; hold **Alt** to do the opposite for one drag. The Measure menu
also has **Keep on Map**, on by default: turn it off to measure without leaving anything behind —
the measurement shows only on the player's screen while they drag and disappears when they let
go, so it never reaches your map.

The tools only ever draw, so measurements and effects can overlap: a drag on top of one draws a
new one. A drag from the first or last point of a player's own measurement adds a point there
instead, so a measurement can bend around a corner. After an area effect is placed, the toolbar
goes back to **Move**.

What players placed shows on your map at once, in their colour, and they change it with **Move**:

- **Tap** it to select it; its handles appear.
- **Drag** a point to move that point, a measurement's line or an effect's shape to move all of it,
  and an effect's far end to resize and turn it.
- **Delete** it with the bin beside it, or Delete or Backspace. **Esc** deselects.

Players change only what they placed, and area effects coming from a token they control — the
effect's **Source**, which you set in the app. They never change one you locked, and what they
place is always visible and unlocked: hiding and locking are yours. You can change and delete all
of it, on your device or in a web client signed in with the [GM code](#game-master-code).

To hand a measurement or an area effect to a player — or take one back — open it in the app and
pick them under **Players → Created By**; **GM** keeps it yours. Deleting a player hands what they
placed back to you.

### Rolling dice

The web client supports 3D dice. Players can roll from two places:

- **The message log** — type `/roll` and a formula, such as `/roll 1d20+5 [Dagger: attack]`, or tap
  the dice under the box to build one.
- **A character sheet** — tap a roll on the sheet, such as an attack or a check. What can be rolled
  there is up to the game system.

Either way the app rolls, as it rolls everything, and the web client throws 3D dice across the
screen that land on what was rolled. The roll joins the log once they have landed, so the result
isn't read before it is seen.

A sheet opened in a browser tab of its own, outside the web client, throws 3D dice only if the game
system's sheet includes them. The roll reaches the log either way. If you build sheets, see
[3D dice in a browser](/system-development/sheets/#3d-dice-in-a-browser).

Each browser chooses under **Settings → 3D Dice**:

- **Whose dice roll across its screen:** *None*, *Mine only* (the default), *Mine and the GM's* (the
  default in TV mode) or *Everyone's*. The GM's dice are the rolls you make in the app.
- **What the player's own dice are made of:** *Solid*, *Gloss*, *Steel*, *Crystal*, *Marble* or
  *Galaxy*, in the player's colour. Other players' dice show in their colour, in this browser's
  material; yours are solid, in the colour the log marks your messages with. Dice the game system
  colours, such as Daggerheart's Hope and Fear, keep their colour.

A roll of more than 40 dice, or of dice with no shape (a d7), shows only its result. Players' dice
never appear on your screen or on the external display.

## Access

**Settings → Remote Play → Access.**

Signing in tells the app who is at each browser, so it knows whose characters they are and what
they may change. It's one code per person — no accounts, no passwords, nothing to approve.

### Players

**Add Player** creates a player with a code. Hand the code to the player — read it out, or send it.
They type it once on each device they use, and stay signed in there; the same code works on their
phone, tablet and laptop alike.

Tap a player to change their name or colour, or to manage their code:

- **New Code** replaces the code and signs out every device that used the old one. Use it when a
  code got around, or a device is lost.
- **Turn Off Sign-in** signs the player out everywhere and keeps them without a code, until you turn
  it on again.
- **Delete Player** signs them out and removes them.

Under **Characters**, the page lists what the player plays in the campaign you are playing — for a
shared table, the whole party — or says they have no character yet. **Campaign Settings** below the
list opens that campaign's settings, where characters are [given](#player-characters).

Players belong to the app, not to a campaign, so the same player can play in several campaigns.

### Shared table

A touch screen lying on the table that the players share — passing turns around one screen, or
moving their own tokens on it — signs in as a **shared table**. **Add Shared Table** makes one,
with a code like a player's. The table plays the whole party of the campaign you are playing: it
moves every party member's token, with interactions set to *Token*, and changes their sheets. It
sees only what players see, so your stat blocks and hidden pages stay private — unlike the
[GM code](#game-master-code), which shows everything.

There is nothing to assign: the table follows the [party](/guides/campaigns-and-modules/#party), and
each party member keeps their own player for their own phone. To give the table a token that isn't a
party member's, pick it under [Controlled By](#giving-tokens-to-players).

### Player characters

Adding a player gives them a code, not a character. Which character a player plays is set per
campaign, in the campaign's [party](/guides/campaigns-and-modules/#party):

1. Add the player under **Settings → Remote Play → Access**, if you haven't yet.
2. Open **Settings → Current Campaign → Campaign Settings** — or tap the player in **Access** and
   then **Campaign Settings** under **Characters**; for another campaign, the menu on its detail
   screen → **Campaign Settings**.
3. Under **Party**, tap **Add Party Member** and pick the characters from the library, if they
   aren't there yet. Any entity can be a member, so a companion or sidekick can have a player too.
4. Beside each member, open the menu showing **No Player** and pick the player who plays them. A
   player can play several members; each member has one player.
5. Tap **Save**.

The menu appears once at least one player exists, and only beside a member that is in your
library — a member whose entry was deleted can't be given a player. Shared tables aren't offered
there: a [shared table](#shared-table) plays the whole party anyway.

The choice takes effect as you save, also for players already connected. To check who plays what,
tap a player in **Access**: their page lists their characters in the campaign being played. It belongs to that
campaign only: a player plays nobody in a campaign where you haven't picked them, and a character
deleted and imported again loses its player, so pick it once more.

A player signed in then:

- can change their own characters, on their sheets — and only those,
- moves their own characters' tokens, with interactions set to *Token* — the web client knows
  which ones, so there is no token to pick in its settings,
- finds their characters on the server's front page.

### Giving tokens to players

Most tokens on a map — monsters, NPCs, scenery — are moved by you alone, and a player character's
token is moved by whoever plays that character. That is what every token does until you say
otherwise. To hand a token to someone else — a summoned wolf, a hireling, the party's cart, a hero
who is charmed for a fight — edit the token and pick who controls it under **Players → Controlled
By**:

| Option | Who moves it, with interactions set to *Token* |
| --- | --- |
| **Default** | Only you, or the player whose character it is — and a [shared table](#shared-table), for a party member |
| **All Players** | Every player who signed in, shared tables included |
| *a player or shared table* | That one only — even when the token is someone else's character |

**Default** decides from the token's character. The token stands for an entity in the library — the
one it was placed from, shown under **Reference** in the token editor. If that entity is a party
member with a player picked in the [campaign settings](/guides/campaigns-and-modules/#party) of the
campaign you're playing, that player moves the token. Otherwise — a monster, an NPC nobody plays, a
token without a reference, or a character from another campaign's party — only you do. Changing a
member's player in the campaign settings takes effect as you save, also for players already
connected.

Picking **All Players** or a player overrides that, for this token only: other tokens of the same
entity keep **Default**, so giving one summoned wolf to a player doesn't give them every wolf. A
player picked here replaces the character's own player for as long as you leave it — pick
**Default** again to hand the token back.

In the app you move every token, whatever is picked here, and so does a browser signed in with the
GM code, unless interactions are set to *None*.

The section shows once you have added a player. The choice stays with the token, on this device: it
isn't exported with the map, and deleting the player sets the token back to **Default**.

### Guests

Guests watch: they see what players see and never change anything — no moving tokens, no rolls, no
messages. By default anyone who can reach the server is a guest without signing in, which suits a
TV or a second screen showing the map: it never needs a code.

**Turn On Guest Code** lets in only the people you give the code to. From then on a browser without
a code sees nothing until it signs in — with the guest code, a player's or the GM's — and browsers
already watching are asked for one. The code works on any number of devices. **New Code** signs out
every device that used the old one; **Turn Off Guest Code** lets everyone watch again, and devices
signed in with the code stay signed in.

### Game Master code

**Turn On GM Code** gives you a code that signs a device in with full control, like the app itself —
a touch screen lying on the table running the map, say. It is off until you turn it on; turn it off
again when no other device needs it.

### API keys

Tools such as Stream Deck, stream overlays or other apps sign in with an **API key** instead of a
code. **Add API Key** asks for a name and whether the key may only read or also change things, then
shows the key once — copy it into the tool right away. **Revoke** a key to cut the tool off. See the
[Server API](/reference/server-api/authentication/) for how tools use it, and [MCP](/reference/mcp/)
for connecting an AI client such as Claude: the new key's page also shows the MCP address and a
command that adds it to Claude Code.

### The front page

The server's own address — `http://192.168.1.42:8080/`, without `/client/` — is a small front page.
It opens the web client, and a player who signs in there sees their characters and opens their
sheets directly, already signed in. The web client and the front page share the sign-in, so signing
in on one signs in the other.

### Join links

A link can carry a code, so a player only taps it: add `#code=` and the code to the web client's
address from [Local Access](#3-share-the-address), as in `http://192.168.1.42:8080/client/#code=FLK-DRP`
— or to the front page's, `http://192.168.1.42:8080/#code=FLK-DRP`. Opening it signs that device
in, as typing the code would, and the code disappears from the address bar so it isn't bookmarked.
A link opened on a device signed in as someone else switches it to the link's player.

The link holds the code itself, so treat it like the code: **New Code** makes every link with the
old code stop working. The address in it changes when your device gets a new one from the router;
the code keeps working either way. A guest link for a TV adds `?runMode=tv` before the `#`.

### Things to know

- **The connection isn't encrypted.** Codes keep out people who stumble on the address, but anyone
  who can watch your network could read them. Over the internet, treat what players can see as
  public.
- **What players see.** Players, shared tables and guests see everything in your library, campaigns and modules
  except what you hide from them — [entries](/guides/library/#hiding-entries-from-players),
  [pages, groups, maps and whole modules](/guides/campaigns-and-modules/#hiding-content-from-players)
  — and types the game system hides, plus their own characters. Hidden things stay out of their
  lists and pickers, and their pages and sheets don't open for them. With a web client you host
  yourself rather than the one the app serves, hidden pages don't open on a GM's browser either.

## Playing over the internet

A local address is unreachable from outside your home network, so the connection has to be let
through your router. The app tries to arrange that itself.

1. Open **Settings → Remote Play → Web Server → Public Access**. The address is looked up when the
   screen opens, so give it a moment to appear.
2. Check **UPnP Port Forwarding**. When it reports success, the router has opened the port for you
   and the public client URL is ready to hand out.
3. If it did not, forward the port by hand on your router — the default is **8080**, and it must
   point at the local IP address shown under Local Access. [portforward.com](https://portforward.com)
   has instructions for most routers, otherwise consult your router's manual.

Two things are worth knowing before you troubleshoot for an hour:

- **Some connections cannot be port-forwarded at all.** If your provider puts you behind carrier-grade
  NAT — common on mobile and some cable connections — no amount of router configuration will help,
  because the address the world sees is not yours. Enabling **IPv6** in
  [Server Settings](/settings/remote-play/#ipv6) sometimes works around this if every player also
  has IPv6.
- **The address can change.** Most home connections get a dynamic public address, so the public URL
  from last week's session may not be this week's. Re-check it each time.

## Troubleshooting

### The link does not open at all

Check, in this order:

1. The server is still **Enabled** — it stops when you switch it off, and nothing else turns it on.
2. A web client version is installed. With none installed there is a server but no page to serve.
3. Players are using the **client URL** ending in `/client/`, not the bare server URL.
4. For local play, players are on the same Wi-Fi — a phone that fell back to cellular is off the
   network.

### The browser turns the address into `https://`

The server speaks plain HTTP, so a browser that upgrades the address to `https` will fail to
connect. Have the player type the `http://` address in full, and if the browser still rewrites it,
try a private/incognito window or clear the site data for that address.

### A hidden page says Not Found on a GM device

The browser lost its sign-in for pages, which happens when cookies are cleared. Open
**Settings** in the web client, **Sign Out**, and sign in again with the GM code. With a web
client you host yourself, hidden pages and entries never open in a browser; use the app.

### The web client keeps asking for the code

The code was replaced or turned off since the device signed in, or the player was deleted. Hand the
player their current code from **Access**.

### It says it is disconnected, or players drop mid-session

The server restarts when the app has been in the background for more than a few seconds, and clients
reconnect after that. Leaving Encounter+ in the foreground on the DM device keeps the session
stable; on iPad, a split-screen app running beside it is still foreground.

If a client stays disconnected, switch the web server off and on again and have the player reload the
page.

### A change I made in settings has no effect

Everything under **Server Settings** — port, IPv6, UPnP — is read when the server starts. Toggle
**Enabled** off and on again to apply it, then have players reconnect.

### Tokens are missing or stale

Move the token on your device to force a refresh. If that does not do it, restart the server and have
the players reload.

### Which browsers work?

Any current browser. Safari and Chrome get the most testing; Firefox and Edge are fine. On phones,
landscape gives players a usable amount of map.

## Known limitations

- There is no way to kick a connected player, and no per-game password.
- Tokens can pass through walls unless restricted movement is enabled on the map.
- Markers on the DM layer are not visible to players.
- Players can't set an area effect's source or reference, and can't place cylinders; you can, in
  the app.

## Still stuck?

Ask on our [Discord](https://discord.gg/psWk84h) or on
[r/EncounterPlus](https://www.reddit.com/r/EncounterPlus/).
