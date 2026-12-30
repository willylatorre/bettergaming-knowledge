# Combat mechanics

Researched 2026-12-29 from the Fextralife Combat, Posture, Deathblows, Stealth, Resurrection and New Player Help pages.

## Vitality and Posture

Every combatant has a Vitality bar and a Posture gauge. Vitality is health; at zero Wolf dies and bosses lose a health marker. Posture fills when a character blocks, deflects, is hit or has attacks blocked or deflected. When a Posture gauge fills, the character is briefly vulnerable: enemies can be finished with a Shinobi Deathblow, while Wolf is staggered and takes extra damage until he recovers or uses a safety roll (step dodge or jump) to shorten the stagger.

| Rule | Detail |
| --- | --- |
| Deflection vs. block | A timed guard press deflects; holding guard blocks |
| Deflect and Posture | A deflect never breaks Wolf's Posture, even if the bar is full |
| Blocking and Posture | Blocking fills Wolf's Posture and does not damage the attacker's |
| Enemy recovery | Enemy Posture begins recovering immediately when not pressured |
| Wolf recovery | Wolf's Posture starts recovering roughly one second after the last Posture damage |
| Holding guard | Holding L1 speeds up Posture recovery |
| Recovery blocks | Posture does not recover while attacking, sprinting, grappling or staggered |
| Vitality and recovery | Lower Vitality slows Posture recovery (see table below) |
| Full Posture window | A broken enemy recovers a small amount of Posture if the Deathblow is not taken quickly |

Vitality's effect on Posture recovery, as listed on the Fextralife Posture page (community-tested figures):

| Vitality remaining | Posture recovery rate |
| --- | --- |
| 100%–75% | 100% |
| 75%–50% | 66% |
| 50%–25% | 33% |
| 25%–0% | 1% |

This is why bosses with huge Posture pools often need a mix of Vitality damage and deflects. Chip damage alone can be enough against some, but lowering health first makes Posture breaks far faster.

## Deflection

Deflection is a guard press timed just before an attack connects. The Combat page gives the window as within about half a second, though repeated tapping reduces the effective window. A deflect deals significant Posture damage to the attacker and only a little to Wolf, and it opens a counterattack opportunity. Multiple deflects in quick succession build more Posture damage on the enemy.

Guard only partially protects against special damage types. The wiki table for Vitality damage taken through a block lists physical attacks at 0% (fully blocked), piercing at 50% through, thrust at 100% through (so never block thrusts), spirit-based at 75% through, and fire at roughly 67% through. Deflecting avoids these penalties.

Several skills improve deflection:
- Ascending Carp increases Posture damage from a successful deflect.
- Descending Carp temporarily increases all Posture damage after a deflect.
- Flowing Water reduces Posture damage taken from sword-wielding enemies.
- Shinobi Eyes increases the Posture damage of Mikiri Counters.

## Perilous attacks

A red kanji flashes when an enemy begins an unblockable Perilous Attack. There are four types, and each needs a different answer:

| Type | How to defend | How to counter |
| --- | --- | --- |
| Thrust | Cannot be blocked; can be deflected | Mikiri Counter (Shinobi Arts skill) for heavy Posture damage |
| Sweep | Cannot be blocked or deflected | Jump over it, then press jump again on the enemy's head to kick off |
| Grab | Cannot be blocked or deflected | Step dodge to the side or jump away |
| Lightning | Cannot be blocked | Jump to be struck, then press attack in mid-air to reverse it before landing |

Counters deal little or no Vitality damage but far more Posture damage than a normal deflect. If a counter fills the enemy's Posture, the follow-up Deathblow gets a unique animation. Mikiri Counter also works on many thrusting regular enemies, so it pays for itself immediately.

Lightning Reversal deserves special care: jump into the lightning, then attack before touching the ground to send it back. Mist Raven can also redirect lightning, but the wiki warns not to input a direction when hit, or Wolf lands before releasing it.

## Deathblows and stealth

Deathblows are finishers that remove one red marker from an enemy or boss. Regular enemies usually have one; mini-bosses and bosses have several, and each marker removal fully restores the boss's Vitality and Posture, sometimes adding moves. After the last marker, bosses require a special finisher animation.

