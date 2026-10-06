# Troubleshooting and reporting

*Player guide · Companions Forever 0.8.7 beta*

## Report a Lua error

1. Update to the latest available beta and `/reload`.
2. Run `/cf errors`.
3. Click **Select / copy**, then Ctrl+C.
4. [Open a GitHub issue](https://github.com/Warlune/Companions-forever/issues/new) and paste the report with the steps that triggered it.

Include the addon version, client build, realm, what you expected and what actually happened. A screenshot helps with layout/model problems. If the report box is empty, copy the actual Lua error and stack from the game's error display if available.

Automatic beta error sharing defaults on; an explicit opt-out stays saved. It sends short redacted Companions Forever error summaries to **War Lune on Classic Beta PvP 2, Horde**. Both players must be online on that realm/faction, with working addon messaging. It does not automatically submit a GitHub issue.

Version 0.8.7 checks actual send results and a receiver handshake. Active chat lockdown can still delay delivery. Failed connection sends retry after 30 seconds; accepted but unanswered checks may wait ten minutes. `/cf errors` shows status and provides manual copying. Reports contain version, build, file/line and a short error summary; the sender's character name is visible. No chat logs, locals or full saved game are included.

## Report an issue without a Lua error

Copy this template into a GitHub issue:

```text
Addon version:
WoW client build / realm:
Solo, party or raid:
Pet species / level / rarity:
Screen or tower mode / floor:
Steps to reproduce:
Expected result:
Actual result:
Screenshot or error text, if available:
```

## Common questions

**No pet dropped after many kills.** Check that the exact creature is farmable, your party has stable space and you are not in a raid. At 5%, long dry streaks are possible. Turn on roll messages to see whether a roll occurred.

**No pet XP.** Run `/cf xp`. Check gray difficulty, the pet's level cap, the twelve-base-XP-per-minute budget and whether the client provided usable kill details. Your WoW character being level-capped does not itself stop pet XP.

**A gear drop is missing.** Check every bag slot and your worn gear; equipped items no longer occupy the loose bag. Tower/boss rewards may wait to be claimed if full. Ordinary gear drops stop when no bag space is available.

**A pet or frame is missing from Collection.** Secret companions and the ten illustrated frames intentionally remain hidden until unlocked. Ordinary collection entries persist after retirement or death.

**The mini disappeared.** Try `/cf pet`, then `/cf reset` if it is off-screen. Reset only repositions windows; it does not erase your pets. Check that the addon is enabled on this character.

**Inspect shows one pet or “not shared.”** Update both players, enable sharing and click Inspect target again. Older snapshots or clients may only provide an active pet. The player strip lists confirmed addon users, not every guild member.

**Trade is waiting.** Keep both players online, open Trade and use Retry delivery. Check version compatibility, space and messaging status. Do not delete saved data or restore an older save to clear a pending trade.

**The pet model is invisible, clipped or strangely angled.** Report its species, screen, client build and a screenshot. Models are supplied by the WoW client, so appearance can vary between supported builds.

**My rested pet is not healing.** Health recovery begins only after energy is full, with food at least 10 and no tower battle. It restores one actual HP per five seconds. Feed the pet if hunger has paused recovery.

---
[Wiki home](https://github.com/Warlune/Companions-forever/wiki/Home) · [Report an issue](https://github.com/Warlune/Companions-forever/wiki/Troubleshooting-and-Reporting)
