# Talents, trainer racials and retirement

*Player guide · Companions Forever 0.8.7 beta*

## Trainer levels and pet caps

Retiring pets earns **trainer XP**. The trainer has a **level-40 cap** and forty normal talent points to allocate. Early points arrive sooner; later trainer levels require more XP.

Pets initially cap at level 10. Every three trainer levels raises the pet cap by ten, up to 100 at trainer level 27. The cap depends on trainer level, not which talent branch you choose.

| Trainer level | Pet level cap |
| --- | --- |
| 0–2 | 10 |
| 3 / 6 / 9 | 20 / 30 / 40 |
| 12 / 15 / 18 | 50 / 60 / 70 |
| 21 / 24 / 27+ | 80 / 90 / 100 |

XP is not banked while a pet is capped. Each pet level normally needs **20 + 5 × current pet level** XP.

## Allocate talents

Select the desired ranks, review the pending allocation and press **Confirm**. Clicking nodes alone does not spend points. Fill the preceding node in a branch before moving further down it. A normal talent respec costs **25 tokens**; it refunds points without removing trainer XP or reducing earned pet level caps.

| Branch | Talent | Ranks | Effect per rank |
| --- | --- | --- | --- |
| Endurance | Vitality | 5 | +1% maximum health per rank. |
| Endurance | Thick Hide | 2 | +0.5 percentage points of armor per rank. |
| Endurance | Resilience | 3 | 2% less poison and burn damage per rank. |
| Endurance | Steady Income | 3 | +10% online tokens per rank. Fractions carry over between payments. |
| Expertise | Power | 4 | +1% attack per rank. |
| Expertise | Mentor | 2 | +2% retirement training XP per rank. |
| Expertise | Lucky Find | 5 | +0.2% chance per rank to upgrade pet or equipment loot by ONE rarity tier. Applies to drops and purchased boxes; never above Legendary. |
| Expertise | Tower Bounty | 2 | +5% tower victory tokens per rank. Fractions carry over between victories. |
| Exploration | Agility | 3 | +1% speed per rank. |
| Exploration | Tracker | 2 | +0.02 percentage points to solo farmable pet drop chance per rank. 5% becomes 5.04% at 2/2. Shared party drops stay 5%. |
| Exploration | Scavenger | 5 | +0.2 percentage points to equipment drops per rank. 3% becomes 4% at 5/5. |
| Exploration | Herbalist | 4 | +0.25 percentage points to herb drops per rank. 0.5% becomes 1.5% at 4/4. |
| Care | Deep Reserves | 2 | +5 maximum energy per rank. +10 at full rank. |
| Care | Steady Appetite | 4 | Food drains 5% more slowly per rank, including tower entry. 20% at full rank. |
| Care | Comfort Food | 2 | Treats restore 5% more health per rank. 10% more at full rank. |
| Care | Herbal Care | 2 | Herbs restore 5% more health per rank, in and out of battle. 10% more at full rank. |


Lucky Find reaches a **1% chance of a one-tier rarity upgrade** at full allocation; it does not add 1% directly to every high-rarity result. Scavenger raises base gear drops from 3% to **4%**. Tracker raises solo pet drops from 5% to **5.04%**, while shared party drops remain 5%.

## Retire a pet

Use Retire beside the pet's name in Camp or select it in Talents. Pets of **any level**, alive or dead, can be retired while no tower battle is active. Review the XP breakdown and the trainer XP-bar preview, then confirm.

Retirement permanently removes that individual. **Equipment returns to the bag and collection discovery stays.** It is not a temporary dismissal. At maximum trainer level, retirement is unavailable.

Without bonuses, the calculation is:

`floor(10 × [pet level × (1 + 0.25 × floor(pet level / 10)) + rarity points] × mentor multiplier × death multiplier)`

Rarity points are **1 / 3 / 5 / 7 / 10** from Common to Legendary. The death multiplier is **0.5** for a dead pet and 1 otherwise. Mentor and the Human racial increase the combined reward. Milestones boost the level portion, not the rarity bonus.

A living level-10 Common is worth **135 trainer XP** without bonuses; a dead one is worth **67**. A free recovery pet has no rarity bonus and earns its level portion only from levels gained after level 1.

## Your character's trainer racial

| WoW race | Passive |
| --- | --- |
| Dwarf | +0.5 percentage points pet armor |
| Gnome | +2% online token income (fractional gains accumulate) |
| Human | +1% retirement training XP |
| Night Elf | +1% pet speed |
| Orc | +1% pet attack |
| Undead | Herbs restore 2 additional health percentage points |
| Tauren | +1% pet maximum health |
| Troll | +2% resting energy recovery |


Hover the racial icon for its effect. After clearing normal floor 100, the four separate token-purchased [Hard Mode training nodes](https://github.com/Warlune/Companions-forever/wiki/Hard-Mode) become available.

---
[Wiki home](https://github.com/Warlune/Companions-forever/wiki/Home) · [Report an issue](https://github.com/Warlune/Companions-forever/wiki/Troubleshooting-and-Reporting)