Ways to land a Deathblow:
- Break the enemy's Posture in open combat.
- Sneak up behind an unaware enemy (backstab); crouching helps you close distance.
- Drop from above, hang from a ledge and strike, or perform a wall Deathblow from around a corner.
- Use Vault Over (Shinobi Arts) to leap over a Posture-broken enemy and backstab them.
- Use Anti-Air Deathblow (text sold by Blackhat Badger) against certain airborne enemies.
- Use a Ninjutsu follow-up after a backstab Deathblow on a non-boss enemy.

Stealth detection is shown by a triangle over enemies' heads: white/yellow as they notice you, red when spotted. Crouching reduces noise and visibility, and Suppress Sound / Suppress Presence from Shinobi Arts improve it further. Eavesdropping (down on the d-pad) gives lore and hints. Grappling and jumping break crouch, so re-crouch on landing.

## Poise

Poise is a hidden value for large enemies such as the Guardian Ape, Chained Ogre, Demon of Hatred and Taro Troop. It lets them absorb a hit without flinching; once depleted, they stagger for a few seconds and take free damage. Poise is separate from Posture.

## Resurrection and death

When Wolf's Vitality hits zero and a Resurrection node is available, he can revive on the spot. By default there are two nodes: resting at an Idol restores one full node, and the other is charged by defeating enemies (and temporarily locked after use until recharged). A third node can be gained from the Sakura Droplet given to Kuro after Genichiro Ashina (see the note in `mechanics/progression.md`). Jizo Statues and Dragon's Blood Droplets can restore nodes.

Dying by falling off a ledge resets Wolf to solid ground without consuming a resurrection. If no node is available, or you decline, you respawn at the last Idol: current Sen and the current skill XP bar are halved unless Unseen Aid triggers, and there is a chance of spreading Dragonrot. The Hidden Tooth and Bite Down items let Wolf die deliberately so he can resurrect without a lockout; Red Lump items block resurrection while active.

## Status effects and consumables

| Effect or item | Notes |
| --- | --- |
| Burn | Fire damage over time; cured by Dousing Powder; red-eyed enemies fear flame |
| Poison | Damage over time; Antidote Powder or Green Mossy Gourd help; Contact Medicine trades weak poison for resistance |
| Terror | Builds from apparitions (Headless, Shichimen Warrior) and kills at full; Pacifying Agent or Mottled Purple Gourd reduce it |
| Shock | Lightning damage; Eel Liver reduces it |
| Divine Confetti | Boosts damage against spirit, apparition and demon enemies by about 37.5% |
| Sugar / Spiritfall | Temporary buffs: Ako (damage), Ungo (defence), Gokan (Posture), Gachiin (stealth), Yashariku (attack up, max Vitality/Posture halved) |

Apparition enemies (Headless, Shichimen Warrior) generally need Divine Confetti to be damaged efficiently. Beast-type enemies are stunned and take heavy Posture damage from the Shinobi Firecracker.

## Controls quick reference (PlayStation)

Move left stick; camera right stick; Jump X; Step dodge Circle; Interact/Talk Square; Attack R1; Guard/Deflect L1; Use Prosthetic Tool R2; Grapple Hook L2; Crouch L3; Lock on R3; Use Quick Item up on d-pad; cycle Quick Items left/right on d-pad; Combat Art L1+R1; switch equipped tool Triangle (per the wiki's controller list). The wiki notes controls can be remapped in settings.

## Sources

- Combat: https://sekiroshadowsdietwice.wiki.fextralife.com/Combat
- Posture: https://sekiroshadowsdietwice.wiki.fextralife.com/Posture
- Deathblows: https://sekiroshadowsdietwice.wiki.fextralife.com/Deathblows
- Stealth: https://sekiroshadowsdietwice.wiki.fextralife.com/Stealth
- Resurrection: https://sekiroshadowsdietwice.wiki.fextralife.com/Resurrection
- New Player Help: https://sekiroshadowsdietwice.wiki.fextralife.com/New_Player_Help
- Controls: https://sekiroshadowsdietwice.wiki.fextralife.com/Controls
- Items: https://sekiroshadowsdietwice.wiki.fextralife.com/Items
