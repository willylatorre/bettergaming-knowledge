# Combat mechanics

Researched 2026-12-29 from the Dark Souls 2 Wiki (Fextralife) Combat, Controls, Agility, Equipment Load, Status Effects and Stats pages.

## Core loop

Dark Souls II combat is about stamina, positioning and commitment. Every attack, roll, backstep, block, parry, spell and fast ladder climb spends stamina. Stamina regenerates while you are not acting, more slowly at higher equipment load and while holding a shield up. If you empty the bar you cannot sprint for a short time, and attacks made without enough stamina are slower and weaker.

Damage comes from **Attack Rating (AR)** multiplied by each move's motion value. AR depends on base weapon damage, upgrade level, infusions, stat scaling and buffs. Defence works in two ways: elemental defence (fire, lightning, magic, dark) reduces damage by a percentage, while physical defence (slash, thrust, strike) reduces damage by a flat amount, which makes small physical defence values less impactful late in the game.

## Offence at a glance

| Action | Input (PlayStation) | Notes |
| --- | --- | --- |
| Light attack | R1 | Fast, low stamina; chains into combos |
| Heavy attack | R2 | Slower, stronger, more stamina |
| Two-hand weapon | Triangle | Two-hand right weapon; hold for left weapon or Power Stance |
| Guard break / shoulder push | Forward + R1 | Breaks a humanoid shield guard and opens a riposte window; greatshields resist |
| Backstab | R1 behind an enemy, not blocking | Requires facing and position; some enemies are immune |
| Riposte | R1 on a parried or guard-broken enemy | High critical damage; brief invincibility after |
| Dash attack | Double-tap Circle then R1 | Closing attack after a sprint |
| Jump attack | Forward + R2 | Overhead/gap-closing attack; harder to parry |
| Plunging attack | R1 while falling | Drop attack on enemies below |

Two-handing halves a weapon's Strength requirement, though it does not double your damage scaling. Many Ultra Greatswords and Great Hammers become usable far earlier when two-handed.

## Defence and evasion

| Action | Input (PlayStation) | Notes |
| --- | --- | --- |
| Roll | Direction + Circle | Invincibility frames at the start; distance and recovery depend on equipment load |
| Backstep | Neutral Circle | Short evasive hop; fewer i-frames than a roll, starting later in the animation |
| Guard / block | Hold L1 with shield or weapon | Costs stamina per hit; low stability or empty stamina causes a guard break |
| Parry | L2 with parry shield, some weapons, or small shields | Creates a riposte opening; shield bash on large shields instead |
| Lock on / switch target | R3, then move right stick | Keeps camera focus; disables weapon autotracking, so aim swings manually |

**Agility and i-frames.** Agility is calculated from Adaptability × 0.75 plus Attunement × 0.25. It controls roll and backstep invincibility frames, Estus/item use speed, weapon-swap speed and how fast you raise a guard. Key roll breakpoints from the wiki table (measured at 30 fps, but the seconds are what matter):

| Agility | Roll i-frames | Duration | Notes |
| --- | --- | --- | --- |
| 85 | 6 | 0.20 s | Very tight; starting Bandit is here |
| 88 | 9 | 0.30 s | First meaningful step up |
| 92 | 10 | 0.33 s | Common minimum target |
| 96 | 11 | 0.37 s | Comfortable mid-game target |
| 99 | 12 | 0.40 s | Popular stopping point |
| 105 | 13 | 0.43 s | Generous window |
| 110 | 14 | 0.47 s | Endgame/light-build target |
| 116 | 16 | 0.53 s | High investment |

Agility only improves at breakpoints, so there is no benefit stopping between listed values. Item use also improves noticeably between 90 and 100 Agility; at 100+ Estus takes about 1.93 seconds to drink versus about 2.27 seconds below 90. Agility above 100 gives no extra roll frame until the next breakpoint.

**Equipment load.** Under 30% gives the fast roll, 30–70% the medium roll, and above 70% the slow "fat roll", which keeps the same i-frames but has longer recovery. Above 100% you cannot roll or backstep. Roll distance grows with lighter load. Stamina regeneration also declines steadily as equipment load percentage rises, and holding a shield up slows it further.

## Poise, guard breaks and parries

