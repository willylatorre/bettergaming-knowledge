# Combat and systems

Researched 2026-12-29 from FF Resonance Wiki (Combat & Systems, Combat for Beginners, Boss Weaknesses, Difficulty), Game8 and RPG Site. Numbers below are for Normal difficulty unless noted.

## The battle loop

1. **Read the turn order.** It runs left to right across the top of the screen; allies are blue, enemies red. Nothing is real-time, so plan around who acts next.
2. **Find and hit weaknesses.** An enemy's weakness stays hidden until the matching element hits it, or until Libra scans it. Liberal probing with cheap first-tier spells (5–6 MP) or a Libra user saves turns.
3. **Drain the stagger gauge.** Every skill lists stagger power. Hit an elemental weakness to multiply stagger by 3; resisted elements give 0.5× and healing/absorbed elements do nothing to the gauge. Before confirming an attack, the game previews its effect on the gauge.
4. **Stagger before the enemy acts.** Emptying the gauge skips that enemy's turn, cancels its charged "devastating attack", and increases damage it takes by 1.5×. The hero who lands the break gets an extra action at the end of the round — the **Bonus Phase**.
5. **Break every enemy in the same turn.** That is a **Sweeping Stagger**: all party members get an extra action, and at the end of the Bonus Phase you choose one equipped Vision's **Resonance** attack from the select wheel. Against a lone boss, every stagger is a Sweeping Stagger.
6. **Spend big skills on staggered targets.** Third-tier spells and high-power skills are best used after the break, when they deal 1.5× damage and often finish the fight during the Bonus Phase.

### Multipliers

| Enemy reaction | Damage | Stagger |
| --- | --- | --- |
| Weakness | ×1.5 | ×3 |
| Neutral | ×1 | ×1 |
| Resisted | ×0.5 | ×0.5 |
| Immune | 0 | 0 |
| Absorbed | Heals enemy | 0 |

A staggered enemy also takes ×1.5 damage, and critical hits deal ×1.5 (before other bonuses). A weakness is normally discovered by hitting it or by Libra.

### Level difference and stagger

Level is compared when a hit touches the stagger gauge. Damage uses stats versus defense, not the level gap.

| Your level vs enemy | Stagger dealt | If you are lower, extra hits needed |
| --- | --- | --- |
| 20 levels below | 40% | 60% more |
| 10 levels below | 60% | about two-thirds more |
| 5 levels below | 74% | about one-third more |
| Equal | 100% | — |
| 5 levels above | 126% | — |
| 10 levels above | 140% | — |

Because hitting a weakness triples stagger, bringing the right element usually compensates for being a few levels low. Being far below an optional boss makes every break take much longer.

### Result-screen bonuses

| Bonus | Condition | Reward |
| --- | --- | --- |
| No Damage Bonus | Win without taking damage | ×1.2 EXP |
| Overkill Bonus | Defeat all enemies in the Bonus Phase and take the follow-up attack | ×1.3 gil |
| Stagger Finish Bonus | Defeat the final enemy while it is staggered | ×1.3 MRP |

EXP and gil are unchanged by difficulty. MRP is 1.5× on Expert.

## Roles

Every hero and Vision has one of six roles. Roles are suggestions, not restrictions: any Vision can be equipped on any hero.

| Role | Purpose | Heroes | Visions |
| --- | --- | --- | --- |
| Commando | Deals damage | Lid, Jake, Sakura | Camille, Noctis, Onion Knight, Sephiroth, Shantotto, Squall, Terra, Victoria (8) |
| Breaker | Staggers enemies | Lasswell | Aileen, Bartz, Clive, Cloud, Firion, Lightning, Tidus, Tronn, Vaan, Y'shtola (10) |
| Sentinel | Protects allies | Rain | Cecil, Charlotte, Warrior of Light, Wilhelm (4) |
| Medic | Heals and supports | Fina | Ayaka, Leah (2) |
| Synergist | Buffs allies | Nichol | None |
| Saboteur | Weakens and disrupts enemies | Dark Fina | Amelia, Zidane (2) |

Practical implications:

- Nichol is the only Synergist in the game; if you want Formation buffs, he must be in the party.
- Fina is the only hero Medic, and only two Visions are Medics, so healing is the scarcest hero role.
- Breaker and Commando Visions are plentiful; put those roles on heroes through Visions.
- Six of the eight heroes have only one native damage element. Visions are the main way to cover more weaknesses. Light and Dark are the rarest elements, found on only a few Visions and heroes.

## Visions in battle

