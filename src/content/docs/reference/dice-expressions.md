---
title: Dice Expressions
description: The full dice syntax Encounter+ understands — dice, arithmetic, every modifier (kh, kl, dh, dl, r, ro, !, !o, cs, cf, df, sf, b, p), labels and targets.
---

Every roll in Encounter+ goes through the same parser, so the syntax on this page works wherever a
formula is accepted. For how rolling fits into play — the roller, roll tables, rolls in text — see
[Dice & Roll Tables](/guides/dice/).

## Where expressions are accepted

| Place | Notes |
| --- | --- |
| The dice roller's custom formula field | The full syntax |
| Dice in rendered text | Found automatically, or written as `[2d6+3](roll)` — see [Writing Content](/guides/writing-content/#dice) |
| A roll table's first column name | `d100`, `d20` — decides how rows are matched |
| Hit point formulas on a creature | `4d8+12` rolls average or random hit points |
| Initiative formulas | From the game system's initiative configuration |
| The web client chat | `/roll 2d6+3` or `/r 2d6+3` — see [Remote Play](/guides/remote-play/) |
| Roll links in content | `/roll/<formula>/<name>/<type>` |

Expressions are case-insensitive and whitespace is ignored, so `2D6 + 3` and `2d6+3` are the same.

## Dice

```
[count]d<faces>[modifier]
```

`count` is optional and defaults to 1, so `d20` and `1d20` are identical. `faces` is required.

```
d20        one twenty-sided die
4d6        four six-sided dice, summed
2d10       two ten-sided dice
100d6      one hundred six-sided dice
```

Any number of faces works, not just the physical dice — `d7`, `d3` and `d1000` are all valid.

### A system's own dice

Where the number of faces goes, a die the game system declares is written by its id:

```
4dF          four Fate dice: −, −, blank, blank, +, +
2dA + 1dP    two of the system's A dice and one P
3dAkh2       three A dice, the two highest kept
```

`F`, the Fate die, is built in: its sides count −1, −1, 0, 0, +1 and +1, so `4dF` gives −4 to +4.
Every other id comes from the system, which says what each side shows and counts for (see
[Dice types](/system-development/config/#dice-types)). Ids are letters only and matched without
regard to case, `4df` being `4dF`; a formula with an id the system doesn't have, `4dZ`, is
[invalid](#limits-and-edge-cases).

Such a die lands on one of its sides, and the side's value is what the roll adds up: a side
without one counts 0. The roll's detail shows what the sides show, `(−, 0, +, +)`, and the log adds
any symbols the system's dice carry, `failure 1 · success 2`. [Modifiers](#modifiers) compare the
values, so `kh`, `r` and `cs` work as on numbered dice; `!` without a comparison explodes on the
sides the system marks, or else on the highest value.

In the app's dice roller, a system's own dice shaped `d6`, `d8`, `d10`, `d12` or `d20` are thrown
in 3D, drawn as the system says. Those shaped `d2` or `d4` are rolled by the random generator there,
while the roll's other dice are still thrown; numbered `d2`, `d3` and `d4` dice are thrown as usual,
a `d2` there as a six-sided die numbered 1, 2 three times round. In a browser every shape is thrown
in 3D, a `d2` as a coin.

### The bare modifier shorthand

An expression that is *only* a signed number is read as a d20 roll with that modifier — the common
case of tapping a `+7` in a stat block.

```
+7    →  d20 + 7
-2    →  d20 - 2
```

## Arithmetic

Dice and numbers can be combined with the usual operators:

| Operator | Meaning |
| --- | --- |
| `+` | Add |
| `-` | Subtract |
| `*`, `x`, `×` | Multiply |
| `/`, `÷` | Divide |
| `(` `)` | Group |

Multiplication and division bind tighter than addition and subtraction, and brackets override that.

```
2d6 + 3
1d8 + 1d6 + 4
(1d6 + 3) * 2
d6 x (100 + d6)
4d6 / 2
```

:::note[Whole numbers only]
Everything is integer arithmetic. Division truncates — `7/2` is `3` — and a division by zero is not
evaluated at all.
:::

## Modifiers

A modifier is written directly after the die, with no space. Most take an optional
[comparison](#comparison-operators) and a number; where one is omitted the default in the table
applies.

| Modifier | Name | Default | What it does |
| --- | --- | --- | --- |
| `kh[n]` | Keep highest | `kh1` | Keeps the `n` highest dice, discards the rest |
| `kl[n]` | Keep lowest | `kl1` | Keeps the `n` lowest dice, discards the rest |
| `dh[n]` | Drop highest | `dh1` | Discards the `n` highest dice |
| `dl[n]` | Drop lowest | `dl1` | Discards the `n` lowest dice |
| `r[cmp]<n>` | Reroll | `r1` | Rerolls any matching die, repeatedly, until it no longer matches |
| `ro[cmp]<n>` | Reroll once | `ro1` | Rerolls any matching die exactly once, keeping the new value whatever it is |
| `![cmp]<n>` | Explode | max face | Adds an extra die for every matching die, and keeps going while the new die also matches |
| `!o[cmp]<n>` | Explode once | max face | Adds one extra die for every matching die, and stops there |
| `cs[cmp]<n>` | Count successes | `cs1` | The result becomes the *number* of matching dice, not their sum |
| `cf[cmp]<n>` | Count failures | `cf1` | The result becomes the number of matching dice, counted as failures |
| `df[cmp]<n>` | Deduct failures | `df1` | Sums the dice, then subtracts 1 from the total for each matching die |
| `sf[cmp]<n>` | Subtract failures | `sf1` | Sums the dice, with each matching die subtracted instead of added |
| `b[n]` | Bonus dice | `b1` | On one `d100` only: `n` extra tens dice, the lower result kept — see [Bonus and penalty dice](#bonus-and-penalty-dice) |
| `p[n]` | Penalty dice | `p1` | On one `d100` only: `n` extra tens dice, the higher result kept |

Discarded and rerolled dice are not thrown away in the display — they stay in the roll detail with a
`☓` beside them, so you can see what the dice actually did.

### Comparison operators

`r`, `ro`, `!`, `!o`, `cs`, `cf`, `df` and `sf` all take an optional comparison in front of their
number:

| Written | Matches |
| --- | --- |
| `=` or nothing | Equal to |
| `>` | Greater than |
| `>=` | Greater than or equal |
| `<` | Less than |
| `<=` | Less than or equal |

So `r1` and `r=1` are the same, and `r<3` rerolls anything under 3.

### Examples

```
2d20kh1        advantage — roll two d20, keep the higher
2d20kl1        disadvantage
4d6dl1         ability score — roll four d6, drop the lowest
4d6r1          great weapon fighting — reroll 1s until they are not 1s
4d6ro<3        reroll 1s and 2s, once each
2d6!           exploding sixes, chaining
2d6!o          one extra die per six, no chain
1d10!>=8       explode on 8, 9 or 10
6d10cs>=7      count how many dice rolled 7 or better — a result of 3 is three successes
10d6sf<3       sum the dice, subtracting any that rolled under 3
```

:::caution[One modifier per die]
A die group takes a single modifier. `4d6dl1kh2` is not stacked — parsing stops at the second
modifier and the rest of the expression is dropped. Combine dice in separate groups instead, or pick
the one modifier that expresses what you want.
:::

### Bonus and penalty dice

Call of Cthulhu's bonus and penalty dice add tens dice to a percentile roll. Every tens die is read
with the same units die, and a bonus keeps the lowest result, a penalty the highest:

```
1d100b1    one bonus die — 44 or 24 keeps 24
1d100b2    two bonus dice
1d100p1    one penalty die — 21 or 41 keeps 41
```

A tens die of 00 with a units die of 0 is 100, the worst result, so a bonus die never keeps it over
another reading. The detail lists every reading with the ones not kept marked `☓` — `(44☓, 24)`.
`b` and `p` work only on a single `d100` (`1d100`, `d100`), take no comparison, and go up to 10
dice; anything else makes the formula invalid rather than rolling a plain d100. One bonus die and
one penalty die cancel out, which the game system's roll menu does for you (see
[Dice](/system-development/config/#dice)).

## Advantage, disadvantage and criticals

The roller can upgrade an expression rather than making you rewrite it:

| Upgrade | Effect |
| --- | --- |
| **Advantage** | Every `d20` in the expression becomes `2d20kh1`; other dice, a system's own 20-sided dice too, are untouched |
| **Disadvantage** | Every `d20` becomes `2d20kl1` |
| **Critical** | Every die's count is doubled — `2d6+3` becomes `4d6+3` |

Advantage and disadvantage replace any modifier already on the d20, so a formula written with `kh`
by hand and then rolled with advantage does not compound.

## Roll names and types

A roll can carry a label and a type, which is what lets the roll log tell one roll from another and
what selects the dice theme it is rolled with.

The types are `attack`, `damage`, `heal`, `check` and `save`.

In Markdown, the label is the link title and the full form is a path:

```markdown
[2d6+3](roll "fire damage")
[+7](/roll/d20+7/Longsword/attack)
```

In the web client chat, the label goes in brackets, optionally with the type after a colon:

```
/roll 2d6+3 [Fire damage]
/roll d20+7 [Longsword: attack]
```

Under D&D 5E the app also guesses the type when none is given — a leading `+` reads as an attack, a
`d20` as a check, and a formula near the word *damage* as damage.

## Labelled terms

A term can carry a label of its own, in brackets right after it, with no space between:

```
1d12[Hope] + 1d12[Fear] + 2
2d20kh1[Advantage] + 5
1d20 + 2[Agility]
```

The label names the term's dice in the roll's detail — `Hope (7) + Fear (3) + 2` — and stays in the
formula, so the logged roll reads the same way again. A label keeps its case, may hold spaces, and
can be up to 64 characters; it cannot contain brackets. Labels don't change the result.

What a label is for is up to the game system: its `config.json` can colour labelled dice in the 3D
roller and read an outcome from them, such as Daggerheart's *with Hope* — see
[Dice](/system-development/config/#dice). Without that, a label only names the dice.

In chat, brackets after a space are the roll's name, not a label, and only at the end:

```
/roll 1d12[Hope] + 1d12[Fear] + 2 [Agility: check]
```

## Targets

A comparison after the whole formula gives the roll a target:

```
1d100 <= 65         Call of Cthulhu: roll under the skill
1d20 + 5 >= 15      a check against a difficulty
1d100b1 <= 65       a target with a bonus die
4d10cs>=6 >= 3      three or more successes
```

The result is still the number rolled; the target decides whether the roll succeeded, and the roll
log shows **Success** or **Failure** beside it. The comparisons are those of the
[modifiers](#comparison-operators): `<=`, `>=`, `<`, `>` and `=`. A game system can read more from
a target — Call of Cthulhu's *Hard* and *Extreme* successes, critical and fumble — through its
[dice outcomes](/system-development/config/#dice), which then replace the plain success or failure.

The target goes last, after a number, a closing bracket or a label. Right after a modifier's
letters a comparison is the modifier's own, so `4d10cs>=6` counts successes and has no target,
while `4d10cs>=6 >= 3` compares that count with 3. Spaces around the comparison are optional, and
the formula writes it back as `1d100 <= 65`.

A target travels with the formula, so it works wherever a formula does: roll links, chat and sheets.

```markdown
[Spot Hidden 65%](/roll/1d100<=65/Spot Hidden/check)
```

```
/roll 1d100 <= 65 [Spot Hidden: check]
```

In a link the comparison can be written plainly, as above, or percent-encoded (`%3C%3D`); both read
the same. Added terms from a roll menu go before the target, so it stays last.

## Limits and edge cases

- **Dice count and faces** are each capped at 1,000,000.
- **Rerolling and exploding** stop after about 100 extra dice per die, so `d6!` on a run of sixes
  terminates rather than hanging.
- **Roll detail** — a group of more than 10 dice reports only its total; the individual rolls are not
  listed or sent to players.
- **Thousands separators** in a number are ignored: `1,000d6` is a thousand d6.
- **Automatic detection in text is narrower than the parser.** Prose is scanned for the plain
  `2d6+3` shape only, so an expression with `!`, `r`, `cs` or brackets in it has to be written as an
  explicit [`(roll)` link](/guides/writing-content/#writing-a-roll-yourself) to become tappable.
- **Text the parser can't read ends the formula.** It rolls what it read from the start and ignores
  the rest, so `2d6+3 fire` rolls `2d6 + 3`, and `4d6dl1kh2` rolls `4d6dl1` (see
  [One modifier per die](#examples)). The roll's formula is written back as it was read, so the log
  shows what was actually rolled. Only an expression with nothing readable at its start produces no
  roll — in chat it comes back as *Invalid expression*.

## Where to go next

- [Dice & Roll Tables](/guides/dice/) — the roller, rolls in content, and roll tables.
- [Writing Content](/guides/writing-content/) — dice inside Markdown, and links to your own content.
- [Dice Roller Settings](/settings/dice-roller/) — rollers, random generator, sound and themes.
- [URL Scheme](/reference/url-scheme/) — opening the app with a link.
