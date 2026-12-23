---
title: Views
description: Building detail screens — choosing between HTML templates and native views, layout, view types, data iteration, computed attributes and partials.
---

A **view** is the detail screen for an entity type: the stat block, the spell card, the character
sheet. You can build it as an HTML template or as a native view definition.

## Which renderer?

Use an **HTML template** for new systems. The app and the browser show the same markup, so your
players can open the entry during [remote play](/guides/remote-play/). A native view exists only in
the app: in a browser, players get a message that the renderer isn't available for that entry.

| Renderer | Built from | In the app | In a browser |
| --- | --- | --- | --- |
| `html` (recommended) | [`views/<name>.html`](#the-html-renderer) | Yes | Yes |
| `sheet` ([preview](/system-development/sheets/)) | `sheets/<id>/` | Yes | Yes |
| `native` | `views/<label>.json` | Yes | No |

- Pick `html` for anything that mostly displays: creatures, spells, items.
- Pick `sheet` for a character sheet with inputs and rules.
- Pick `native` only when the type never needs to open in a browser.

`native` is still what a type gets when `config.json` sets no renderer, so choose `html` or `sheet`
[explicitly](#the-html-renderer).

The next sections, from [Anatomy](#anatomy) to [Partials](#partials), and
[Compact views](#compact-views) describe native view definitions.
[Computed attributes](#computed-attributes) are there for every renderer.

Reference: [ViewDefinition](/reference/schema/view-definition/).

## Anatomy

The root is a layout container; everything below it is a tree of views:

```json
{
  "spacing": 8,
  "padding": [16],
  "views": [
    {
      "type": "hStack",
      "spacing": 8,
      "views": [
        {
          "type": "vStack",
          "spacing": -1,
          "views": [
            { "style": "title",    "value": "{{name}}" },
            { "style": "subtitle", "value": "{{data.school | map: 'SpellSchool'}}" }
          ]
        },
        { "type": "image", "value": "/icons/spell/{{data.school}}.png", "height": 52 }
      ]
    },
    { "type": "divider" },
    { "type": "text", "value": "{{descr}}" },
    { "type": "tags", "attribute": "tags" }
  ]
}
```

The root accepts `type` (a layout type — `vStack` by default), `spacing`, `padding`, `alignment`,
`bgColor`, `bgImage`, `width`/`height`/`frame`, `views`, `bgViews` (drawn behind the content) and
`debug`.

## Values are templates

Almost every string a view renders is a [template](/system-development/templates/) evaluated
against the entity's context:

```json
{ "type": "text", "value": "{{data.size | map: 'Size'}} {{data.type | map: 'MonsterType'}}, {{data.alignment | map: 'Alignment'}}" }
```

A view whose rendered `value` is empty is **dropped**, along with, in most cases, its container.
That is why a stat block does not show a blank “Damage Resistances” line for a creature that has
none — no `visibleIf` is required for the common case.

## View types

**Layout** — `vStack`, `hStack`, `zStack`, `lazyVStack`, `flow`, `scroll`, `grid`, `gridRow`,
`spacer`, `divider`, `disclosureGroup`, `tabs`.

**Content** — `text`, `label`, `image`, `icon`, `tags`, `progress`, `statBlock`.

**Data-driven** — `list`, `table`, `tableRow`, `partial`, `field`.

**Interactive** — `button`, `buttonGroup`, `menuButton`, `checkbox`, `checkboxGroup`.

Common properties across all of them: `title`, `value`, `attribute`, `attributeType`, `style`,
`link`, `alignment`, `spacing`, `padding`, `color`, `bgColor`, `bgImage`, `borderWidth`,
`borderColor`, `borderEdges`, `cornerRadius`, `width`, `height`, `frame`, `imageResizeMode`,
`visibleIf`, `hiddenIf`, `action`, `custom`, `views`.

`statBlock` is a container that draws itself with the theme's stat-block styling — parchment
background, decorative top and bottom bars, the horizontal rules. Wrap a creature's stats in one
and the framing comes for free.

## Styles

`style` names an entry in the theme's `textStyles` (or `tableStyles` for a table, `buttonStyles`
for a button, and so on):

```json
{ "style": "title",    "value": "{{name}}" }
{ "style": "heading3", "value": "Actions" }
{ "style": "stats-body", "value": "{{data.speed}}" }
```

Keeping every typographic decision in the [theme](/system-development/themes/) rather than inline
on the view is what lets a system be restyled without touching its views.

## Iterating over data

A `list` renders its child views once per element of an array:

```json
{
  "type": "list",
  "attribute": "data.actions",
  "custom": { "divider": true },
  "views": [
    { "type": "partial", "value": "monster-feature" }
  ]
}
```

Inside the loop, paths are relative to the **element**, so `{{name}}` is the action's name, not the
creature's. `custom.divider` inserts a divider between elements, and
`custom.alternatingRowBackground` (`"even"` or `"odd"`) suppresses the row background on
alternating rows.

What the loop yields depends on what the attribute holds:

| `attribute` resolves to | Each iteration provides |
| --- | --- |
| an array of objects | the object itself |
| an array of scalars | `{ "value": … }` |
| a positive integer *n* | *n* iterations of `{ "value": 1 … n }` |
| an object, with `attributeType` set | `{ "key": …, "value": … }`, one per option of that type, in the type's order — including options the object has no entry for |

That last row is how ability scores render: the object `data.abilities` is walked in the order of
the `Ability` type, so STR, DEX, CON, INT, WIS, CHA come out in the right sequence and a missing
score still gets a row.

An empty array renders nothing at all, title included.

### Tables

A `table` with an `attribute` treats its first child view as the header row and its last as the
row template:

```json
{
  "type": "table",
  "style": "clean",
  "attribute": "data.abilities",
  "attributeType": "Ability",
  "views": [
    { "type": "tableRow", "views": [ { "value": "ABILITY", "style": "sheet-label" }, { "value": "MOD", "style": "sheet-label" } ] },
    { "type": "tableRow", "views": [ { "value": "{{key | map: 'Ability'}}" }, { "value": "{{value | modifier}}" } ] }
  ]
}
```

Without an `attribute`, a table simply lays out the rows you give it.

## Context

By default a view sees the **local** context — the entity at the top level, the element inside a
loop. `context` changes that:

```json
{ "context": "global" }   // the whole entity, even inside a loop
{ "context": "mixed" }    // the whole entity, with the local item available as `self`
```

`mixed` is the one to reach for when a row needs both its own values and something from the
creature that owns it.

## Conditional views

```json
{ "type": "partial", "value": "monster-stats-new", "visibleIf": "attributes.ruleset == '5.5e'" },
{ "type": "partial", "value": "monster-stats",     "visibleIf": "attributes.ruleset == '5e' or attributes.ruleset == null" }
```

This is the shape used to ship two stat block layouts in one system and switch between them per
entity.

## Partials

`views/partials/` holds two kinds of reusable fragment.

**View partials** are `.json` files containing a single view, included by name:

```json
{ "type": "partial", "value": "monster-stats" }
```

Adding an `attribute` scopes the partial to a sub-object:

```json
{ "type": "partial", "value": "character-ability", "attribute": "data.abilities.str" }
```

**Text partials** are `.md` files of Markdown-with-templating, included from inside a template
string:

```
{% include 'spell-primary.md' %}
{% include 'activation.md' data.activation %}
```

They are the right tool for prose-shaped output — the “**Casting Time:** 1 action” block of a
spell card is a text partial, not fifteen nested stacks. And because a form's summary row can
include the same file, the editor and the detail view stay phrased identically. See
[Templates](/system-development/templates/#partials).

## Computed attributes

`views/transforms/<label>.json` is a [DataTransform](/reference/schema/data-transform/): a recipe
that enriches an entity's context before any view reads it. Derived values belong here, not in
storage.

```json
{
  "attributes": [
    {
      "data.xp": "#{{data.cr | valueMap: 'ChallengeRatingToXP'}}",
      "data.armor": "#{{data.ac | integer}}",
      "data.passivePerception": "#{% if data.passivePerception %}{{data.passivePerception}}{% else %}{% eval %}10 + {{data.abilities.wis | modifier | default: 0}}{% endeval %}{% endif %}",
      "data.proficiencyBonus": "#{% if data.proficiencyBonus %}{{data.proficiencyBonus}}{% else %}{{data.cr | map: 'ProficiencyBonus', '0'}}{% endif %}"
    },
    {
      "data.initiativeValue": "# 10 + {{data.initiativeBonus}}"
    }
  ]
}
```

Three things to note:

- A rendered result prefixed with `#` is **evaluated as a formula**, so arithmetic works.
- `attributes` is an **array of groups**, processed in order. A later group can read what an
  earlier one computed — that is why `data.initiativeValue` sits in its own group, after
  `data.initiativeBonus` exists.
- The pattern `{% if stored %}{{stored}}{% else %}{{derived}}{% endif %}` gives a computed default
  that an author can override by filling the field in.

A transform also has `references` (key paths whose entity references are resolved and inlined
before attributes are computed, so a character's class data is readable) and `modifiers` (where
global modifiers are gathered from, see below). Transforms follow the same `extends` fallback as
views: an NPC with no transform of its own uses the Monster one.

### Gathering modifiers

Each entry in `modifiers` names a list in the entity's data, or a single object, whose items carry
`modifiers` of their own. Those with `"scope": "global"` are collected before `attributes` are
computed and apply to the whole entity: a ring's +1 to armor class, a species' speed. An entry is a
plain key path, or an object that also says which items count:

```json
"modifiers": [
  "data.classes.features",
  "data.species",
  { "attribute": "data.items", "filter": "equipped != false and (attunement != true or attuned == true)" },
  "data.feats"
]
```

With a plain key path, an item counts unless its `enabled` or `equipped` is `false`. A `filter`
replaces that check, so your system decides what "active" means. It is a predicate tested against
each item, in the syntax a [`query`](/system-development/templates/#query) filter uses, and `$` key
paths read the entity's context: `level <= $data.level`. A key that an item doesn't have reads as
nothing, so `equipped != false` holds for an item without `equipped`. A modifier whose own
`enabled` is `false` is skipped either way. A filter that isn't a valid predicate fails the
transform when the system loads: nothing is computed, and the context carries the error as
`data.error`.

The filter runs before `attributes`, so it can't read values the transform computes. Test what
the item stores.

For items in a list inside another, `"parents": true` lets the filter read what holds each item, as
it does for [an attribute](#gathering-across-lists), and `variables` names values of the item for
its modifiers to use. Here a class feature counts once its class has reached the feature's level,
and its modifiers read that class's level as `@classLevel`:

```json
{
  "attribute": "data.classes.features",
  "parents": true,
  "filter": "level == nil or level <= parent.level",
  "variables": { "classLevel": "parent.level" }
}
```

### How modifiers apply

A modifier changes the value at its `attribute`: `{ "mode": "add", "attribute": "data.ac",
"value": "1", "scope": "global" }`. When several change the same value, their mode decides the
order, not where they come from:

| Order | Mode | What it does |
|---|---|---|
| 1 | `add` | A bonus or a penalty, added to the number. With no number there, it sets one. Text is added to a list instead (see below). |
| 2 | `multiply` | Multiplies the number, bonuses included. A whole number is rounded down. |
| 3 | `downgrade` | At most: lowers a higher value. |
| 4 | `upgrade` | At least: raises a lower value. Of several, the highest counts. |
| 5 | `override` | Exactly: the final value, over every other modifier. Also sets text and booleans. |

A Strength of 18 with a belt that makes it at least 21 and a blessing of +1 is 21, in whatever order
the two are gathered. Don't use `override` for a base value: bonuses no longer count on top of it.

`downgrade` and `upgrade` compare numbers, or the proficiency levels `half`, `proficient` and
`expertise`; having none is the lowest.

A `value` is a number, text, or a formula of the entity's data, `10 + @data.abilities.dex.modifier`,
whose result is rounded down. A path that finds nothing is 0. A modifier that can't be applied, such
as a number added to text, is logged and changes nothing.

`add` with text puts it in a list: a resistance or a language granted by a feature,
`{ "mode": "add", "attribute": "data.damageResistances", "value": "poison" }`. The text is added once,
after what the list already holds; with nothing there, the list is made. Text is never added to text
or to a number.

A formula reads the value as it stands when the modifier is applied, bonuses before it included. That
is how to write a cap: "+1, to a maximum of 30" is
`min(1, max(0, 30 - @data.abilities.str.value))`.

Modifiers have no conditions yet. A feature that counts only sometimes ("while you aren't wearing
armor") can get a plain modifier for the usual case, with the condition left in its text; the player
corrects the exception with an override or a modifier of their own.

By default all of this happens after `attributes` are computed. To apply modifiers earlier, so later
attributes use the result, list their targets in a group's own `modifiers`; those are applied before
the group's keys. A target is the start of a path, or a pattern after `r/`:

```json
{
  "modifiers": ["r/^data\\.ac$"],
  "data.ac": "#{% if overrides.ac != nil %}{{overrides.ac}}{% else %}{{data.ac}}{% endif %}"
}
```

The mode order holds within one group. Here the player's own value, kept in `overrides.ac` by an
earlier group, is laid over the result, so it beats every modifier.

### Gathering across lists

An attribute that reads a key path through lists, such as `data.classes.features.actions`, gets
every action of every feature of every class as one list. By default each element's `path` and
`keyPath` are only its position in that flattened list, which a sheet can't write to. Add
`"parents": true` to keep where each element really is and what holds it:

```json
"sheet.classActions": {
  "attribute": "data.classes.features.actions",
  "parents": true,
  "map": { "source": "{{self.parent.parent.name}}: {{self.parent.name}}" },
  "filter": "parent.level <= parent.parent.level"
}
```

Each element then has:

- `path`, its address as a sheet writes it, `data.classes[aB3x].features[2].actions[0]`: a list
  item by its `id` where it has one, by position otherwise.
- `keyPath`, the same with positions only, `data.classes.0.features.2.actions.0`.
- `parent`, the nearest object above it, here the feature, which has its own `path`, `keyPath`
  and `parent` (the class), and so on up to, but not including, `data`. Objects reached by a key count too: in
  `data.species.traits.actions`, an action's parent is the trait and the trait's parent is the
  species.

`map` templates (`{{self.parent.name}}`) and `filter` predicates (`parent.parent.level`) can read
`parent`. Once they have run, `parent` is removed, so the gathered list doesn't carry a copy of
every class with it. Copy what you need in the `map`. A `merge` of the list keeps each element's
`path` and `keyPath`. A key path through no list is read as it is without the option, and an
item's own `parent` key is replaced while the option runs.

### Texts as HTML

A [sheet](/system-development/sheets/) shows long texts as HTML, but they are stored as Markdown.
`html` names the fields to convert:

```json
"sheet.items": { "attribute": "data.items", "html": ["descr"] }
```

Each field is replaced by its HTML, under its name with `HTML` added: `descr` becomes `descrHTML`.
The Markdown isn't kept, because a sheet already has it in the entity's model, and long texts sent
twice make up much of a big character. Dice links and images come out as with the
[`md`](/system-development/templates/) filter. A blank or missing text gets no HTML.

`html` works on a list or on a single object, and runs after `map` and `filter`, so it converts what
`map` wrote, and only the elements `filter` kept. It takes the element's own fields, not nested ones
such as `options.text`.

Use it for lists made for a sheet. Where a template also reads the Markdown, add the HTML beside it
in the `map` instead: `"descrHTML": "{{self.descr|md}}"`.

An app version without this option ignores it, and the sheet gets no HTML. Set your system's
`compatibility.minimum` to a version that has it.

Because everything a transform computes is present on the context, views, list subtitles and
combatant details all read the same values.

## Compact views

`views/<label>-compact.json` is a second layout for the same type, chosen automatically when the
view is rendered into a narrow enough space — a floating panel over the battle map, a secondary
column. Omit it and the full view is used at every width.

## The HTML renderer

This is the recommended way to build a view, and what makes a type readable in a browser. Set it in
`config.json`:

```json
"entities": {
  "Character": {
    "view": {
      "renderer": "html",
      "template": "character",
      "updateMode": "reload"
    }
  }
}
```

The template is `views/<name>.html` — a full Stencil template with the entity context available,
free to pull in CSS and JavaScript from the system's `assets/` folder. `updateMode` controls
refresh behavior: `load` (once), `reload` (every appearance), `event` (on change) or `none`.

Renderer values are `native` (the default), `html`, `custom` and `sheet`.

Write `{{ runtime }}` after the content and before your own scripts. It is the app's own plumbing,
the same in every template and kept up to date by the app: today it loads the
[sheet SDK](/system-development/sheets/) with `ep-ui.js`, which gives every roll link a menu — a
right-click, or a long press on a touch screen — with the system's
[roll options](/system-development/config/#dice), and rolls the links in a browser. Table and
status-effect templates take it too; page templates already do. A template that loads `ep.js`
itself keeps working: the second copy does nothing.

```html
<main>…</main>
{{ runtime }}
{% for src in env.scripts %}<script src="{{ src }}"></script>{% endfor %}
```

For a full character sheet with inputs and rules, use the `sheet` renderer, which opens a
[sheet](/system-development/sheets/) rather than a template. A template can still follow its entity
and bind a few values live; see [In a template](/system-development/sheets/#in-a-template).

## Debugging

Set `"debug": true` on a view definition to visualize its layout. A file that fails to decode is
replaced with an error view that renders the decoder's message where the content would be, and a
transform that fails to decode writes its message to `data.error`.

## Where to go next

- [Templates](/system-development/templates/) — the filters and tags used throughout this page.
- [Themes](/system-development/themes/) — where `style` names come from.
- [ViewDefinition reference](/reference/schema/view-definition/) — every key and enum value.