- **Poise** decides whether an attack animation gets interrupted. It only matters while you are attacking; an idle character always staggers when hit. Each hit removes poise, it regenerates slowly (under 1 per second), and reaching zero staggers you. Most PvE enemies have more poise than a typical player.
- **Guard break** happens when a blocking character runs out of stamina while blocking a hit; their shield is knocked away and they take extra damage and can be riposted. The forward+R1 shoulder push also breaks a humanoid's guard if it connects (except greatshields).
- **Parrying** works on standard weapon attacks; shield attacks and many jump attacks are harder or impossible to parry. A parried player character sits down; take the riposte with R1. Parry timing varies by tool, and the wiki's frame data table is community-produced.
- **Backstabs** happen from behind with a light attack while not blocking. After any backstab or riposte, the victim gets a brief invincibility window, so do not expect to chain more hits immediately.

## Dual wielding and Power Stance

You can equip weapons in both hands and use each hand's own moveset. If you have at least 1.5× the Strength and Dexterity requirements of compatible weapons, holding Triangle enters **Power Stance**: off-hand attacks become combined dual-weapon movesets, generally with wide arcs and two hits per swing. Costs are high (roughly double stamina for the dominant weapon's move) and wind-ups are longer, so use it when you have openings or multiple targets. The dominant weapon's weight class and type decide the moveset; some weapons (for example the Warped Sword) have unique Power Stance attacks. If you only have 1.5× and not 2× stats, note that two-handing's requirement discount does not make up the gap.

## Weapon classes and attack properties

Weapons are grouped into Daggers, Straight Swords, Greatswords, Ultra Greatswords, Curved Swords, Katanas, Curved Greatswords, Piercing Swords, Axes, Great Axes, Hammers, Great Hammers, Fists & Claws, Spears, Halberds, Lances, Reapers, Twinblades and Whips. Each class (and many individual weapons) has its own moveset, reach, stamina cost, poise damage and motion values, so try weapons rather than judging them by AR alone. Boss-soul and special weapons are forged or traded rather than found.

## Status effects

| Status | Effect | Cures / protection |
| --- | --- | --- |
| Bleed | Cuts maximum stamina sharply (around 75%) for several seconds, adds about 200 damage, slows movement and roll recovery | Bleeding Serum/Bloodbite Ring; Bleed infusion applies it |
| Poison | Drains roughly 1,050–1,100 HP over time at a steady tick | Poison Moss, Monastery/Dragon Charm, Divine Blessing, Caressing Prayer; Common Fruit adds resist |
| Toxic | Faster poison variant, roughly 1,365–1,485 damage over a shorter period | Same cures as poison; Toxic Mist applies it |
| Petrification | Instantly kills; death leaves a larger HP penalty than normal death | Fragrant Branch cures statues; Triclops Snake Troches and petrify resist help |
| Curse | Lowers maximum HP and hollows you; typically caps at half health | Human Effigy to reverse; Divine Blessing cleanses buildup; Cursebite Ring slows it |

Youtube-style damage figures in the wiki are community measurements and vary slightly with frame rate. Status buildup bypasses shields, so do not block through poison or bleed if you can avoid it. Bosses and certain enemies are immune to specific statuses.

## Magic in combat

Sorceries need a staff, Miracles a chime, Pyromancies a Pyromancy Flame, and Hexes can use a staff or chime. Spells have limited casts that refill at bonfires and can be restored with herbs. Binoculars allow first-person aiming of spells. Projectiles can sometimes be deflected by attacking them. Casting speed scales with Attunement and slightly with Intelligence/Faith, and breakpoints exist at higher Attunement.

## Controls quick reference (PlayStation)

Move left stick; camera right stick; roll direction + Circle; sprint hold Circle; backstep Circle; jump run + L3 (or Circle via options); R1 light attack; R2 heavy attack; L1 guard/left-hand action; L2 parry (or shield bash); forward + R1 guard break; Triangle two-hand; hold Triangle Power Stance/left two-hand; R3 lock-on; Cross (X) interact; Square use selected item; D-pad up cycle spell, down cycle item, left/right swap hands; Start menu; Select gestures. Ladder controls include Circle to drop off, hold down + Circle to slide, hold up + Circle to climb fast.

## Sources

- Combat: https://darksouls2.wiki.fextralife.com/Combat
- Controls: https://darksouls2.wiki.fextralife.com/Controls
- Agility: https://darksouls2.wiki.fextralife.com/Agility
- Equipment Load: https://darksouls2.wiki.fextralife.com/Equipment_Load
- Status Effects: https://darksouls2.wiki.fextralife.com/Status_Effects
- Stats: https://darksouls2.wiki.fextralife.com/Stats
- Weapons: https://darksouls2.wiki.fextralife.com/Weapons
