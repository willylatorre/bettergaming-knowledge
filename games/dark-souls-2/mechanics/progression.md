# Progression, stats, covenants and upgrades

Researched 2026-12-29 from the Dark Souls 2 Wiki (Fextralife) Stats, Agility, Soul Memory, Covenants, Upgrades, Magic, Keys, Dull Ember and Soul Vessel pages.

## Leveling and attributes

Souls are spent at the **Emerald Herald** in Majula to raise one attribute per level. There are nine attributes, maximum Soul Level is 838 (all stats at 99), and every attribute adds at least some HP. Soul level cost rises with each level; respecs use a **Soul Vessel** at Strowen in Things Betwixt (allocated points only, not class base stats, and your level cannot be lowered).

| Attribute | Main effects | Soft caps / notes |
| --- | --- | --- |
| Vigor | HP, petrify resistance | Soft caps 20 and 50; biggest HP gain per point, especially early |
| Endurance | Stamina, slight physical defence and poise | Soft cap 20; stamina keeps rising slowly to 99 |
| Vitality | Equipment load, slight physical defence, poison resistance | Soft caps 29, 49, 70; about 1.5 load per level early |
| Attunement | Spell slots, casts per spell, casting speed, Agility, curse resistance | Slots at 10, 13, 16, 20, 25, 30, 40, 50, 60, 75; casting breakpoints 30/45/60/80 |
| Adaptability | Agility, poise, all resistances, poison bonus | No soft cap; main source of dodge i-frames |
| Strength | Strength-scaling attack, physical defence, guard break ability | Soft caps 40 and 50; two-handing halves weapon requirement |
| Dexterity | Dexterity-scaling attack, poison/bleed bonus, physical defence | Soft caps 40 and 50 |
| Intelligence | Magic/fire/dark attack and defence, casting speed; Sorceries and Hexes | Soft caps 40 and 50 |
| Faith | Lightning/fire/dark attack and defence, casting speed; Miracles and Hexes | Soft caps 40 and 50 |

**Agility** = floor(0.75 × Adaptability + 0.25 × Attunement). It governs roll/backstep invincibility frames, Estus and item speed, guard raise speed and weapon-swap speed. See `mechanics/combat.md` for the breakpoint table; 92, 96 and 99 are common targets.

**Scaling soft caps.** Strength, Dexterity, Intelligence and Faith all follow a similar curve, reaching about 140 bonus at 40 and 155 at 50, with much smaller gains beyond. Physical defence from stats is flat and modest; do not level Vitality or Strength purely for defence.

## Soul Memory and matchmaking

**Soul Memory (SM)** is the total number of souls a character has collected. It never decreases, is shown at the top right of the player status screen, and is the sole matchmaking stat for co-op and invasions (Soul Level does not matter). Soul items and boss souls count when consumed; souls lost on a second death still count; souls recovered from a bloodstain do not count again. NG and NG+ share the same SM ranges.

The wiki lists 45 SM tiers, from Tier 1 (0–9,999) up to Tier 44 (45,000,000–359,999,999) and Tier 45 (360,000,000+), where matchmaking flattens and anyone past the threshold can pair. Each item reaches a set number of tiers up and down:

| Multiplayer item | Down / up tiers | Notes |
| --- | --- | --- |
| White Sign Soapstone | −3 / +1 | Normal co-op sign |
| White Sign + Name-Engraved Ring | −6 / +4 | Ring restricts signs to the same chosen god |
| Small White Sign Soapstone | −4 / +2 | Short co-op session; returns Smooth & Silky Stones |
| Small White Sign + Name-Engraved Ring | −7 / +5 | Widest co-op range |
| Red Sign Soapstone | −5 / +2 | Voluntary PvP summon |
| Dragon Eye | −5 / +5 | Dragon Remnants duel sign; no humanity required |
| Cracked Red Eye Orb | 0 / +4 | Invasion orb (table also lists an 0/+8 variant) |
| Cracked Blue Eye Orb | −3 / +3 | Blue Sentinels invade sinners |
| Bell Keeper's Seal | −1 / +3 | Belfry invasions |
| Crest of the Rat | −1 / +3 | Rat covenant summoning |
| Guardian's Seal | −7 / +6 | Blue Sentinel protection summons |

These tier values are community-tested (credited on the wiki to illusorywall, optic_niko and others) and can change with calibrations. The **Agape Ring** (Straid, 5,000 souls, requires SM above 30,000) absorbs all incoming souls while worn, letting you cap SM for co-op or PvP; it also blocks consuming soul items.

## Covenants

There are nine covenants. Joining is done by speaking or praying to a leader; you may abandon or switch freely via **Sweet Shalquoir** in Majula with no penalty, and **covenant rank is not lost** when you leave. Rank is checked at Sweet Shalquoir. Each covenant grants a ring at rank 0 and rewards at ranks 1–3.

