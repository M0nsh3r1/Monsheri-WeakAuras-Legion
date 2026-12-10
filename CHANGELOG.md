# Changelog

## Incoming Damage 1.0.2
- The list grows from bottom to top, anchored by its bottom left corner, newest row at the bottom.
- 15 rows, each shown for 25 seconds, the last 3 seconds fade out (was 10 rows, 10 seconds).
- Health bar uses the ElvUI health texture and color, plain Blizzard bar without ElvUI.
- Shadow damage is purple.
- Hits and ticks of the same spell within 1.5 seconds merge into one row with the total and a counter (`Burning Ground x4`). Healing merges the same way. A merged row moves to the top and its timer restarts.
- On death the list freezes without fading and the last damage taken gets a red border. After release the list runs again; new events are not logged while frozen.
- `TEST` button under the list replaces the `/incdmg` command (WeakAuras blocks slash commands from auras).
- Settings at the top of the Init Action: `ROWS`, `LIFE`, `FADE`, `MERGE`, `BARW`.

## Incoming Damage 1.0.1
- Port of "Incoming Damage Scrolling Text" to Legion 7.3.5 with incoming healing.

## Monk Mobility 1.0.4
- Disable moved to Monk Control. Provoke and Transcendence shifted left to close the gap.
- Roll and Chi Torpedo charges are the number on the icon itself, bottom right. The separate stack auras are gone.
- Timers: yellow for 59 seconds and below, white `1m`, `2m` from 60 seconds instead of `1:15`; rounded to the nearest second.
- Cooldown shading is blue instead of black.

## Monk Mobility 1.0.3
- Transcendence and Transfer merged into one aura in one slot.
- Flying Serpent Kick: cooldown is read by spell id, so the in-flight second stage no longer hides it.

## Monk Mobility 1.0.2
- Tiger's Lust: your buff on any unit, then its cooldown.
- Roll and Chi Torpedo share a slot, Chi Torpedo only loads if you know the spell.

## Monk Mobility 1.0.1
- First version: Roll, Chi Torpedo, Tiger's Lust, Flying Serpent Kick, Transcendence, Detox, Disable, Provoke.

## Monk Control 1.0.0
- First version: Spear Hand Strike, Arcane Torrent, Paralysis, Disable, Leg Sweep, Touch of Karma, Touch of Death glow.

## Gear Bar 1.0.2
- The equipment set shows only when worn. A partly worn set (up to 3 pieces swapped) is yellow with the number of missing pieces, e.g. `SET: DPS (-1)`. Otherwise the set icon and name are hidden and only item level and artifact stay.
- The row is anchored by its left edge, so it no longer shifts when the text changes.
- Fixed a broken color code in the set name.
