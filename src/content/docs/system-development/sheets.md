---
title: Character Sheets
description: Interactive sheets for system authors — static web apps that follow an entity and change it, in the app and in a browser, through the sheet SDK.
---

:::caution[Preview]
Sheets are a preview, meant for system authors for now. The sheet protocol, the SDK, `sheet.json`
and [model schemas](/system-development/schemas/) are not a stable public interface yet: they can
change between releases without a deprecation period, so expect to adjust your sheet when the app
updates. The protocol and the SDK already carry a version; see [Compatibility](#compatibility).
:::

A **sheet** is a small web app that shows one entity and lets the user change it. It lives in your
system's `sheets/<id>/` folder, and opens at the same address in the app and in a browser:
`/sheets/<id>/?id=<entity-id>`.

A sheet is plain files, so any tool that produces HTML and JavaScript works. The app gives it two
things:

- **The entity, live.** The sheet gets the entity as the app stores it, plus everything your
  [transforms](/system-development/views/#computed-attributes) compute, and an update whenever
  anyone changes it: a form, the combat bar, another browser.
- **Checked writes.** The sheet sends changes as small operations, and the app checks each one
  against the entity type's [model schema](/system-development/schemas/). Your sheet can't store
  something the schema doesn't allow.

The **sheet SDK**, `ep.js`, is the easy way to use both. It is optional: everything it does goes
through the [WebSocket protocol](/reference/server-api/websocket/#entity-subscriptions), which a sheet can
speak without it.

Before you start, give the entity type a [model schema](/system-development/schemas/). A sheet
without one can read the entity, but every write is refused.

## Sheet or template?

A [view template](/system-development/views/#the-html-renderer) is rendered by the app, once, with
everything it needs. A sheet is drawn in the page, and changes as the entity changes.

| Use | When |
| --- | --- |
| A template | The view mostly displays. It can still bind a few live values, see [Templates](#in-a-template) |
| A sheet | The view is mostly inputs, tabs and rules, and should feel like an app |

Both open in the app and in a browser, which [native views](/system-development/views/#which-renderer)
don't.

The two work well together. An entity type can open as a small GM card with a button to its sheet,
which is how the Dragonbane system does it.

## A first sheet

This sheet needs no build step: one file, in `sheets/default/`.

```html title="sheets/default/index.html"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Character</title>
  <link href="/systems/my-system/styles/default.css" rel="stylesheet">
</head>
<body>
  <main id="sheet" hidden>
    <h1 data-text="name"></h1>
    <label>Hit points <input type="number" min="0" data-bind="data.hp.current"></label>
    <progress data-bar="data.hp.current" data-max="view.data.hp.maximum"></progress>
    <p><a href="/roll/1d20/Awareness">Roll Awareness</a></p>
  </main>
  <p id="message" hidden></p>

  <script src="/_app/js/ep.js"></script>
  <script src="/_app/js/ep-ui.js"></script>
  <script>
    const character = EP.entity

    function explain(text) {
      const message = document.getElementById('message')
      message.textContent = text
      message.hidden = false
    }

    if (character) {
      character.addEventListener('error', (event) => {
        explain(`Not saved: ${event.detail.errors.map((error) => error.message).join('; ')}`)
      })
      character.connect().then(
        () => {
          EP.bind(document, character)
          document.getElementById('sheet').hidden = false
        },
        (error) => explain(error.message)
      )
    } else {
      explain('The address needs ?id=<entity-id>.')
    }
  </script>
</body>
</html>
```

Then tell the entity type to open it, in `config.json`:

```json
{
  "entities": {
    "Character": {
      "view": { "renderer": "sheet" }
    }
  }
}
```

Reload the system and open a character. The input writes `data.hp.current`, the bar follows it, and
the link rolls in the app's dice roller, or in the shared log in a browser. Change the value in the
character's form and the sheet follows.

## Connecting a sheet to an entity type

Two keys in an entity type's [configuration](/system-development/config/#per-entity-configuration)
decide what a type opens as:

| `view` | Opens as |
| --- | --- |
| `{ "renderer": "sheet" }` | The sheet in `sheets/default/` |
| `{ "renderer": "sheet", "sheet": "hero" }` | The sheet in `sheets/hero/` |
| `{ "renderer": "html", "sheet": "hero" }` | Its template, which links to the sheet through `env.sheetURL` |

A template's link is an ordinary one, and the app opens it over the card:

```html
{% if env.sheetURL %}<a href="{{ env.sheetURL }}">Open sheet</a>{% endif %}
```

Users can change this per entity type under **System Settings → Sheets**, which lists the sheets
that can show the type. In a browser, every sheet opens at its own address, and an entity's
reference (`/hero/brin`) redirects to its sheet when its type opens as one.

### `sheet.json`

A file beside the sheet, with optional keys. A sheet with none of these needs no file at all.

```json
{
  "root": "dist",
  "api": 1,
  "entities": ["Hero"]
}
```

| Key | Default | Meaning |
| --- | --- | --- |
| `root` | the sheet's folder | The folder the sheet's address serves. Nothing outside it is reached through `/sheets/<id>/`, but your system's folder is served too, at `/systems/<id>/`, so keep nothing secret in it |
| `api` | `1` | The protocol version the sheet was written for |
| `entities` | any | The entity kinds it can show, as definitions name them. System Settings lists the sheet only for these |

A sheet is **unavailable** when its `api` is one this app doesn't speak, when `root` isn't a folder
inside the sheet, or when a value has the wrong type. It serves nothing, and the reason is in the
app's log.

:::tip
A sheet with a build step should always name its `root`. Without it, the app serves the whole
folder, sources included.
:::

## The store

`EP.entity` is the entity the sheet shows, as a **store**, or `null` when the address names none.
A sheet shows and changes this one entity. It changes the entity itself, never a combatant: a
[standalone](/system-development/entities/#behavior-flags) type such as a character keeps the two
in step, but for other types each combatant keeps state of its own, which a sheet doesn't change.

`connect()` resolves once the store has the entity, so start your sheet there. In the app that is
at once, because the app hands the sheet its first state before the page loads, and the sheet draws
in its first frame. In a browser it waits for the app to answer. It rejects when the entity doesn't
exist or the app can't be reached.

```js
const hero = await EP.entity.connect()

hero.subscribe(({ model, view, pending, status }) => {
  // called at once, and after every change
})
```

Each change gives you a new, frozen **snapshot**:

| Field | Holds |
| --- | --- |
| `model` | The entity as stored, with your waiting changes applied. This is what you write to |
| `view` | The model with your transforms' computed values laid over it. This is what you display |
| `pending` | How many of your writes the app hasn't confirmed yet |
| `status` | `connecting`, `connected` or `disconnected` |

The rule of thumb: **inputs bind to the model, displays read the view.** A hero's stored hit points
are `data.hp.current`, and a computed maximum is `view.data.hp.maximum`.

`subscribe` is the standard store contract, so frameworks use the store directly:

```js
// Svelte: $hero in a component, nothing else needed

// React
const snapshot = useSyncExternalStore(hero.subscribe, () => hero.snapshot)
```

### Reading values

`get` reads a value by path, from the model, or from the view with a `view.` prefix:

```js
hero.get('name')
hero.get('data.hp.current')
hero.get('view.data.damageBonus')
hero.get('data.weapons[0].name')    // a list item by position
hero.get('data.items[k3x9].weight') // by id, in a list with ids
```

Read the entity's id from the store, `hero.id`.

`hero.env` is the view's environment: `dataURL`, `systemURL`, `theme` and `styles`. Image paths in
content are relative, so `hero.resolvePath(hero.get('image'))` gives the address the page can load.
`hero.client` says where the sheet runs, `app` or `browser`, for the few things that differ between
them; see [In the app and in a browser](#in-the-app-and-in-a-browser).

### What the model holds

`model` is the entity as the app stores it, nothing computed and nothing left out: the app's own
fields (`name`, `image`, `tags`, `notes`…) beside your system's `data`. Every stored key is there to
read, whether or not your schema declares it; the schema decides only what a sheet can write. A
link to another object is its id: `combatantId` is the entity's combatant, and having one doesn't
mean the entity is in combat.

What is computed is in `view` only: your transforms' values, and a few the app adds — `reference`
(the entity's address, `/hero/brin`), `location` (its module or campaign), and the display strings
`source`, `sourceFormatted`, `locationFormatted` and `footer`.

## Writing

A sheet writes under `data.…`, and there only what the
[model schema](/system-development/schemas/) declares. A key the schema doesn't declare can still be
read, but a write to it is refused, even though the entity's form saves it. Beside `data`, two of
the app's own fields can be set: `name`, which can't be empty, and `notes`. Each write returns a
promise that resolves when the app has applied it, and rejects when it fails.

```js
await hero.set('data.hp.current', 7)
await hero.increment('data.hp.current', -3)
await hero.remove('data.conditions.dazed')
await hero.insert('data.notes', { text: 'Owes the guild' })
await hero.move('data.weapons[2]', 0)
await hero.set('name', 'Brin the Bold')

// several changes at once, applied whole or not at all
await hero.update((data) => {
  data.hp.current = data.hp.maximum
  data.rest.round = false
})
```

`update` gives you a copy of `data` to change, and sends what you changed. A batch is applied whole
or not at all, so use it whenever two values must change together.

`increment` changes a number by an amount, and is the one to use for anything counted up or down —
hit points, ammunition, coins. `set` writes the value your sheet worked out from what it last saw,
so when two people change the same number at once, one change is lost; `increment` is applied by the
app to the value it holds, so both count. The result stays within the schema's `min` and `max`
rather than being refused, and a value that isn't there counts from 0. Until the app answers, the
sheet shows the plain sum.

Renaming changes the entity's name only. Its address (`/hero/brin`) stays as it is, so links to it,
copies of it and its tokens keep working.

**Any write can be refused** — by the schema today, and by permissions once the app has them — so a
sheet handles refusals once. The sheet shows a write at once, before the app answers. If the app
refuses it, the value goes back and the store reports why. Listening once, at the top of your
sheet, covers every write:

```js
hero.addEventListener('error', (event) => {
  showMessage(event.detail.errors.map((error) => error.message).join('; '))
})
```

With that listener in place, a write needs no `catch` of its own: a refused write nobody awaits is
reported there and nowhere else. `await` a write, or chain `.catch`, only where your code has
something to do when that one write fails.

Each error has a `message`, a `code`, and the failing op's `index` and `path`; the codes are listed
under [Entity subscriptions](/reference/server-api/websocket/#entity-subscriptions). The store also dispatches
`deleted` when the entity is deleted.

### Without a connection

Nothing waits for a connection. A write made while the sheet has none is refused at once, with the
code `disconnected`, and never shows; nothing is sent later. `EP.field` and `EP.bind` disable their
inputs from the moment the connection goes until the entity's state arrives again. Disable your own
controls while `status` is `disconnected`; a write in the moment between reconnecting and the state
arriving is refused as well.

A write that was on its way when the connection went, or that the app didn't answer within ten
seconds, fails with `disconnected` or `timeout`. Its value goes back, but the app may have applied
it, and the next state shows what happened. The SDK never sends a write again, so a sheet that
retries one decides for itself that doing it twice is safe.

In the app the connection is the web view itself, so this happens only in a browser.

In a browser the SDK reconnects by itself while a store follows its entity. It tries again half a
second to a second after the connection goes, and waits twice as long after each attempt that
fails, up to 30 seconds. When the browser comes back online, or the page is shown again, it tries
at once. A connection can look open when it is gone, after a phone wakes up or the network changes,
so a page shown again after 10 seconds or more asks the app for its entity once more. Without an
answer within five seconds the SDK closes the connection and reconnects. Each time it reconnects,
the store subscribes again and the entity's state arrives in full.

### Inputs

`EP.field` binds one input, select or text area to a model path. It returns what a Svelte action
returns, so it works directly with `use:`:

```svelte
<input type="number" use:EP.field={{ store: hero, path: 'data.hp.current' }}>
```

Elsewhere, call it yourself and call `destroy()` when the element goes:

```js
const field = EP.field(element, { store: hero, path: 'data.hp.current' })
```

The field shows the value and writes on `change`:

| Input | Writes |
| --- | --- |
| Checkbox | `true` or `false` |
| Radio | Its `value`, when picked |
| Number, range | A number |
| Anything else | Its text |
| Emptied | Removes the key |

An input someone is typing in is left alone until it loses focus, and a refused write puts the
stored value back. While there is no connection the input is disabled.

### In a template

`EP.bind` connects the markup a [template](/system-development/views/#the-html-renderer) already rendered,
which suits a card with a few live values. Load `ep.js` in the template, and mark up what is live:

```html
<h2 data-text="name">{{ name }}</h2>
<input type="number" data-bind="data.hp.current" value="{{ data.hp.current }}">
<span data-text="data.kin" data-label="Kin"></span>

<script src="/_app/js/ep.js"></script>
<script>
  EP.configure({ labels: false })
  EP.bind(document, EP.entity, { refresh: 'main' })
</script>
```

| Attribute | Does |
| --- | --- |
| `data-bind="data.…"` | An input, as `EP.field` binds one |
| `data-text="path"` | Shows the value as text; with `data-label="Enum"`, its label |
| `data-count="data.…"` | Draws a count across the checkboxes inside. `data-max="path"` disables those past the maximum |
| `data-bar="path"` | With `data-max="path"`: sets `value` and `max` of a `<progress>` or `<meter>`, else the `--value`, `--max` and `--ratio` CSS variables |

Values the template rendered stay until the first state arrives. With `refresh`, a change made
elsewhere that no bound element shows, such as a weapon added on the sheet, renders that part of the
page again from the server. The view's own writes never do.

Templates get no starting state, since they are rendered with the entity.

## The library, dice and text

### Picking from the library

`EP.pick` lets the user choose a library entry. `embed` adds a copy of it to the entity, with the
listed keys of its data; the app makes the copy and checks it like any write.

```js
const axe = await EP.pick({ entity: 'Item' })   // null when cancelled
if (axe) {
  await hero.embed('data.weapons', axe, ['skill', 'damage'])
}

const several = await EP.pick({ entity: 'Item', multiple: true })
```

When the entry links to others in a list its schema marks with
[`copyFrom`](/system-development/schemas/#links-that-are-filled-in), such as the spells an item
grants, the copy has them filled in. An `insert` into a marked list fills in the item the same way,
so `{ name, reference }` is enough to add one.

`entity` is the kind as your definitions name it, and includes the kinds extending it. In the app,
`EP.pick` shows the app's library list. In a browser it needs `ep-ui.js` or your own picker; see
[Optional scripts](#optional-scripts).

### Listing the library

A sheet that draws its own picker — a dialog, a dropdown, the spells a class can learn — lists
entries with `EP.query`. It resolves with one page of entries and how many match in all:

```js
const { entries, total } = await EP.query({
  entity: 'Item',
  search: 'a',                                                  // part of the name
  where: { type: 'weapon', 'data.skill': ['axes', 'swords'] },  // equal to a value, or one of a list
  sort: '-data.weight',                                         // a path; - for descending
  keys: ['data.skill', 'data.weight'],                          // data each entry carries
  limit: 20,                                                    // 50 by default, at most 200
  offset: 0
})
for (const entry of entries) {
  console.log(entry.name, entry.data?.skill, entry.image)
}
```

Each entry is `{ id, name, kind, type?, reference, source?, detail?, image?, icon?, tags?,
visibility?, data?, view? }`, the same as `EP.pick` gives, so `embed` takes it as it is. `image` is an address the page
can use as it is, in the app and in a browser; `data` holds the `keys` you asked for, at their
paths. `ids` lists only the entries you name, for showing what the sheet already holds.

`keys` can also ask for values the app computes, with a `view.` prefix: `view.data.evasion` is
evasion with its modifiers applied. They arrive in the entry's `view`, apart from the stored values
in `data`, so you can tell which is which; `embed` copies stored values only. Computed values are
worked out for the page answered, so `where` and `sort` read stored values only.

`keys: 'list'` asks for the paths your system's `filters.json` filters, groups and sorts that kind
by — the columns the app's own library list works with. It suits a picker that should show useful
values without naming them, such as one shared across systems; it can sit among paths too,
`keys: ['list', 'data.price']`.

Every entry also carries `detail`, the line under its name in the app's own library list — your
`config.json`'s `entities.<Kind>.collection.detail`, rendered — so a picker's second line matches the
app's without asking for it.

`where` reads `name`, `type`, `kind`, `source`, `tags` and anything under `data.`, and an entry is
kept when every path holds the value given, or one of the list given; a list the entry holds, like
`tags`, matches when any of its items does. For anything else, give a path operators, which must
all hold:

```js
where: {
  'data.level': { gte: 1, lte: 3 },        // numbers: lt, lte, gt, gte
  'data.school': { nin: ['necromancy'] },  // not equal: ne for one value, nin for a list
  'data.ritual': { exists: true }          // has a value, or has none with false
}
```

`null`, `''` and `[]` count as no value, which never equals anything, so `ne` and `nin` keep
entries without one; add `exists: true` when they shouldn't. It is plain data, not an expression,
and a query the app can't read rejects with an `EP.Error` saying why. The details are under
[Where operators](/reference/server-api/websocket/#where-operators).

### Rolling dice

A link to `/roll/<dice>/<name>` rolls, and is the simplest way:

```html
<a href="/roll/1d20/Awareness">Roll Awareness</a>
<a href="/roll/2d6%2B3/Longsword/damage">Damage</a>
```

Encode the formula, since `+` and spaces must survive the address. Text the app rendered from
Markdown already has such links. The optional last part is the roll's type: `attack`, `damage`,
`heal`, `check` or `save`. With `ep-ui.js`, a right-click or a long press on a link opens its menu
(see [Roll menus](#roll-menus)).

When the sheet needs the result, call `EP.roll`:

```js
const roll = await EP.roll('1d12[Hope] + 1d12[Fear] + 2', { label: 'Action', type: 'check' })
if (roll) {
  const hope = roll.dice.find((group) => group.label === 'Hope')
  console.log(roll.result, hope.result, roll.outcome?.id)   // 17, 9, 'hope'
}
```

Each dice term is a group of its own in `roll.dice`, and a [label](/reference/dice-expressions/#labelled-terms)
finds it whatever the formula's order. When the system declares outcomes
([`dice.outcomes`](/system-development/config/#dice)), the roll carries the one it gave as
`roll.outcome`, which the log shows too: branch on its `id`, and apply what follows from it — the
app only names it.

A roll against a number writes it as the formula's [target](/reference/dice-expressions/#targets),
so the app reads the outcome rather than the sheet:

```js
const roll = await EP.roll(`1d100 <= ${skill}`, { label: 'Spot Hidden', type: 'check' })
// roll.target is the skill, roll.outcome.id 'hard' with Call of Cthulhu's rules,
// else 'success' or 'failure'
```

The system's [own dice](/system-development/config/#dice-types) roll the same way, written by id,
and the roll counts the symbols their sides show as `roll.symbols`; each group says which die it is
and each die which side it landed on (see [Rolling dice](/reference/server-api/websocket/#rolling-dice)):

```js
const roll = await EP.roll('2dA + 1dP', { label: 'Pilot' })
// roll.symbols { success: 2, advantage: 1 }; roll.dice[0].die 'A', roll.dice[0].rolls[0].side 7
```

`ep-ui.js` shows the symbols in its banner, and the log shows them after the result.

It rejects when the formula has nothing to roll at its start. Text after what the app can read is
ignored, as in roll links: `roll.formula` is what was rolled, written back as it was read, so a
sheet that builds formulas can compare it with what it sent. The roll reaches the shared log unless
it is private. In the app, the dice roller shows the roll and `roll` is the first result to finish;
rolling again in the same roller is the user's own. It is `null` when the user closed the roller
first, or something else was already showing. So a sheet always needs a way forward without a
result. In a browser the app rolls without showing anything on its screen, and the result goes to
`onRoll` (`ep-ui.js` shows it in a banner).

`mode: 'private'` (or `'public'`) overrides the app's roll mode in the app; a browser's rolls are
always public for now. In the app the roll is for the entity the view shows, as its combatant is
named when it has one.

#### 3D dice in a browser

In a browser, `EP.roll` throws the roll's dice across the screen and resolves once they have
landed, so a sheet that shows the result shows it after the dice:

- **In the web client's windows**, the sheet hands the roll to the web client, which throws the
  dice over the whole client, as its own rolls are thrown, in the player's material and colour. The
  roll joins the web client's log once they land, so `onRoll` isn't called and `ep-ui.js` shows no
  banner. When the player chose to see no dice, the banner shows as before.
- **In a tab of its own**, add `/_app/js/ep-dice.js` after `ep.js`, and the sheet throws the dice
  itself, then calls `onRoll`. It uses the material and colour the web client keeps for the app's
  address, else solid grey; a signed-in player's colour comes first. Without the script no dice
  show.

The dice land on what the app rolled: they only show the result, never decide it. The system's own
dice are drawn as its [`dice.types`](/system-development/config/#dice-types) say, labels and
images. A roll of dice with no shape (`1d7`), or of more than 40 dice, shows only its result. A sheet whose `roller` threw
its own dice throws none again, and `EP.configure({ dice: false })` throws none at all.

#### Roll menus

With `ep-ui.js` loaded, a roll link (`/roll/…`) has a menu: a right-click, or a long press on a
touch screen, the same in the app and in a browser. Templates that write `{{ runtime }}` get it
without a script tag (see [The HTML renderer](/system-development/views/#the-html-renderer)). The app says what it lists: the plain roll,
then the system's [roll options](/system-development/config/#dice) that apply to the link's roll —
Daggerheart's advantage and disadvantage, D&D's advantage and critical damage — and in the app's own
views the GM's roll in the other roll mode and *Customize…*. Each item rolls a formula of its own,
so a sheet needs no code for them. *Customize…* opens the app's advanced dice roller and never
reaches the sheet: what the GM rolls there is theirs.

A choice reaches the link as a cancelable `ep-roll` event, `detail: { formula, label, type, option,
mode? }`, `formula` being what the item rolls. A link the sheet rolls itself — to apply what the
roll's outcome gives — cancels it and rolls that formula:

```js
link.addEventListener('ep-roll', (event) => {
  event.preventDefault()
  rollAction(event.detail.formula, event.detail.mode)
})
```

Left alone, the item is `EP.roll` of its formula. A sheet can add items of its own after the app's
with `rollItems`, which it then handles in `ep-roll` (left alone, they do nothing):

```js
EP.configure({
  rollItems: (link, roll) => link.closest('[data-action]') ? [{ id: 'spend-hope', label: 'Spend Hope' }] : []
})
```

A view with a menu of its own leaves `ep-ui.js` out and uses `EP.rollOptions(link)` and
`EP.rollLink(link, item)`.

#### Game resources

A sheet changes the campaign's [game resources](/system-development/config/#game-resources) — the
GM's Fear in Daggerheart — with `EP.adjustResource` and `EP.setResource`:

```js
const roll = await EP.roll('1d12[Hope] + 1d12[Fear] + 2', { label: 'Agility' })
if (roll?.outcome?.id === 'fear') {
  await EP.adjustResource('fear', 1)   // { id: 'fear', label: 'Fear', min: 0, max: 12, value: 5, … }
}
```

`adjustResource` changes the value by a whole number and `setResource` sets it; both keep it within
the resource's range and resolve with the resource as it is now. The app applies the change to the
value it holds, so two players adding at once both count. In a browser only resources the players
see can be changed; any other id rejects, as does a call with no campaign being played. A call
without a connection rejects with `disconnected` and is never sent later.

To show them, read `EP.resources`, a store of the resources the view may see: the players' in a
browser, all of them in the app. It starts following when something subscribes, and the app sends
the list again after every change, whoever made it — the GM's bottom bar, another sheet, this one.

```js
EP.resources.subscribe((list) => {
  // called at once — with an empty list until the app answers — and after every change
  const fear = list.find((resource) => resource.id === 'fear')
  fearCounter.textContent = fear ? `${fear.value} / ${fear.max}` : ''
})

EP.resources.get('fear')?.value   // the last value received
```

It follows the store contract, so in Svelte `const resources = EP.resources` reads as `$resources`.
The list is empty when no campaign is being played. A countdown the players don't see yet, at 0, is
left out of a browser's list, so `adjustResource` resolves with `null` when it takes one there.

#### Your own dice

A sheet with its own dice — 3D dice in the page — throws them itself and lets the app do the
rest. Pass a `roller`, and `EP.roll` calls it before asking the app:

```js
EP.configure({
  roller: async ({ formula, label, type }) => {
    const faces = await myDice.throw(formula)   // [[4, 17], [3]] for 2d20kh1 + 1d6
    return faces                                // or null when the user cancels
  }
})
const roll = await EP.roll('2d20kh1 + 1d6', { label: 'Longsword', type: 'attack' })
// roll.result is 20, roll.clientThrown is true
```

The roller gives one list of faces per dice term, in the formula's order, each holding every die
thrown for that term in the order thrown — including the extra dice of an explosion (`!`) or a
reroll (`r`), which the app takes from the end of the term's list. A term of the system's
[own dice](/system-development/config/#dice-types) gives the sides its dice landed on, `1…N` in the
order the system lists them, never their values; a percentile term with
[bonus or penalty dice](/reference/dice-expressions/#bonus-and-penalty-dice), `1d100b1`, gives one
whole result per tens die, its own first (see [Rolling dice](/reference/server-api/websocket/#rolling-dice)).
The app checks the faces,
computes the result with the formula's modifiers, logs it marked as the client's dice, and
`EP.roll` resolves with it, `clientThrown: true`. Faces that don't fit the formula reject. A roller
that returns `null` resolves `EP.roll` with `null` and sends nothing. This works the same in the app
and in a browser.

`dice` has one group per dice term, in the formula's order, so `1d12+1d12` keeps the two dice apart
where `2d12` would add them up. Each group is `{ formula, faces, result, rolls }`, and `rolls` holds
every die thrown as `{ value }`, with `dropped: true` on one that doesn't count: the lower die of
`2d20kh1`, a reroll, a failure. A group with dice to draw also has `thrown`, the dice for a 3D
renderer (see [Rolling dice](/reference/server-api/websocket/#rolling-dice) in the protocol).
`detail` is the roll as text, for showing; don't read values out of it.

### Text

The system's strings and enum labels come with the first state:

```js
EP.t('Common.HitPoints')    // from lang/, in the system's language
EP.label('Kin', 'elf')      // an enum key's label
```

A view that uses neither saves the transfer with `EP.configure({ labels: false })`, before it
connects.

### Asking first

`EP.confirm` asks the user before a change they can't take back, such as removing a list entry. It
resolves `true` when they take the action.

```js
if (await EP.confirm(`Remove ${item.name}?`, { action: 'Remove', destructive: true })) {
  await hero.remove(`data.items[${item.id}]`)
}
```

`action` names the button that takes it (`OK` by default), and `destructive` marks an action that
removes something. `EP.confirm` shows `ep-ui.js`'s dialog, or your own `confirmer`, the same in the
app and in a browser. Without either it falls back to the page's `confirm`, which the app shows as
its own alert, with Cancel and OK, and a browser in its own style.

### Opening things

`EP.open('/item/broadsword')` opens a reference the way a link to it would: the app shows its card
over the sheet, the web client opens it in a floating window of its own, and a browser tab goes to
it. A plain `<a href="/item/broadsword">` does the same, so a link is usually enough. In a browser
tab of its own the sheet is left behind, so give the link `target="_blank"` if the sheet should stay
open there (the web client then leaves it to the browser too). `EP.open(reference, { title })` names
the window; a link's window is named by its text.

#### Links in the web client's windows

The web client shows sheets, stat blocks and other views in floating windows. When a page in one
loads `ep.js` — every sheet that uses the SDK, and every template through
[`{{ runtime }}`](/system-development/views/#the-html-renderer) — a plain click on a link to a reference opens the
reference in a new window, and the sheet stays where it is. Only the address decides, so links
written in Markdown work as well as your own markup. These are references:

- `/<label>/<name>` and `/<label>/<name>/<source>`, such as `/item/axe`, `/monster/goblin/mm`,
  `/entity/<id>`, `/table/wild-magic` or `/page/intro`, with or without a query
- `/module/<slug>/page/<slug>`, and the same under `campaign` and `system`

Everything else stays a link: files (anything with an extension), the sheet's own files and pages
(`/sheets/…`), a page's own address and links between pages (`/modules/…`), `/roll/` links, other
sites, and anchors in the page. So do middle clicks and clicks with a modifier key, links with a
`target` other than `_self` or with `download`, and any click your own code has already handled
with `preventDefault()` (a router's, for example): the SDK looks at the click last, after every
listener of the page, and never stops it from reaching them.

Two attributes change it, on a link or on anything around it, and the nearest one decides:

| Attribute | What it does |
| --- | --- |
| `data-ep-navigate` | Keeps links links. On `<html>` it turns the behaviour off for the whole page. |
| `data-ep-reference` | Opens a link to any address on the app's server in a window, whatever its form. |

```html
<nav data-ep-navigate>
  <a href="/item/axe">Equipment</a>       <!-- a link -->
  <a href="/spell/light" data-ep-reference>Light</a>   <!-- a window: the nearer marker -->
</nav>
```

A sheet that builds its markup in script can turn it off with
`EP.configure({ referenceLinks: false })` instead. In the app's web views and in a browser tab of
their own, nothing changes: the app follows links into its cards, a tab follows them.

A window showing an entry or a table, such as a token's stat block or an item opened from a sheet,
fits its height to the page once it has loaded, as the app fits its cards: no taller than it
opened, and only the first time, until it is moved or resized. It shows only once it has, or
shortly after the page loaded if no height comes. It measures the height of `<html>`,
so a stylesheet that stretches the page to its frame (`min-height: 100vh` on `body`) keeps the
window at full height. Sheets and pages always open at full height: a sheet draws itself after it
has loaded.

Without the SDK, a page speaks the same messages with `postMessage`. The web client posts
`{ type: 'encounterplus:host', version: 1 }` to each page a window loads, and again whenever the page
posts `{ type: 'encounterplus:ready', version: 1 }` to its parent, so a script that starts late
still hears it. From then on the page can post `{ type: 'encounterplus:open', version: 1, path,
title }` to the parent, at the origin the host message came from: `path` is an address on the app's
server, starting with a single `/`. Once the page has loaded it may post
`{ type: 'encounterplus:size', version: 1, height }`, its content's height in CSS pixels, which the
web client needs when it can't measure the page itself, being served from elsewhere than the app.
The web client takes these only from its own window's page, on the app's origin.

A web client that throws dice says so in its host message, `dice: true`. A page can then hand it a
roll the app answered, `{ type: 'encounterplus:dice', version: 1, id, roll, messageId? }`: `id` is
the page's own, `roll` is `diceRolled`'s roll and `messageId` its message, which the web client
holds back from its log until the dice land. It answers `{ type: 'encounterplus:diceLanded',
version: 1, id, animated }` once they have, `animated` being `false` when it showed none — then
the page shows the result itself. A host message without `dice: true` comes from a web client that
throws no dice: show the result in the page.

In a browser, the page it opens is signed in by the browser's
[page-load cookie](/reference/server-api/authentication/#page-loads), also inside the web client's dialog: an
entry the person may not see — hidden from players — is a Not Found page, the same as one that
doesn't exist. Inside a web client served from elsewhere than the app, pages open as a guest's.

## Optional scripts

`ep.js` loads nothing else by itself. Add what your sheet needs as script tags, after it:

| Script | Adds |
| --- | --- |
| `/_app/js/ep-ui.js` | The dialog for `EP.confirm`, in the app and in a browser; and for browsers, the search dialog for `EP.pick` (over `EP.query`, each entry with its `detail` line) and a banner with each `EP.roll` result, where the app's own UI is used in the app. All in one style; see [Colours](#colours) below |
| `/_app/js/ep-schema.js` | The app's write checks in the page. See below |
| `/_app/js/ep-dice.js` | 3D dice for a sheet opened in a tab of its own; in the web client's windows the client throws them. See [3D dice in a browser](#3d-dice-in-a-browser). About 170 KB compressed, so add it only if the sheet rolls |

To use your own look instead of `ep-ui.js`, pass your own functions:

```js
EP.configure({
  picker: async ({ entity, multiple }) => openMyDialog(entity, multiple),  // a list of entries, empty when cancelled
  confirmer: async ({ message, action, destructive }) => askMyWay(message, action),  // true to take the action
  onRoll: ({ name, formula, result, detail }) => showMyBanner(name, result),  // in a browser
  roller: async ({ formula }) => myDice.throw(formula)  // your own dice; see Rolling dice
})
```

### Colours

`ep-ui.js` draws in the system colours, which follow the viewer's light or dark appearance, rather
than in your page's: a page's colour variables can disagree with each other (text pinned light while
the background follows a dark scheme), and pairing them can put dark text on a dark card. Set any of
these on the page to use your own:

| Variable | For | Default |
| --- | --- | --- |
| `--ep-ui-background` | The dialogs' and the banner's background | `Canvas` |
| `--ep-ui-color` | Their text | `CanvasText` |
| `--ep-ui-accent` | Focus rings and a dialog's main button | `AccentColor` |
| `--ep-ui-danger` | The button of a destructive action | The system's red, light or dark |

Buttons on the accent and danger colours have white text, so choose colours dark enough for it.
Set just one or two to keep the rest following the viewer's appearance:

```css
:root {
  --ep-ui-danger: #8F332E;
}
```

**`ep-schema.js` is rarely needed.** The app checks every write anyway. With it, a write the app
would refuse never shows, and `set` converts values the way the app will (`"7"` to `7`) at once.
Without it, a refused write shows briefly and goes back, and a value is converted when the state
arrives. It costs a request for the schema on every open and about 13 KB of script, so leave it out
unless the flash of a refused value matters to your sheet.

## Styling

A sheet links its own stylesheets. Your system's are at `/systems/<id>/styles/`, and anything in
your system can be reached the same way.

The SDK gives a sheet what a template writes itself, from the first state:

- `data-entity-id`, `data-kind`, `data-type` and `data-view-theme` on `<html>`, so a stylesheet
  shared with your templates works the same: `:root[data-view-theme="night"] { … }`.
- Links to the container's `styles/custom.css`, from `env.styles`.

The app ships no theme files, so a [view theme](/system-development/config/#view-themes) with its
own stylesheet links it from the sheet, using `store.env.theme`. A container's `scripts/custom.js`
does not run in sheets.

## Building a sheet with Svelte

Any framework works; the sheet only has to end up as static files. This is a complete Svelte
project, built the same way as the Dragonbane and Daggerheart sheets. It lives in
`sheets/character/`, as its own Node project.

The app serves the build, `dist/`, so `dist/` belongs in your system and `node_modules/` doesn't.
Import drops `node_modules` anyway.

```json title="sheets/character/sheet.json"
{
  "root": "dist",
  "api": 1,
  "entities": ["Character"]
}
```

```json title="sheets/character/package.json"
{
  "name": "my-system-character-sheet",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "check": "svelte-check --tsconfig ./tsconfig.json"
  },
  "devDependencies": {
    "@sveltejs/vite-plugin-svelte": "^7.3.1",
    "@tsconfig/svelte": "^5.0.8",
    "svelte": "^5.57.2",
    "svelte-check": "^4.7.7",
    "typescript": "^6.0.3",
    "vite": "^8.3.5"
  }
}
```

```ts title="sheets/character/vite.config.ts"
import { defineConfig } from 'vite'
import { svelte } from '@sveltejs/vite-plugin-svelte'

// The app's web server. `npm run dev` serves the sheet itself and forwards everything else there.
const server = process.env.EP_SERVER ?? 'http://localhost:8080'

export default defineConfig({
  plugins: [svelte()],
  // the sheet is served at /sheets/character/: relative addresses only
  base: './',
  define: {
    __EP_SERVER__: JSON.stringify(server)
  },
  server: {
    proxy: Object.fromEntries(['/systems', '/modules', '/campaigns', '/api', '/_app'].map((path) => [path, server]))
  }
})
```

```js title="sheets/character/svelte.config.js"
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte'

export default {
  preprocess: vitePreprocess()
}
```

```json title="sheets/character/tsconfig.json"
{
  "extends": "@tsconfig/svelte/tsconfig.json",
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "types": ["vite/client"],
    "strict": true,
    "noEmit": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*.ts", "src/**/*.svelte", "../../cache/ep.d.ts"]
}
```

```html title="sheets/character/index.html"
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Character</title>
  <link href="/systems/my-system/styles/default.css" rel="stylesheet">
</head>
<body>
  <div id="app"></div>
  <script src="/_app/js/ep.js"></script>
  <script src="/_app/js/ep-ui.js"></script>
  <script type="module" src="./src/main.ts"></script>
</body>
</html>
```

```ts title="sheets/character/src/env.d.ts"
/// <reference types="svelte" />
/// <reference types="vite/client" />

/** The app's web server that `npm run dev` forwards to. */
declare const __EP_SERVER__: string
```

```ts title="sheets/character/src/character.ts"
import type { CharacterData } from '../../../cache/schemas/character'

/** The character's store, typed by the model schema's export. */
export type Character = EPEntityStore<CharacterData>

/** The character the address names, or `null` when it names none. */
export const character = EP.entity as Character | null
```

```ts title="sheets/character/src/main.ts"
import { mount } from 'svelte'
import App from './App.svelte'
import { character } from './character'

// `npm run dev` serves the sheet from Vite: the SDK's web socket goes to the app's server
if (import.meta.env.DEV) {
  EP.configure({ server: __EP_SERVER__ })
}

const target = document.getElementById('app')!

function explain(message: string) {
  target.appendChild(document.createElement('p')).textContent = message
}

// the sheet mounts with the entity: in the app from its first frame, in a browser when the
// subscription answers
if (character) {
  character.connect().then(
    (store) => mount(App, { target, props: { character: store } }),
    (error) => explain(`No character: ${error.message}`)
  )
} else {
  explain('The address needs ?id=<character-id>.')
}
```

```svelte title="sheets/character/src/App.svelte"
<script lang="ts">
  import type { Character } from './character'

  let { character }: { character: Character } = $props()

  /** The last refused write. */
  let refusal = $state<string | null>(null)

  $effect(() => {
    const onError = (event: CustomEvent<EPErrorDetail>) => {
      refusal = event.detail.errors.map((error) => error.message).join('; ')
    }
    character.addEventListener('error', onError)
    return () => character.removeEventListener('error', onError as EventListener)
  })

  const view = $derived($character.view)
</script>

<main>
  <h1>{view.name}</h1>
  <label>
    Hit points
    <input type="number" min="0" use:EP.field={{ store: character, path: 'data.hp.current' }}>
  </label>
  <p>Maximum: {view.data.hp?.maximum ?? '–'}</p>
  <p><a href="/roll/1d20/Awareness">Roll Awareness</a></p>

  {#if refusal}
    <p role="alert">Not saved: {refusal}</p>
  {:else if $character.status === 'disconnected'}
    <p>Disconnected, trying again…</p>
  {/if}
</main>
```

```sh
npm install      # once
npm run build    # dist/; reload the sheet to see it
npm run dev      # live reload, forwarding to the app's web server
npm run check    # types, including the model's
```

**`npm run build`** is all you need: the app serves `dist/`, and a sheet always shows its latest
build.

**`npm run dev`** serves the sheet at `http://localhost:5173/?id=<entity-id>`. The SDK, your system's
files and the entity all come from the app, so the app must be running with its web server on, and
`EP_SERVER` must point at it. With the app closed you'll see a proxy error (`ECONNREFUSED`) and an
empty page; start the app and reload. The app accepts web socket connections from pages on `localhost` and
your own network, so open the dev server by one of those addresses rather than a public domain
name; see [Who can connect](/reference/server-api/websocket/#who-can-connect).

**Types** come from the app. When it loads your system it writes the SDK's types to `cache/ep.d.ts`
and your model's to `cache/schemas/<label>.d.ts`, so open the system in the app once before running
`npm run check`. `cache/` is generated, so leave it out of your repository and your package.

## In the app and in a browser

The same sheet runs in both, with a few differences:

| | In the app | In a browser |
| --- | --- | --- |
| First state | Before the page loads | When the subscription answers |
| Connection | The web view | A web socket to the app, which reconnects by itself |
| `EP.pick` | The app's library list | `ep-ui.js`, or your `picker` |
| `EP.confirm` | `ep-ui.js`, your `confirmer`, or the app's alert | `ep-ui.js`, your `confirmer`, or the browser's `confirm` |
| `EP.roll` | The dice roller; can resolve `null` | Rolled by the app without showing anything, logged under the browser's name; 3D dice thrown by the web client or `ep-dice.js`, then the result shown by `ep-ui.js` or your `onRoll` |
| `EP.roll` with a `roller` | Your dice; the app computes the result | The same |
| `EP.query` | The same | The same |
| A link to a reference | The app's card over the sheet | A floating window in the web client; a tab of its own follows it |
| `store.client` | `app` | `browser` |
| Signed in | Always, as the GM | As the person who signed in, or a guest; see [Who is looking](#who-is-looking) |
| `store.writable` | `true` | Whether this client may change the entity |
| Without a connection | Doesn't happen | Writes are refused and inputs disabled, see [Without a connection](#without-a-connection) |

A browser that can't reach the app when the page loads gets a rejected `connect()`, so give the user
a message and let them reload. Once a sheet is open, it reconnects by itself, and `status` says what
is happening.

### Who is looking

In a browser, the person looking at a sheet may be the character's player, another player, a
shared table playing the whole party, or a guest, who only watches (see [Access](/guides/remote-play/#access)). The
SDK signs the connection in before its first request, with the first of:

1. `EP.configure({ accessToken })`, for a page that signs in its own way;
2. the access token the web client or the server's front page stored for this server, when the
   sheet is served by the app — they share the origin, so a player who signed in there is signed in
   here;
3. `#accessToken=…` in the sheet's address, which a web client served from elsewhere adds. The SDK
   stores it, and removes it from the address.

A token the app refuses is forgotten, and the sheet carries on as a guest. `EP.session` says who
the connection is, `{ role, permissions, name?, player? }` — `role` `guest` for one signed in with
the guest code — or `null` when it hasn't signed in, and in the app's web views, which act for the
GM.

`store.writable` says whether this client may change the entity: `true` in the app, for the
character's own player and for a shared table when the character is in the party, `false` for a
guest or someone else's character. `EP.field` and `EP.bind`
keep their inputs disabled when it is `false`; draw your own controls read-only too. It is a hint
— every write is still checked, and refused with `notAllowed` (signed in) or `unauthenticated`
(a guest). A guest may not roll either.

An entity the client may not see — hidden from players, or another player's character in a
system that hides characters — is refused with `noSuchEntity`, so `connect()` rejects as if it
didn't exist.

:::caution[Scripts on the app's origin act for whoever is signed in]
A sheet runs on the app's own address, as do the web client, other sheets, and modules' and
campaigns' `scripts/custom.js`. Any script there can use the sign-in stored for that address: a
player's, or, on a GM's device, the GM code's full control. Install sheets and content you trust.
:::

## Where rules go

A sheet is one of several ways an entity changes: the entity's form, the combat bar, the REST API
and other sheets change it too, and none of them runs your sheet's code. So put each rule where
everything that needs it will meet it:

| A rule that | Belongs in | Because |
| --- | --- | --- |
| Computes a value from others — a maximum, a bonus, a total | A [transform](/system-development/views/#computed-attributes) | Templates, cards, lists and every sheet read the same `view`, and nothing stores a value that can go stale |
| Limits what can be stored — a type, a range, an enum | The [model schema](/system-development/schemas/) | The app checks every write against it, a sheet's and a form's alike |
| Happens when the player does something — a rest, a level up, what a roll's outcome gives | The sheet | It is an action, taken once, by whoever pressed the button |

Don't store what a transform can compute, and don't rely on the sheet to keep stored values
consistent: a value changed in the form never passes through it.

## Keeping it fast

Sheets open during play, so a few habits are worth keeping:

- **Mount after `connect()`.** In the app that gives you the entity in your first frame, with no
  loading state to draw.
- **Leave out what you don't use.** `ep-schema.js` costs a request on every open. A card with no
  `EP.t` can decline labels with `EP.configure({ labels: false })`.
- **Link the SDK, don't bundle it.** `/_app/js/ep.js` is shared and kept by the web view. Bundled
  file names with a hash, such as Vite's `assets/index-C-zLHah5.js`, are kept too, so repeat opens
  are cheaper.
- **Keep the build small.** A sheet is opened far more often than it is edited.

## Compatibility

:::caution[Preview]
This is how sheets will stay compatible once they leave the preview. Until then a release can change
`ep.js` and protocol version `1` themselves, and a sheet may need adjusting when the app updates.
:::

The address `/_app/js/ep.js` stays compatible. The app updates it, and existing sheets keep working.
A breaking change arrives as a new file, `ep-2.js`, next to it, so a sheet moves when you choose.

`api` is the protocol's version. `EP.version` gives the one the SDK speaks, and `sheet.json`'s `api`
says which one your sheet was written for.

Within a version the app only adds: new keys in states and answers, new events, new error codes, new
SDK functions. A sheet keeps working by ignoring what it doesn't know, and by treating an error code
it doesn't know as a refusal. The protocol's own rules are under
[Compatibility](/reference/server-api/websocket/#compatibility) in the server API.

The SDK comes with the app, so a sheet that uses something new needs an app that has it. Raise your
system's [`compatibility.minimum`](/system-development/packaging/#compatibility) when you start
using it.

Permissions and authentication are planned. A sheet that handles a refused write, as above, needs
no change for them.

## Where to go next

- [Entity subscriptions](/reference/server-api/websocket/#entity-subscriptions) — the protocol, for a sheet
  without the SDK: every event, op and error code.
- [Model Schemas](/system-development/schemas/) — declaring what a sheet can write.
- [Views](/system-development/views/#computed-attributes) — the transforms behind `view`.
- [Packaging & Distribution](/system-development/packaging/) — shipping a system with its sheets.