| Covenant | Leader / location | Focus | Rank rewards (highlights) |
| --- | --- | --- | --- |
| Way of Blue | Crestfallen Saulden, Majula | Invader protection; auto-summons Blue Sentinels | Bloodbite Ring (1), Hush (2), Blue Tearstone Ring (3); defeat 1/5/10 invaders |
| Heirs of the Sun | Sunlight altar, Harvest Valley | Co-op; gold summon signs | Sunlight Parma (10 medals), Sun Sword (20), Sunlight Spear (30) |
| Blue Sentinels | Targray, Cathedral of Blue | Defend Way of Blue; duel; invade sinners | Spirit Tree Shield (50), Wrath of the Gods (150), Bountiful Sunlight + Targray's Set (500) |
| Brotherhood of Blood | Titchy Gren, Undead Purgatory | Duel arenas and invasions | Curved Twinblade (50 points), Crescent Sickle (150), Great Chaos Fireball + Nahr Alma set (500) |
| Bell Keepers | Bell Keeper, Belfry Luna/Sol | Belfry invasions | Titanite Slab (10), Hidden Weapon (30), Bell Keeper Set (100) |
| Rat King | Rat King, Grave of Saints/Doors of Pharros | Defend rat territory | Small Smooth & Silky Stones (10 tails), Smooth & Silky Stones (20), Slumbering Dragoncrest Ring (35) |
| Dragon Remnants | Magerold, Iron Keep (needs Petrified Egg) | Dragon Eye duels | Dragon Head Stone (10 scales), Dragon Torso Stone (20), Black Dragon Greatsword (30) |
| Company of Champions | Victor's Stone, Majula | Harder PvE; no co-op summons; enemies never despawn | Great Magic Weapon (10 Awestones), First Dragon Ring (25), Vanquisher's Seal (50) |
| Pilgrims of Dark | Darkdiver Grandahl (three locations) | Dark Chasm of Old dungeons; PvE hexes | Resonant Soul (clear 1), Great Resonant Soul (clear 3), Climax + Xanthous Set (defeat Darklurker) |

Joining the Brotherhood of Blood needs a Token of Spite; Blue Sentinels need a Token of Fidelity. Some rewards are exclusive to covenants (notably Sunlight Spear, Climax, Great Chaos Fireball, Wrath of the Gods, Hidden Weapon), though the wiki notes Chancellor Wellager sells some covenant rewards in NG++.

## Weapon reinforcement

Reinforcement is done by any blacksmith (Lenigrast, McDuff, Ornifex). Each level adds a percentage of the weapon's original base damage and also improves scaling:

| Path | Max level | Materials | Base damage per level |
| --- | --- | --- | --- |
| Normal | +10 | Titanite Shard (+1–3), Large Titanite Shard (+4–6), Titanite Chunk (+7–9), Titanite Slab (+10) | +10% per level (×2 at +10) |
| Special / unique | +5 | Twinkling Titanite | +10% per level (×1.5 at +5) |
| Boss soul weapons | +5 | Petrified Dragon Bone | +30% per level (×2.5 at +5) |

Titanite, Twinkling Titanite and Petrified Dragon Bone can be bought from Chloanne in limited then unlimited quantities as you progress; Crystal Lizards and late-game areas are other sources. Armor can be reinforced with Titanite too, but cannot be infused.

## Infusions (Steady Hand McDuff only)

Give McDuff the **Dull Ember** to unlock infusions. In SotFS the ember is in an iron chest at the Tower Apart bonfire in the Lost Bastille after The Pursuer; in the original it is in Iron Keep. Infusions are reversible with a Palestone and can be applied at any reinforcement level. Most elemental infusions cut physical base damage by about 30.5%, reduce Strength/Dexterity scaling and add that element's scaling and damage.

| Infusion | Stone | Effect summary |
| --- | --- | --- |
| Magic / Fire / Lightning / Dark | Faintstone / Firedrake Stone / Boltstone / Darknight Stone | Converts much of physical damage into the element and adds C-rank scaling; best with matching casting stats and same-element buffs |
| Poison / Bleed | Poison Stone / Bleed Stone | Adds 112 poison/bleed buildup on normal weapons (96 on weapons with existing elemental damage); best on fast or already status-inflicting weapons |
| Raw | Raw Stone | Raises base physical damage about 14.4% but drops scaling to D/E; good for low-scaling weapons or low-level characters |
| Enchanted | Magic Stone | Keeps base damage, lowers other scaling, makes physical damage scale with Intelligence; for high-INT casters |
| Mundane | Old Mundane Stone | Cuts base damage about half and scales off your lowest stat; for evenly leveled builds and low-base weapons |

Weapon spells (Magic Weapon, Sunlight Blade, Dark Weapon etc.) and resin items work on normal and Raw weapons; infused weapons can still take weapon spells but not resin items. Matching the buff element to the infusion adds 30% to existing elemental damage plus the buff's flat damage. Shields can be infused for elemental defence (a few reach 100% in one element, listed on the Upgrades page); armor cannot.

Spell requirements can be reduced with **Skeptic's Spice** (Faith) and **Simpleton's Spice** (Intelligence), down to a minimum of 10 in that stat, by Magerold of Lanafir in Iron Keep.

## Sources

- Stats: https://darksouls2.wiki.fextralife.com/Stats
- Agility: https://darksouls2.wiki.fextralife.com/Agility
- Soul Memory: https://darksouls2.wiki.fextralife.com/Soul_Memory
- Agape Ring: https://darksouls2.wiki.fextralife.com/Agape_Ring
- Covenants: https://darksouls2.wiki.fextralife.com/Covenants
- Upgrades: https://darksouls2.wiki.fextralife.com/Upgrades
- Dull Ember: https://darksouls2.wiki.fextralife.com/Dull_Ember
- Magic: https://darksouls2.wiki.fextralife.com/Magic
- Keys: https://darksouls2.wiki.fextralife.com/Keys
- Soul Vessel: https://darksouls2.wiki.fextralife.com/Soul_Vessel
