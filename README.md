# Monsheri WeakAuras (Legion 7.3.5)

WeakAuras for WoW Legion 7.3.5. Each aura is an import string in a text file. Made for WeakAuras 2.x on the 7.3.5 client (tested on WeakAuras 2.16.3), ElvUI optional.

## What is where

| Folder | Aura | File | Version | What it does |
| --- | --- | --- | --- | --- |
| `general/` | Incoming Damage | `IncomingDamage.txt` | 1.0.2 | Live log of damage and healing taken |
| `general/` | Gear Bar | `GearBar.txt` | 1.0.2 | Talents, gear, equipment set and artifact in one row |
| `monk/` | Monk Mobility | `MonkMobility.txt` | 1.0.4 | Roll, Chi Torpedo, Tiger's Lust, Flying Serpent Kick, Detox, Provoke, Transcendence |
| `monk/` | Monk Control | `MonkControl.txt` | 1.0.0 | Kick and crowd control icons, Touch of Karma, Touch of Death glow |

`general/` works for any class, `monk/` is for Windwalker Monk.

## How to import
1. Open the file and copy the whole text (it starts with `!`).
2. In game: `/wa`, then **New**, then **Import**, paste, **Import**.
3. WeakAuras may warn about "outdated triggers" when importing; it converts them itself, this is normal.
4. If you had an older version of the same aura, delete it first so no old copy keeps running.

## WeakAuras for the 7.3.5 client
The auras were made and tested on WeakAuras 2.16.3 adapted for the 7.3.5 client. A copy of that build is attached to the Releases page of this repository (it is the official WeakAuras code, GPL-2.0, by the WeakAuras Team).

## Incoming Damage (`general/IncomingDamage.txt`)

![Incoming Damage](docs/screenshots/incoming-damage.png)

A live log of damage and healing taken by your character. Port of "Incoming Damage Scrolling Text" (Dragonflight) to Legion 7.3.5, with incoming healing added. Original WeakAura: wago.io/gw1vFY36o

- Spell icon on the left; a bar with the health left after the hit and a segment in the damage school color showing the hit (ElvUI bar texture if ElvUI is loaded).
- Amount and percent of max health (5.4K [6.8%]) and the spell name.
- Healing as a light green segment (+22K [0.9%]), effective healing only, overhealing excluded.
- Misses, dodges, parries and blocks as separate rows.
- Repeated hits of the same spell merge into one row with a counter (x4).
- The list grows from the bottom up, up to 15 rows, 25 seconds each. When you die the list freezes and the last hit gets a red border.
- `TEST` button under the list: left click shows a demo, right click also shows the death freeze. Set `SHOWTEST = false` at the top of the Init Action to hide it.
- Settings at the top of the Init Action: `ROWS`, `LIFE`, `FADE`, `MERGE`, `BARW`. Damage absorbed by shields is not shown.

## Monk Mobility (`monk/MonkMobility.txt`)

![Monk Mobility](docs/screenshots/monk-mobility.png)

Mobility cooldown icons: colored icon with a yellow timer only while on cooldown (`1m`, `2m` from 60 seconds), blue cooldown shading and a short flash when ready.
- Roll and Chi Torpedo share a slot (Chi Torpedo only if you know it); charges are the number on the icon, bottom right.
- Tiger's Lust: your buff on any unit, then its cooldown.
- Flying Serpent Kick: cooldown read by spell id.
- Detox, Provoke.
- Transcendence and Transfer share one slot: Transfer when the statue exists, Transcendence in combat when it does not.

## Monk Control (`monk/MonkControl.txt`)

![Monk Control](docs/screenshots/monk-control.png)

In combat all icons are shown, out of combat only those on cooldown.
- Spear Hand Strike, Arcane Torrent (blood elf), Paralysis, Leg Sweep.
- Disable: the root timer in red while the target is rooted, then the slow timer in yellow until it ends.
- Touch of Karma: buff timer first, then the cooldown.
- Touch of Death helper (no icon): glows the action button `ElvUI_Bar6Button8` in combat while the spell is ready; out of combat it blinks for 2.5 seconds when the cooldown comes back. If your Touch of Death sits on another bar, change the button name in the glow action of that aura.

## Gear Bar (`general/GearBar.txt`)

![Gear Bar](docs/screenshots/gear-bar.png)

One row showing your talents, equipment and artifact.
- Selected talents, one per tier.
- Equipped legendaries and trinkets with item level above each (colored by quality, upgrades included).
- Equipped item level above the equipment set icon, with the set name next to it. The set shows only when worn; a partly worn set (up to 3 pieces swapped) is yellow with the missing count, e.g. `SET: DPS (-1)`.
- Artifact icon, level and artifact power under the set name.
- Hover any icon for the talent or item tooltip. Everything moves as one aura. Size, spacing and scale are set at the top of the Init Action (`ICON`, `GAP`, `SCALE`).

## License
MIT, see [LICENSE](LICENSE). Incoming Damage is based on the original WeakAura linked above; credit goes to its author.