- Each hero equips one Vision in Equipment & Abilities. While equipped, the Vision's own abilities and the Mastery abilities that hero has already learned from it work automatically, with no AP cost and no equipped-slot cost.
- Abilities learned from a Vision can be kept under another Vision by equipping them with AP (eight slots per hero).
- Each Vision grants a **Resonance**, usable at the end of a Sweeping Stagger's Bonus Phase, or as part of a hero's Last Resonance finisher. The Resonance's element colors the finisher, so a Vision can add a weakness hit to a hero's kit.
- MRP is earned by the Vision a hero has equipped in battle. Mastery Rank belongs to that hero for that Vision; another hero starts from rank 0 with the same Vision.
- Magicite awakens Visions in three steps (Shard, Magicite, Cryst) and unlocks new skills/passives.

See `mechanics/visions.md` and `mechanics/mastery.md` for full lists and progression.

## Limit Bursts

- A Limit Burst spends a full 100% limit gauge. The gauge fills from taking hits, staggering enemies (+25%) and Sweeping Staggers (+50%), and can be accelerated with accessories or Mastery abilities.
- A hero learns a second Limit Burst in the mid-game (most at Lv. 25–35). Once learned, they have two gauges and can charge to 200%, then choose whether to spend 100% or 200%.
- Lid's second Limit Burst, Enterprise Airstrike, is unlocked by the story at the end of chapter 4 rather than by leveling.
- Notable: Fina's Radiant Restoration (Lv. 25) revives all KO'd allies; Sakura's Eternal Veil (Lv. 1) blocks the next hit on every ally; Nichol's Mirroring Prism (Lv. 30) lets each ally repeat their chosen action once; Lasswell's Null Moon (Lv. 1) makes a target easier to stagger for 3 turns.

## Espers

Fina summons Espers in battle. Only one Esper can be active at a time, and each summon stays for three turns. New Espers are obtained by hearing rumors and completing trials (see `mechanics/espers.md`).

## Status effects, buffs and debuffs

- **Status ailments** (Poison, Blind, Silence, Sleep, Confuse, Paralysis, Petrify, Charm, Berserk, Instant Death, etc.) are removed by Esuna, remedies, or specific items/abilities. A confused or sleeping ally can also be cured by hitting them with a physical attack.
- **Debuffs** (Deprotect, Deshell, Slow, etc.) cannot be removed by Esuna or items. Wait them out, or overwrite with the opposing buff: Protect cancels Deprotect, Shell cancels Deshell, Haste cancels Slow. Ayaka's Purify removes debuffs.
- Protect/Protectga cut physical damage by 30%; Shell/Shellga cut magic damage by 30%. Haste raises speed; Bravery raises physical attack; Faith raises magic attack.
- "All" spells hit every target for reduced effect per target; good for groups, weaker against a lone boss unless boosted by abilities such as Sakura's Eminent Casting or mages' Area Effect Adept.
- **Devastating attacks** are flagged enemy moves that can be canceled by staggering the user before they land; Defend halves damage until the hero's next action.

## MP, rests and saving

- First-tier spells cost about 5–6 MP; second-tier 15–18; third-tier around 44–50. Carry Ethers for long fights, especially on Expert.
- Save points in towns and dungeons save, restore HP/MP via tent, and sometimes teleport between entrance and deepest point. On the world map you can save anywhere. Autosave is optional.
- Fast travel works from the world map to visited places, not from inside dungeons. Chocobos speed field travel; the airship arrives in chapter 5.

## Difficulty

| Multiplier | Casual | Normal | Expert |
| --- | --- | --- | --- |
| Enemy HP | ×0.6 | ×1 | ×1.6 |
| Enemy stagger gauge | ×0.4 | ×1 | ×1.6 |
| Enemy speed | ×0.8 | ×1 | ×1.4 |
| Damage taken | ×0.6 | ×1 | ×1.4 |
| Damage dealt | ×1.1 | ×1 | ×0.8 |
| Mastery Points (MRP) | ×1 | ×1 | ×1.5 |
| EXP | ×1 | ×1 | ×1 |
| Gil | ×1 | ×1 | ×1 |

Difficulty can be changed in Options → Gameplay outside battle. Content, quests, bosses, endings and trophies are identical on all three settings. Dropping to Casual for a hard boss costs no EXP, gil or MRP.

## Sources

- FF Resonance Wiki, Combat & Game Systems: https://ffresonance.wiki/game/combat/
- FF Resonance Wiki, Combat for Beginners: https://ffresonance.wiki/guides/ff-resonance-combat-for-beginners/
- FF Resonance Wiki, Boss Weaknesses: https://ffresonance.wiki/guides/ff-resonance-boss-weaknesses/
- FF Resonance Wiki, Difficulty: https://ffresonance.wiki/guides/ff-resonance-which-difficulty/
- FF Resonance Wiki, Recommended Level by Chapter: https://ffresonance.wiki/guides/ff-resonance-recommended-level-by-chapter/
- FF Resonance Wiki, Every Limit Burst: https://ffresonance.wiki/guides/ff-resonance-all-limit-bursts/
- Game8, Combat System Explained: https://game8.co/games/Final-Fantasy-Resonance/archives/632151
