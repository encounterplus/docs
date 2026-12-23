---
title: Configuration
description: config.json — per-type behavior, combat tracker bars, measurement systems, initiative, game resources and view themes.
---

`entities.json` says what types exist and `forms/` and `views/` say how they are edited and shown.
`config.json` says how the app **behaves** for them.

## `config.json`

### Per-entity configuration

The `entities` block is keyed by entity `name`, with a `Default` block applying to all of them:

```json
{
  "entities": {
    "Default": {
      "combatant": {
        "bars": [
          { "attribute": "data.hp", "title": "Common.HitPoints", "label": "Common.HP", "temporary": true }
        ]
      }
    },
    "Monster": {
      "collection": {
        "detail": "{{data.size|map: 'Size'}}{{data.type|map: 'MonsterType'|prefix: ' '}}{{data.alignment|map: 'Alignment'|prefix: ', '}}"
      },
      "combatant": {
        "detail": "{{'Common.AC'|l}} {{data.armor}} • {{'Common.PP'|l}} {{data.passivePerception}} • {{'Common.CR'|l}} {{data.cr}}"
      }
    },
    "NPC": { "role": "neutral" },
    "Character": {
      "role": "friendly",
      "combatant": {
        "states": { "defeated": "#{{data.hp.current|default: 1}} <= -{{data.hp.maximum|default: 0}}" }
      }
    }
  }
}
```

