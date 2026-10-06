# Farming, map markers and dungeon rewards

*Player guide · Companions Forever 0.8.7 beta*

<img src="https://raw.githubusercontent.com/Warlune/Companions-forever/main/docs/images/pet-paw.png" width="64" alt="Light green pet farming paw marker">

## Farm a matching creature

Collection's source text and optional map paws identify creatures that can drop an addon companion. The base chance is **5% per eligible creature kill**. The creature must match a listed source; killing any random beast does not roll for every pet.

The map has a **Pet locations** toggle inside its viewport in both full-size and half-size views. Hover a paw for the creature, pet and approximate coordinates. These are farming hints, not live spawn tracking. Addon-related creature tooltips also provide source information.

The **School of Fish** entry refers to the underwater creature NPC, not a fishing pool. Killing the creature can trigger its pet roll; fishing does not. Snake Trap summons are not farming sources.

## Solo and party drops

- Solo: 5% base chance; Tracker can raise this to 5.04%.
- Party: a shared 5% result for the same observed kill. Nearby compatible addon users with stable room receive a pet when it succeeds. Each recipient rolls rarity separately.
- Raid groups do not receive these shared farmed pet drops.
- A full party stable receives no pet copy. Solo finds can wait in Collection when the stable is full or a tower fight prevents claiming them.

There is no bad-luck guarantee. Thirty eligible kills can still produce no drop. The chat roll is out of 10,000: **500 or less wins at the base rate**. `/cf rolls off` hides these messages; `/cf rolls on` restores them.

Base world-pet rarity is **50% Common, 30% Uncommon, 15% Rare, 4% Epic and 1% Legendary**. That makes a Legendary pet a base **0.05% chance per eligible kill** before bonuses: roughly one in 2,000 on average, not a promise after 2,000 kills.

## Small kill-XP rewards

| Enemy difficulty to your WoW character | Base pet XP |
| --- | --- |
| Gray | None |
| Green | 1 |
| Yellow | 2–3 |
| Orange | 3–4 |
| Red | 4–5 |

Known elites and rare elites add **1 XP**, within the shared limit of **12 base kill XP per minute**. Hard Mode XP bonuses apply afterward. Kill XP works at your WoW character's level cap; it does not rely on gaining player XP. Pet XP stops at the pet's unlocked cap. Use `/cf xp` to check the last eligibility result.

When a confirmed PvE instance party kill has hidden details, it can give **1 XP** within that limit. Hidden identities cannot identify a particular creature pet. The addon also cannot reliably determine gray difficulty or elite bonuses from hidden details.

## Other mob loot

Eligible green-through-red NPC kills have a **3% base equipment chance**, even when the pet-XP budget is exhausted or no pet is active. Known enemy level sets the rarity bracket. Only in five-player dungeons can an unreadable enemy level fall back to your character's level. Known gray enemies remain excluded.

Normal eligible enemies roll 0–1 token; elites roll 0–2. Herbs have a 0.5% base chance before Herbalist. Coin pouches have a separate 2% roll when space permits. Full bags stop new ordinary gear/pouch drops; keep room available.

## Dungeon and raid bosses

| Source | Reward | Local reward interval |
| --- | --- | --- |
| Dungeon boss completion | 3 tokens and a 20% chance for a Scout's Adoption Crate | Once per boss per 24 hours |
| Supported raid boss completion | 10 tokens and a 5% chance for that boss's Epic companion | Once per boss per seven days |

The client must provide a supported boss/encounter event. Failed rolls also use the interval; it is separate from the realm's reset schedule. Unrecognized bosses do not award a guessed boss pet.

Dungeon pet crates appear as **unopened items in Equipment**. Right-click to open when you have stable room and are outside a tower battle. A full bag can leave boss crates waiting to be claimed in Equipment. These are virtual addon rewards, separate from normal WoW loot.

---
[Wiki home](https://github.com/Warlune/Companions-forever/wiki/Home) · [Report an issue](https://github.com/Warlune/Companions-forever/wiki/Troubleshooting-and-Reporting)
