# Combat

Researched 2026-12-29 from the Fextralife Stats, Endurance, Strength, Dexterity, Intelligence, Faith, Vitality, Attunement, Weapons, Weapon Scaling, Upgrades, FAQ, Enemies and Walkthroughs pages.

> Source note: the wiki's dedicated Combat page (`/COMBAT`) currently returns no article text when checked on 2026-12-29. This document therefore assembles combat mechanics from the wiki's stat, equipment, upgrade and walkthrough pages.

## The core loop

Dark Souls combat is turn-based in disguise. Enemies telegraph attacks, commit to recovery frames, and punish greedy follow-ups. The player's job is to read the animation, avoid or absorb the hit efficiently, and land one or two safe attacks during the opening. The Fextralife walkthrough page frames boss fights as observation (what triggers each move and how long recovery lasts), strategy (how to stay alive and where to strike) and execution (practice). It also stresses that most bosses can be beaten without taking damage if you choose the conservative option first.

Every offensive and defensive action except a neutral walk costs stamina. Attacking, blocking a hit, rolling, sprinting, jumping, backstepping and some weapon skills all drain the bar. Stamina regenerates after a short pause in activity; heavier equipment slows recovery. At zero stamina the character cannot attack, block or roll until some returns, which is why leaving a small reserve is more important than squeezing in one extra swing.

## Health, stamina and equip load

| Resource | Governed by | Key facts |
| --- | --- | --- |
| Health | Vitality | 10 Vitality gives 572 HP, 40 gives 1,325, 70 gives 1,675 and 99 gives 1,900. Returns diminish sharply after 30 and again after 49. |
| Stamina | Endurance | Caps at 160 at 40 Endurance. Stamina does not rise past 40, but equip load and bleed resistance continue to improve. |
| Equip load | Endurance | Also raised by Havel's Ring (+50%) and the Ring of Favor and Protection (+20%). The percentage of burden carried decides roll type. |
| Attunement slots | Attunement | 0–9 slots 0, 10–11 one, 12–13 two, 14–15 three, 16–18 four, 19–22 five, 23–27 six, 28–33 seven, 34–40 eight, 41–49 nine, 50+ ten. |

Equip load thresholds are the single most misunderstood beginner mechanic:

- **Under 25% of maximum equip load:** fast roll and fastest movement.
- **25% to 50%:** standard medium roll.
- **50% to 100%:** fat roll, slow movement and slower stamina regeneration.
- **100% or more:** you cannot roll or run at all.

Armour matters for poise and resistances, not just defence numbers. Poise determines whether an incoming hit staggers you; high-poise heavy armour lets you finish a swing through light attacks, while light robes leave you interrupted by almost anything. The Wolf Ring adds 40 poise. Shields have a stability stat: higher stability means less stamina lost per blocked hit, and upgrading a shield generally raises its stability (elemental ascensions trade stability for elemental reduction).

## Offence, scaling and damage types

Weapons show base attack values for Physical, Magic, Lightning and Fire damage, plus parameter bonuses (scaling grades) and auxiliary effects. The grade letter represents a scaling range: E roughly 1–24%, D 25–49%, C 50–74%, B 75–99%, A 100–139%, S 140–200%. Physical scaling from Strength and Dexterity rises quickly up to 40 in the stat and slows sharply after that soft cap; magical scaling from Intelligence and Faith soft-caps nearer 50. The wiki's scaling tables show Strength/Dexterity contributing about 85% of their maximum bonus by 40, and Intelligence/Faith about 80% by 50.

Weapon requirements work differently by stat:

- Not meeting **Strength** leaves you with a slow, clumsy single swing and reduced damage. Two-handing a weapon grants a 50% Strength bonus for both requirements and scaling, which is why many Strength builds stop at 27 Strength and two-hand a 40-requirement greathammer.
- Not meeting **Dexterity**, **Intelligence** or **Faith** makes the weapon rebound on contact and stagger you, and reduces damage.
- Dexterity also speeds up casting between 35 and 45 Dexterity, reaching maximum casting speed at 45; it reduces fall damage as well.

Damage types matter because enemies have different defences. Physical damage is split into strike, slash and thrust, and armour weighs each differently. Magic, Fire and Lightning are separate elemental channels. Upgrading a weapon down an elemental path usually removes most or all physical stat scaling in exchange for flat elemental damage, which makes Fire, Chaos and Lightning attractive at low Soul Level. Divine weapons deal bonus damage to skeletons and prevent them from reassembling while their necromancer lives; Occult weapons deal bonus damage to Black Knights, Silver Knights, Gwyn and other divine or "godly" enemies.

## Rolling, blocking, parrying and criticals

Rolling grants brief invulnerability frames (i-frames) while spending stamina. Roll direction and timing matter more than distance: rolling through an attack toward the enemy's side often keeps you in range to punish recovery. The Dark Wood Grain Ring changes the roll into a faster flip but only works below 25% equip load as of patch 1.06.

