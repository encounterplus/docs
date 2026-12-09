---
title: Remote Play Settings
description: The built-in web server, the web client, and what connected players are allowed to interact with.
---

**Settings → Remote Play.**

The whole section requires a **Premium subscription**; without it these rows are not shown. For
setting up a remote session end to end — including troubleshooting — see the
[Remote Play guide](/guides/remote-play/).

## Web Server

The row shows *Enabled* or *Disabled*; tapping it opens the web server screen.

### Enabled

Starts and stops the built-in server. Off by default.

While it is running, the screen gains the access sections described below.

### Local Access

The address to hand to players on the same network. Tapping it opens the full address, ready to be
shared.

### Public Access

The address to hand to players over the internet, plus the status of **UPnP Port Forwarding**.

The address is looked up when the screen opens, so it may take a moment to appear; the row stays
disabled until it does.

:::note
You probably need to enable port forwarding or UPnP on your router to make this work.
:::

### Network Interfaces

Lists the network interfaces the device has, so you can tell which address corresponds to which
connection when a device is on more than one network.

## Server Settings

Reached from the web server screen. **A server restart is required** for changes here to take
effect — switch **Enabled** off and on again.

### Port

The port the server listens on. **8080** by default.

Change it only if something else on the device already uses that port, or your network requires it.
The port is part of the address your players connect to.

### IPv6

Serves over IPv6 as well as IPv4. Off by default.

### UPnP Port Forwarding

Asks the router to open the port automatically. On by default.

It works only if your router supports UPnP and has it enabled. When it does not, the port must be
forwarded by hand — the Public Access section shows the current status.

## Web Client

The row shows the installed client version, or *None*. Tapping it opens the client manager, where
you can install the web client, update it when a new release is available, browse other releases, or
delete the installed copy.

The web client is the page your players open in their browser, so a copy must be installed for
remote play to work. It is versioned separately from the app and downloaded on demand, so this is
the one part of remote play that needs an internet connection — install or update it before a
session, not during one.

## Access

Who may connect, and what they may do. The row shows how guests get in: *Open to Guests*, or
*Guest Code* once the guest code is on. Changes apply at once, without a server restart, and work whether the server is
running or not. For how it fits together, see
[Access](/guides/remote-play/#access).

| Section | What it holds |
| --- | --- |
| **Guests** | Guests watch and never change anything. Without a code anyone may watch (the default); **Turn On Guest Code** lets in only the people you give it to, with **New Code** and **Turn Off Guest Code** once it is on |
| **Players** | A row per player and [shared table](/guides/remote-play/#shared-table) with its code; **Add Player** and **Add Shared Table** make one. Tap one to change its name or colour, copy its code, get a **New Code**, **Turn Off Sign-in**, or delete it, and to see its characters in the campaign being played, with a link to **Campaign Settings** |
| **Game Master** | A code that signs a device in with full control; off until you **Turn On GM Code** |
| **API Keys** | Keys for tools and integrations, each read-only or read & write, for the REST API, the WebSocket and MCP alike; shown once when created, and revoked here |

Adding a player doesn't give them a character: which character each player plays is picked per
campaign, beside each party member in **Campaign Settings** — see
[Player characters](/guides/remote-play/#player-characters). A player's page shows what they play
in the campaign being played, and links to its **Campaign Settings**.

A new code, turning sign-in off, deleting a player and revoking a key all sign the affected devices
out at once. Turning the guest code on closes browsers watching without one, which then ask for a
code; turning it off signs nobody out.

## Interactions

What connected players are allowed to move.

| Option | Effect |
| --- | --- |
| **All** | No restrictions, be careful! |
| **Token** | Players move their characters' tokens, and tokens given to them. |
| **None** | No interactions. |

*Token* is the usual choice: each signed-in player moves the tokens of the characters you gave them
in the [campaign settings](/guides/campaigns-and-modules/#party), and tokens you
[give them](/guides/remote-play/#giving-tokens-to-players), and nothing else; a
[shared table](/guides/remote-play/#shared-table) moves the whole party's. Guests only watch.