Values resolve in four layers, each overriding the last: `config.json`'s `Default`, the user's
settings `Default`, `config.json`'s entity block, the user's settings for that entity. That is
what allows a system to ship a sensible default and still let a user change it from the
[settings form](/system-development/forms/#the-system-settings-form).

| Key | Meaning |
| --- | --- |
| `role` | The side this type joins combat on — `friendly`, `neutral`, `hostile`. |
| `collection.detail` | Template for the subtitle in library lists. |
| `collection.image` | Which image a library row shows. |
| `combatant.detail` | Template for the subtitle in the combat tracker. |
| `combatant.image` | Which image a combatant row shows. |
| `combatant.bars` | Tracked value bars — see below. |
| `combatant.states` | Named state conditions — see below. |
| `view.renderer` | `native` (default), `html`, `custom`, `sheet`. Set `html` or `sheet` for types players should be able to open in a browser; `native` views show only in the app. See [Which renderer?](/system-development/views/#which-renderer) |
| `view.template` | Which `views/*.html` file the `html` renderer uses. |
| `view.sheet` | Which `sheets/<id>/` folder the type's [sheet](/system-development/sheets/) is. With the `sheet` renderer the type opens as it, `default` when this is left out; with `html` the template links to it through `env.sheetURL`. |
| `view.updateMode` | `load`, `reload`, `event`, `none`. |
| `load` | What loading the type produces — `creature`, `statusEffect`, `areaEffect`. See below. |
| `visibility` | Whether players and guests on the web client see entries of this type: `players` (the default) or `gm`. See below. |

`collection.detail` and `combatant.detail` are the one-line summaries under a name. They are
ordinary [templates](/system-development/templates/) over the entity's context, which means they
can read anything a [transform](/system-development/views/#computed-attributes) computed — the AC,
passive Perception and CR in the example above are all derived values.

#### Visibility

Everything in the library is visible to players on the [web client](/guides/remote-play/) unless
it is hidden: in their pickers and lists, and to their sheets. The GM hides single entries from the
library ([Hiding entries from players](/guides/library/#hiding-entries-from-players)). A system can
hide a whole type by default — monsters a party shouldn't browse, GM-only rules:

```json
"entities": {
  "Monster": { "visibility": "gm" }
}
```

`Default` hides every type, so only the ones that say `"players"` are shown. The GM can still show
a single entry of a hidden type, and a player always sees their own characters. There is no user
setting per type: the type's default is the system's call, single entries are the GM's.

An entry without a setting of its own also follows its module or campaign: in a hidden one it is
hidden, whatever its type says. A module can ship entries hidden or shown regardless of both, with
`visibility` on the entity, which is what hiding one in the app writes — see
[Hiding content from players](/reference/file-types/#hiding-content-from-players).

#### Tracked bars

`combatant.bars` declares what the combat tracker tracks. Each entry names an attribute holding a
`current` / `maximum` (and optionally `temporary`) group:

```json
"bars": [
  { "attribute": "data.hp", "title": "Common.HitPoints", "label": "Common.HP", "temporary": true }
]
```

The **first** bar is the primary one: it backs the defeated and bloodied states and is what the
tracker shows most prominently. A system with more than one pool — stamina, stress, sanity — adds
further entries.

A bar's `type` says what `current` holds. The default, `pool`, is what is **left**: a combatant
starts at `maximum`, damage subtracts, and it is defeated at `minimum` (0). A system whose rules
mark slots instead — Daggerheart's Hit Points and Stress — sets `marked`, and `current` becomes what
is **marked**:

```json
"bars": [
  { "attribute": "data.hp", "title": "Common.HitPoints", "label": "Common.HP", "type": "marked" }
]
```

| `type` | `current` is | Starts at | Damage | Defeated at |
| --- | --- | --- | --- | --- |
| `pool` (default) | what is left | `maximum` | subtracts | `minimum` |
| `marked` | what is marked | `minimum` (0) | adds, kept within `minimum`–`maximum` | `maximum` |

A marked bar draws the marks: empty at the start and filling as the combatant is hurt, in the same
colours as a pool — red once bloodied, which here means half or more marked. Sheets and templates read and write the same marked
count. An unknown `type` is read as `pool`, with a warning in the log when the system loads.

#### States

`combatant.states` maps a state name to a condition template. `defeated` is the one the app acts
on:

```json
"states": { "defeated": "#{{data.hp.current|default: 1}} <= -{{data.hp.maximum|default: 0}}" }
```

The leading `#` makes it a [formula](/system-development/templates/#formulas). This example is the
D&D 5E instant-death rule; without it, the default rule of reaching zero applies.

#### Load targets

`loadable` in [`entities.json`](/system-development/entities/) decides whether a type can be
loaded at all. `load` decides what loading it produces:

```json
"Spell": { "load": ["statusEffect", "areaEffect"] }
```

| Target | Produces | Needs in the entity data |
| --- | --- | --- |
| `creature` | A combatant and/or token, following the load mode. | — |
| `statusEffect` | A status effect on the selected token. | `data.duration`, `data.durationUnit` or `data.durationType` |
| `areaEffect` | An area effect placed on the map. | `data.areaEffectShape` |

Without the key a loadable type loads as a creature only, so status and area effects need the
type to list them. An entity's duration or area data alone never makes one. An empty list loads
nothing.

The app tries the targets in order: a status effect when a token is selected, then an area
effect, then a creature. An entity that lists effects but has neither the data nor a selected
token is reported as an error instead of being loaded as a creature, unless the list also
includes `creature`. The combat/map load-mode menu is shown only for types whose list includes
`creature`.

### Status effect menus

```json
"statusEffects": { "menuProvider": ["Rule:condition"] }
```

Each entry names an entity type to offer as status effects, optionally narrowed by a
subtype after a colon. `Rule:condition` is what makes a 5E system's conditions appear in the
tracker's status effect menu — the conditions are ordinary content, not a hardcoded list.

### Linked status effects

A character sheet's condition toggles can show as status effects on the character's combatant, and
so on its token. List them under the entity type, in `statusEffects`:

```json
"Character": {
  "statusEffects": [
    { "attribute": "data.conditions.vulnerable", "reference": "/condition/vulnerable", "name": "Condition.Vulnerable", "icon": "gi-broken-shield" },
    { "attribute": "data.exhaustion", "name": "Condition.Exhaustion" }
  ]
}
```

| Key | Values |
| --- | --- |
| `attribute` | Required. The flag's path, starting with `data.`, made of plain keys. No list items |
| `name` | Required. The effect's name; a localization key works here |
| `icon` | A `gi-` game icon name, or the icon path a status effect holds. Wins over the rule's icon |
| `reference` | The entity describing the effect, such as `/condition/vulnerable` |

The flag is the source of truth, and the two stay in step in both directions:

- Turning a flag on adds its effect, unless the combatant already has a matching one. Turning it
  off removes every matching effect.
- Adding a matching effect turns the flag on, and removing the last one turns it off, however the
  effect was added or removed: from the menu, in a form, or when its duration runs out.
- Anything else is left alone. Changing hit points doesn't touch effects, and adding Bless doesn't
  touch flags.

A flag is on when it is `true` or a number other than zero, so a level such as Exhaustion works as
well as a boolean. When an effect turns a flag on, a boolean is written as `true` and a number as
`1`; a level already above zero is kept. Removing the last effect writes `false` or `0`.

An effect matches a link by `reference`, compared on the label and slug only, so
`/condition/vulnerable/srd` matches `/condition/vulnerable` whichever source provides the rule.

Write the address the app gives the entity. A [`dynamic`](/system-development/entities/) type goes
by its subtype, so a `Rule` of type `condition` is `/condition/vulnerable`, not `/rule/vulnerable`.
References that differ never match, even when the names are the same, so a wrong label means an
effect added from the menu doesn't turn its flag on.

When the link or the effect has no reference they are compared by name, ignoring case. Name
matching uses the translated name, so prefer a `reference` when the system has rules to point at.
With one, the effect also takes its description, color, duration, modifiers and aura from the rule,
if the rule is installed.

Links need three things, and a link missing one is reported as a warning when the system loads:

- The entity type is `standalone`. Only those entities share one combatant, so links on any other
  type are ignored. A flag written to such an entity is saved as plain data.
- The type has a [model schema](/system-development/schemas/).
- `attribute` is declared in the schema as a boolean, integer or number.

A flag that is already on when a combatant is created gets its effect then. A flag turned on before
the links were added to the system, on a combatant that already exists, gets no effect until it is
toggled.

### Measurement

Declares the measurement systems the ruleset uses, their units, display format and conversions:

```json
"measurement": {
  "imperial": {
    "default": true,
    "title": "MeasurementSystem.Imperial",
    "units": ["ft", "mi", "lb"],
    "format": "@value @unit.",
    "conversion": {
      "metric": { "ft": { "m": "@value * 0.3" }, "mi": { "km": "@value * 1.5" }, "lb": { "kg": "@value * 0.5" } }
    }
  },
  "metric": {
    "title": "MeasurementSystem.Metric",
    "units": ["m", "km", "kg"],
    "format": "@value @unit",
    "conversion": {
      "imperial": { "m": { "ft": "@value / 0.3" }, "km": { "mi": "@value / 1.5" }, "kg": { "lb": "@value * 2" } }
    }
  }
}
```

Units are listed in matching order across systems, so the first unit of one maps to the first of
another. `@value` and `@unit` are the placeholders. The `default` system applies until the user
picks one in system settings.

Every value passed through the `units` filter, and every form field with a `units` key, is
converted accordingly:

```
{{ data.range | units: 'ft' }}
```

A creature authored in feet displays in metres for a metric user, with no change to the content.

### Initiative

```json
"combat": {
  "initiative": {
    "mode": "roll",
    "rollFormula": "d20 + @entity.data.initiativeBonus",
    "autoRoll": "hostileAndNeutral",
    "group": null,
    "everyRound": false,
    "sortOrder": "desc"
  }
}
```

| Key | Values |
| --- | --- |
| `mode` | `roll` (default), `draw`, `fixed` |
| `rollFormula` | The expression rolled; defaults to `d20 + @entity.data.initiativeBonus` |
| `rollTimes` | How many times to roll |
| `drawPool` | Highest value in the draw pool, for `draw` mode (default 20) |
| `deck` | The cards to draw, for `draw` mode, instead of `drawPool` — see [below](#drawing-cards) |
| `autoRoll` | `all`, `hostile`, `hostileAndNeutral` (default), `none` |
| `group` | How ties are grouped |
| `everyRound` | Re-roll initiative each round |
| `sortOrder` | `desc` (default) or `asc` |

A system that draws sets `"mode": "draw"`; a system where initiative is a fixed derived score sets
`"mode": "fixed"`.

#### Drawing cards

In `draw` mode nobody draws a value someone else holds. With `drawPool` the values are the numbers
from `1` up. With `deck` they are cards, shown by name in the combat tracker and picked from the
deck instead of typed:

```json
"initiative": {
  "mode": "draw",
  "deck": "standard52+jokers",
  "everyRound": true,
  "group": "type"
}
```

`deck` is one of these names, or a list of the system's own cards:

| Deck | Cards |
| --- | --- |
| `standard52` | A standard deck. Ranks go from 2 to ace, and equal ranks by suit: clubs, diamonds, hearts, spades |
| `standard52+jokers` | The same, with two jokers above the ace of spades |

```json
"deck": [
  { "value": 1, "label": "The Magician" },
  { "value": 2, "label": "The High Priestess" }
]
```

A card needs a whole-number `value`, unique in the deck, which is what the turn order sorts by, and
a `label`; a localization key works there. The number is what is stored, so in the standard decks
2♣ is `1`, A♠ is `52` and the jokers are `53` and `54`.

`autoRoll` decides who the app draws for. Everyone else draws by hand, from a real deck, and the GM
enters their card. With `everyRound`, all cards go back at the end of a round; when someone draws by
hand, the new round then
[waits for their cards](/guides/encounters/#drawing-initiative-cards) before the app draws the rest.

Everything here can be exposed to users through the settings form, since settings merge over
config.

### Game resources

Counters the table spends and accumulates during play, such as Daggerheart's Fear:

```json
"resources": [
  { "id": "fear", "label": "Fear", "icon": "gi-burning-skull", "min": 0, "max": 12, "visibility": "players" }
]
```

`resources` is always a list, even for a system with a single resource. Each entry becomes a
counter in the game screen's bottom bar, where the GM changes it with `−` and `+`, sets it directly
from a menu on the value, or resets it.

| Key | Values |
| --- | --- |
| `id` | Required. Identifies the resource and the value stored for it; keep it stable across system versions |
| `label` | The name shown with the value; a localization key works here. Defaults to the `id`, capitalized |
| `icon` | A `gi-` game icon name, or the path of an image in the system folder |
| `type` | `counter` (default) or `countdown` |
| `min` | The lowest value; defaults to `0` |
| `max` | The highest value; leave it out for no upper limit |
| `initial` | The starting value; defaults to `min` |
| `visibility` | `gm` (default) or `players` |

A resource with `players` visibility is shown on the player display and the web client. One with
`gm` visibility stays with the GM; its value never leaves the device. The default is `gm`, so a
resource is only shown to players when the system says so. Players see the `max` beside the value
(`5 / 12`) when the resource has one, and the value alone when it does not.

The menu on a counter's value lists every value from `min` to `max`, so the GM can set it in one
step. Without a `max` it lists `min` to `min + 12`; `+` still goes past that.

A `countdown` works like a counter for the GM, who sets it and counts it down. Players see it only
while it is running: at `0` it is hidden, at any other value it shows (when its visibility is
`players`). Daggerheart's countdowns are a good fit:

```json
{ "id": "countdown", "label": "Countdown", "type": "countdown", "visibility": "players" }
```

Values belong to the campaign. They persist across sessions and never reset on their own, not even
when combat ends. A resource the GM has not changed reads as its `initial` value, and a value is
always kept within `min` and `max`, even after a system update narrows them.

Besides the GM's bottom bar, a sheet can change a resource — Daggerheart's sheet gives the GM a
Fear when a roll goes with Fear — with [`EP.adjustResource`](/system-development/sheets/#game-resources);
in a browser only resources with `players` visibility.

An entry without an `id`, a repeated `id`, or a `type` the app does not know is skipped, so a
system written for a newer app still loads.

### Dice

How labelled dice look in the 3D roller, what outcome a roll gives, what a roll
link's menu offers besides the plain roll, and the system's own dice, which formulas write by id
(see [Dice types](#dice-types)). A label is
written after a dice term in a formula, `1d12[Hope]` (see
[Labelled terms](/reference/dice-expressions/#labelled-terms)); this is Daggerheart's duality roll:

```json
"dice": {
  "labels": {
    "Hope": { "color": "#e8b931" },
    "Fear": { "color": "#5b2a86", "textColor": "#ffffff" }
  },
  "outcomes": [
    { "id": "critical", "label": "Roll.Critical", "color": "#e8b931", "when": { "equal": ["Hope", "Fear"] } },
    { "id": "hope", "label": "Roll.WithHope", "color": "#e8b931", "when": { "greater": ["Hope", "Fear"] } },
    { "id": "fear", "label": "Roll.WithFear", "color": "#5b2a86", "when": { "greater": ["Fear", "Hope"] } }
  ],
  "options": [
    { "id": "advantage", "label": "Roll.Advantage", "when": { "labels": ["Hope", "Fear"] }, "add": "1d6[Advantage]" },
    { "id": "disadvantage", "label": "Roll.Disadvantage", "when": { "labels": ["Hope", "Fear"] }, "add": "-1d6[Disadvantage]" }
  ]
}
```

A sheet then rolls `1d12[Hope] + 1d12[Fear] + 2`, and the log shows the roll as
`Hope (7) + Fear (3) + 2` marked **With Hope**. Every part is optional, and a system without them
rolls as before.

**`labels`** gives the dice of a label their colours, matched without regard to case:

| Key | Values |
| --- | --- |
| `color` | The dice's colour, `#rrggbb`. The dice are solid dice in this colour whatever material the user picked in the dice roller settings, so they look the same at every table |
| `textColor` | The colour of the numbers, `#rrggbb`. Without one, dice in `color` get black or white numbers, whichever shows on it; dice without `color` keep the numbers of the user's dice theme |

A label's style replaces the colours of the die's [type](#dice-types) as a whole: a term whose label
is styled here takes both colours from the label, never one from each. A label with only
`textColor` leaves even a system's own die in the user's material, with those numbers.

**`outcomes`** is a list of rules, tried in order after every roll; the first that matches is the
roll's outcome:

| Key | Values |
| --- | --- |
| `id` | Required. What sheets branch on: a roll carries it as `outcome.id`. Several rules may share one, when an outcome has more than one way to it |
| `label` | The name the log shows; a localization key works here. Defaults to the `id`, capitalized |
| `color` | The colour the log shows the name in, `#rrggbb` |
| `when` | Required. The conditions of the roll, every one of which must hold |

`when` takes any of these keys:

| Key | Holds when |
| --- | --- |
| `equal` | The dice of two labels have the same result: `["Hope", "Fear"]` |
| `greater` | The dice of the first label have a higher result than those of the second |
| `result` | The roll's result passes the [test](#outcome-tests) |
| `target` | The roll's [target](/reference/dice-expressions/#targets) passes the test — `65` in `1d100 <= 65`. A roll without a target has no value here |
| `natural` | A die's own face passes the test, whatever the formula adds to it, keyed by the die: `{ "d20": 20 }`. See [natural dice](#natural-dice) |
| `labels` | Every label named is on one of the roll's dice terms |
| `faces` | The roll has dice, and every dice term has one of these faces: `[100]`. Numbered dice only: a term of the system's own dice never matches |
| `types` | The roll's type is one of these: `["check"]` |
| `symbols` | Counts of the symbols the system's own dice show pass the [test](#outcome-tests), keyed by a symbol or a difference of symbols: `{ "success-failure": { "gte": 1 } }`. See [symbols](#symbols) |

`equal` and `greater` use the results of the dice with those labels — other dice and the modifier
don't count, so an advantage die changes the total but not the outcome. Should more than one term
carry a label, their results are added. A roll missing either label doesn't match, so a plain `2d12`
or a damage roll gets no outcome. An entry without an `id`, with an empty `when`, or with a key or
test the app can't read is skipped.

A roll with a target that no rule matches gets the app's own outcome, `success` or `failure` by the
target's comparison, labelled `Roll.Success` / `Roll.Failure` when the system's language files have
those keys and *Success* / *Failure* otherwise. So a system needs no rules for a plain check against
a difficulty, and rules only where it reads more than that. A roll without a target that no rule
matches has no outcome.

The outcome is worked out wherever the roll is — the dice roller, a roll from chat, a sheet's
`EP.roll` — and stored with the roll, so the log keeps it, the web client shows it, and a sheet gets
it as `roll.outcome`. It only names the result: what follows from it, such as gaining Hope or giving
the GM Fear, is the sheet's to apply, since only the sheet knows whether the roll was one that
counts.

#### Outcome tests

A test of `result` or `target` is a value to equal, or an object of operators that must all hold:

| Operator | Holds when the number is |
| --- | --- |
| a plain value | Equal to it: `"result": 1` |
| `ne` | Not equal to it |
| `lt`, `lte`, `gt`, `gte` | Less than, at most, greater than, at least: `{ "gte": 96 }` |
| `exists` | `true`: there is a number (a target, say); `false`: there is none |

A value is a whole number or a formula over the target — `"target"`, `"target/2"`, `"target/5"`,
`"target * 2 + 1"` — worked out with the [dice arithmetic](/reference/dice-expressions/#arithmetic),
whose division rounds down. A value that names the target has none on a roll without one, so no
test of it holds there. A test of `result` alone holds for any roll with that result, a damage roll
too: add `"target": { "exists": true }`, `faces` or `types` to keep it to the rolls it is about.

Call of Cthulhu reads its success levels this way, rolled as `1d100 <= 65`:

```json
"outcomes": [
  { "id": "critical", "label": "Roll.Critical", "when": { "target": { "exists": true }, "result": 1 } },
  { "id": "fumble", "label": "Roll.Fumble", "when": { "target": { "exists": true }, "result": 100 } },
  { "id": "fumble", "label": "Roll.Fumble", "when": { "target": { "lt": 50 }, "result": { "gte": 96 } } },
  { "id": "extreme", "label": "Roll.Extreme", "when": { "result": { "lte": "target/5" } } },
  { "id": "hard", "label": "Roll.Hard", "when": { "result": { "lte": "target/2" } } },
  { "id": "regular", "label": "Roll.Regular", "when": { "result": { "lte": "target" } } },
  { "id": "failure", "label": "Roll.Failure", "when": { "target": { "exists": true } } }
]
```

#### Natural dice

`result` is the roll's total, so on `1d20 + 7` a result of 20 is a 13 on the die. `natural` tests
the die itself, keyed by the die, with the same tests as `result`:

```json
"outcomes": [
  { "id": "critical", "label": "Roll.CriticalHit", "when": { "types": ["attack"], "natural": { "d20": 20 } } },
  { "id": "fumble", "label": "Roll.CriticalMiss", "when": { "types": ["attack"], "natural": { "d20": 1 } } }
]
```

The face is that of the first term of those dice that keeps one die: the d20 of `1d20 + 7`, the
higher of `2d20kh1 + 7`, the second throw of `1d20r1 + 7`. Other dice don't count, so the Bless die
of `1d20 + 5 + 1d4` and the dice of a damage roll are never the d20, and a roll whose d20s are all
kept, `2d20`, has no natural face. Only numbered dice have one: a system's own 20-sided die is never
the d20. A die name takes its faces, `d20`, `d12`, `d100`, and an object
may test several dice, all of which must hold. D&D 5e's critical hit is for attacks only, hence the
`types`; Daggerheart's adversaries, whose attack is the only d20 roll, need no type:
`{ "id": "critical", "label": "Roll.Critical", "when": { "natural": { "d20": 20 } } }`.

#### Dice types

**`types`** declares the system's own dice, keyed by the id formulas write after `d` where a number
of faces would go: `4dF`, `2dA + 1dP`, `3dAkh2` (see
[A system's own dice](/reference/dice-expressions/#a-systems-own-dice)). Each side has a value,
which the roll adds up and modifiers compare, and may show symbols, counted beside the result:

```json
"types": {
  "A": { "name": "Ability", "shape": "d8", "color": "#2e7d32", "faces": [
    { "label": "" },
    { "label": "S", "value": 1, "symbols": { "success": 1 } },
    { "label": "S", "value": 1, "symbols": { "success": 1 } },
    { "label": "SS", "value": 2, "symbols": { "success": 2 } },
    { "image": "images/dice/advantage.png", "symbols": { "advantage": 1 } },
    { "image": "images/dice/advantage.png", "symbols": { "advantage": 1 } },
    { "label": "SA", "value": 1, "symbols": { "success": 1, "advantage": 1 } },
    { "label": "AA", "symbols": { "advantage": 2 } }
  ] }
}
```

| Key | Values |
| --- | --- |
| `name` | What the log and the dice tray call the die. Defaults to its id |
| `shape` | The die it is drawn as: `d2` (a coin), `d4`, `d6`, `d8`, `d10`, `d12` or `d20`. Required |
| `faces` | Its sides, as many as the shape has, side 1 first. Required |
| `color` | The dice's colour, `#rrggbb`: solid dice in it, as a [label's](#dice) colour gives them. A term whose label is styled in `labels` takes the label's colours instead, both of them |
| `textColor` | The colour of the sides' labels, `#rrggbb`. Without one, a colour that shows on `color` |

A side takes:

| Key | Values |
| --- | --- |
| `label` | The text drawn on the side, a character or two: `+`, `S`. Empty or absent draws nothing |
| `image` | A picture drawn on the side in place of the label: a path in the system's folder. Make it square, with the motif centred and a transparent background: it is drawn the size of the face, as it is |
| `value` | What the side counts for, a whole number, negative too. Defaults to 0 |
| `symbols` | What the side shows besides its value, each a positive count: `{ "success": 1, "advantage": 1 }`. A name can't contain `-`, which [outcomes](#symbols) read as less |
| `explodes` | `true` for the sides `!` explodes on. Without any, `!` explodes on the sides of the highest value |

Ids are letters only and unique without regard to case; formulas match them without regard to
case, and try the longest id first, so with both `A` and `Ar` declared, `2dAr` is two `Ar` dice,
never two `A` dice rerolled. The app warns about such an id when the system loads; keep ids to a
letter or two. `F`, the Fate die (−, −, blank, blank, +, +, counting −1, 0 and +1), is built in, and
a system's own `F` replaces it. An entry with a shape the app doesn't know, the wrong number of
faces or anything else it can't read is skipped, and logged.

The 3D dice draw each side's label or image, in the browser and in the app's dice roller alike. The
app's roller throws a `d6`, `d8`, `d10`, `d12` or `d20`; dice shaped `d2` or `d4` are rolled by the
random generator there, as they are wherever 3D dice are turned off. The log shows the sides'
labels, or their values for sides with only an image.

#### Symbols

A roll of the system's own dice counts the symbols their sides show, over the dice that count (a
die kept out by `kh` doesn't), and the log shows them after the result: `failure 1 · success 2`.
`symbols` in an outcome's `when` tests them, keyed by a symbol, `"advantage"`, or by a symbol less
others, `"success-failure"`, with the same [tests](#outcome-tests) as `result`. A symbol nobody
rolled counts 0. A Genesys-style roll, where failures cancel successes:

```json
"outcomes": [
  { "id": "triumph", "label": "Roll.Triumph", "when": { "symbols": { "triumph": { "gte": 1 }, "success-failure": { "gte": 1 } } } },
  { "id": "success", "label": "Roll.Success", "when": { "symbols": { "success-failure": { "gte": 1 } } } },
  { "id": "failure", "label": "Roll.Failure", "when": { "symbols": { "success-failure": { "lt": 1 } } } }
]
```

A roll carries the counts as `roll.symbols`, so a sheet reads them without the rules.

#### Roll options

**`options`** lists what a roll link's menu offers after the plain roll — a right-click, or a long
press on a touch screen, wherever `ep-ui.js` is loaded (see [Roll menus](/system-development/sheets/#roll-menus)).
Each option that applies to the link's roll is listed, in order, with the formula it rolls
instead:

| Key | Values |
| --- | --- |
| `id` | Required. What a view's `ep-roll` handler sees as `option`. `roll`, `public`, `private` and `customize` are the app's own |
| `label` | The name the menu shows; a localization key works here. Defaults to the `id`, capitalized |
| `add` | A term added at the end of the formula, subtracted with a leading `-`: `-1d6[Disadvantage]` |
| `transform` | What changes in the roll's dice: `advantage` (each d20 becomes `2d20kh1`), `disadvantage` (`2d20kl1`), `critical` (every dice term rolls twice the dice), `bonus` (each `d100` gains [bonus dice](/reference/dice-expressions/#bonus-and-penalty-dice), `1d100b1`) or `penalty` (`1d100p1`) |
| `count` | With `bonus` or `penalty` only: how many dice, 1 to 10. Defaults to 1 |
| `when` | Which rolls the option applies to; every key given must hold, and an option without `when` applies to every roll |

An option has one of `add` and `transform`. `when` tests the roll:

| Key | Holds when |
| --- | --- |
| `labels` | Every label named is on one of the roll's dice terms: `["Hope", "Fear"]` |
| `faces` | The roll has dice, and every dice term has one of these faces: `[20]`. Numbered dice only |
| `types` | The roll's type is one of these: `["damage"]`. A link without a type has none |

D&D 5e's, which the app's older menu had built in:

```json
"options": [
  { "id": "advantage", "label": "Roll.Advantage", "when": { "faces": [20] }, "transform": "advantage" },
  { "id": "disadvantage", "label": "Roll.Disadvantage", "when": { "faces": [20] }, "transform": "disadvantage" },
  { "id": "critical", "label": "Roll.Critical", "when": { "faces": [4, 6, 8, 10, 12] }, "transform": "critical" }
]
```

Call of Cthulhu's bonus and penalty dice. A bonus die cancels a penalty die the roll already has,
and the other way round, so a link to `1d100p1 <= 65` offers `1d100 <= 65` as *Bonus Die*; an added
term or a transform keeps the roll's target last:

```json
"options": [
  { "id": "bonus", "label": "Roll.BonusDie", "when": { "faces": [100] }, "transform": "bonus" },
  { "id": "bonus2", "label": "Roll.TwoBonusDice", "when": { "faces": [100] }, "transform": "bonus", "count": 2 },
  { "id": "penalty", "label": "Roll.PenaltyDie", "when": { "faces": [100] }, "transform": "penalty" },
  { "id": "penalty2", "label": "Roll.TwoPenaltyDice", "when": { "faces": [100] }, "transform": "penalty", "count": 2 }
]
```

An option changes only what is rolled: the result is logged as any roll is, with its outcome. In
the app's own views the menu also offers the GM a roll in the other roll mode — *Roll Privately*
when rolls are public — and *Customize…*, which opens the advanced dice roller with the roll's
formula. An entry without an `id`, with a reserved or repeated one, or with anything
the app can't read is skipped.

### View themes

Named looks for the system's HTML views — pages, entity views rendered with the `html` renderer,
and tables — that the user picks under **Appearance** in the system settings:

```json
"viewThemes": [
  { "id": "parchment", "label": "Parchment" },
  { "id": "clean", "label": "Clean" }
]
```

| Key | Values |
| --- | --- |
| `id` | Required. Letters, digits, `-` and `_`; keep it stable, it is what the user's choice is saved as |
| `label` | The name shown in the picker; a localization key works here. Defaults to the `id`, capitalized |

The app does no styling of its own. It writes the selected id as `data-view-theme` on `<html>`,
and your stylesheet does the rest:

```css
:root { --accent: #58180d; --paper: #fdf1dc; }
:root[data-view-theme="clean"] { --accent: #1f4e79; --paper: #ffffff; }
```

With no theme picked — the default — there is no `data-view-theme`, so your base rules are the
default look. Your own templates in `views/*.html` write the attribute themselves from
`env.theme`:

```html
<html lang="en" data-kind="{{kind}}"{% if env.theme %} data-view-theme="{{env.theme}}"{% endif %}>
```

The bundled templates already do. A theme that needs more than variables can live in its own file,
linked from your template through `{{ env.systemURL }}styles/themes/{{ env.theme }}.css`.

Modules with their own look (`styles/page.css`) and older modules (`assets/css/global.css`) never
load the system's styles, so themes do not reach them. A theme is shown everywhere the view is,
the web client included.

#### Light and dark

With no theme picked, views follow the app's appearance, which the user sets for the whole app.
Declare which schemes your stylesheet supports and write colours with `light-dark()` (or system
colours such as `Canvas`), and they follow it:

```css
:root { color-scheme: light dark; }
body { color: light-dark(#222, #eee); background: light-dark(#fff, #1e1e1e); }
```

To offer a look that is always light or always dark, make it a theme and force the scheme in CSS.
`light-dark()`, `Canvas`, form controls and scrollbars all follow `color-scheme`:

```css
:root[data-view-theme="night"] { color-scheme: dark; }
:root[data-view-theme="parchment"] { color-scheme: light; }
```

`@media (prefers-color-scheme: dark)` does not follow `color-scheme`, only the app's appearance,
so rules written with it ignore a forced theme.

[Pico](https://picocss.com) switches its colours on a `data-theme="light"` or `"dark"` attribute
rather than on `color-scheme`, and CSS cannot set an attribute. A Pico-based system writes it in its
own templates, from the theme:

```html
<html lang="en"{% if env.theme == "night" %} data-theme="dark"{% endif %}>
```

Keep `data-theme` for that alone: Pico reads any value on `<html>` as a forced scheme, so a theme id
there would turn off its automatic dark mode. That is why the app writes themes as
`data-view-theme`.

## Where to go next

- [Templates](/system-development/templates/) — the expressions in `detail` and `states`.
- [Forms](/system-development/forms/#the-system-settings-form) — exposing config to users.