Blocking reduces damage according to the shield's physical and elemental reduction percentages and drains stamina according to its stability and the attack's strength. A blocked hit that empties your stamina breaks your guard and staggers you. Some attacks (grabs and certain heavy blows) cannot be blocked and must be dodged; shield-piercing attacks such as the shotel's heavy attack also bypass blocking.

Parrying is timing a shield or parrying-weapon deflection just before a parryable hit lands, then pressing light attack for a riposte. Not every attack or enemy can be parried: most bosses and huge weapons cannot be parried, while many humanoid enemies, including Black Knights and Silver Knights, can. Backstabs work on most humanoid enemies when you are positioned behind them and press light attack at close range. Both criticals benefit from the Hornet Ring (+30% critical damage) and can be improved by weapon choice; the Leo Ring instead boosts thrust counter-damage (+40%) when you hit an enemy during its attack animation.

Other useful moves include the kick (breaks guards and pushes enemies off ledges), plunging attacks from a drop for huge damage, running attacks, jump attacks (forward + heavy attack), and two-handed attacks with increased damage and different movesets. Weapon-specific strong attacks may consume durability or have special properties; dragon weapons often release a projectile or shockwave when two-handed.

## Status effects

| Status | What it does | Counterplay |
| --- | --- | --- |
| Bleed | Builds a meter on hit or by certain weapons; when it triggers, a large burst of damage (or 50% max HP for Lifehunt Scythe) lands. | Higher bleed resistance from Endurance and armour, Bloodbite Ring (+400%), avoid trading hits with bleed weapons. |
| Poison | Slow damage over time, builds up from poison attacks or swamp water. | Purple Moss Clump cures it; Blooming Purple Moss Clump cures poison and toxic; resting at a bonfire cures poison and toxic. |
| Toxic | Faster, harsher damage over time than poison, inflicted by blowdart snipers and swamps. | Blooming Purple Moss Clump, avoid darts, use cover. |
| Curse | Halves maximum HP on death with curse buildup full; basilisks and certain traps inflict it. | Purging Stone, Ingward's curse removal, Rare Ring of Sacrifice prevents the death effect; Cursebite Ring and Humanity raise resistance. |
| Frost/egghead/etc. | Egg parasite drains souls from kills; cured with Egg Vermifuge. | Talk to Eingyi with an egg on your head for an Egg Vermifuge, or farm tree lizards in Darkroot Garden. |

## Enemies and bosses

Enemies respawn at bonfires unless they are bosses, mini-bosses, NPCs or special one-time foes. Boss fights occur behind fog gates in closed arenas, usually show a large health bar, and can only be beaten once per cycle in your own world (you can be summoned to help others). You can also fight bosses in a different order than the "intended" one, skip several with the Master Key or advanced routes, and use the environment (pillars, stairs, ledges) to break line of sight or block charges.

Tail cuts yield special weapons from several bosses and the Everlasting Dragon. The wiki notes tail weapons only drop in your own world. Boss souls can be consumed for many souls or kept for the Giant Blacksmith, who forges them into unique weapons; several boss souls have two or three possible crafts, so check before consuming or crafting.

For practical fight advice: learn the boss's two or three most dangerous moves first, keep the camera unlocked when large bosses fill the screen, punish only clearly safe recovery windows, and do not heal while an attack is already incoming. Summoning Solaire or other players for bosses is part of the intended toolkit, and helping another player defeat a boss as a white phantom lowers the Faith requirement for joining the Warrior of Sunlight covenant by 5 per boss (down to zero). NPC summons have their own quest conditions.

## Online play in brief

Human form allows you to summon helpers but exposes you to invasions by hostile players, while Hollowed players can still place a White Sign to be summoned into someone else's world. Messages and bloodstains show other players' hints and deaths. In Remastered, sessions support up to six players, password matchmaking bypasses the usual level ranges, phantoms can heal themselves and spawn with a reduced Estus supply, and humanity healing is disabled during invasions. Summoning phantoms increases the chance that your world is targeted by invaders; the Dried Finger resets invasion cooldowns at the cost of making invasions more likely.

## Sources

- COMBAT (currently empty): https://darksouls.wiki.fextralife.com/COMBAT
- Stats: https://darksouls.wiki.fextralife.com/Stats
- Endurance: https://darksouls.wiki.fextralife.com/Endurance
- Strength: https://darksouls.wiki.fextralife.com/Strength
- Dexterity: https://darksouls.wiki.fextralife.com/Dexterity
- Weapon Scaling: https://darksouls.wiki.fextralife.com/Weapon_Scaling
- Weapons: https://darksouls.wiki.fextralife.com/Weapons
- Upgrades: https://darksouls.wiki.fextralife.com/Upgrades
- Walkthroughs: https://darksouls.wiki.fextralife.com/Walkthroughs
- FAQ: https://darksouls.wiki.fextralife.com/FAQ
- Dark Souls Remastered (online changes): https://darksouls.wiki.fextralife.com/Dark_Souls_Remastered
