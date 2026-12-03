# Detect the Dwellers

**Status:** the rules below are current as of [The second five-component review](#the-second-five-component-review-3-player-hp-the-round-in-adventure-view-2026-11-23) (2026-11-23). The sim (`SYS=n6`), the print-and-play PDF and the web version all play them. Play it at https://n0sfera0x2.github.io/DetectTheDwellers/. **Next step:** a table playtest (`docs/PLAYTEST.md`).

## The rules now

1–4 players, each an analyst. Survive the feed and beat the boss. Anyone at 0 HP and the shift is lost.

**Setup.** Four decks: the **situation deck** (15 alarms and 9 situations), the **story deck** (9 story situations, Full Shift only), the **item deck** (18 items) and the **bosses** (3). The story cards never mix into the situation deck, so setup needs no sorting (since 2026-11-04).

| Mode | Feed | HP | Setup items | Boss |
| --- | --- | --- | --- | --- |
| **Quick Shift** | deal 8 from the situation deck | 10 (solo 8, 2 players 12, 3 players 14, 4 players 14; since 2026-11-26) | 1 per player, split however the crew likes (since 2026-11-23); solo 2 (since 2026-11-24) | its core ability only |
| **Full Shift** | deal 9 from the situation deck; after the 1st, 3rd and 5th fight won, the top story card is the next flip | 13 (solo 9, 2 players 15, 3 players 17, 4 players 19; since 2026-11-26) | the same | its core ability and its **Full Shift** row trigger |

One boss, drawn at random, goes face down under the feed. A crew draws 2 items (3 or 4 players: 3). The number of alarms in a feed varies: about 4.3 in Quick, 5.6 in Full.

**A flip.** Pick who's on point; they stay on point through any situations until the next fight ends. Flip the top card of the feed. A situation: play it, then flip again. An alarm: set its threat dice just below the card, turned to the numbers printed on its bottom edge (3 players roll one more threat die and set it as it lands, 4 players roll two, each time the alarm arrives or comes back; the card’s bottom edge shows them as dice to roll). On point may **baseline** it. If anything is on the row, roll the row. Two or more alarms in play is a multi-alarm fight. When the feed is empty, the boss arrives with one last row roll.

**A fight round.**

1. **Row.** From the second round on, roll the row first.
2. **Roll.** Everyone rolls one crew die; on point rolls two. Solo rolls two of their own plus the crew die (second colour). Each Triage Agent's holder rolls one more of their own dice. **Once a round, each player may take 1 damage to reroll one of their own dice**, never at 1 HP (a pencil tick on their box of the shift tracker).
3. **Match.** A die takes out one threat die showing exactly its number.
4. **Hits back.** Every alarm with dice left hits everyone who isn't blocking, for its Damage. An alarm with no dice left is beaten.

**Doubles.** Each analyst has two **magic numbers**, neighbours, and nobody has the 6 (since 2026-11-20; it was their own number plus the 6): a die of theirs that lands on one is a double. A **second-colour die** never doubles on its own, though it can still pair: the solo crew die and the Hunter’s extra die (since 2026-11-21; a Triage die is its holder’s own and doubles). **Pairs:** two of your own dice showing the same number make a double. A double counts as two dice showing its number (under one alarm or two), **or** it guards: you block this round (only you; a Responder double may heal 3 instead). Never both.

**The row.** Beaten alarms always go back on the row, unless they were baselined. Roll the two amber dice: a row alarm comes back if the sum is at most its number. **With 3 or 4 players, one more** (since 2026-11-22): back on 2–5 comes back on 6 or less. Comebacks return with their printed dice and join the fight; nobody is hit on arrival (since 2026-11-03, when every range also went one step wider). Since 2026-11-23 every range is one more step wider: back on 2–4 to 2–7, 17–58% a roll (was 2–3 to 2–6, 8–42%). The first time an alarm comes back, note it on the HP paper (a coin until 2026-11-23).

**Baseline it (optional).** When an alarm flips, or comes back, on point can make the fight harder for a lasting reward. Never the boss. Roll the dice shown on the alarm’s **Baseline it** strip at the bottom of its card and add them to its threat dice (rolled since 2026-12-03; they were set to a printed face) (a comeback adds one more; **Full Shift, 3 or 4 players:** one more per player past 2, since 2026-11-20). Take out every die. Nine strips say **Draw** (since 2026-11-26): the crew draws one more item after the fight, then the alarm leaves the game. Any other strip: slide the alarm under an agent card someone holds, so only that strip shows. The agent keeps the strip’s bonus for the rest of the shift (since 2026-11-19 nothing on a strip is checked each round). Three strips say **Overclock**: use the agent’s Overclocked line. **One** alarm per agent; once every agent holds one, a baselined alarm goes on the row with no bonus. A tucked alarm can’t come back (a card can’t be in two places), but if its agent is discarded, it goes back on the row. No agent yet? Set the alarm aside until someone draws one.

**After a fight.** Tick the next **fights won** box on the shift tracker. Once 3 fights are won, every alarm (not the boss) deals 1 more Damage for the rest of the shift. **Full Shift:** after the 1st, 3rd and 5th, put the top story card on the feed; it's the next flip. Draw 1 item, or 2 if the fight began with two or more alarms (a multi-alarm fight; since 2026-11-26, it was always 2), plus one for each Draw strip beaten. Solo draws 1, or 2 if an alarm came back off the row this fight. Decide who takes each.

- **Agents** are passive and work for the whole crew. **Consumables** are used once.
- Both take a slot: each player holds **4 items** (solo 6). Full? Discard one to take another. There is no hand.

### Alarms (15)

Every alarm's dice come from `sim.js` `numbersFor`: a main number, repeated, with its neighbours. All 15 carry a band, one each. Since 2026-11-26: nine say **Draw** (the five 1-Damage alarms and the four 4-Damage alarms with no trick of their own), three **Overclock** their agent (the 3-Damage alarms), and three keep a trick of their own (Hardened, Siphon, Locked). None of them is checked each round. Fileless is a d6 rule: there are no agent dice to stop, so Containment skips it (it cuts the highest-Damage alarm that isn't Fileless).

| Card | Dice (1–2p) | Damage | Keyword | Back on | Band (Baseline: roll 2 dice) |
| --- | --- | --- | --- | --- | --- |
| Mailer Daemon | 2 | 1 | Beacon: roll the row when it arrives or comes back | 2–7 | **Draw:** draw an item, then this alarm leaves the game |
| Macro Gremlin | 5 | 1 | Targeted: only on point takes its damage, doubled | 2–7 | **Draw:** draw an item, then this alarm leaves the game |
| Password Sprayer | 4 | 1 | Piercing: blocks don’t stop it | 2–7 | **Draw:** draw an item, then this alarm leaves the game |
| MFA Banshee | 1 | 1 | Stalker: it only hits whoever has the lowest HP | 2–7 | **Draw:** draw an item, then this alarm leaves the game |
| Vibe Coded App | 6 | 1 | Escalating: +2 Damage when it comes back | 2–7 | **Draw:** draw an item, then this alarm leaves the game |
| PowerShell Wraith | 2 2 | 3 | Fileless: containment Agents don’t cut its Damage | 2–6 | **Overclock:** its agent’s Overclocked line applies |
| Living-off-the-Land Scavenger | 3 3 | 3 | Exfil: still up at round end, the crew discards an item | 2–6 | **Hardened:** its agent keeps working against the Rogue AI |
| DNS Beacon Drone | 4 4 | 3 | Beacon: roll the row when it arrives or comes back | 2–6 | **Overclock:** its agent’s Overclocked line applies |
| OAuth Consent Grifter | 1 | 3 | Targeted: only on point takes its damage, doubled | 2–5 | **Overclock:** its agent’s Overclocked line applies |
| Rootkit Implant | 5 6 6 | 4 | Regen: at round end, if no die took one of its dice, put back one it lost | 2–5 | **Draw:** draw an item, then this alarm leaves the game |
| Kerberoast Enforcer | 2 3 3 | 4 | Piercing: blocks don’t stop it | 2–5 | **Draw:** draw an item, then this alarm leaves the game |
| LSASS Siphon | 1 1 | 4 | Regen: at round end, if no die took one of its dice, put back one it lost | 2–5 | **Siphon:** its agent takes no item slot |
| PsExec Swarm | 3 4 4 | 4 | Beacon: roll the row when it arrives or comes back | 2–5 | **Draw:** draw an item, then this alarm leaves the game |
| Golden Ticket Ghost | 4 5 5 | 4 | Exfil: still up at round end, the crew discards an item | 2–4 | **Locked:** Exfil can’t take its agent |
| Exfil Courier | 5 5 | 4 | Escalating: +2 Damage when it comes back | 2–5 | **Draw:** draw an item, then this alarm leaves the game |

### Bosses (3, one drawn at random)

Every boss hits for 5 (`cards.js` `BOSS_DMG`; the production data says 9, which against 8–10 HP made one unguarded round the end of the shift). The threat's +1 doesn't apply to bosses.

The Full Shift trigger rolls the row at round end (the Operator's when it comes back; the AI's when a consumable is used); comebacks join the fight. Quick Shift plays only the core ability.

| Boss | Dice (1–3p) | Damage | Ability | Full Shift: roll the row |
| --- | --- | --- | --- | --- |
| The Lockjaw Syndicate | 2 2 3 3 3 3 3 4 | 5 | **Double extortion.** +2 Damage until it has lost two dice. | Down to 6, 4 and 2 dice: roll the row. |
| The Persistent Operator | 1 1 2 2 2 2 2 3 | 5 | **Living off your network.** The first time you beat it, it comes back with 2 dice. | When it comes back, and down to 4 dice: roll the row. |
| The Rogue AI | 4 5 5 5 5 5 6 | 5 | **Hostile takeover.** Agents and their traits do nothing while it’s in play. | Each consumable you use: roll the row (not Change Freeze). |

### Analysts (4)

One line each since 2026-11-03; no wild numbers. Only the Engineer's turn needs a tick on the shift tracker. Forensics and the Shift Lead (review 2) were cut.

| Analyst | Magic numbers | Ability |
| --- | --- | --- |
| Hunter | 4, 5 | On point, you roll one more die in a fight’s first round: a second-colour die. It can pair, but never doubles alone. (First round only since 2026-11-05.) |
| Responder | 3, 4 | A double of yours can heal anyone 3 instead of guarding. |
| Engineer | 1, 2 | Once a fight, turn one of your dice to its opposite side (1↔6, 2↔5, 3↔4). It counts as one die. On point, a double of yours can guard another analyst instead. (Both since 2026-11-05; the turn was once a round.) |
| Soarcerer | 2, 3 | On point, while you baseline an alarm, roll two more dice. (Since 2026-11-05: every round of that fight.) |

Setup is one item per player, and the crew splits them however it likes (since 2026-11-23). From 2026-11-20 each analyst card printed a solo starting count (Hunter 3, Engineer 2, Responder 1, Soarcerer 1, one an agent); that line is gone.

### Items (18)

| Item | Kind | Copies | Does |
| --- | --- | --- | --- |
| Triage Agent | Agent | 2 | Every round, roll one more of your own dice. In a multi-alarm fight, two more. (Since 2026-11-05.) |
| Containment Agent | Agent | 2 | The highest-Damage alarm deals 2 less to everyone, never below 1. |
| Enrichment Agent | Agent | 1 | Once a round, turn any crew die to any number. |
| Recovery Agent | Agent | 1 | After every won fight, heal 4 HP split across the crew. |
| Watchlist Agent | Agent | 1 | Row alarms come back on one less: back on 2–5 is back on 2–4. (Since 2026-11-04.) |
| Surge Playbook | Consumable | 2 | After the roll: roll 3 more dice. |
| Threat Intel Feed | Consumable | 2 | After the roll: every die matches anything this round. |
| Isolation Script | Consumable | 2 | Remove one die from every alarm (the boss keeps at least one). |
| Shift Coffee | Consumable | 2 | Heal 6 HP split across the crew. |
| Change Freeze | Consumable | 2 | Skip the next row roll. |
| Takedown Request | Consumable | 1 | Pick an alarm on the row. It leaves the game. (Since 2026-11-04.) |

### Situations (18) and conditions

The production deck's 18 situations with rules rewritten for the dice. Core cards play in both modes; story cards are their own deck, Full Shift only (production's Recon lines aren't used). Ties (Threat Intel Drop, Old Case) are the crew's pick.

| Situation | Deck | Kind | Rule |
| --- | --- | --- | --- |
| Impossible Travel | Core | Grab | **Chase it:** On point rolls 2 dice. Total 7 or more: draw an item. Less: lose 2 HP. **Let it go:** Nothing happens. |
| Coffee Run | Core | Choice | **Pass it round:** Everyone heals 2 HP. **Double shot:** Whoever has the lowest HP heals 5. |
| Marketing Blast | Core | Choice | **Everyone triages:** Everyone loses 1 HP. **Take it alone:** On point loses 3 HP and draws an item. |
| Patch Tuesday | Core | Choice | **Take a breather:** Everyone heals 3 HP. **Raid the supply closet:** Draw an item. On point loses 1 HP. |
| CISO Wants a Briefing | Core | Challenge | On point rolls 2 dice. Total under 6: lose 3 HP. |
| Threat Intel Drop | Core | Event | The alarm on the row with the highest Damage leaves the game. |
| Pentest Day | Core | Choice | **Run it:** Everyone rolls a die. A 1 or 2: you lose 2 HP. **Reschedule:** Discard an item. |
| Pager Storm | Core | Stay or run | **Ride it out:** Everyone loses 2 HP. Draw an item. **Mute it:** The next alarm rolls one more threat die. |
| Budget Approved | Core | Choice | **Tools:** Draw 2 items. **Training:** Draw an item. Everyone heals 2 HP. |
| The Badge That Wasn't | Story (Full) | Stay or run | **Hold the room:** On point takes Exposed. Win the next fight: draw an item. **Fall back:** Draw 2 items. The next alarm that flips goes straight on the row, unfought. Not the boss. |
| Lateral Whispers | Story (Full) | Event | Roll the row now. Anything that comes back joins the next fight. |
| The CEO's Inbox | Story (Full) | Choice | **Quarantine everything:** Everyone loses 2 HP. **Let it ride:** The next alarm you flip gets +2 Damage this fight. |
| Ghost in the Change Window | Story (Full) | Event | The next alarm you flip sets one more threat die: a copy of the first die on its card. |
| Dark Web Chatter | Story (Full) | Grab | **Dig in:** On point picks 1–4 dice and rolls them. Any 6: draw 2 items. None: lose 1 HP per die. **Let it go:** Nothing happens. |
| The Janitor's USB | Story (Full) | Grab | **Grab it:** On point rolls 3 dice. Any pair: draw 2 items and take Focused. No pair: take Rattled. **Leave it:** Draw an item. |
| Old Case, New IOC | Story (Full) | Event | The row alarm that comes back on the highest number comes back now. It joins the next fight. |
| Honeytoken Tripped | Story (Full) | Event | Everyone heals 2 HP. |
| Vendor Breach Notice | Story (Full) | Stay or run | **Rotate everything:** Everyone loses 2 HP, then roll the row. Comebacks join the next fight. **Cut them off:** On point loses 3 HP. No row roll. |

Conditions are cards kept in front of a player, one of each at most. **Rattled:** your next roll has no doubles. **Exposed:** next fight, each round anything hits you, take 1 more. **Focused:** once, after you roll, turn one of your dice to any number.

**The shift tracker.** A reference card with boxes to tick in pencil (and erase as the round or fight ends) for everything the table would otherwise have to remember: each player's reroll and the Enrichment turns, two for an Overclocked one (this round); the Engineer's turn and Hold the room's bonus draw (this fight); the fights won, with the story and threat marks; a pending Change Freeze, Pager Storm's Mute die and a Badge fall-back (waiting). It also says how to track Regen. The web version tracks all of this itself.

### Components

63 cards: 15 alarms, 3 bosses, 1 dice reference, 1 shift tracker, 4 analysts, 18 items, 18 situations, 3 conditions. Standard d6s in four colours, nothing custom: crew dice (3 per player: on point rolls two, a Triage Agent adds one), 2 in a second colour (the solo crew die, the Hunter’s extra die), 2 amber for the row, and about 24 threat dice (16 until 2026-11-23: with the wider row, a fight at 3–4 players sometimes needs up to 26). A pencil and paper for HP, the alarms that came back, and the shift tracker. No coins (since 2026-11-23).

## Where it stands

Bot sims, `SYS=n6 N=600`, 2026-12-03, every default as shipped: the rules above, with the Baseline dice rolled (2026-12-03), a crew drawing 1 item a won fight (2 after a multi-alarm fight), nine Draw bands and HP moved to match (2026-11-26), and before that with the row one more step wider, HP raised to match, one setup item per player (2026-11-23), 4-player HP 2 lower, solo with 2 setup items and one more draw after a fight where an alarm came back off the row, Full solo at 14 HP and Regen only after a round nothing hit it (2026-11-24). The decision and scare columns were last measured before the 2026-11-24 changes; “(before)” marks them. Every game deals its own feed and draws its own boss. Crews are every combination of the four analysts: 4 solos, 6 pairs, 4 threes and, at 4 players, all four. The sim’s report includes 3 players since 2026-11-23. The win, skill gap, dice choice, rounds, comeback and early-loss columns come from `node game/sim.js`. The decision and scare columns come from the review probe on `play()` (same seeds; [history](#the-second-five-component-review-3-player-hp-the-round-in-adventure-view-2026-11-23)). “Any real decision” counts a round with a real dice choice or a reroll on offer.

| Mode, crew | Win | Skill gap (smart − random) | Rounds with a real dice choice | Any real decision | Rounds | Comebacks | Losses before the boss | Wins with a scare (someone at 5 HP or less: one boss hit from 0) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Quick, 1p | 60% | 30 pts | 43% | 96% | 15.2 | 1.5 | 57% | 31% (before) |
| Quick, 2p | 50% | 28 pts | 54% | 96% | 12.6 | 1.5 | 48% | 59% (before) |
| Quick, 3p | 52% | 28 pts | 56% | 96% | 12.0 | 1.6 | 41% | 30% (before) |
| Quick, 4p | 51% | 26 pts | 53% | 95% | 11.8 | 1.3 | 40% | 29% (before) |
| Full, 1p | 54% | 24 pts | 42% | 96% | 16.1 | 3.2 | 47% | 14% (before) |
| Full, 2p | 55% | 28 pts | 54% | 97% | 14.4 | 1.9 | 42% | 30% (before) |
| Full, 3p | 50% | 25 pts | 58% | 96% | 13.7 | 2.1 | 50% | 22% (before) |
| Full, 4p | 52% | 28 pts | 53% | 95% | 14.3 | 2.1 | 48% | 15% (before) |

Solo by analyst: Quick Hunter 51%, Responder 67%, Engineer 50%, Soarcerer 64%; Full 48 / 63 / 47 / 56%. Pairs: Quick 43% (Hunter + Soarcerer) to 58% (Responder + Engineer); Full 49% (Hunter + Soarcerer) to 63% (Responder + Engineer). Baselines per shift: about 3.0–3.6 in Quick and 3.4–4.0 in Full (2026-11-26, not rerun).

### Targets

What the sim should hold after any rule change, and what to turn when it misses. Every target is a starting value (posture B): set on 2026-11-01 from the then-current numbers, and checked against bot sims only. Move them when a table disagrees. Each mode is checked on its own. Now: Quick / Full, 1p / 2p / 3p / 4p, 600 games, 2026-12-03 (rows marked “not rerun” are older).

| Measure | Target | Quick | Full | If it misses |
| --- | --- | --- | --- | --- |
| Win rate, every crew size | 50–60% | 60 / 50 / 52 / 51% | 54 / 55 / 50 / 52% | the mode's HP by crew size |
| Spread across crew sizes | 10 points or less | 10 | 5 | HP by crew size |
| Solo spread across analysts | 10 points or less | 17 (misses) | 16 (misses) | items and agents (the owner’s call, 2026-11-05), not the analyst’s ability; the per-analyst solo items went with the one-per-player setup |
| Pairs, lowest to highest | within 15 points | 43–58% (15, at the limit) | 49–63% (14) | the strongest pair's abilities |
| Skill gap (smart − random) | 20 points or more | 30 / 28 / 28 / 26 | 24 / 28 / 25 / 28 | more decisions per roll |
| Rounds with a real decision | 60% or more | 96 / 96 / 96 / 95% (not rerun) | 96 / 97 / 96 / 95% (not rerun) | the reroll; its cost |
| Rounds with a real dice choice | 40% or more | 43 / 54 / 56 / 53% | 42 / 54 / 58 / 53% | solo: more of your own dice to place |
| Losses before the boss | 40–60% | 57 / 48 / 41 / 40% | 47 / 42 / 50 / 48% | the boss's Damage; the threat timing (`ESC`) |
| Wins with a scare (someone at 5 HP or less) | 40% or more (since 2026-11-04; was 3 HP or less, 30%) | 31 / 59 / 30 / 29% (not rerun; 1p, 3–4p miss) | 14 / 30 / 22 / 15% (not rerun; all miss) | no lever found: see Open |
| Alarms coming back off the row per shift | solo 3–8; crews 1–4 (since 2026-11-23, the owner asked for more; was solo 3–6, crews 1–3) | 1.5 / 1.5 / 1.6 / 1.3 (solo misses) | 3.2 / 1.9 / 2.1 / 2.1 | the row ranges (`ROWSHIFT`, `ROWADD`); the feed size |
| Baselining worth doing | always beats never | +29 / +25 / +40 / +42 | +31 / +34 / +42 / +47 | the Baseline dice and the traits |
| Every situation choice is real | forced options within 4 points | not rerun since 2026-11-04 | not rerun since 2026-11-04 | the losing option's payoff |
| The boss is a climax | beating it once there: 75% or less | 74 / 70 / 73 / 72% (2026-11-23, not rerun) | 78 / 69 / 73 / 74% (2026-11-23, not rerun) | its row marks (`BOSSSTEPS`) |

“Baselining worth doing” is the bot’s win rate against a bot that never baselines (`BASE=0`, which never rolls Baseline dice, so its 2026-11-26 numbers stand), 600 games, 2026-12-03.

**Open:**

- **Crews of 3–4 win without a scare** (Quick 30 / 29%, Full 22 / 15%, against 40%; lower since the HP raise of 2026-11-23, from 36 / 35% and 26 / 19%). On average the lowest anyone reaches on a won shift is 6–9 HP. Crews either die in a pile-up or cruise. Every boss at 6 or 7 Damage moved Full 4p scares only from 19% to 20% and 23% while wins fell to 49% and 47% (2026-11-23). Full Shift scares have missed at every crew size since 2026-11-05. Not tuned: a table decides whether crew wins feel flat before a rule moves, and the 5 HP line may be the wrong test at 13–17 HP.
- **Full Shift solo** was at 63% until its HP went 18 → 14 (2026-11-24); now 59%.
- **Fewer alarms come back off the row** since the Draw bands (2026-11-26): a Draw alarm leaves the game when it is baselined, so the row holds fewer cards. Quick comebacks fell from 4.8 / 2.4 / 2.3 / 1.8 a shift to 1.6 / 1.4 / 1.6 / 1.3 (solo now under its 3–8 target), Full from 6.3 / 3.5 / 3.2 / 2.7 to 3.0 / 1.8 / 2.1 / 2.1. The owner asked for more comebacks on 2026-11-23, so this is the cost to watch. Levers: the row ranges (`ROWSHIFT`, `ROWADD`), or a Draw alarm going on the row instead of leaving the game.
- **A first-shift rule that skips baselining can’t be fixed with HP for crews.** Since the Draw bands (2026-11-26) it is further off: Quick with no baselining wins 31 / 25 / 12 / 9%, Full 23 / 21 / 8 / 5% (`BASE=0`, 600 games). Before them, Quick with no baselining (600 games, 2026-11-24) won 44 / 43 / 25 / 18% at 1 / 2 / 3 / 4 players; 6 more HP for everyone gives 52 / 52 / 32 / 24%. Baselining is what carries 3–4 players. The rules-sheet box is on hold for the owner’s call.
- **4 players** win 51% Quick and 52% Full at 14 and 19 HP (2026-12-03).
- **Quick solo sits at the 60% ceiling** (60%, 2026-12-03) since the Baseline dice are rolled; Quick 2 players moved from 49% to 50%.
- **Baselining is close to automatic for crews, and that is mostly the bot.** A bot that baselines down to half HP (`BASEHP=0.5`) comes within 0–3 points of always baselining. Rule levers tried on 2026-11-23 did not make it a choice: 2 or 3 HP to baseline (`BASECOST`), one more Baseline die per player past 2 in Quick (`BASEPLUS=1`), and no baselining comebacks (`BASEBACK=0`, which changes nothing: the bot never baselines a comeback).
- **Doubles are the hardest thing to teach.** Eight rules touch them (magic numbers, pairs, the second-colour die, the Triage die, two dice or a guard, the Responder’s heal, the Engineer’s guard, Rattled). The dice reference card is the longest card in the deck (84 words). Unchanged until a table shows which rule trips people up.
- **Agents decide wins** (2026-11-23, no agents in the item deck): crews lose 22–36 points, solo 14–17. The owner wants this. Agent callouts show it on the page (2026-11-21).
- **A deliberate player:** the Soarcerer on point every fight adds 1–4 points to crews. At 4 players it cuts rounds with a real dice choice to 36% Quick and 35% Full, under the 40% target.
- **4-player deaths are pile-ups.** Of the deaths from 5+ HP in one round, 74–86% happened with 3–6 alarms in play (2026-11-04). A cap of 2 comebacks per row roll is the lever to try, if a table finds it unfair.
- **Shift length:** solo 18 rounds in Quick and 18 in Full (2026-11-24). “About 30 minutes” for Full needs a table to time it.
- **The other proposed cards** (2026-11-04 history) are simmed but not in the deck.
- Paper tuck: one tucked alarm per agent. Untested at a table.
- **The owner's own play (2026-11-23), the first table notes on these rules:** chose not to baseline in some early fights; felt the shift could be lost; doubles were fine; alarms coming back off the row felt like enough, and challenging. One player, so a direction rather than a measurement: it argues against tuning for the bot's low scare rate.
- No group has played these rules yet. Teach time, play time and whether matching feels better than adding all need a table.

## How to run

```bash
SYS=n6 HP=10 node game/sim.js               # Quick Shift (the default MODE) at its HP, 600 games per case (a few minutes)
MODE=full SYS=n6 HP=13 node game/sim.js      # Full Shift at its HP
SYS=n6 node game/sim.js             # the current rules, HP tuned to ~50% at 2p
node game/sim.js                    # the legacy d20 baseline and chapter dice side by side
SYS=d6 node game/sim.js             # the earlier symbol d6 system (1–2 Detect, 3–4 Contain, 5–6 Eradicate)
node game/web/build.js              # web/index.html, one self-contained file
node game/paper/build.js            # paper/chapter-dice-paper.pdf
node --test game/web/spec.js        # engine rules, jsdom click-through, card parity
npm run serve                                          # build and serve the web version on localhost:8080
```

The main env knobs are below. Each history section lists the knobs its pass added.

| Knob | Does |
| --- | --- |
| `SYS` | `d20`, `n6`, `d6`, comma-separated (default `d20,n6`) |
| `N` | games per case (default 600) |
| `BOSSDMG` | n6: every boss's Damage (default 5) |
| `ESC`, `ESCMAX` | n6 threat: after every `ESC` fights won, alarms deal 1 more, up to `ESCMAX` (default 3 and 1; `ESC=0` off) |
| `RAMP` | `RAMP=count`: Escalating's old +1 Damage per round it stays up (the default since 2026-11-19 is +2 Damage when it comes back) |
| `HEALX` | scales the after-fight heals (default 1) |
| `QSOLO`, `SOLOAG` | items a solo player starts with (default 2 since 2026-11-05; 1 on 2026-11-04); `SOLOAG=1` (default): one of them is an agent |
| `TRIMULTI`, `CORR` | `TRIMULTI=1` (default since 2026-11-05): each Triage Agent rolls two in a multi-alarm fight; `CORR=1` or `2`: Correlation Agents (one die per alarm past the first) in the deck, a proposal |
| `HUNR1`, `HUNR1N`, `ENGFLIP`, `ENGN` | `HUNR1=1` (default since 2026-11-05): the Hunter's extra die on point only in a fight's first round (`HUNR1N` dice); `ENGFLIP=fight` (default since 2026-11-05): the Engineer turns once a fight (`ENGN` times; `round` was the rule before) |
| `START34` | extra setup items for a crew of 3 or 4 (default 1; 2 for part of 2026-11-04) |
| `HUNNEW`, `HUNWILD` | the Hunter: `die` (default: on point, one more die); `triple`, `fewer`, `fewer2`, `immune` were tried; `HUNWILD=1` brings back the wild 1s |
| `RESHEAL` | what a Responder double heals with `RESNEW=heal` (default 5); `RESNEW=healor` lets it guard too |
| `ANALYSTS` | the analyst pool crews are drawn from (default `HUN,RES,ENG,SOA`; `FOR` and `LEAD` still run) |
| `HUNANY`, `HUNBOSS`, `HUNEND` | the Hunter's 1s: wild on any alarm (`HUNANY=1`), on the boss too (`HUNBOSS`, default on), and the old once-a-fight comeback removal (`HUNEND=once`, default off) |
| `RESNEW`, `RESPERK`, `RESARR` | the Responder: `RESNEW=top` (default) cuts the highest-Damage alarm by 1; the old stand (`RESPERK=stand`) and arrival cut (`RESARR=crew`) are off |
| `MORE`, `BASECHEAP` | `MORE=1` (default since 2026-11-04): all 15 alarms can be baselined (`MORE=0`: the eight before); `BASECHEAP=1` (default): the bot baselines a 1-Damage alarm unless someone is at 3 HP or less |
| `ENGPT` | the Engineer on point: `other` (default since 2026-11-05): a double of theirs can guard another analyst; `crewguard` (the whole crew), `two` (turn up to two dice), `dbl` (a turned die keeps its double), empty for none |
| `RESPT` | proposal: a fight won with the Responder on point heals the lowest analyst this much (off) |
| `SOANEW`, `SOAPERK`, `SOATUCK` | the Soarcerer: `SOANEW=basedie2` (default since 2026-11-05): on point, two more dice every round while baselining; `basedie` (one more), `both` (one more and the draw), `drawpoint` (each baseline on point draws an item, 2026-11-04), `twinown` (their agents count as two, earlier that day), `wilddbl` (any die a double for baselining, the rule before), `wildbase`, `up1` (a tuck under their agent also overclocks it) and `pair5` were tried; the old 2-die cost (`SOAPERK=auto`) and tuck draw (`SOATUCK=1`) are off |
| `SOLOQ` | solo setup items by analyst (default since 2026-11-20 `HUN:3,RES:1,ENG:2,SOA:1`, the analyst cards; `SOLOQ=` gives everyone `QSOLO`) |
| `BASEPLUS` | baselining adds one more die per player past 2 (default since 2026-11-20: `1` in Full Shift, `0` in Quick) |
| `HPN` | extra starting HP by crew size on top of `HP` (default since 2026-11-26: Quick `1:-2,2:2,3:4,4:4`, Full `1:-4,2:2,3:4,4:6`; from 2026-11-24 Quick `1:3,2:1,3:3,4:3`, Full `1:1,2:1,3:3,4:5`; earlier on 2026-11-24 Full `1:5,2:1,3:3,4:5`; from 2026-11-23, with the wider row, Quick `1:3,2:1,3:3,4:5`, Full `1:5,2:1,3:3,4:7`; earlier on 2026-11-23 Quick `1:1,3:2,4:3`, Full `1:2,3:2,4:4`; on 2026-11-22 Quick `1:1,3:3,4:3`, Full `1:2,3:3,4:4`; from 2026-11-20 Quick `1:1`, Full `1:2,3:1,4:2`; `HPN=` turns it off) |
| `MAGIC` | each analyst doubles on two magic numbers, no 6, and the solo crew die and agent dice never double (`1`, default since 2026-11-20); `0` is the old signature doubles (your number plus a 6) |
| `MAGICSET` | overrides the magic numbers, e.g. `HUN:4,5;RES:3,5` (set B, a shared 5, was simmed and not taken) |
| `XROLL` | the crew’s extra threat dice (one per player past 2) are rolled each time an alarm enters play (`1`, default since 2026-11-20); `0` sets them to 6, the rule until then |
| `PAGERROLL` | Pager Storm’s Mute adds a rolled threat die (`1`, default since 2026-11-21); `0` is the old fixed 6 |
| `BASEROLL` | the Baseline dice are rolled (`1`, default since 2026-12-03); `0` sets them to the printed face below |
| `BASECAP` | with `BASEROLL=0`, the highest a Baseline die shows (`5`, default since 2026-11-21, so never a 6); `6` is the old 7 − main |
| `ROWADD` | at 3–4 players every row roll counts this much lower, so alarms come back on that many more numbers (default `1` since 2026-11-22, issue #8; `ROWADD=0` is the printed ranges at every crew size) |
| `STARTPER` | setup is one item per player, split as the crew likes (default since 2026-11-23); `STARTPER=0` is the old setup (`QSOLO`, `SOLOAG`, `START34`, `SOLOQ` apply only then) |
| `SOLOSTART` | solo setup items under `STARTPER` (default `2` since 2026-11-24; `1` before) |
| `REGEN` | when a Regen alarm puts a die back: `untouched` (default since 2026-11-24) only after a round where nothing took its dice; `any` every round (the old rule) |
| `SOLOBACK` | solo draws one more item after a won fight where an alarm came back off the row since the last fight ended (default on since 2026-11-24; `SOLOBACK=0` turns it off) |
| `SOLOSLOTS` | solo item slots (default `6`; 7, 8, 10 and unlimited measured the same on 2026-11-24) |
| `BASECOST` | proposal (2026-11-23), not taken: on point takes this much to baseline |
| `ROWSHIFT` | every row range this many steps narrower than the d20 tiers (default `1` since 2026-11-23, back on 2–4 to 2–7; `2` from 2026-11-03, 2–3 to 2–6; `0` is one more step wider) |
| `DRAWS` | items a won fight draws, `solo,crew` (`1,2`: the data's `kitSolo` and `kitPerFight`); crews read it only with `DRAWMULTI=` since 2026-11-26 |
| `DRAWMULTI` | `crew` (default since 2026-11-26; proposed 2026-11-23): a crew’s won fight draws the data’s `kitCrew` (1), or `kitMulti` (2) when it began against two or more alarms. `all` solo too; `DRAWMULTI=` the old draw (`DRAWS`) |
| `DRAWTRAIT` | which alarms’ band says Draw (baseline it: one more item, it leaves the game). `split` (default since 2026-11-26): the 1-Damage five and Rootkit, Kerberoast, PsExec, Exfil Courier; `cheap` the 1-Damage five; `over` all twelve Overclock bands; `DRAWTRAIT=` none. `DRAWMODE=fight` (measured, not taken): it tucks, and each fight won draws one more per Draw band held |
| `ROWCREW` | proposal (2026-11-20): in a crew, every row range is this many steps wider (default 0) |
| `AGENTS=0` | the 7 agents are removed from the item deck, not replaced (11 consumables; a measurement, 2026-11-19) |
| `POINT` | who's on point: `bot` (default, whoever has the most HP); `soa`, the Soarcerer whenever they're in the crew (a deliberate player, measured 2026-11-19) |
| `HP` | starting HP; skips the tune-to-50% search |
| `N6DICE` | n6: dice per analyst each round (default 1; on point +1) |
| `N6SOLO` | n6: dice a solo player rolls (default 3: two own plus the crew die) |
| `DICE=custom` | the custom symbol dice instead of pip d6s; also switches the d6 row back to the d20 |
| `DOUBLES_JSON` | override the double numbers, e.g. `{"HUN":[1,2,6],"CREW":[6],"AGENT":[6]}` (pip dice only) |
| `DICE_JSON` | override whole dice as `[symbol, count]` faces, e.g. `{"HUN":[["D",2],…]}` |
| `SOLO` | `mixed` (default): solo rolls two own dice plus the crew die. `own`: three own dice |
| `ROW` | `2d6` (default for d6) or `d20`. The d20 system always rolls the d20 |
| `ROWMAP` | `tier` (default) or `near`, the rejected nearest-odds mapping |
| `SOLO_REROLL=1` | solo rerolls one dead die a round (tested, rejected) |
| `MODE` | `quick` (default): deal 8 core cards. `full`: 11 core, story cards at `STORYAT`. `classic`: the six printed alarms and six situations of the passes before the full pool |
| `DEALQ`, `DEALF`, `STORYF` | the deal sizes (8, 14, 3) |
| `FEED` | `mixed` (default, 2026-11-02): situations shuffled into the feed. `split` (classic only): a situation before every flip after the first |
| `TRAITS=0` | the 2026-11-01 crew-wide Baseline lines instead of agent traits |
| `TRAITSET=agent` | the rejected agent-only traits (Twin, Stealth, Relay, Repair) |
| `TRAITSET` | `v6` (default since 2026-11-19): twelve bands Overclock their agent, plus Hardened, Siphon and Locked (since 2026-11-26 `DRAWTRAIT` turns nine of the twelve into Draw), nothing checked each round; `v5` the 2026-11-04 set with the conditional “counts as two” traits (Beacon, Escalate, Golden, Rooted, Targeted, Piercing, Twin); `v4` the set with Signature, Feedback, Siphon heals and Callback |
| `STORYAT` | Full Shift: the fights won after which a story card is the next flip (default `2,4,6`); `STORYAT=0`: the old deal, 3 story cards shuffled into 11 |
| `NEWCARDS` | proposed cards to add, comma-separated: `locker`, `zeroday`, `stuffer`, `deepfake` (alarms), `honeypot`, `watchlist`, `correl` (agents), `kill`, `firewall`, `takedown` (consumables) |
| `DECK18` | the Watchlist Agent and Takedown Request in the item deck (default on; `DECK18=0` the 16-item deck) |
| `BADGEHP` | on point's HP at or below which the bot falls back from The Badge That Wasn't (default 5) |
| `SITV` | `2` (default): the review's situation options. `1`: the earlier ones |
| `BADGEDRAW`, `USBLEAVE`, `PATCHHEAL`, `PATCHCOST` | the situation payoffs: Fall back's draw (2), Leave it (`item`), the breather's heal (3), the raid's HP cost (1) |
| `BOSSROW` | `steps` (default): the boss pulls the row at `BOSSSTEPS` (6,4,2) dice left. `round`: every round it lost a die. `none` |
| `TUCKOUT=0` | a baselined alarm also stays on the row (the rules before the tuck) |
| `SOLORES=1` | solo, the stood-down alarm also loses a die (tested, +1 pt, not adopted) |

Nothing in `src/`, `data/` or `ui/` reads this folder. This folder reads the alarm names, flavour, Damage, keywords and comeback ranges from `data/cards.json`, and the art from `data/art.json` and `data/art-print.json`.

## Print and play

`node game/paper/build.js` writes `paper/chapter-dice-paper.pdf` (and the HTML it prints from). Letter pages, printed at 100%:

1. **Rules:** the one-page rules sheet, both modes.
2. **Cards:** the 63 cards above, 2.5 × 3.5 in, printed single-sided with dashed cut lines.

**Test plan:** play it with 2 players using the cold-read script in `docs/PLAYTEST.md`. Record teach time, play time, W and R tags, every rule played wrong, and whether the table would play again. A side-by-side against the legacy d20 Quick Shift is optional now that d6 is the direction.

## Web version

The same game in the browser, for playtests without the physical bits.

```bash
node game/web/build.js              # writes web/index.html (one self-contained file)
open game/web/index.html            # double-click works too: file://, no server
node --test game/web/spec.js        # engine rules, jsdom click-through, card parity
```

Add `?seed=123` to the URL to replay a shift.

**Adventure view** (a switch in the **Menu**, on the opening screen and in the top bar; on for new players, and turning it off is remembered per browser) turns a fight into a side-view battle scene. The crew stands on the left of a pixel SOC, with each agent bobbing beside whoever holds it like a pet. The alarms stand on the right with their threat dice, and the boss fights in a server aisle. The crew are full-body sprites (`full_<class>`; the cards and the crew pick keep the portraits). Below is a HUD: the table view's crew plates, each with that analyst's dice, agents and items (Use buttons too), and the action panel. Each alarm's keyword sits on its name tag. It uses the table view's own dice and buttons, so a fight plays the same. The backdrops are in `art/backdrops/` (PixelLab, 512 × 168).

The analysts, alarms, bosses and items are animated pixel sprites (`art/sprites.js`, since 2026-11-20). To remake one, change its entry in `art/sprites/prompts.json`, regenerate its frames into `art/sprites/src/`, then run `node game/art/sprites.js` and rebuild.

**Same cards as print.** `cards.js` holds the card markup and card CSS: mobs, the boss (with the bottom dice strip), analysts, agents, the dice reference, the pip faces and each analyst's doubles. `paper/build.js` and `web/build.js` both use it, so a card reads identically on the table and on paper. The web only adds live state around a card: the threat dice set just below it (taken ones turned aside, the crew's extra dice marked +), highlights on the dice the selected die can take, and "Came back" and "Beaten" stamps. Nothing is drawn on a card face; the parity test checks each card on the page against the shared function's output.

**Look and feel (2026-10-30 restyle).** The page wears the d20 game's Ink & Static look: its tokens, fonts, chamfered buttons and panels, and the paper card frames. The cards carry the game's scenes, added in `cards.js` so print and web match: a mob by its id, the boss by its print scene (`art-print.json` `boss_wyrm`), an analyst by class id, an agent by `kit_<type>`, in an art panel of fixed height per card type. `web/build.js` inlines only those scenes plus the hero, the boss's win room and the card back. The motion and sound follow `ui/ui.js`:

- crew pick with analyst portraits; the feed face down between fights, with who's on point as portrait cards;
- a shift clock from 22:00 by flip index (05:59 for the boss), a feed bar, crew HP readouts that flash on damage;
- a new mob flips in, a comeback lands a Back stamp, a beaten mob goes down with a Down stamp, a taken threat die bursts and turns aside;
- the flipped mob's flavour is read aloud line by line; a lone mob sits beside the round in plain words;
- dice tumble and land (doubles land with a glow), the amber row pair tumbles in its banner, the boss scans in with a reveal;
- short Web Audio stings (roll, hit, double, guard, down, comeback, boss, win, loss) behind a Sound toggle; no ambience bed;
- an end screen with the win room or the killer's scene, a Contained or Flatlined stamp, the crew's portraits and Copy result.

`prefers-reduced-motion` turns the motion off. Animations use transform, opacity and filter only.

**Layout (2026-11-19): one table, one screen.** After a UI audit and critique found that a fight needed scrolling (1,678px tall on desktop, 3,110px on a phone), that the fixed dice dock covered the threat dice on phones and 1280×720 laptops, and that half the fight screen's text was under 12px, the page was rebuilt as one viewport-high table. Where the bullets below mention the mat's item groups, the side panel or the dock, read this instead.

- From top to bottom: the shift bar (clock, feed bar, Sound, **Keys on/off**, Cards, Log, New); the **persistence row strip** (every row alarm with its back-on range, the last amber pair, what it brought back, lit); the **stage** (the fight, or the flip, situation, deal or tuck between fights); **your dice** right under the threat dice; one **plate per analyst** (HP, Incoming, on point, the ability, conditions, items as chips with an n/4 count, a tucked alarm as a band on its agent's chip); and **one instruction line** with the main buttons. Nothing is fixed over a tap target; the page itself never scrolls.
- **Alarms are compact tiles:** scene, name, keyword, Damage, the threat dice (44px, 52px for a lone alarm on a laptop or desktop), what it does this round, Baseline it, and an **ⓘ** with This alarm, Keyword, Beaten and To hit. A lone alarm on a wide screen shows those rows beside it as **What now**. Three or more alarms on a phone become compact rows.
- **Every printed card is one hover, tap or keyboard focus away** (the peek), so no card face is shrunk on the table: alarms, item and condition chips, the ability chip and row alarms all open the full card.
- **Triage Agent dice sit in the tray** with the rest, marked as agent dice.
- The plates scroll in their own box when a big crew holds many items; the stage keeps a floor so alarms never collapse. Between fights on a phone the plates show HP only, until the deal or the tuck.
- **Safety nets:** End round asks once while a die can still hit, guard or heal (**End round anyway**); a round that would drop someone opens the instruction line with "Hunter drops this round".
- **Access:** focus moves to the next die (or End round) after each placement; the gallery, log, boss reveal and end screen take focus, make the table inert, close on Esc where it makes sense, and give focus back; the ⓘ takes focus and stays open across re-renders; a persistent live region announces dice rolled, HP lost, guards, alarms down and row comebacks; round steps show state with colour and a ✓, not faded text; **Keys off** turns every single-key shortcut off and hides the hints (stored per browser); key hints are `aria-hidden` and the keys go in `aria-keyshortcuts`.

**What it plays:** exactly the paper rules sheet ([The rules now](#the-rules-now)).

- 1–4 players, each with their own analyst (Hunter, Responder, Engineer, Soarcerer), all at 10 HP.
- Pick **Quick** or **Full Shift** on the setup screen. The page deals the feed from the whole situation deck and draws one of three bosses. The shift bar counts feed cards; the page never says what the top one is. 4 players get the card's + die (a 6).
- **Items:** the deck is the 18 items. Each player starts with 1 (the crew splits them as it likes; solo 2) and the crew draws 1 after each won fight, 2 after a multi-alarm fight, plus one per Draw band beaten (solo 1, or 2 if an alarm came back off the row that fight). A **deal** step shows each drawn card, with a line saying why the crew drew that many (since 2026-11-26) with a **Give to …** button per player; an agent for a full player asks which of their agents to discard, or **Keep it out**. Solo deals itself. The mat shows one group per player: their agent cards (a Triage Agent's extra die sits under its card), empty slots, and their consumables with a **Use** button that lights only when its timing allows (Surge Playbook and Threat Intel Feed after the roll; Isolation Script before or after; Shift Coffee outside an open roll; Change Freeze before a row roll).
- **A flip:** pick who's on point, then **Flip the top card**. The row roll shows the amber pair, their sum and what came back; the side panel shows each row mob's number on a 2–12 track. The two highest-Damage comebacks hit everyone on arrival, and the Beacon chains.
- **A round:** roll the row (from round 2), then roll the dice. Each die shows its pips; doubles are ringed and labelled. Tap a die, then a glowing threat die under a mob showing the same number (a Hunter's 1 glows on every die under every alarm except an Evasive one; with a Threat Intel Feed every die glows). A double is labelled "Double ×2": it stays selected after its first take ("1 left") so you can tap a second die showing its number, under the same mob or another. Or press Guard instead, before it takes anything, and pick who it covers. Two of your own unused dice on one number show a **Pair** button (P) that makes them one double; pairing is optional. You can also turn a die to any number with a running Enrichment Agent, undo the last move, and end the round.
- **Situations:** a situation flipped from the feed sits on the mat with one button per option (keys 1–9). The Badge That Wasn’t's Fall back is greyed out with the reason when no alarm is left in the feed. Dark Web Chatter has a 1–4 dice picker. The result (dice, Won or Lost, what happened) shows before "Flip the next card". On point locks once a situation is resolved, until the next fight ends.
- **Conditions** sit as small cards beside their holder in the crew strip. With a die selected: **Focused: turn to…** (any number), for the Engineer **Opposite side** (key O). The Responder gets a **Stand it down** button under each mob once a fight; the mob then shows "Stood down" and deals nothing at round end. A Rattled die keeps no doubles for that whole round, even if it is rerolled or turned.
- **Baselining:** before the first roll, the alarm just flipped has a **Baseline it** button (key B). Its extra dice are set under it, marked +, with a Baselining stamp. Beat it and the mat asks which agent it tucks under (**Tuck it here**); the alarm card then sits under that agent with only its tuck band showing, as at the table (hover it to read the whole card), and a Twin Triage Agent's spot says it rolls 2 dice. The end screen counts what each trait did. The fight header says **multi-alarm** when two or more are up.
- **The crew strip** shows each analyst's incoming damage live as you place dice, Exposed included.
- **End screen:** rounds, comebacks, time, guards and lowest HP; **What your items did**, one line per item type that did something (dice the Triage and Surge dice took or guarded with, damage Containment stopped, HP healed, turned dice put to work, wild takes, threat dice removed, row rolls skipped); and a "Copy result" line for playtest notes.

**Keyboard:**

| Key | Does |
| --- | --- |
| F | Flip |
| R | Roll |
| 1–9 | Pick a die |
| G | Guard |
| P | Pair two of your own dice |
| J | A double takes just its match |
| U or Backspace | Undo |
| E | End round |
| X | Reroll the selected die (take 1) |
| O | Engineer: turn to the opposite side |
| B | Baseline it |
| L | Log |
| Esc | Back out of a double's second pick, deselect, or close |

**Keys on/off** in the top bar turns all of these off except Esc (WCAG 2.1.4); the choice is kept per browser.

**Files:**

- `web/engine.js`: the rules engine. DOM-free and seeded. The main exports: `newGame`, `setPoint`, `flip`, `resolveSit`, `baseline`, `tuck`, `roll`, `assign`, `pair`, `guard`, `enrichTurn`, `focus`, `engTurn`, `stand`, `unassign`, `endRound`, `targets` and `incoming`.
- `web/ui.js` and `web/ui.css`: the page.
- `web/build.js`: inlines the data, sim.js's `numbersFor`, `cards.js`, the engine, the page and the fonts.

**Rulings where the paper sheet is silent** (the sim's choice unless noted):

- Row comebacks in rounds 2+ also hit on arrival, for the two highest-Damage comebacks.
- Heals go one HP at a time onto whoever is lowest.
- The Isolation Script takes a repeated number first, else the highest.
- A double counts as two dice showing its number, on one mob or two; its second take is optional.
- Regen puts back the die lost most recently, and only after a round where nothing (a die or an item) took one of its dice.
- A Containment Agent's "biggest hitter" is whichever single alarm would deal its holder the most that round.
- Each Enrichment Agent gives its holder one turn a round.

## History

### Baseline dice are rolled; a plainer Draw band (2026-12-03)

The owner, from the page: baselining should be part of the game’s luck, not a printed face. Until now the **Baseline it** strip showed two dice set to the main number’s opposite side (capped at 5 since 2026-11-21), so Vibe Coded App always baselined with two 1s.

- **The Baseline dice are rolled** when on point baselines, like the crew’s extra threat dice (since 2026-11-20). The strip prints two dice to roll (the dashed die with a ?), never a face. They can land on 6, as the crew’s extra dice already do. Sim: `BASEROLL` (default `1`; `0` sets the old face, still capped by `BASECAP`).
- **The Draw band reads plainer:** “Draw: draw an item, then this alarm leaves the game.” (was “Draw: it doesn’t tuck. Draw an item; it leaves the game.”). No rule change.

Sims, 600 games, 1 / 2 / 3 / 4 players. `BASEROLL=0` reproduces the 2026-11-26 numbers exactly.

| Baseline dice | Quick | Full |
| --- | --- | --- |
| Set to the printed face (before) | 56 / 49 / 50 / 54% | 57 / 54 / 50 / 50% |
| **Rolled (shipped)** | **60 / 50 / 52 / 51%** | **54 / 55 / 50 / 52%** |

Every crew size stays inside 50–60%, and Quick 2 players is back on the floor. Quick solo moves to the ceiling. Alarms coming back off the row and the solo spread across analysts barely move.

### A won fight draws 1, 2 after a multi-alarm fight; nine Draw bands; HP moved to match (2026-11-26)

The owner’s report: beating the first alarm offered two items, and that should only happen after a multi-alarm fight. They also asked for some alarms to give an item when baselined instead of changing an agent. Measured first, then built as the owner chose (option 1 of the split).

- **Crews draw 1 item after a won fight, or 2 when the fight began against two or more alarms** (was always 2). Solo is unchanged: 1, or 2 if an alarm came back off the row. The page’s deal step says why: “Fight won: draw 1”, “Multi-alarm fight won: draw 2”, “+1 Draw band”.
- **Nine bands say Draw:** baseline it and beat it, and it doesn’t tuck: the crew draws one more item after the fight, and the alarm leaves the game. The five 1-Damage alarms (Mailer Daemon, Macro Gremlin, Password Sprayer, MFA Banshee, Vibe Coded App) and four 4-Damage alarms (Rootkit Implant, Kerberoast Enforcer, PsExec Swarm, Exfil Courier). The three 3-Damage alarms (PowerShell Wraith, DNS Beacon Drone, OAuth Consent Grifter) still Overclock; Hardened, Siphon and Locked are unchanged.
- **Starting HP:** Quick solo 13 → 8, 2 players 11 → 12, 3–4 players 13 → 14. Full solo 14 → 9, 2 players 14 → 15, 3 players 16 → 17, 4 players 18 → 19.

Win rate, 1 / 2 / 3 / 4 players (`DRAWMULTI=crew`, the `DRAWTRAIT` knob; 400 games per crew size, 2026-11-25 and 2026-11-26, except the first and last rows):

| Variant | Quick | Full |
| --- | --- | --- |
| As shipped before (draw 2; 600 games, reproduces 2026-11-24) | 59 / 55 / 60 / 60% | 59 / 59 / 58 / 59% |
| Draw 1, 2 after a multi-alarm fight, no Draw bands | 59 / 30 / 27 / 34% | 61 / 34 / 25 / 32% |
| + Draw on the five 1-Damage alarms | 75 / 41 / 44 / 48% | 69 / 46 / 44 / 45% |
| + Draw on all twelve Overclock alarms | 81 / 49 / 55 / 57% | 76 / 51 / 51 / 49% |
| + Draw on all twelve, tucked, one more item each fight won (`DRAWMODE=fight`) | 57 / 47 / 60 / 69% | 54 / 49 / 58 / 63% |
| + Draw on the 1-Damage and 3-Damage alarms | 80 / 43 / 51 / 52% | 71 / 48 / 49 / 49% |
| + Draw on the 4-Damage alarms | 68 / 38 / 38 / 39% | 69 / 44 / 37 / 38% |
| + Draw on the 3-Damage and 4-Damage alarms | 72 / 43 / 45 / 48% | 71 / 47 / 44 / 44% |
| + Draw on the 1-Damage and 4-Damage alarms (taken) | 79 / 47 / 49 / 55% | 74 / 51 / 47 / 46% |
| … solo −5 HP, crews +1 HP | 58 / 51 / 51 / 56% | 57 / 57 / 50 / 48% |
| … solo −5 HP, crews +2 HP | 58 / 54 / 62 / 62% | 57 / 60 / 51 / 57% |
| **Shipped (600 games, 2026-11-26)** | **56 / 49 / 50 / 54%** | **57 / 54 / 50 / 50%** |

- Draw 1 on its own costs crews 24–33 points: won fights carried about 80% of a crew’s items, and a crew wins only 0.3–0.6 multi-alarm fights a shift.
- Every Draw version lifts solo 10–22 points, because solo already drew 1. Solo’s extra draw after a comeback barely mattered (`SOLOBACK=0`: 80 / 76%); solo HP did (Quick 10 / 8 / 6 HP: 73 / 60 / 46%; Full 11 / 9 / 7: 72 / 57 / 48%).
- **Cost:** fewer alarms come back off the row (Quick 4.8 / 2.4 / 2.3 / 1.8 → 1.6 / 1.4 / 1.6 / 1.3 a shift), since a Draw alarm leaves the game. See Open.

### Full solo HP 14, Regen only when untouched, a first-shift guide on the page (2026-11-24)

From the eight-principle review. The owner approved three changes and parked a fourth.

- **Full Shift solo starts at 14 HP** (was 18). Solo had gone to 63% with 2 setup items and the comeback draw. Sim `HPN` Full default `1:1,2:1,3:3,4:5`; `engine.js` `hpBy`; the rules sheet’s setup line; the spec.
- **Regen puts a die back only at the end of a round where nothing took one of its dice** (was every round). The two Regen alarms, Rootkit Implant and LSASS Siphon, were in 50–58% of solo’s fights of 10+ rounds against 15–16% of all fights: a crew that hit them every round but missed the last die could never finish. Now hitting it at all holds it still. Sim `REGEN` (default `untouched`; `any` is the old rule); `engine.js` marks an alarm hit when any die or item takes its dice (undo restores it); the keyword line on both cards and the shift tracker’s Regen note. Measured first in a probe (1,200 solo games): solo shifts with a fight of 10+ rounds went 14 → 10% in Quick and 17 → 12% in Full.
- **A first-shift guide on the page.** The first time each rule comes up (the deal, on point, threat dice, exact matching, doubles, the reroll, Baseline it, a multi-alarm fight, the row, a comeback, Exfil, the boss, and each alarm keyword), one short line marked *First shift* sits above the instruction line until the step moves on. Each shows once a shift. It is on until a shift has been played to the end, then off; the Menu has a switch for it. Presentation only.
- **Parked: a “first shift” box on the rules sheet** (play Quick and skip baselining). No HP fixes it for crews: with no baselining, Quick wins 44 / 43 / 25 / 18% at 1–4 players at 10 HP, and 52 / 52 / 32 / 24% at 16 (600 games each). See Open.

| 600 games, 2026-11-24 | Quick 1 / 2 / 3 / 4p | Full 1 / 2 / 3 / 4p |
| --- | --- | --- |
| Before (Full solo 18 HP, Regen every round) | 57 / 53 / 58 / 57% | 63 / 56 / 57 / 58% |
| **Shipped** | **59 / 55 / 60 / 60%** | **59 / 59 / 58 / 59%** |

### Solo: 2 setup items, and one more draw when an alarm came back (2026-11-24)

The owner’s call, after more item slots measured as no change. **Solo starts with 2 items** (was 1) and **draws 2 after a won fight where an alarm came back off the row** that fight (was always 1). “That fight” is any comeback since the last fight ended: at the flip, in a round’s row roll, or from a situation that sends one into the next fight. Crews don’t change. Sim `SOLOSTART` (default 2) and `SOLOBACK` (default on); `engine.js` `startItems` and `afterFight`; the rules sheet’s setup and after-a-fight lines (two phrases trimmed to fit: “the top story card goes on the feed: flip it next” became “flip the top story card next”, and “Agents are passive and work for the whole crew” became “Agents work for the whole crew”).

| Solo, 1,200 games each, 2026-11-24 | Quick win | Full win | Hunter / Responder / Engineer / Soarcerer (Quick) |
| --- | --- | --- | --- |
| Before (1 item, always draw 1) | 46% | 49% | 39 / 50 / 36 / 58% |
| 2 setup items only | 53% | 57% | 47 / 55 / 47 / 63% |
| One more draw on a comeback only | 53% | 54% | 45 / 60 / 43 / 62% |
| **Both (shipped)** | **60%** | **64%** | 52 / 60 / 57 / 69% |
| Both, Full solo at 16 / 14 / 13 HP | | 62 / 58 / 56% | |

The official run (600 games) has solo at 57% Quick and 63% Full; spread across analysts 13 points in both (was 20 and 16).

### 4-player HP 2 lower (2026-11-24)

The owner approved the measured fix for 4 players after setup went to one item per player. **Quick 4 players 15 → 13 HP, Full 20 → 18.** Sim `HPN` defaults `4:3` (Quick) and `4:5` (Full); `engine.js` `hpBy`, the rules sheet and the spec match.

| 4 players, 600 games, 2026-11-24 | Win | Wins with a scare | Beat the boss once there | Comebacks |
| --- | --- | --- | --- | --- |
| Quick, 15 HP (before) | 66% | 19% | 77% | 1.6 |
| Quick, 13 HP | 57% | 29% | 72% | 1.8 |
| Full, 20 HP (before) | 64% | 12% | 78% | 2.5 |
| Full, 18 HP | 58% | 15% | 74% | 2.7 |

1–3 players don’t change. Also asked: **solo holds more items.** Not shipped, because it measures as no change. Solo already holds 6 items (crews 4), and draws 1 after each won fight, so it rarely fills them: 3% of Quick and 5% of Full shifts end with 6 or more. Solo win rate by slots (1,200 games each): 6 → 46 / 49%, 7 → 46 / 49%, 8 → 46 / 50%, 10 → 46 / 50%, unlimited → 46 / 50% (Quick / Full). The knob is wired: 4 slots give 39%, 2 give 24% (Quick, 600 games).

### One item per player at setup; 24 threat dice; the owner's table notes (2026-11-23)

The owner answered the third review: one item per player at the start of a shift, and the crew divides them as it likes. Also taken: about 24 threat dice in the component list, and the target for alarms coming back off the row moved to solo 3–8 and crews 1–4 a shift.

#### What changed

- **Setup:** draw 1 item per player. Gone: the analyst cards' Solo line (Hunter 3, Engineer 2, Responder 1, Soarcerer 1), the guaranteed solo agent and the 3–4 player extra item. Sim `STARTPER` (default on), engine `startItems`, the analyst cards, the page's analyst picker, the rules sheet, the spec.
- **About 24 threat dice** (was about 16). With the wider row, a single fight at 3–4 players sometimes needs more than 16, peaking at 26.
- **The owner's own play**, recorded under Open: chose not to baseline in some early fights, felt the shift could be lost, doubles were fine, and alarms coming back off the row felt like enough and challenging.

#### Numbers (600 games per crew size, 2026-11-23)

| Win rate | Quick 1 / 2 / 3 / 4p | Full 1 / 2 / 3 / 4p |
| --- | --- | --- |
| Before (solo by analyst card, crews 2 or 3) | 49 / 53 / 58 / 56% | 51 / 56 / 57 / 54% |
| **One item per player (shipped)** | **44 / 53 / 58 / 66%** | **48 / 56 / 57 / 64%** |
| … and the solo agent kept | 42 / 53 / 58 / 66% | 45 / 56 / 57 / 64% |
| … and 4-player HP 2 lower (Quick 13, Full 18) | 44 / 53 / 58 / 57% | 48 / 56 / 57 / 58% |
| … and solo draws 2 after a won fight | 69 / 53 / 58 / 66% | 74 / 56 / 57 / 64% |

#### Measured and not taken: making baselining a choice for crews

| Win rate, bot / always baseline | Quick 1 / 2 / 3 / 4p | Full 1 / 2 / 3 / 4p |
| --- | --- | --- |
| As shipped before this change | 49 / 53 / 58 / 56% · 50 / 55 / 64 / 61% | 51 / 56 / 57 / 54% · 55 / 63 / 63 / 61% |
| On point takes 2 to baseline (`BASECOST=2`) | 42 / 51 / 53 / 51% · 34 / 48 / 62 / 57% | 44 / 50 / 50 / 49% · 40 / 57 / 56 / 55% |
| On point takes 3 (`BASECOST=3`) | 41 / 48 / 50 / 51% · 25 / 41 / 56 / 56% | 43 / 49 / 51 / 46% · 33 / 50 / 52 / 55% |
| Quick, one more Baseline die per player past 2 (`BASEPLUS=1`) | 44 / 53 / 50 / 55% · 45 / 55 / 55 / 59% | – |
| A bolder bot (`BASEHP=0.5`), no rule change | 50 / 56 / 63 / 59% | 54 / 61 / 61 / 58% |

Every cost still leaves always-baselining ahead at 3–4 players, and costs every crew size points. The bolder bot closes most of the gap with no rule change. A bot that never baselines wins 10–38%.

### Pencil and paper, no coins (2026-11-23)

The owner's rule for the table: HP is tracked with pencil and paper, and the game no longer ships or suggests coins for tracking anything.

- **HP** goes on paper. With HP now up to 20 per player, coins meant up to 80 on the table (Full Shift, 4 players).
- **The shift tracker** is ticked in pencil, and a row is erased when its round or fight ends. Its header says Pencil, not Coins.
- **An alarm that comes back** for the first time is noted on the HP paper instead of getting a coin.
- Changed in the rules sheet (`paper/build.js`), the shift tracker card (`cards.js`), this README, the root README and the playtest kit. No rule or number changed, and the sim and web page are untouched: the page tracks all of this itself.

### The row one step wider, HP to match (2026-11-23)

The owner asked to consider two things: drawing fewer than two items after a won fight, and making row alarms come back more often. Measured first (600 games per crew size, 2026-11-23), then the owner chose the wider row with HP to make up for it, and set the draw change aside.

#### What changed

- **Every row range is one more step wider:** back on 2–4 to 2–7 (17–58% a roll; was 2–3 to 2–6, 8–42%). With 3 or 4 players, still one more number on top. Sim `ROWSHIFT` default 1 (was 2), `cards.js` `rowTop`, every alarm card, the alarm table above.
- **Starting HP goes up to pay for it.** Quick 10: solo 13, 2 players 11, 3 players 13, 4 players 15 (was 11 / 10 / 12 / 13). Full 13: solo 18, 2 players 14, 3 players 16, 4 players 20 (was 15 / 13 / 15 / 17). Sim `HPN`, engine `hpBy`, the rules sheet, both READMEs, the spec.
- Sim knob `DRAWMULTI` added for the draw proposal below; not the default.

#### Numbers

| Win rate / alarms coming back off the row per shift | Quick 1 / 2 / 3 / 4p | Full 1 / 2 / 3 / 4p |
| --- | --- | --- |
| Before (row 2–3 to 2–6, old HP) | 53 / 54 / 60 / 54% · 3.9 / 1.5 / 1.7 / 1.7 | 53 / 58 / 60 / 52% · 5.4 / 2.3 / 2.5 / 2.5 |
| Row one step wider, old HP | 45 / 50 / 55 / 48% · 5.4 / 2.2 / 2.3 / 2.1 | 47 / 53 / 54 / 46% · 7.3 / 3.3 / 3.0 / 2.9 |
| **Wider row, new HP (shipped)** | **49 / 53 / 58 / 56% · 5.7 / 2.3 / 2.4 / 2.0** | **51 / 56 / 57 / 54% · 7.7 / 3.4 / 3.1 / 2.9** |
| Row two steps wider (`ROWSHIFT=0`), old HP | 38 / 48 / 52 / 44% · 6.8 / 2.9 / 2.7 / 2.5 | 39 / 49 / 50 / 41% · 8.7 / 4.2 / 3.4 / 3.2 |

Quick solo at 13, 14 and 15 HP wins 49, 50 and 51%: HP barely moves solo, so it stays at 13. Full 4 players at 19 HP won 49%, at 20 HP 54%.

#### Measured and not taken: fewer items after a won fight

Won fights supply about 80% of a crew's items (Quick 8–9 a shift, Full about 10; situations and story cards 1.1–1.9). Solo already draws 1, so only crews change.

| Crew win rate | Quick 2 / 3 / 4p | Full 2 / 3 / 4p |
| --- | --- | --- |
| Draw 2 (as shipped) | 54 / 60 / 54% | 58 / 60 / 52% |
| Draw 1 (`DRAWS=1,1`) | 26 / 29 / 25% | 33 / 27 / 22% |
| Draw 1, crews +3 to +7 HP | 36 / 35 / 30% | 39 / 28 / 25% |
| Draw 1, or 2 when the fight began against 2+ alarms (`DRAWMULTI=crew`) | 29 / 31 / 27% | 36 / 29 / 24% |

Agents decide wins, so fewer draws means fewer agents, and HP can't buy that back. The owner's variant (draw 2 only when an alarm came back off the row into the fight) barely differs from draw 1: crews win only 0.3–0.6 such fights a shift. With solo drawing 2 in those fights too (`DRAWMULTI=all`), solo moves from 53% to 56% Quick and 59% Full.


### The second five-component review: 3-player HP, the round in Adventure view (2026-11-23)

A second pass of the five-component filter (Response, Clarity, Satisfaction, Fit, Motivation) over the rules of 2026-11-22, the page and the print deck. It was the first to measure 3-player crews: the sim's report skipped them, and their HP was a guess between the 2- and 4-player numbers. The owner approved three of its options; a fourth (playtest questions) is not yet decided.

#### What changed

- **3 players start with 1 HP less:** Quick 12 (was 13), Full 15 (was 16). Sim `HPN`, engine `hpBy`, the rules sheet, this README and the root README.
- **Adventure view shows the round's steps.** The table view's Row → Roll → Match → Hits back strip sits at the top of the command panel, labels only, with the current step lit. Presentation only.
- **The sim reports 3 players** (`teams()` gives threes, the report prints a 3p row). The `PUSH` knob row is gone from the knob table: the shipped reroll (once a round, 1 HP) never reads it, and `PUSH=0` gave byte-identical output. The code stays for `REROLL=all`.
- **Where it stands** rewritten against one run: 1–4 players, scares and decisions rerun, the Open list made to agree with the Targets table.

#### Numbers (`SYS=n6`, 600 games per crew size, 2026-11-23)

| 3 players | Quick win | Full win | Quick scares | Full scares | Beat the boss once there (Quick / Full) |
| --- | --- | --- | --- | --- | --- |
| Quick 13, Full 16 (2026-11-22) | 62% | 64% | 29% | 22% | 75 / 77% |
| **Quick 12, Full 15 (kept)** | **60%** | **60%** | **36%** | **26%** | **73 / 74%** |

1, 2 and 4 players don't change. Also measured and not taken: every boss at 6 or 7 Damage (Full 4p scares 19% → 20% / 23%, wins 52% → 49% / 47%).

| Variant, win rate | Quick 1 / 2 / 3 / 4p | Full 1 / 2 / 3 / 4p |
| --- | --- | --- |
| As shipped on 2026-11-22 | 53 / 54 / 62 / 54% | 53 / 58 / 64 / 52% |
| Always baseline (`BASEPICK=always`) | 52 / 53 / 66 / 58% | 55 / 63 / 66 / 58% |
| Never baseline (`BASE=0`) | 38 / 48 / 38 / 25% | 36 / 42 / 29 / 14% |
| No agents (`AGENTS=0`) | 36 / 27 / 31 / 28% | 39 / 32 / 28 / 22% |
| The Soarcerer on point (`POINT=soa`) | 53 / 55 / 64 / 56% | 53 / 60 / 67 / 56% |

#### Tests

`node --test game/web/spec.js`: 90 pass (the HP test now wants Quick [11, 10, 12, 13] and Full [15, 13, 15, 17]; the Adventure test checks the four steps with Match lit). `npm test`: 83 pass. Paper build: no overflow. Screenshots: `production/qa/evidence/2026-11-23-steps-adv-*.png`.

Every pass since the first d6 test, newest first. Each records what changed, what the sim measured, and the knobs it added. Numbers in a section are true for the rules of that date only.

### Row alarms come back more often with 3 or 4 players (2026-11-22)

Issue #8. The owner wanted crews to see the persistence row more (a 4-player crew saw about one comeback a shift), and turned down boss-driven row rolls. Rule: **with 3 or 4 players, every row alarm comes back on one more number** (back on 2–5 comes back on 6 or less), and those crews start with more HP to pay for it: Quick 13 (was 10), Full 3 players 16 (was 14), 4 players 17 (was 15). Solo and duo play as before. The cards keep their printed ranges; the dice reference, the rules sheet and the page's row strip carry the +1. Knobs: `ROWADD` now defaults to 1, `HPN` to Quick `1:1,3:3,4:3`, Full `1:2,3:3,4:4`.

600 games per crew size, 2026-11-22, 4 players (1p and 2p unchanged: Quick 53 / 54%, Full 53 / 58%):

| Option | Quick win | Quick comebacks | Full win | Full comebacks |
| --- | --- | --- | --- | --- |
| Before | 53% | 0.9 | 56% | 1.7 |
| One more number, +2 HP | 49% | 1.7 | 52% | 2.5 |
| One more number, Quick +3 HP (shipped; Full +2) | 54% | 1.7 | 52% | 2.5 |
| Two more numbers, +3 HP | 48% | 2.1 | 47% | 2.9 |

Comebacks nearly double in Quick and rise about half in Full. The owner picked Quick 13 HP over 12 to keep 4-player wins inside 50–60%. A death still ends the shift: this changes only how often alarms come back.

Also on 2026-11-22 (no rule change): the pre-roll prompt lists **Use** and **Baseline it** on their own lines, two-word die labels stack inside the die, and a click on empty space puts a picked die down.

`node --test game/web/spec.js` has 89 tests and all pass (new: the row at 3–4 players comes back on one more number; starting HP by crew size updated).

### No accidental 6s, one look for the dice that never double, agents you can see (2026-11-21)

From the 5-component design review (issues #5, #6, #7). Since the magic numbers no analyst doubles on a 6, so a threat die fixed at 6 only falls to a pair of 6s.

- **Pager Storm’s Mute rolls its die.** The next alarm rolls one more threat die when it arrives (it was a 6). The card and the shift tracker show the dashed rolled die. Sim: `PAGERROLL` (default `1`; `0` is the old 6).
- **Baseline dice never show a 6.** They show the main number’s opposite side, capped at 5: MFA Banshee, OAuth Consent Grifter and LSASS Siphon baseline with 5s now. Sim: `BASECAP` (default `5`; `6` is the old rule). Rootkit Implant (5 6 6) and Vibe Coded App keep their printed 6s as the two deliberately hard alarms (the owner’s call).
- **The second-colour die.** The solo crew die and the Hunter’s extra die never double, and now they look it: the second-colour die at the table (2 in the box), one dark die marked “Pairs only” on the page. The legend card says it once (“a second-colour die never does. Two of yours on one number: a double, any colour”), and the Hunter’s card names it. A Triage die is its holder’s own die and still doubles on their numbers (the review had it wrong; the owner kept it).
- **Agents acting.** When an agent does something, its pet in Adventure view pulses with a short callout (“Containment −4”, “Recovery +3 HP”, “Triage +1 die”, “Enrichment 2→5”, “Watchlist holds 1”), and its chip flashes in the table view. The engine lists the acts in `G.acts`; no rule reads them. Reduced motion keeps the callout and drops the pulse.

| `SYS=n6`, 600 games per crew size, 2026-11-21 | Quick 1p / 2p / 4p | Full 1p / 2p / 4p |
| --- | --- | --- |
| Before (`PAGERROLL=0 BASECAP=6`) | 54 / 54 / 51% | 50 / 58 / 54% |
| After | 53 / 54 / 53% | 53 / 58 / 56% |
| Solo spread across analysts, before → after | 10 → 12 pts | 13 → 14 pts |
| Comebacks per shift, after | 3.9 / 1.5 / 0.9 | 5.4 / 2.3 / 1.7 |

Every crew size stays inside 50–60%. The solo spread grew by 1–2 points, inside the sim’s noise at 600 games, but Quick now misses its 10-point target by 2.

**Making the row matter for crews (issue #8): simmed here, then shipped on 2026-11-22 (see the next History section).** A 4-player crew sees about one comeback a shift (0.9 Quick, 1.7 Full). The row already rolls on every flip and every round after the first, and Full Shift’s boss rolls it at 6, 4 and 2 dice left, so the levers left are these (600 games per crew size, 2026-11-21, rules above):

| Option | Quick win 1p / 2p / 4p | Quick comebacks 4p | Full win 1p / 2p / 4p | Full comebacks 4p |
| --- | --- | --- | --- | --- |
| Today | 53 / 54 / 53% | 0.9 | 53 / 58 / 56% | 1.7 |
| 3–4 players: comebacks on one more number (`ROWADD=1`) | 53 / 54 / 46% | 1.4 | 53 / 58 / 49% | 2.2 |
| … on two more (`ROWADD=2`) | 53 / 54 / 41% | 1.7 | 53 / 58 / 44% | 2.6 |
| `ROWADD=1` and +1 HP at 3–4 players | 53 / 54 / 48% | 1.5 | 53 / 58 / 50% | 2.3 |
| Quick gets the boss steps (`BOSSROW=steps`) | 47 / 49 / 46% | 1.1 | (already the rule) | 1.7 |
| The boss rolls every round it loses a die (`BOSSROW=round`) | 45 / 48 / 46% | 1.1 | 52 / 56 / 56% | 1.8 |

Only `ROWADD` reaches crews without touching solo and duo, and it costs a 4-player crew about 14 points a comeback; +1 HP buys back 2. The boss options barely move crews and cost solo 6–9 points. Next, if the owner wants it: `ROWADD=1` with +2 HP at 3–4 players.

`node --test game/web/spec.js` has 88 tests and all pass (new: the mute die rolls across seeds, Baseline dice cap at 5, the second-colour flag on the crew and Hunter dice and never on a Triage die, `G.acts` matches the engine’s tallies, the callout lands on the right pet).

### Binary Defense brand: A Binary Defense Adventure (2026-11-20)

#### What changed

The owner asked for more of the Binary Defense brand, and for the landing page to say **A Binary Defense Adventure**. This is the page’s look only; the cards and the PDF keep their print palette.

- **Landing page:** “A **Binary Defense** Adventure” as a brand caption above the title (uppercase, +10% tracking, “Binary Defense” in Flare). The brand line “Think fast. Fight smart. **Stay human.**” closes the intro, and the browser tab reads “Detect the Dwellers · A Binary Defense Adventure”. There’s no Binary Defense logo: none was available to embed, and the brand forbids re-typesetting it.
- **Palette:** Kevlar `#0E0E0E` ground, Chrome `#EAEAEA` type, Smoke `#C2C2C2` for quiet text, panels in Kevlar shades. **Flare** `#FF5A2A` is now the call-to-action color (Clock in, Roll, End round) and highlights key words. The game’s cyan stays for in-play feedback (the picked die, on point).
- **Squared, never rounded:** the menu switches, the alarm plates, the die pop-out and the chips lost their rounded corners. The dice keep theirs; they’re game pieces.
- **Type:** body copy in **Epilogue** (OFL, `fonts/Epilogue-Variable.woff2`), the brand’s free fallback for PP Neue Machina. The game’s headings and labels keep Chakra Petch.

#### Tests

`node --test game/web/spec.js` has 85 tests and all pass. `npm test` has 83 tests and all pass. Screenshots are in `production/qa/evidence/2026-11-20-brand-*.png`.

### Adventure view (2026-11-20)

#### What changed

Look only; no rule changed. The owner asked for a fight screen that reads like a classic JRPG battle, with the analysts’ sprites on the field and their agents beside them like pets, as a setting called **Adventure view**.

- **How it was chosen:** a throwaway prototype rendered three layouts from the real game (side view, front row, lanes). The owner picked side view. The prototype was retired once the real view was in; its build target and files are gone from `main`.
- **The view:** `ui.js` `vAdventure()`, a switch in the **Menu** (`cd-adventure` in local storage). It’s on for new players (the owner’s call); turning it off is remembered. The Menu (its **Settings** section) also holds Sound and Keyboard shortcuts; it opens from the opening screen and the top bar, Escape closes it. Only fights change; the flip, deal and situation screens are the same.
- **The scene:** two PixelLab backdrops in `art/backdrops/`, a SOC control room for fights and a server aisle for the boss. `web/build.js` inlines them as CSS variables.
- **Nothing falls off:** the field sizes everything from its own height (CSS container units). A crew of three or four stands in two ranks. The alarms share one row, each capped at a share of the field’s height, and the row scrolls rather than clips. Measured at 1280 × 900, 1280 × 720 and 390 × 844 with 1–4 players and a boss: no analyst or alarm is cut off, and the page doesn’t scroll (it’s 1 px over, as it already was).

**Second pass, the same day (owner’s notes):** full-body analysts on the field (`full_HUN`, `full_RES`, `full_ENG`, `full_SOA`, PixelLab, 64 px with idle loops). The retro bottom windows are now a modern HUD: the table view’s crew plates with each analyst’s dice inside, and the action panel. That fixed a gap: the first pass had no item **Use** buttons, so consumables couldn’t be used in Adventure view. The Alarms window was dropped (the field already names them), and the keyword moved onto each alarm’s tag. On short screens the HUD gets more room and the omen line gives way. The action panel’s message scrolls, but its buttons never do. Measured at 1280 × 900, 1280 × 720 and 390 × 844, with 2 or 4 players and a boss: no analyst cut off, no die or button out of view, and the page doesn’t scroll.

**Third pass, the same day (owner’s notes: “messy and cluttered”, “hard to see the characters”):** each alarm is now its sprite plus one translucent plate under its feet, holding the name, the Damage chip, a Back or Down marker, the keyword and the threat dice. That replaces three floating boxes. **Baseline** moved into the action panel (“Baseline LSASS Siphon +3”), so it’s with the other commands and still there whenever the table view offers it. For contrast, the backdrop is dimmed and desaturated, and every crew and alarm sprite gets a light outline, a soft glow and a pool of light at its feet. The crew grew to 128 px at most. They still shrink to fit, and the layout probe again found nothing cut off or out of view.

**Fourth pass (owner: “clunky”, “UI gore”):** a picked die’s own actions (Guard, Heal and its targets, Reroll with the rerolls left, the Engineer’s and Enrichment turns, Focused) pop out in a small menu anchored above the die, with an arrow. The menu opens only when there’s something to press. The panel keeps one short line and the round’s controls: the round-end damage, Undo and End round. `ui.js` `vHand` now builds the die’s controls and the round’s apart (`dieCtl`, `roundCtl`); the table view joins them as before, so its markup didn’t change.

#### Tests

`node --test game/web/spec.js` has 85 tests and all pass, one of them new: Adventure view shows every analyst, every alarm with its threat dice, and each die beside its owner; a die picks up as in the table; and turning it off brings the table back. `npm test` has 83 tests and all pass. Screenshots are in `production/qa/evidence/2026-11-20-adventure-*.png`.

### Starting HP by crew size (2026-11-20)

#### What changed

The owner asked to close the gaps that two magic numbers left with more HP. A single HP per mode couldn’t: Full 2p was already 58%, near the ceiling. So starting HP now goes by crew size. **Quick:** solo 11, everyone else 10. **Full:** solo 15, 2 players 13, 3 players 14, 4 players 15. The page’s start bar shows the crew’s HP, and the rules sheet’s setup line lists it.

#### Numbers

Bot sims, 600 games per crew size, 2026-11-20. Extra HP over the mode’s (`HPN`):

| Setting | Quick 1p / 2p / 4p | Full 1p / 2p / 4p | Solo spread Q / F |
| --- | --- | --- | --- |
| None (10 and 13 for everyone) | 49 / 54 / 51% | 48 / 58 / 45% | 13 / 13 |
| Quick solo +1 (adopted) | **54** / 54 / 51% | | 10 / |
| Quick solo +2 | 55 / 54 / 51% | | 11 / |
| Full solo +1, 3p +1, 4p +2 | | 47 / 58 / 54% | / 15 |
| Full solo +2, 3p +1, 4p +2 (adopted) | | **50** / 58 / **54**% | / 13 |
| Full solo +2, 3p +2, 4p +3 | | 50 / 58 / 55% | / 13 |

Every crew size is inside 50–60% again. Two things HP can’t do: close Full solo’s analyst spread (13 points) or its skill gap (15). Both are in **Open**. 3 players aren’t simmed; their HP sits between 2 and 4.

#### Tests

`node --test game/web/spec.js` has 84 tests and all pass, one of them new: starting HP for every mode and crew size, from the engine and a new game. `npm test` has 83 tests and all pass.

### Two magic numbers each, no 6 (2026-11-20)

#### What changed

The owner’s call. A 6 was a double for every analyst, so it read as nobody’s number. Now each analyst has two **magic numbers**, neighbours, and a die of theirs that lands on one is a double: Hunter 4 and 5, Responder 3 and 4, Engineer 1 and 2, Soarcerer 2 and 3. The solo crew die and an agent’s die never double (they doubled on a 6).

Analyst cards say “Your magic numbers: doubles”, the crew pick shows **Magic numbers**, and the dice legend and the rules sheet say both dice never double. The rules sheet and the legend card cut words to fit (no overflow).

#### Numbers

Bot sims, 600 games per crew size, 2026-11-20, each mode at its HP.

| Win rate, 1p / 2p / 4p | Quick | Full |
| --- | --- | --- |
| Your number plus a 6 (`MAGIC=0`) | 54 / 54 / 50% | 55 / 57 / 47% |
| One magic number each | 32 / 39 / 40% | 38 / 46 / 34% |
| **Two, neighbours (adopted)** | **49 / 54 / 51%** | **48 / 58 / 45%** |
| Two, a shared 5 (`MAGICSET`, not taken) | 50 / 55 / 51% | 52 / 59 / 44% |

One number each halved everyone’s doubles, and every crew size fell 8–22 points. The owner chose two each, and the neighbours over the shared 5, so each analyst feels distinct. Solo and Full 4p sit just under the floor, and the solo spread is 13 points (see **Open**). Nothing else was tuned.

#### Tests

`node --test game/web/spec.js` has 83 tests and all pass. The doubles test now pins the new pairs, agent dice never double, and twelve fixtures that made a double from a 6 (or a single from a 3 or 4) use the new numbers. `npm test` has 83 tests and all pass.

### The crew’s extra threat dice are rolled (2026-11-20)

#### What changed

The owner’s call: a die on the 6 face read wrongly, and the extra dice should be rolled. A crew of 3 rolls one more threat die for each alarm and the boss, a crew of 4 rolls two, and they’re set under the card as they land. They’re rolled again every time the alarm comes into play: the flip, a comeback, the boss’s arrival. Until now they were set to 6.

- **Cards:** the bottom strip shows **3 players +** one die to roll and **4 players +** two: a dashed die with a **?** (`cards.js` `rolled()`), never a face. The rules sheet says to roll them each time the alarm arrives or comes back.
- **Page:** the engine rolls them on entry (`engine.js` `rollExtras`), and the log says what they rolled. The die keeps its **3P** or **4P** badge, and its label says “rolled for a crew of 3”.
- **Sim:** `XROLL=1` (the default) rolls them on entry; `XROLL=0` is the old rule.

#### Numbers

Bot sims, 600 games per crew size, 2026-11-20, each mode at its HP. Solo and 2 players have no extra dice and came out identical under both rules.

| 4 players | Set to 6 (`XROLL=0`) | Rolled (`XROLL=1`) |
| --- | --- | --- |
| Quick: win | 53% | 50% |
| Quick: skill gap | 29 pts | 24 pts |
| Full: win | 50% | 47% |
| Full: skill gap | 29 pts | 25 pts |

A 6 is a double for every analyst, so it was the easiest threat die to take out. A rolled die is harder, and Full Shift 4p fell below the 50% floor. Nothing else was tuned in this pass: the fix is the owner’s call (see **Open**).

#### Tests

`node --test game/web/spec.js` has 83 tests and all pass, one of them new: a crew of 3 or 4 rolls one extra die per player past 2 on entry, and over 60 seeds every face comes up. The card test now expects only the printed faces on the strip, then dice to roll. `npm test` has 83 tests and all pass. Screenshots are in `production/qa/evidence/2026-11-20-pass5-*.png`.

### The crew's extra dice spelled out, a spookier omen (2026-11-20)

#### What changed

Wording and look only; the rule is unchanged (3 players add one threat die set to 6, 4 players add two).

- **Extra dice, spelled out.** "+ ⚅ per player past 2" read as six dice, or as a die per player. The card strip now says **3 players + ⚅** and **4 players + ⚅⚅**, and the rules sheet says "3 players: add one more die, set to 6. 4 players: add two." On the page the die a crew adds is badged **3P** or **4P** (its label says "added for a crew of 3"). Any other extra die, like Pager Storm's, keeps a plain **+**. The boss card sets its crew lines beside its dice, and its art box went from 74 to 68 px to make room; the PDF reports no overflow.
- **The omen:** IM Fell English Italic (OFL, embedded from `fonts/`), with a red-and-cyan ghost on the letters. The alarm-name byline is gone. On a 1280 px screen it's one 38 px line.
- **Easier to read:** the doubles dice on the crew pick went from 18 to 26 px, and the feed card's title sits inside the card back's frame.

### No ink left on the page: pixel scenes and dice, a JRPG crew, a boss row (2026-11-20)

#### What changed

Art and layout only; no rule changed and the sim was not rerun. This follows on from the first sprite pass below.

- **The last ink art is gone from the page.** The 18 situations have animated 64 px sprites (`sit_<id>`, because `coffee` and `intel` are item ids too). The hero, the feed's card back and the three boss win rooms are animated pixel scenes that fill their boxes (`.spr.cover`). The page build drops every ink scene a sprite replaces, so `CD_ART` is empty.
- **Pixel dice.** PixelLab's blank die is traced into `art/die.js` (a 32 × 32 text map) with 4 × 4 pips drawn on its front face, so every number reads exactly and the page's colour rules still apply (amber row dice, grey taken dice, cyan picks). A roll flashes random faces while the die snaps through quarter turns with a hop, then lands with a squash. PixelLab's own tumble animation was tried and dropped: it never turned the die over, and half its frames showed an X instead of a face. The print cards keep their vector pips.
- **JRPG crew.** Each crew plate shows its analyst's sprite facing the alarms. The analyst on point steps forward and glows, a hit shakes them, and a downed analyst slumps grey.
- **The boss row.** With alarms beside it, the boss takes the whole top row with a 128 px sprite, and the comebacks line up underneath.
- **The omen.** On the page an alarm's flavour is now an italic serif line with a red seam and a faint flicker, signed with the alarm's name. The "read it aloud" cue is gone; the print cards keep it for the table.
- **Fixes.** The crew picks are all one height (`.picks` rows are `1fr`). The Overclocked line on agent cards and the perk on analyst cards cleared the cut corner of the frame (at least 16.8 px under the last line; it was 10). The Came back, Back ×2, Down and Baselining stamps sit in their own band instead of over the alarm's name.
- **Bigger dice, same layout.** Threat dice went from 44 to 48 px (58 for a lone alarm), the dice tray from 36 to 46 px, and phones step up too. The boss's sprite sits in a left column beside its name and dice, so its row stays short. On a 1280 × 900 screen a boss fight with three comebacks now fits the fight area exactly (447 of 447 px). Shorter screens scroll the fight area as they did before; the page itself never scrolls (it is 1 px over at every size, as it was before this pass).
- **A quieter card back:** a dark field, a thin cyan frame and a small blinking eye low down, so the feed's title reads clean. The first back (a big eye emblem with circuitry everywhere) and a second try (circuitry still everywhere, eye off-centre) were dropped.
- **Sprites:** `art/sprites.js` now reads each sheet's frame count and size from `art/sprites/meta.json`, written by the stitch. `prompts.json` has all 57 prompts.

#### Tests

`node --test game/web/spec.js` has 82 tests and all pass. The sprite test now also covers the situations and scenes, and a new test checks that the pixel die shows exactly n pips and can be recoloured. Screenshots are in `production/qa/evidence/2026-11-20-pass2-*.png`: the landing page, the flip with the card back, a fight, a mid-roll frame, the rolled dice, the boss row (1280 and 390 px wide) and the PDF situation cards.

### Pixel sprites for every analyst, alarm, boss and item (2026-11-20)

#### What changed

Art only; no rule changed and the sim was not rerun. The 4 analysts, 15 alarms, 3 bosses and 11 items (5 agents, 6 consumables) now wear animated pixel sprites made with PixelLab. The situations, the hero, the win rooms and the card back keep their Ink & Static scenes.

- **Sprites:** a 64 × 64 still for each analyst, alarm and item, and a 128 × 128 still for each boss (`create_image_pixen`). A 4-frame idle loop for each (`animate_image`): breathing, hovering, a blinking eye, steam. One dark palette with black outlines and the cyan accent. That's 66 generations.
- **Files:** `art/sprites/src/<id>_f0..f4.png` hold the raw frames (frame 0 is the still). `node game/art/sprites.js` stitches them into `art/sprites/<id>.png`, one 5-frame sheet each. `art/sprites/prompts.json` keeps each prompt and motion so any sprite can be remade.
- **Playback:** `art/sprites.js` writes one CSS block with a class per sprite. The loop ping-pongs (0 1 2 3 4 3 2 1, 150 ms a frame) so a last frame that drifts from the first never snaps back. Reduced motion and print show frame 0.
- **Where they show:** `cards.js` `SCENE` picks the sprite first and falls back to the ink scene, so the page's cards and the PDF's match (card parity). On the page they're on the crew pick, the crew cards, the alarm tiles, the end-screen roster and the killer on a loss. A lone alarm's tile grew from 64 to 112 px on screens 761 px wide and 700 px tall or more.
- **Size:** the page went from about 1.2 MB to 1.9 MB.

#### Tests

`node --test game/web/spec.js` has 81 tests and all pass: the art test now expects the sprite when one exists, and a new test checks that every analyst, alarm, boss and item has a 5-frame square sheet in the CSS, with no motion in print or under reduced motion. `npm test` has 83 tests and all pass. Screenshots are in `production/qa/evidence/2026-11-20-sprites-*.png`.

### Solo items by analyst, Full Shift baselining by crew size (2026-11-20)

#### What changed

- **Solo setup items by analyst.** Each analyst card prints how many items a solo player starts with: Hunter 3, Engineer 2, Responder 1, Soarcerer 1. One is always an agent, as before. Items close the gap, not abilities (the owner’s call, 2026-11-05). Knob: `SOLOQ`.
- **Full Shift, 3 or 4 players: baselining adds one more die per player past 2**, like the alarm’s own + die. Quick is unchanged. It takes the edge off a crew that baselines every time. Knob: `BASEPLUS` (on in Full by default).
- **The crew comebacks target is 1–3 a shift** (solo stays 3–6). No rule change.
- The analyst card art is 14px shorter, so the solo line fits the Engineer’s card.

#### What was tried (`SYS=n6`, 600 games a row, Quick HP 10 / Full HP 13, 1p / 2p / 4p, 2026-11-20)

Solo by analyst (Hunter / Responder / Engineer / Soarcerer):

| Solo setup items | Quick | Full |
| --- | --- | --- |
| 2 for everyone (before) | 45 / 63 / 50 / 64% (spread 19) | 49 / 69 / 51 / 65% (20) |
| Hunter 3 | 56 / 63 / 50 / 64% (14) | 59 / 69 / 51 / 65% (17) |
| Hunter 3, Engineer 3 | 56 / 63 / 62 / 64% (9) | 59 / 69 / 62 / 65% (9) |
| **Hunter 3, Engineer 2, Responder 1, Soarcerer 1 (adopted)** | **56 / 57 / 50 / 53% (6)** | **59 / 62 / 51 / 55% (10)** |

Full Shift at 4 players (bot / always baselining / the Soarcerer on point and always baselining):

| Rule | Full 4p |
| --- | --- |
| Before | 59 / 65 / 71% |
| No setup item for 3–4 players (`START34=0`) | 47% / – / 62% |
| The Soarcerer adds one die, not two (`SOANEW=basedie`) | 59% / – / 69% |
| **Baselining +1 die per player past 2 (adopted, Full only)** | **50 / 49 / 58%** |

The same rule in Quick drops the bot’s 4p to 40%, so it stays out of Quick.

Comebacks a shift, 2p / 4p (win rate in brackets):

| Rule | Quick | Full |
| --- | --- | --- |
| Before | 1.5 / 0.9 (54 / 53%) | 2.4 / 1.6 (57 / 59%) |
| Crew row one step wider (`ROWCREW=1`) | 2.1 / 1.3 (50 / 47%) | 3.3 / 2.2 (52 / 49%) |
| Crew row two steps wider (`ROWCREW=2`) | 2.9 / 1.6 (48 / 41%) | 4.3 / 2.7 (48 / 43%) |
| `ROWCREW=2`, 3–4 players draw 2 setup items | 2.9 / 1.4 (48 / 50%) | 4.3 / 2.3 (48 / 56%) |
| `ROWCREW=2`, crews draw 3 items after a fight | 2.1 / 1.0 (55 / 70%) | 3.3 / 1.8 (59 / 74%) |
| The Quick boss pulls the row (`BOSSROW=steps`) | 1.7 / 1.1 (49 / 48%) | (Full already does) |
| `ROWSHIFT=3` (one step narrower for everyone) | 0.8 / 0.6 | 1.4 / 1.1 |

None reached 3–6 at 4p without moving win rates out of 50–60%, so the target moved instead.

After the change: Quick 54 / 54 / 53%, Full 55 / 57 / 50%. Every other target holds except Quick 4p comebacks (0.9).

### Escalating at one moment (2026-11-19)

An audit of the alarm keywords that need tracking every round on paper ([#4](https://gitlab.com/nosfera0x2-crypt-group/detectthedwellers/-/work_items/4)). Escalating (Vibe Coded App, Exfil Courier) put a coin on the tracker each round it stayed up: 0.5–1.8 coins a shift. It now reads **+2 Damage when it comes back**: no coin, one moment the table can see, and the alarm still gets worse over the shift. Regen stays (putting a die back is physical, nothing is remembered, 0.3–1.1 times a shift). The tracker's Escalating note is gone. Sim: `RAMP=count` plays the old rule.

#### What was tried (`SYS=n6`, 600 games a row, Quick HP 10 / Full HP 13, 1p / 2p / 4p, 2026-11-19)

| Escalating | Regen | Quick win | Full win |
| --- | --- | --- | --- |
| +1 per round it stays up (old) | one die back per round | 54 / 53 / 52% | 57 / 57 / 58% |
| +1 from round 2 | as now | 54 / 54 / 52% | 57 / 58 / 60% |
| **+2 when it comes back (shipped)** | as now | 54 / 54 / 53% | 58 / 57 / 59% |
| +1 printed, keyword gone | as now | 54 / 53 / 51% | 58 / 57 / 58% |
| as before | a comeback returns with one more die | 56 / 54 / 53% | 57 / 59 / 60% |
| +2 when it comes back | a comeback returns with one more die | 55 / 56 / 54% | 58 / 59 / 61% |

### How much the agents carry (2026-11-19)

Measured on the rules just before Escalating changed (Escalating then moved win rates by 1 point or less).

No rule changes. The owner wants agents to decide wins, not pad them. The last check (2026-11-01, older rules) found they carried little; today's tuck traits make most tucked agents Overclocked.

`AGENTS=0` takes the 7 agents (Triage ×2, Containment ×2, Enrichment, Recovery, Watchlist) out of the item deck. They are removed, not replaced: the deck is the 11 consumables, reshuffled when it runs out. Solo starts with 2 consumables. A baselined alarm with no agent to go under is set aside, as the rules say, so it never comes back. The last row sends it back to the row instead (`TUCKOUT=0`), which takes the tuck's removal away too.

`SYS=n6`, 600 games per crew size (the sim's seeds), Quick HP 10 / Full HP 13, 1p / 2p / 4p, 2026-11-19:

| Item deck | Quick win | Full win | Baselines, Quick / Full |
| --- | --- | --- | --- |
| Normal (18 items) | 54 / 53 / 52% | 57 / 57 / 58% | 3.6 / 3.1 / 3.4 · 3.8 / 3.5 / 3.5 |
| No agents (`AGENTS=0`) | 41 / 22 / 21% | 41 / 28 / 28% | 3.2 / 2.5 / 2.7 · 3.3 / 2.6 / 2.7 |
| No agents, a baselined alarm goes back on the row (`AGENTS=0 TUCKOUT=0`) | 16 / 12 / 7% | 12 / 11 / 7% | 2.9 / 2.4 / 2.6 · 2.9 / 2.4 / 2.5 |

- **Agents decide wins.** Without them crews lose 29–31 points in both modes, solo 13–16. That is far more than the 2026-11-01 check found.
- **Taking alarms off the row is most of the rest.** With no agents, setting a baselined alarm aside is still worth 10–29 points; sent back to the row, crews fall to 7–12%. With agents, that removal is the tuck, so an agent's value is its own line plus the alarm it holds.
- **Not tracked:** a count of rounds where an agent's die or effect changed a result. It needs each round replayed without the agent; not cheap, so it's left out.
- No buff is needed. Whether players see what their agents did is a table question. Knob: `AGENTS=0` (default: agents in the deck).

### A deliberate player: the Soarcerer on point, always baselining (2026-11-19)

Measured on the rules just before Escalating changed (Escalating then moved win rates by 1 point or less).

No rule changes. The targets are measured with a bot that keeps whoever has the most HP on point and baselines only when the crew is healthy. Two things a player might do on purpose, measured under the tuck traits of 2026-11-19 before the first table playtest.

`SYS=n6`, 600 games per crew size (the sim's seeds, so the bot row is the bare run), Quick HP 10 / Full HP 13, 1p / 2p / 4p, 2026-11-19. Baselines are per shift. The last column is the three 2p crews with the Soarcerer, 600 games.

| Play | Quick win | Full win | Baselines, Quick / Full | 2p with the Soarcerer, Quick / Full |
| --- | --- | --- | --- | --- |
| (a) The bot | 54 / 53 / 52% | 57 / 57 / 58% | 3.6 / 3.1 / 3.4 · 3.8 / 3.5 / 3.5 | 51 / 55% |
| (b) Always baseline (`BASEPICK=always`) | 57 / 51 / 55% | 59 / 58 / **64%** | 4.6 / 4.3 / 4.5 · 5.3 / 5.0 / 5.3 | 52 / 57% |
| (c) The Soarcerer on point (`POINT=soa`) | 54 / 53 / 52% | 57 / 58 / **61%** | 3.6 / 3.3 / 3.5 · 3.8 / 3.7 / 3.6 | 54 / 59% |
| (b) and (c) | 57 / 55 / 58% | 59 / **63** / **72%** | 4.6 / 4.5 / 4.8 · 5.3 / 5.3 / 5.5 | 58 / 66% |

Solo is the same in (a) and (c): a solo Soarcerer is always on point.

- **Quick holds.** Every row stays inside 50–60%.
- **Full 4p breaks it.** Always baselining is 64%; with the Soarcerer on point too, 72%. Full 2p goes to 63% with both.
- **The Soarcerer on point does little alone** (0–3 points): their two extra dice only come while the crew baselines, and the bot still baselines only when it's healthy. The 72–76% noted under the 2026-11-05 rules doesn't hold for (c) alone today; (c) with (b) reaches it in Full.
- Nothing changed: the targets stay as they are until a table shows players doing this. Knob: `POINT=soa` (default `bot`).

### Tuck traits with nothing to check each round (2026-11-19)

A design review after research into roguelike card games that ship on paper and on screen (the Slay the Spire board game's chief complaint is bookkeeping). Twelve of the 15 tuck bands gave the agent a conditional “counts as two” (seven traits: Beacon, Escalate, Golden, Rooted, Targeted, Piercing, Twin), and the table had to check each one every round. The owner had already rejected “counts as two” as swingy and hard to track.

#### What changed

- **Twelve bands say Overclock:** its agent’s Overclocked line applies, for good. That line is already printed on every agent card.
- **Golden Ticket Ghost: Locked.** Exfil can’t take its agent (its own Exfil, turned around).
- **Unchanged:** the Scavenger’s Hardened and the LSASS Siphon’s Siphon. Four traits in all, and none is checked each round.
- **Shift tracker:** the Beacon “comeback joined” box is gone; the second Enrichment box reads “Enrichment again” (an Overclocked Enrichment Agent turns twice a round).
- Sim: `TRAITSET=v6` (default); `TRAITSET=v5` plays the old set.

#### What was tried (`SYS=n6`, 600 games a row, Quick HP 10 / Full HP 13, 1p / 2p / 4p, 2026-11-19)

| Set | Quick win | Full win | Baselining vs never, Quick / Full |
| --- | --- | --- | --- |
| v5, the old traits | 54 / 50 / 51% | 58 / 54 / 57% | +12 / +3 / +17 · +18 / +12 / +31 |
| Conditionals become Overclock, Twin stays | 54 / 53 / 53% | 58 / 57 / 58% | +12 / +6 / +19 · +18 / +15 / +32 |
| **Shipped:** Twin becomes Overclock too, Golden Ticket Locked | 54 / 53 / 52% | 57 / 57 / 58% | +12 / +6 / +18 · +17 / +15 / +32 |
| Burn it: slide the tucked alarm onto the row to Overclock its agent for one round | 48–50 / 47–49 / 44–47% | 47–53 / 47–52 / 49–53% | lower |

Burn it lost 4–10 points with every bot timing tried (in a multi-alarm fight, at low HP, against the boss), though it raised comebacks by 0.4–1.4 a shift. **Cost:** twelve bands now say the same thing, so most alarms no longer teach their agent their own trick. A later pass could give a few their own permanent trait, Locked-style.

### A first-round Hunter, a once-a-fight Engineer, agents for multi-alarm fights (2026-11-05)

The owner's notes: the Engineer's turn is once a fight; the Hunter's extra die on point comes in a fight's first round only. Win-rate gaps are for items and agents to close, not analyst buffs: using agents to tackle multi-alarm fights is a theme of the game.

- **The Hunter: "On point, you roll one more die in a fight's first round. It's never a double."** Alone, solo Hunter 58 → 25% (Quick), 59 → 29% (Full): solo is always on point, so the die came every round. Two or three dice in the first round (46–49%) were offered; the owner kept one.
- **The Engineer: "Once a fight, turn one of your dice…"** Alone, solo Engineer 48 → 40%, 53 → 43%. The turn moved to the shift tracker's This fight row.
- **Solo starts with 2 items, one an agent** (deal until an agent comes up, shuffle the rest back, draw 1 more). Every solo analyst gains 4–19 points.
- **The Triage Agent: "In a multi-alarm fight, two more."** +1–4 points.
- **Tried, not kept:** a Correlation Agent (one die per alarm past the first) cost crews 4–5 points (Quick 2p 49 → 44%): crews see few multi-alarm fights, and it takes a slot from a consumable. Two of them: worse. The bot's search falls back to greedy play with many dice (`ENUM`); the Correlation result held with a 15× larger search.

Sims, 600 games per crew size, 2026-11-05: Quick 54 / 50 / 51%, Full 58 / 54 / 57%. Solo spread 17 and 19 (the Hunter lowest). Pairs 42–58% and 46–60%. Scares Quick 66–76%, Full 28–39%. Baselining beats never by 3–17 points in Quick and 12–31 in Full. Knobs: `HUNR1=1`, `ENGFLIP=fight`, `SOLOAG=1`, `QSOLO=2`, `TRIMULTI=1` (defaults), `CORR` (off).

### On point: the Engineer guards a crewmate, the Soarcerer baselines with two more dice (2026-11-05)

The owner's notes: put on-point abilities on the analysts; for the Soarcerer, roll one more die for baselining when an alarm can be baselined, in place of the item draw. For the Engineer, nothing that removes alarm dice.

- **The Soarcerer: "On point, while you baseline an alarm, roll two more dice."** Every round of that fight. Tried (600 games, solo Soarcerer Quick / Full): the draw on point 55 / 59%, one more die 47 / 52% (weakest analyst), one more die and the draw 68 / 70%, two more dice 55 / 53%. Crews moved 0–2 points.
- **The Engineer: "On point, a double of yours can guard another analyst instead."** The page asks **Guard who?** Tried: guarding the whole crew lifted Engineer + Soarcerer to 66 / 69% (pairs spread 19), so it covers one analyst. A turned die keeping its double (solo 52 / 55%) and turning up to two dice (51 / 56%) both helped the solo Engineer; the owner wanted something other than the turn. Also offered: a flipped alarm sets one fewer die (no: don't take dice off alarms), draw-then-discard on a flip, 1s and 6s count as each other, no damage in the first round.
- **The Responder** stays as is: a fight won on point healing the lowest 1 or 2 put the solo Responder at 66% in Full, already the highest.

Sims, 600 games per crew size, 2026-11-05: Quick 54 / 52 / 54%, Full 56 / 59 / 56%. Solo spread 10 in both (Quick Engineer 48%; Full Engineer and Soarcerer 53%). Pairs 46–60% and 49–63%. Scares Quick 69–75%, Full 31–50% (2p 38%). Baselining beats never by 3–21 points in Quick and 20–29 in Full. Knobs: `ENGPT=other`, `SOANEW=basedie2` (defaults), `RESPT` (off).

### Every alarm baselines, the Soarcerer draws on point (2026-11-04)

The owner's notes: "Your agents count as two" is swingy and hard to track at a table; make the Soarcerer about baselining. Then: more alarms should have a tuck band, so a shift has more than 1.6 baselines.

- **The Soarcerer: "On point, when you baseline an alarm, draw an item."** One moment the whole table sees, nothing to track. Tried (600 games, Quick / Full solo Soarcerer, before the other changes): no ability 51 / 46%, agents count as two 60 / 57%, the draw on point 56 / 53%, a draw on any crew baseline 56 / 53% but 64% at 4 players, an alarm being baselined deals 1 less 53 / 51% (4 players 62–65%). Making baselining easier did almost nothing (any die takes a Baseline die, the opposite side takes one, a 1-die cost, two tucks per agent, heal 2 on a baseline: 0–4 points over no ability): the cost wasn't what held baselining back, how often it came up was.
- **All 15 alarms carry a tuck band.** The seven new ones reuse a trait or bring their keyword's: Mailer Daemon and PsExec Swarm **Beacon**, Vibe Coded App **Escalate**, MFA Banshee **Rooted**, Macro Gremlin **Targeted** (new: its agent counts as two while its holder is on point), Password Sprayer and Kerberoast Enforcer **Piercing** (new: its agent counts as two in a multi-alarm fight). Ten traits in all. Baselines per shift went from 1.6 to about 3.
- **HP 10 in Quick (was 11), 13 in Full (was 14); a crew of 3–4 draws 3 setup items (was 4); solo starts with 1 (was 2).** All 15 bands alone made the game 6–10 points easier, most at 4 players (68–70%).
- **The bot** baselines a 1-Damage alarm unless someone is at 3 HP or less (`BASECHEAP`), as a player would.

Sims, 600 games per crew size, 2026-11-04: Quick 55 / 52 / 54%, Full 58 / 59 / 56%. Solo spread 10 in both. Pairs 47–60% and 50–62%. Scares Quick 70–76%, Full 31–50%. Baselining beats never by 5–20 points in Quick and 21–29 in Full. Comebacks fell to 1.0–5.1 a shift (see Open). Knobs: `MORE`, `BASECHEAP`, `SOANEW=drawpoint`, `QSOLO=1`, `START34=1` (defaults).

### A new Soarcerer, 4 setup items, Full Shift at 14 HP (2026-11-04)

The three misses the last pass left.

- **The Soarcerer: "Your agents count as two."** With 2 Baseline dice, any one die finished a band, so "any die is a double for baselining" barely mattered (51% solo). Tried, 400 games: no ability 48–49%, drawing an item when the crew tucks 54–56% solo but 63–69% at 4 players, a tuck under their agent also overclocking it 51–52%, agents counting as two 56–62%. It's one line, needs no coin, and puts the agents in charge of the win.
- **A crew of 3 or 4 draws 4 items at setup** (was 3). Quick 4-player crews were at 47%.
- **Full Shift HP 14** (was 15): the two changes above lifted Full to about 60% at every size, room for a tighter shift.

Also checked: the page already shows each round's incoming hit before dice are committed, so 4-player spike deaths aren't hidden information. They are pile-ups (3–6 alarms in play in 74–86% of them).

Sims, 600 games per crew size, 2026-11-04: Quick 62 / 59 / 56%, Full 56 / 56 / 55%. Solo spread 9 (Quick) and 5 (Full), pairs 57–62% and 56–59%. Scares (5 HP or less) Quick 51–63%, Full 29–36%. Baselining beats never by 4–18 points in Quick and 15–30 in Full. Knobs: `SOANEW=twinown` (default), `START34=2` (default).

### Scares measured right, cheaper baselining, a tighter Full Shift (2026-11-04)

The fix for what the morning's pass left open: rare scares, weak baselining in Quick, long Full Shifts.

- **The scare target measured the wrong thing.** A probe (400 games per crew size) found the killing hit is 5–7 Damage (median), so an analyst at 3 HP almost never lives to see the next round. Quick wins already dipped to 6 HP or less 61–69% of the time; Full wins bottomed out at a median of 9–10 HP. A scare is now **someone at 5 HP or less** (one boss hit from 0), target 40% of wins (a starting value: move it when a table disagrees). At 4 players, 43–46% of deaths came from 5+ HP in one round: a clarity problem first (show the round's total hit before dice are committed), left for its own pass.
- **Baselining takes 2 dice** (was 3) in both modes; the bands print 2. Quick Shift has about 4.5 fights, too few to earn back 3.
- **Full Shift deals 9** (was 11) at **15 HP** (was 17), and the story cards come after the **1st, 3rd and 5th** fight won (a 9-card feed averages 5.6 alarms, so a 6th win often never came). **Quick Shift HP 11** (was 12).

Rejected on the way (400 games, 2026-11-04): HP 10 in Quick (44–50%), more healing (`HEALX=1.5`: no change in scares), threat +2 or boss Damage 6 (little change), a 4th solo die (solo Full 74%).

Sims, 600 games per crew size, 2026-11-04: Quick 60 / 56 / 47%, Full 59 / 60 / 50%. Scares (5 HP or less) Quick 54–62%, Full 24–31%. Solo Full Shift 18.9 rounds (was 23.7), comebacks 8.5 (was 12.4). Baselining beats never by 6–12 points in Quick (was 2–14) and 19–25 in Full. New misses: the Soarcerer at 51% solo (spread 13–14), Quick 4-player crews at 47%, Full scares under 40%.

### Traits for the agent only, story cards at the clock (2026-11-04)

Two changes for the table, and a first look at new cards.

- **Story cards are their own deck.** Full Shift used to need the 9 story cards found and set aside, then 3 shuffled back into 11. Now the situation deck is 15 alarms and 9 situations, and the story deck never mixes in. Full Shift deals 11; after the 2nd, 4th and 6th fight won, the top story card goes on the feed and is the next flip. The shift tracker's fights-won row carries the marks (2, 4, 6: story; 3: alarms +1). Quick Shift is unchanged, seed for seed.
- **Every trait changes the agent, never its holder or the row.** Four were holder or row perks and are replaced: Golden Ticket Ghost **Golden** (counts as two against the boss), Rootkit Implant **Rooted** (counts as two while its holder is at half HP or less), LSASS Siphon **Siphon** (takes no item slot), DNS Beacon Drone **Beacon** (counts as two in any fight a comeback joins; a tracker box remembers). Signature, Feedback, the old Siphon heal and Callback are gone.

Sims, 600 games per crew size, 2026-11-04 (`TRAITSET=v5`, `STORYAT=2,4,6`, the defaults): Quick 56 / 59 / 46%, Full 48 / 57 / 46% at 1 / 2 / 4 players (were 59 / 59 / 47 and 51 / 54 / 49). The story clock alone, at 400 games, moved Full by 2–3 points, within noise. The loss is the healing Feedback and Siphon gave. Baselining still pays: always beats never by 7–24 points in Quick and 20–35 in Full.

**Proposed cards, simmed, not in the deck** (`NEWCARDS`, 400 games per crew size, 2026-11-04). Each card added alone; a new item is one copy in a 17-card deck, so a card that does nothing costs a few points by dilution (the dud check: an unknown item cost Quick 0–10 points). Baseline: Quick 54 / 58 / 47%, Full 47 / 54 / 45%.

| Card | Kind | Quick 1 / 2 / 4p | Full 1 / 2 / 4p | Notes |
| --- | --- | --- | --- | --- |
| Takedown Request: a row alarm leaves the game | Consumable | 56 / 56 / 44 | 47 / 60 / 47 | Used 0.3–0.8 a shift. The best item tried. |
| Watchlist Agent: row alarms come back one step less often | Agent | 56 / 56 / 44 | 45 / 55 / 50 | Fewest comebacks (Full 2p 8.3, from 9.7). Answers the busy row. |
| Firewall Rule: everyone blocks this round | Consumable | 54 / 56 / 44 | 44 / 55 / 46 | Neutral. |
| Kill Switch: beat an alarm with 2 or fewer dice left | Consumable | 53 / 55 / 37 | 44 / 51 / 44 | Costs a slot more than it gives. |
| Honeypot Agent: comebacks return with one fewer die | Agent | 52 / 53 / 41 | 40 / 51 / 48 | Backfires: beaten faster, comebacks go back on the row sooner (Full solo 15.0, from 13.9). |
| Correlation Agent: pairs across players | Agent | 52 / 49 / 37 | 38 / 47 / 35 | A pair is worth two dice already; only the guard is new. Cut. |
| Ransomware Locker (Detonate: still up after round 2, 5 to everyone and to the row; tuck Locked) | Alarm | 54 / 59 / 43 | 41 / 54 / 43 | Detonates 0.1–0.4 a shift. Harder, but scares barely move. |
| Zero-Day Phantom (Unknown: roll its dice on arrival; tuck Day one) | Alarm | 59 / 59 / 44 | 46 / 56 / 45 | Neutral. |
| Deepfake CFO (Mimic: hits as hard as the biggest other alarm; tuck Mimic) | Alarm | 56 / 58 / 44 | 45 / 54 / 47 | Neutral. |
| Credential Stuffer (Swarm: 1 per threat die left) | Alarm | 54 / 53 / 35 | 39 / 47 / 32 | Too hard at 4 players: 7 dice there hit for 7. Needs a cap. |

None of them lifts the scare rate, the target they were aimed at.

**Two of them joined the deck** (one copy each, 18 items, 63 cards): the Watchlist Agent and Takedown Request. The art is production's Recon and Hunt scenes. On the page, Takedown lists the row alarms to pick from, and the row shows its odds after the Watchlist. Sims, 600 games per crew size, 2026-11-04: Quick 56 / 55 / 51%, Full 50 / 57 / 53% (were 56 / 59 / 46 and 48 / 57 / 46 without them). The 4-player crews gain most; comebacks fall about a fifth (Full 2p 7.4, from 9.6). Knob: `DECK18=0` takes them out. Knobs: `TRAITSET` (`v5`; `v4` the old set), `STORYAT` (`2,4,6`; `0` the old deal), `NEWCARDS`.

### Traits that change the agent, Exfil, a wider row (2026-11-03)

The owner's notes: Evasive (only a double can hit it) was hard to read, and any double taking a die felt wrong; tucking two alarms under an agent to upgrade it was too much, and most traits were once-a-round effects that felt like consumables; the row's odds looked too low to threaten anyone.

#### What changed

| Change | Detail |
| --- | --- |
| **Exfil** replaces Evasive | The Scavenger and the Golden Ticket Ghost: "Still up at round end: the crew discards an item" (the crew's choice; the page asks). The data still says hardened; `cards.js` KW_OVER maps it. |
| **One tuck per agent; traits change it for good** | Overclock (Grifter: its Overclocked line, the old two-tuck upgrade), Twin (Wraith), Signature (Golden Ticket Ghost: its holder's 5s are doubles too), Escalate (Courier: from round 2 it counts as two), Feedback (Rootkit: each round it works, its holder heals 1), Siphon (LSASS), Callback (Beacon), Hardened (Scavenger: keeps working against the Rogue AI). Spotlight, Slip, Golden ticket, Momentum and Persist are gone. |
| **The row: one step wider, no arrival hits** | Back on 2–3 to 2–6 (8–42% a roll, was 3–28%). Comebacks return with their printed dice and join the fight; nobody is hit on arrival. Every alarm card's range is reprinted. |
| **Responder: guard or heal 3** | Without guards, the Responder fell to 28–36% solo under the wider row (heal 7 still 35–38%). "A double of yours can heal anyone 3 instead of guarding" puts it at 60% / 52%. |

#### What was tried (`SYS=n6`, 400 games a row, 1p / 2p / 4p)

| Variant | Quick (HP 12) | Full (HP 17) |
| --- | --- | --- |
| Before (old traits, two tucks, Evasive) | 50 / 44 / 44% | 48 / 44 / 48% |
| New traits, one tuck, Exfil | 45 / 51 / 53% | 40 / 48 / 51% |
| + row one step wider (arrival hits kept) | 32 / 37 / 37% | 23 / 34 / 32% |
| + row two steps wider, HP 14 / 20 | 24 / 30 / 26% | 14 / 26 / 27% |
| + row one step wider, only the top comeback hits | 38 / 44 / 40% | 28 / 39 / 34% |
| **+ row one step wider, no arrival hits (kept)** | **52 / 57 / 51%** (comebacks 7.2 / 4.8 / 3.1) | **45 / 51 / 48%** (12.1 / 8.9 / 5.5) |
| **+ Responder guard or heal 3 (kept, 600 games)** | **59 / 59 / 47%** | **51 / 54 / 49%** |

### One reroll rule, shared item slots, a clearer page (2026-11-03)

The owner's asks: simplify the dice (what prompts a reroll?), make consumables take item slots (no hand), and make the page clearer. Also asked: what happens to a baselined alarm with no agent to tuck under? It waits beside the shift, face up and off the row, with its trait doing nothing, and slides under the next agent anyone takes; with every agent held already full (two tucked), it goes back on the row with no trait. Unchanged.

#### What changed

| Change | Detail |
| --- | --- |
| One reroll rule | "Once a round, take 1 to reroll one of your own dice" (never at 1 HP) replaces the free reroll and the push. The tracker's reroll boxes are now one per player. |
| Items share the slots | Agents and consumables both take a slot: 4 a player (solo 6). Dealing to a full player discards any item of theirs, or keeps the new one out. |
| Threat back to +1 once 3 fights are won | +1 per 2 fights (up to +2) needed so much HP that the scares went. |
| HP | Quick 12, Full 17; solo starts with 2 items in both modes. |
| Hunter | "On point, you roll one more die. It's never a double." In solo you're always on point, and with rerolls costing HP the extra die was worth the most there (solo 59%). |
| The page | A step strip (Row, Roll, Match, Hits back) lights the current step; a "What now" panel says what to do in a line, with the rules folded under a Rules button (and a "What now" line above a multi-alarm fight); each row alarm shows its chance to come back on a roll ("Back on 2–3 · 8% a roll"); each player's items sit in the dock beside the dice, consumables with Use. |

#### What was tried (`SYS=n6`, 400 games a row, 1p / 2p / 4p)

| Variant | Quick (HP 12) | Full (HP 17) |
| --- | --- | --- |
| Before | 51 / 60 / 54% | 57 / 56 / 52% |
| Reroll: 1 HP, once a fight (the owner's first idea) | 42 / 47 / 41%, real decision in 76–95% of rounds | 47 / 48 / 43% |
| Reroll: 1 HP, once a round (kept) | 43 / 47 / 42%, 93–97% | 45 / 48 / 40% |
| Free reroll each round, no push | 54 / 62 / 51%, 33–49% | 60 / 59 / 51% |
| Consumables in slots, 2 each (solo 4) | 44 / 31 / 52% | 41 / 25 / 43% |
| Consumables in slots, 3 each (solo 5) | 48 / 46 / 55% | 45 / 34 / 52% |
| Consumables in slots, 4 each (solo 6) (kept) | 50 / 58 / 55% | 56 / 53 / 52% |
| Both kept, then HP 13–14 / 18–19 | 46–53%, scares 16–27% | 42–48%, scares 5–20% |
| Both kept, threat back to +1 once 3 are won | 49 / 50 / 49% at HP 12 | 51 / 50 / 49% at HP 16 |

The Hunter's plain extra die and solo's second item then evened the solo analysts (Quick 41–59% to 52–58%), and Full went to HP 17.

### Guards for yourself, more HP (2026-11-03)

The owner's notes: a guard should cover only the player who rolled it; the Soarcerer's ability should make any die a double for baselining; HP up from 9 to 12.

#### What changed

| Change | Detail |
| --- | --- |
| A double guards only its owner | It covered anyone since 2026-10-31. The page's "Guard who?" picker is gone. |
| Soarcerer | "Any die you roll is a double for baselining: it takes two Baseline dice." Two takes, both on Baseline dice, whatever the die shows. |
| Quick Shift HP 12 (was 9) | At 12 with the old threat, solo won 62–74% and 2p 66%. |
| Threat: +1 after 2 fights won, +2 after 4 (was +1 after 3) | The tracker's threat row is now 1, 2 (+1), 3, 4 (+2). |
| Full Shift HP 17 (was 12) | Full plays about 6 fights, so the stronger threat reaches +2 early: at HP 12 solo fell to 34–39%. |
| Solo starts with 1 item in Quick (was 2) | Full stays at 2. |

#### What was tried (`SYS=n6`, 400 games a row; solo range, 2p, 4p)

| Variant | Quick | Full |
| --- | --- | --- |
| Guards self only, HP 12, old threat | 62–74, 66%, 60% | |
| + threat every 2 fights (up to +1) | 60–72, 65%, 59% | |
| + boss hits for 7 | 52–73, 60%, 53% | |
| + 10 cards instead of 8 | 59–69, 66%, 62% | |
| + threat every 2 fights up to +2 | 55–65, 60%, 54% | |
| **+ solo starts with 1 item (kept for Quick)** | **49–57, 60%, 54%** | 34–39, 45%, 39% at HP 12 |
| Full at HP 15 / 16 / 17, solo 1 item | | 39–49 / 41–51 / 42–51; 2p 52 / 53 / 56% |
| **Full at HP 17, solo 2 items (kept, 600 games)** | | **47–58, 57%, 51%** |

The Soarcerer's double for baselining moved the sim by a point over taking one Baseline die (the bot rarely has a second Baseline die to take).

### The analysts, second pass (2026-11-03)

The owner's notes on the first pass: still no to the Hunter's wild 1s (on comebacks and the boss was still a wild 1); the Responder should swap guarding for healing; the Engineer stays; the Soarcerer's rule is right but its text was unclear.

#### What changed

| Analyst | First pass | Now |
| --- | --- | --- |
| Hunter | Your 1s match any number on a comeback or the boss. | On point, you roll one more die. |
| Responder | The alarm with the highest Damage deals 1 less. | Your doubles can’t guard. Instead, a double heals anyone 5. |
| Soarcerer | Your dice take Baseline dice, whatever number they show. | Any die you roll can take a Baseline die. (Same rule.) |

Full Shift HP 12 (was 13). A crew of 3 or 4 draws 3 items at setup, not 2: without the Responder's guard, 4-player crews fell 9–15 points behind 2-player crews, and the + die on the alarm cards is printed, so the fix went on the rules sheet.

#### What was tried (`SYS=n6`, 400 games a row; solo Quick / Full)

| Variant | Hunter | Responder | Notes |
| --- | --- | --- | --- |
| Hunter: comebacks return with one fewer die | 41 / 46 | | Quick Shift has 2–3 comebacks a shift: too few to carry an ability |
| Hunter: comebacks deal you no damage | 75 / 87 | | comebacks are where solo damage comes from |
| Hunter: two fewer dice on comebacks | 41 / 47 | | |
| Hunter: a double of yours counts as three | 45 / 45 | | |
| **Hunter: on point, one more die (kept)** | **56 / 58** | | |
| Responder: doubles heal 2 or 3 instead of guarding | | 30–41 / 32–40 | a guard blocks a whole round |
| Responder: doubles heal 4 instead of guarding | | 44 / 48 | |
| Responder: doubles may heal 2 or 3 instead of guarding (guard kept) | | 61–67 / 65–68 | the strongest analyst by far |
| **Responder: doubles heal 5 instead of guarding, 3–4p draw 3 at setup (kept, 600 games)** | **56 / 54** | **47 / 48** | 2p 57 / 58%, 4p 51 / 53% |

### Four analysts, one line each (2026-11-03)

The owner's call after the squeeze: drop the Hunter's once-a-fight comeback removal, simplify the Responder, keep the Engineer, rework the Soarcerer (too complicated), cut Forensics and the Shift Lead. Each ability is now one passive line; only the Engineer's turn needs a coin. 61 cards (two analyst cards fewer).

#### What changed

| Analyst | Before | Now |
| --- | --- | --- |
| Hunter | 1s wild on a comeback; once a fight a beaten comeback leaves the game | Your 1s match any number on a comeback or the boss. |
| Responder | Once a fight, stand an alarm down; arrivals deal crewmates 1 less | The alarm with the highest Damage deals 1 less. |
| Soarcerer | Baselining costs 2; each tuck draws an item; once a fight, move a tucked alarm | Your dice take Baseline dice, whatever number they show. |
| Forensics, Shift Lead | Peek and bury the feed; hand a die | Cut. |

Quick Shift HP 9 (was 8), Full Shift HP 13 (was 10), solo starts with 2 items in both (was 3 and 4): the cut abilities had carried crews.

#### What was tried (`SYS=n6`, four analysts, 400 games a row; solo Hunter / Responder / Engineer / Soarcerer, then 2p and 4p)

| Variant | Quick | Full |
| --- | --- | --- |
| Each old ability cut to one half (stand only or arrivals only; 2-die cost only or tuck draw only) | solo 46–60 (Soarcerer 47 or 60); 4p 41–51% | solo 45–60; 4p 36–45% |
| Hunter 1s wild on any alarm, Responder arrivals −1 for everyone | Hunter 57, Responder 52 | Hunter 58, Responder 60 |
| Responder: every hit deals it 1 less | Responder 49; 4p 41–42% | Responder 51; 4p 35–37% |
| Soarcerer: one tuck upgrades its agent | Soarcerer 53 | Soarcerer 52 |
| Soarcerer: its 2s and 5s match each other | Soarcerer 58 | Soarcerer 57 |
| Hunter 1s on comebacks only | Hunter 41 | Hunter 47 |
| Soarcerer: baselining costs 2 | Soarcerer 44 | Soarcerer 44 |
| **Hunter: comebacks and the boss; Responder: top hitter −1; Soarcerer: wild on Baseline dice (kept)** | **48 / 49 / 48 / 53; 54%, 50%** | **52 / 46 / 49 / 52; 57%, 53%** |

The owner turned down "1s match any number" as too strong with the Hunter's 4 and 6 doubles, and "one tuck upgrades" in favour of making baselining itself easier. HP: Quick 9 with solo on 2 items gave 56 / 49 / 50 / 50, 2p 56%, 4p 55%; Full 12 left 4p at 45%, Full 13 brought it to 49–51%. Making the + die per player past 3 fixed Full 4p (56%) but pushed Quick 4p to 66%, and it is printed on every alarm, so it stays.

### The squeeze: push, threat, a softer boss (2026-11-03)

From a fun review (`/game-design` "how fun is this game?"). Measured first (600 games a row, 1p / 2p / 4p): every boss hit for 9 against 9–10 HP, so one unguarded boss round ended the shift, and **45–65% of all losses came at the boss**. Only 37–50% of rounds had a real dice choice; in the rest the matches were obvious. The first read, that wins were rarely close (3–7% ended with someone at 2 HP or less), was wrong: healing between fights hides the dips, and 36–42% of wins had someone at 3 HP or less along the way. The owner picked two fixes: build danger slowly instead of at the boss, and give the obvious rounds a choice.

#### What changed

| Change | Why |
| --- | --- |
| Every boss hits for **5** (was 9). | One bad boss round no longer ends the shift. |
| **Threat:** a coin on the shift tracker after each fight won; once 3 are won, alarms (not the boss) deal +1 for the rest of the shift. | Danger climbs through the shift. |
| **Push:** once a round, after your free reroll, take 1 damage to reroll one more of your own dice. Never at 1 HP. | A real decision in most rounds, paid in HP, which also feeds the climb. |
| Quick Shift HP **8** (was 9). Solo starts with **3** items in Quick (was 1), **4** in Full (was 2). | Retune: the threat hits solo hardest. |

#### What was tried (`SYS=n6`, 400 games a row unless noted; losses at the boss in brackets)

| Quick Shift | 1p / 2p / 4p |
| --- | --- |
| Before (HP 9) | 53 / 56 / 56% (45 / 58 / 65%) |
| Boss 5 | 57 / 64 / 64% (40 / 49 / 56%) |
| Boss 5, alarms +1 every 2 fights | 40 / 51 / 51% (35 / 38 / 45%) |
| Halving the after-fight heals on top | 39 / 50 / 51%: no change, so heals weren't the cause |
| Push, the bot pushing any dead die above 4 HP | 27 / 49 / 51%: far too costly; the bot now pushes only when the reroll's average gain beats the HP |
| Boss 5, +1 from the fourth fight, push, HP 8, solo 3 items (**kept**, 600 games) | **53 / 56 / 59%** (42 / 38 / 47%) |

Full Shift kept HP 10 with solo starting on 4 items: 52 / 55 / 60% (59 / 49 / 51%). Push alone: Quick 54 / 52 / 57% without it against 53 / 56 / 59% with it; Full 58 / 56 / 58% without it, 52 / 55 / 60% with it (see Open). A real decision in 82–89% of rounds, up from 37–53%; the bot pushes 1.7–3.7 times a shift.

Knobs: `BOSSDMG`, `ESC`, `ESCMAX`, `PUSH`, `PUSHMIN`, `PUSHGAIN`, `HEALX`, `QSOLO` defaults.

### Review 2: eight traits, six analysts, real choices (2026-11-02)

From a second full review. Measured first (600 games a row, 1p / 2p / 4p): only one trait mattered, and the one that changed the agent did nothing. Each trait alone, against never baselining, in Full: Scramble +11 / +11 / +12, Ghost +7 / +3 / +4, Repair +2 / +3 / −1, **Twin −1 / +3 / +5**. The Soarcerer's extra slot was worth 0 / −2 / 0. Ten of 18 situations had no decision. Only 2–12% of wins were close (someone at 2 HP or less).

| Change | Rule now |
| --- | --- |
| **Eight traits** (A) | Each tuck band teaches the agent the alarm's own trick, turned around: Spotlight (Grifter), Slip (Scavenger), Golden ticket (Golden Ticket Ghost), Momentum (Courier), Persist (Rootkit), Siphon (LSASS Siphon), Callback (DNS Beacon Drone), Twin (Wraith). Ghost, Scramble and Repair are gone. |
| **Richer baselining** (B) | A comeback can be baselined (one more die). An agent holds two tucked alarms at most, and with two it's **upgraded** (printed on each agent card). The Soarcerer: baselining costs 2, each tuck draws an item, and once a fight it moves a tucked alarm. |
| **Analysts** (C) | The Hunter's 1s are wild on comebacks, and once a fight a beaten comeback leaves the game. The Responder's crewmates take 1 less from arrivals. **Forensics** (new): before each flip, look at the top card; an alarm sets one fewer die, anything else may go to the bottom. **Shift Lead** (new): once a round, hand a die to a crewmate (their doubles); solo, one more reroll a round. |
| **Situation choices** (D) | Impossible Travel (chase it or let it go), Coffee Run (everyone 2 or the lowest 5), Pentest Day (run it or discard an item), Budget Approved (2 items, or 1 and everyone heals 2), Vendor Breach Notice (rotate everything or cut them off). |
| **Crew size** | The + die is per player past **2** (was 3): with six analysts, a crew of four stacks four crew-wide abilities. |

#### What was tried

Each new trait alone against never baselining, Full Shift (before the analyst tuning): Callback +8 / +5 / +7, Persist +6 / +2 / +2, Siphon +6 / −1 / +1, Twin +4 / +3 / +3, Spotlight +3 / −1 / −2, Momentum +2 / +1 / −1, Slip +1 / −2 / −2, Golden ticket −1 / −3 / −3. Spotlight, Slip and Golden ticket are player choices the bot makes simply. The upgrade at two traits is worth +2 / +3 / 0; baselining comebacks +1 / +1 / 0. The five new choices land within 3 points in both modes.

Analyst tuning (solo win by analyst, Full, HP 10):

| Variant | Hunter | Responder | Engineer | Soarcerer | Forensics | Shift Lead | Spread | 4p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| First draft (end every comeback; arrivals −1 for all; bury; solo extra die; 2-die baseline) | 70 | 70 | 54 | 46 | 49 | 63 | 24 | 69% |
| + Soarcerer draws on a tuck, Forensics cuts a die, solo Lead rerolls | 63 | 70 | 54 | 58 | 50 | 54 | 20 | 78% |
| Responder: crewmates only; Hunter: once a fight | 65 | 56 | 54 | 58 | 50 | 54 | 15 | 76% |
| + Hunter 1s wild on comebacks only | 59 | 56 | 54 | 58 | 50 | 54 | 9 | 74% |
| **+ the + die per player past 2 (kept)** | **59** | **56** | **54** | **58** | **50** | **54** | **9** | **63%** |

Quick Shift with the same rules: Hunter 47, Responder 55, Engineer 52, Soarcerer 52, Forensics 49, Shift Lead 55 (spread 8). HP: Full at 9 drops solo to 46%, so 10 stays; Quick stays at 9.

Baselining, always vs never: Quick +26 / +2 / +20 (2p now pays, was −2), Full +32 / +13 / +35.

Knobs: `TRAITSET` (`v3` default, `hybrid` the previous set), `CAP`, `UPGRADE`, `BASEBACK`, `SOAPERK` (`auto`), `SOATUCK`, `HUNEND` (`once`), `HUNANY`, `RESARR` (`crew`), `FORPEEK`, `FORCUT`, `LEADSOLO` (`reroll`), `XFROM` (2), `ANALYSTS`.

### The full pool, two modes, three bosses (2026-11-02)

The owner's ask: the shift was a static six fights; it should be a random assortment from one **situation deck** (alarms, situations, everything else), an **item deck** and a selection of **bosses**, as in production.

| Change | Detail |
| --- | --- |
| The deck | All 15 alarms and 18 situations from `data/cards.json`, with the production art. 9 new alarms got d6 dice from `numbersFor` (a main number each, spread so every face is the main of 2–3 alarms). 12 new situations got d6 rules (challenges roll 1–2 dice; choices were tuned to land within 4 points). |
| Modes | **Quick Shift:** deal 6 of the 24 core cards (production's Quick), HP 9, solo starts with 1 item. **Full Shift:** 3 story + 11 core (14, longer than production's 10, which in the d6 averaged 5 fights against today's 6), HP 10, boss row triggers on. |
| Bosses | The Lockjaw Syndicate, the Persistent Operator and the Rogue AI, one at random. Their row triggers are Full Shift only, as in production. |
| Tuck bands | Eight alarms, two per trait. Stacked traits add up. |
| New keywords | Stalker (only the lowest HP). Fileless, in the d6: Containment skips it. |
| Web | A Quick / Full picker on the setup screen; the shift bar counts feed cards (the page never says what the top card is). |

Found on the way: **the printed game was easier than the reported numbers.** The sim had always dealt 6 random alarms of 15 and any boss, while paper and web used the same 6 alarms and the Lockjaw. With the printed 6 (`MODE=classic`), the shift won 72 / 66 / 75%, against the 52 / 58 / 59% reported for it. One deck for sim, web and paper ends the split.

#### What was tried (`SYS=n6`, 600 games a row, 1p / 2p / 4p)

| Variant | Win | Fights | Comebacks |
| --- | --- | --- | --- |
| Quick, HP 10 | 71 / 61 / 68% | 4.5 | 1.3–2.6 |
| Quick, HP 9 | 66 / 54 / 59% | 4.4 | 1.3–2.5 |
| Quick, HP 8 | 60 / 47 / 55% | 4.3 | 1.2–2.2 |
| **Quick, HP 9, solo starts with 1 (kept)** | **56 / 54 / 59%** | 4.4 | 1.3–2.6 |
| Quick with the Full Shift boss triggers | 53 / 49 / 55% | 4.4 | 1.6–2.8 |
| Full, deal 10 (production), HP 10 | 64 / 57 / 61% | 5.0 | 2.3–3.8 |
| Full, deal 12, HP 9 | 51 / 50 / 51% | 5.9 | 3.1–4.5 |
| Full, deal 12, HP 10 | 60 / 58 / 63% | 6.1 | 3.0–4.7 |
| **Full, deal 14, HP 10 (kept)** | **57 / 57 / 61%** | 7.1 | 4.1–6.1 |
| Full, deal 14, HP 11 | 62 / 62 / 63% | 7.2 | 4.2–6.4 |

Baselining, always vs never: Quick +15 / −3 / +2 (2 Baseline dice in Quick: +18 / −1 / +4, not adopted: the band prints 3), Full +30 / +16 / +23. The Full Shift boss triggers cost 6 / 7 / 8 points.

Knobs: `MODE`, `DEALQ`, `DEALF`, `STORYF`, `BLASTDRAW`; `BOSSROW` now defaults to `none` in Quick.

**Then: Quick Shift deals 8.** Six cards left crews about 1.5 comebacks a shift. At HP 9: 7 cards 56 / 57 / 64% (comebacks 1.7–3.2); **8 cards 52 / 54 / 60%** (2.1–3.6, about 5.3 fights; kept). Eight also brought the Quick solo analyst spread from 11 to 7 points and baselining at 2p from −3 to −2.

### Review: real situation choices, the boss pulls the row, the tuck (2026-11-02)

From a full review the same day (HP 10, 600 games a row, 1p / 2p / 4p). The owner's brief: every change has to marry the physical release.

| Finding | Measured before | Change | After |
| --- | --- | --- | --- |
| Situation choices had a right answer | Badge: Fall back −11 / −6 / −11; Pager: Ride −3 / −3 / −1; USB: Leave −2 / −7 / −8; Patch: heal −3 / −2 / 0 | Raise the losing option's payoff. **Fall back:** draw 2 items; the next alarm goes straight on the row, unfought. **Ride it out:** also draw an item. **Leave it:** draw an item. **Take a breather:** heal 3. **Raid:** costs on point 1 HP | every pair within 4 points |
| The boss wasn't the climax | crews at the boss beat it 80 / 84 / 80% (no trigger) | **The boss pulls the row:** at round end, down to 6, 4 and 2 dice, roll the row. Printed on the card | 66 / 72 / 71%; about one comeback per boss fight |
| Baselining barely paid at 2p, and the card was in two places | always vs never +6 / +1 / +4 | **The tuck:** the baselined card slides under its agent with only its blue **tuck band** showing, so it is off the row. Discard the agent and it slides out onto the row | +15 / +9 / +12 |
| Traits did things nobody saw | — | End-screen lines for Twin, Ghost, Scramble and Repair; Ghost and Scramble log when they act; the stale "Exfil Courier baseline" log line fixed | — |
| Table burden | — | A second Enrichment box (Twin) on the tracker; a **Hits back** line on the dice reference | — |

Tried along the way: Badge Fall back that only skips the fight (−8 to −13), or skips and draws 1 (−3 to −7); USB Leave heals 2 (−4 to −8) or 4; Patch heal 4 or 5 (still −3 to −6 at 2p, since most of the crew sits near full HP); the boss rolling the row every round it lost a die (conversion 71–77%, weaker than the marks). The tuck alone is worth +7 / +3 / +3 (the alarm staying on the row: 45 / 55 / 56%). The solo Responder buff (a stood-down alarm also loses a die) moved the solo Responder from 53% to 54%: not adopted. The review's other changes had already closed the solo spread to 4 points.

HP: 9 gives 43 / 51 / 52% (solo 47% with 3 starting items, and a skill gap of only 8 solo); **10 gives 52 / 58 / 59% (kept)**. Situations as a whole are worth +5 / +8 / +10; the boss marks cost 8 / 8 / 6.

Card fit: alarm art 62 px (was 74) to make room for the fixed 44 px tuck band; the dice reference dropped "4 players: add the alarm's + die" (every alarm card prints it) for the Hits back line; the rules sheet dropped one sentence of threat-dice colour.

Knobs: `SITV`, `BADGEDRAW`, `USBLEAVE`, `PATCHHEAL`, `PATCHCOST`, `PAGERHP`, `BOSSROW`, `BOSSSTEPS`, `TUCKOUT`, `SOLORES`.

### Shuffled feed, agent traits, The Badge That Wasn't (2026-11-02)

Three changes from the owner:

| Problem | Change |
| --- | --- |
| The Badge That Wasn't turned the top alarm face up. In the production game the feed mixes situations and alarms, so the top card may not be an alarm. | **Hold the room:** on point takes Exposed; win the **next** fight, draw an item. **Fall back:** the **next alarm** hits everyone once when it flips, then is fought as usual. Never the boss: with no alarm left, Fall back is off. A box for it on the shift tracker. |
| Situations had their own deck, one before every flip after the first. | **One feed:** the 6 alarms and 6 situations shuffled together, the boss underneath. On point, once a situation lands on them, stays on point through the next fight. |
| A baselined alarm's line worked for the crew whatever agent it sat under ("On point rolls one more die" under a Triage Agent). The owner wants the agent itself to change, for a roguelike build. | **Traits:** the alarm gives the agent it tucks under a trait, lost if that agent is discarded. Grifter: **Twin** (the agent counts as two). Scavenger: **Ghost** (comebacks don't hit on arrival). Courier: **Scramble** (+1 to every row roll). Rootkit: **Repair** (after every won fight, the agent heals its holder 2). |

#### What was tried (`SYS=n6`, HP 10, 600 games a row unless noted)

The Badge change alone (split feed, old lines): 56 / 61 / 59%, up 3–5 points from 53 / 56 / 55%; falling back no longer skips a fight, and the bot holds the room more. The mixed feed alone (old lines): 58 / 62 / 60%.

Baselining under each kind of trait. Never baselining: 48 / 61 / 55%.

| Traits | Always baseline | vs never |
| --- | --- | --- |
| Old crew-wide lines (on point +1 die, Ghost, Scramble, heal 5 split) | 59 / 65 / 61% | +11 / +4 / +6 |
| Agent only: Twin, Stealth (no slot), Relay (pass it once a fight), Repair (heal its holder 2) | 40 / 50 / 47% | −8 / −11 / −8 |
| Agent only, 2 Baseline dice | 43 / 53 / 51% | −5 / −8 / −4 |
| Agent only, 1 Baseline die | 51 / 60 / 54% | +3 / −1 / −1 |
| Agent only, every tucked alarm also +1 to its agent | 44 / 55 / 52% | −4 / −6 / −3 |
| Agent only, the alarm leaves the game for good | 54 / 57 / 60% | +6 / −4 / +5 |
| **Hybrid: Twin, Ghost, Scramble, Repair (kept)** | **54 / 62 / 59%** | **+6 / +1 / +4** |

One trait at a time, always baselined (400 games for the traits, 600 for the old lines): Twin −2 / 0 / −2 tucked under Triage first (−3 / +1 / +1 under Containment first), Stealth −2 / −5 / −3, Relay 0 / −3 / −3, Repair −5 / −2 / −2. The old lines alone: Grifter +3 / −1 / −1, Scavenger +5 / +1 / +1, Courier +6 / +2 / +3, Rootkit −1 / −2 / −2. What carried the old lines was protecting the row; an agent-only trait can't, so Ghost and Scramble stay, now carried by the agent card.

HP with everything: 9 gives 44 / 56 / 51% (solo out of band); **10 gives 53 / 60 / 59% (kept)**.

Agents-only vs consumables-only decks: 37 / 23 / 36% vs 23 / 30 / 39%. Rerun under the 2026-11-01 rules at 600 games: 44 / 25 / 35% vs 21 / 30 / 32%, so 2p already missed before this pass.

Renamed: the Rootkit's trait is **Repair**, not Regen, because Regen is the Rootkit's own keyword. Card fit: the trait lines lost "while its agent is held" (the rules sheet says it once) and the tracker's boxes got shorter.

Knobs: `FEED`, `TRAITS`, `TRAITSET`, `BADGEHP`, `LEVEL=1`, `TWINTO=contain`.

### Crew-wide agents, worthwhile baselining, shift tracker (2026-11-01)

From a full review of the d6 game. Four problems, measured at HP 15 (400 games a row per crew size, 2026-11-01):

- **Agents barely mattered in crews; consumables carried the game.** Compared as 16-card decks: agents only won 40 / 13 / 19% at 1p / 2p / 4p, consumables only 27 / 38 / 45%. An agent worked only for whoever held it, and the Triage Agent's die was nearly useless: blanking both Triage cards moved crews by −2 to +2 points. That cut against the theme (automation is how a SOC survives the night) and the goal that agents decide wins.
- **Baselining was a trap for crews.** Never / the bot / always: 58 / 56 / 51% at 2p, 47 / 48 / 44% at 4p, and it made a 2p shift 2.4 rounds longer. Alarm by alarm (forced on), the Mailer Daemon and Password Sprayer lost win rate: one-die alarms with weak lines, made five times the work.
- **The table had about nine things to remember with no marker** (each reroll, the Engineer, Enrichment, the Responder, Change Freeze, Mute, the Badge's draw, Escalating, Regen).
- **Players couldn't see what their agents did.** The end screen showed fights, rounds, comebacks, guards and lowest HP only.

#### What changed

| Problem | Fix |
| --- | --- |
| Personal agents | **Agents work for the whole crew.** Containment: the highest-Damage alarm deals 2 less to everyone. Recovery: heal 4 split across the crew. Enrichment: turn any crew die. |
| A weak Triage die | **Triage: its holder rolls one more of their own dice.** It pairs, guards, rerolls and hits the boss like any of theirs. There are no agent dice any more. |
| Baselining didn't pay | **3 Baseline dice (was 4), and only the four heavier alarms have a line.** The Mailer Daemon and Password Sprayer lose theirs. The alarm still goes on the row. The user chose this over "4 dice, and it leaves the row for good" (stronger, +16 / +8 / +11 over never, but 25% fewer comebacks) and "3 dice, all six" (+7 / +1 / +2). |
| Nothing to track things with | **The shift tracker card** (38 cards). |
| Invisible agents | **What your items did** on the web end screen and in Copy result (`G.stats.items`). |
| Stronger items | **HP 10** (was 15), and **solo starts with 2 items** (was 1). |

#### What was tried (`SYS=n6`, 400 games a row unless noted)

Crew-wide agents and the Triage die, at HP 13 unless noted:

| Variant | 1p | 2p | 4p | Agents-only deck (16) | Consumables-only deck (16) |
| --- | --- | --- | --- | --- | --- |
| Personal agents (was), HP 15 | 52% | 56% | 48% | 40 / 13 / 19% | 27 / 38 / 45% |
| Crew-wide agents | 42% | 57% | 53% | 33 / 14 / 30% | 25 / 35 / 41% |
| Crew-wide + 3 slots each | 42% | 61% | 53% | 33 / 23 / 39% | 25 / 35 / 41% |
| **Crew-wide + Triage as a crew die**, HP 11 | 46% | 57% | 55% | **41 / 29 / 41%** | 14 / 24 / 33% |

Each item's worth, crew-wide agents at HP 13, by blanking its copies (win-rate points lost at 1p / 2p / 4p): Triage 5 / 2 / −2 (worthless in crews), Containment 5 / 10 / 14, Enrichment 6 / 7 / 2, Recovery 4 / 4 / 3, Surge 2 / 9 / 2, Threat Intel 5 / 18 / 10, Isolation 6 / 7 / 3, Shift Coffee 10 / 12 / 5, Change Freeze 0 / 4 / 5. With Triage as a crew die, at HP 11: blanking it costs 14 / 13 / 6.

Baselining, crew-wide agents and the Triage die, HP 11. Never baselining: 43 / 59 / 55%.

| Variant | Always | The bot (when healthy) | Comebacks 2p (never 4.1) |
| --- | --- | --- | --- |
| 4 dice, all six (was) | 47 / 57 / 54% | 46 / 57 / 55% | 4.2 |
| 3 dice, all six | 50 / 60 / 57% | 47 / 59 / 57% | |
| 2 dice, all six | 58 / 64 / 60% | 56 / 61 / 58% | |
| 4 dice, leaves the row, all six | 59 / 67 / 66% | 56 / 64 / 66% | 2.9 |
| 4 dice, leaves the row, heavier four | 59 / 67 / 66% | 56 / 65 / 61% | 3.5 |
| **3 dice, heavier four (kept)** | **56 / 64 / 60%** | **53 / 62 / 59%** | **3.7** |

Alarm by alarm (forced on, 3 dice, stays on the row): Mailer Daemon −3 / −5 / −1, Password Sprayer −2 / −2 / −2, Grifter +4 / +3 / −1, Scavenger +3 / +2 / +2, Courier +3 / +5 / +4, Rootkit +3 / 0 / +1.

HP, with everything (600 games a row):

| HP, solo start | 1p | 2p | 4p | Solo spread | Pairs |
| --- | --- | --- | --- | --- | --- |
| 9, 1 item | 36% | 48% | 47% | 8 | 44–54% |
| 10, 1 item | 43% | 56% | 55% | 11 | 51–61% |
| 11, 1 item | 51% | 60% | 59% | 11 | 56–67% |
| 9, 2 items | 47% | 48% | 47% | 6 | 44–54% |
| **10, 2 items (kept)** | **53%** | **56%** | **55%** | **4** | **51–61%** |

At HP 10, 400 games a row: never baselining 43 / 54 / 52%, always 55 / 59 / 56%. Agents-only deck 46 / 26 / 36%, consumables-only 17 / 24 / 35%. The old personal agents and agent die at HP 10: 44 / 35 / 35%.

**Cost:** HP 10 is low, and stronger items let a random bot win more, so the 2p skill gap fell from 27 to 18 points and real-choice rounds from 49% to 42%. Losses before the boss rose from 44–55% to 54–61%. Shifts are shorter: 10.6 rounds at 2p (was 13.5).

Sim knobs: `PERSONAL=1` (the old personal agents), `TRIAGE=agent` (the old agent die), `CREWSLOTS` (agent slots per player in a crew, default 2), `BASEDICE` (default 3), `BASES` (default `imp,druid,wyrmling,mimic`), `QSOLO` (default 2).

### Guard anyone, pairs, solo Soarcerer (2026-10-31)

This pass fixes the three issues left open by the items pass.

#### What changed

| Problem | Fix |
| --- | --- |
| The solo Soarcerer won 42%. Extra slots do little for a lone player. | Solo only: when you use a consumable, roll a die. On a 2 or 6 (its doubles), keep it. |
| Skill fell with signature doubles: fewer doubles meant fewer choices. Smart over random placement was 16 points at 2p and 13 at 4p. | **A guard covers anyone.** A double that guards blocks you or any crewmate. **Pairs:** two of your own dice showing the same number make a double. |
| Pairs made solo much stronger (+14 points). | Solo starts with 1 item, not 2. |
| 4 players fell behind once pairs and guards landed. | Baselining sets 4 dice at every crew size (no +1 per player past 3). The alarm's own + die stays. |
| Consumables reused kit art. | Five new Ink & Static scenes in `art/` (`art/scenes.js` writes `art/art.json`). |

#### What was tried (`SYS=n6`, 600 games a row per crew size)

| Variant (HP 19 unless noted) | 1p | 2p | 4p | Skill gap 1p / 2p / 4p | Solo spread |
| --- | --- | --- | --- | --- | --- |
| Items pass as shipped | 49% | 51% | 48% | 19 / 16 / 13 | 18 (Soarcerer 42) |
| Solo Soarcerer draws 1 more item per fight | 55% | 51% | 48% | 16 / 16 / 13 | 21 (Soarcerer 70) |
| Solo Soarcerer keeps its first consumable each fight | 56% | 51% | 48% | 20 / 16 / 13 | 15 (Soarcerer 64) |
| **Solo Soarcerer rolls to keep (2 or 6)** | 51% | 51% | 48% | 18 / 16 / 13 | 10 (Soarcerer 52) |
| Guard anyone | 49% | 60% | 55% | 19 / 25 / 28 | 18 |
| Pairs | 63% | 51% | 48% | 27 / 18 / 13 | 13 |
| Both + Soarcerer roll + no 4p baseline die, HP 17 | 63% | 57% | 52% | 24 / 23 / 28 | 7 |
| No + die at 4p at all, HP 16 | 61% | 57% | 76% | 25 / 25 / 25 | 6 |
| **All of it + solo starts with 1 item, HP 15** | **52%** | **55%** | **48%** | **27 / 27 / 28** | **2** |

#### Sim at HP 15 (600 games a row)

- **Win rates:** 1p 52%, 2p 55%, 4p 48%.
- **Solo by analyst:** Hunter 51%, Responder 50%, Engineer 50%, Soarcerer 52% (spread 2 points).
- **Pairs:** 47% (Hunter + Engineer) to 56% (Hunter + Responder).
- **Skill gap:** 27 / 27 / 28 points at 1p / 2p / 4p, up from 19 / 16 / 13.
- **Rounds with a real dice choice:** 40% / 49% / 56%, up from 35% / 38% / 47%.
- **Losses before the boss:** 55% / 44% / 51%.

**Still open:**
- 2p sits 7 points above 4p.
- The bot always pairs when it can. A player can choose not to: two loose dice can't guard, but a pair can.

Sim knobs:
- `GUARDANY=0`, `PAIRADD=0`: turn either rule off.
- `SOASOLOKEEP=1|roll|0`: the solo Soarcerer keeps its first consumable each fight, rolls to keep, or neither.
- `SOASOLODRAW`: extra draws per won fight for the solo Soarcerer.
- `QSOLO`: items a solo player starts with.
- `BASEPLUS=1`: baselining adds 1 die per player past 3.

### Items, four analysts, signature doubles (2026-10-31)

Feedback: "draw an agent" is wrong; the deck is items, either passive (agents) or consumable, with 2 slots per analyst except solo. Cut to four analysts (Soarcerer, Engineer, Responder, Hunter). Three double numbers per analyst felt swingy.

#### Doubles: what was tried (four analysts, HP tuned so 2p ≈ 50%, 1,500 games a row)

| Rule | HP | 1p | 2p | 4p | Solo spread | Skill gap 2p |
| --- | --- | --- | --- | --- | --- | --- |
| Three numbers each (was) | 10 | 39 | 48 | 48 | 13 | 21 |
| **One signature number + 6 (kept, user's pick)** | 15 | 42 | 50 | 55 | 18 | 17 |
| Pairs only, everyone rolls 2 (solo 4) | 18 | 46 | 53 | 58 | 14 | 12 |
| Pairs or any 6, everyone rolls 2 | 10 | 53 | 54 | 56 | 13 | 15 |

Half of every analyst's faces were doubles, and a double is a free extra die plus a guard. One number of your own plus the 6 makes a die a double a third of the time. Which number goes where barely matters (a search of all 120 assignments moved solo results a few points); the gaps come from the abilities. Kept: Hunter 4, Responder 3, Engineer 1, Soarcerer 2.

#### Items

- 16 cards. **Agents** (passive, work for their holder): Triage ×2 (an agent die for you every round), Containment ×2 (your biggest hitter deals you 2 less), Enrichment (once a round, turn one of your dice to any number), Recovery (heal 4 after every won fight). **Consumables** ×2 each, used once: Surge Playbook (roll 3 more dice), Threat Intel Feed (every die matches anything this round), Isolation Script (one die off every alarm), Shift Coffee (heal 6 split), Change Freeze (skip the next row roll).
- **Slots:** each player holds 2 agents (Soarcerer 3); solo 4 (Soarcerer 5). Consumables don't take a slot. The crew starts with 2 items (solo 2) and draws 2 after each won fight (solo 1), deciding who takes each.
- Card art for consumables reuses the main game's other kit scenes (Hunt, Recon, Patch, Decoy) until they get their own.

**Why consumables are outside the slots.** Every old agent card did two jobs: a passive in the shared tray of 5 and a burn. Split into one-job cards, 2 slots each hold half the power and full hands throw draws away. With everything in slots, 2 players needed HP 50 (and still came out far weaker than 1 or 4 players, who reached 70% and 86%). With only agents in slots: HP 14–21 and the counts sit together. Asked and confirmed.

#### Analysts

- **Hunter:** 1s match any number on **any** alarm (was: only came-back alarms; +11 pts solo, it was the weakest).
- **Engineer:** the opposite-side turn is **once a round** (was once a fight; the turned die counts as one, so no guard loop).
- **Responder:** unchanged (stand an alarm down once a fight).
- **Soarcerer:** one more agent slot. The kept first burn each fight made every pair with the Soarcerer win 60–70% (pairs without it 34–47%); a drawn extra item was worse. Slot only: pairs 47–58%.
- **Fixer:** gone.

#### Sim at HP 19 (1,500 games a row)

1p 50% · 2p 52% · 4p 50%. Solo: Hunter 57, Responder 50, Engineer 52, Soarcerer 41 (spread 17). Pairs 46% (Hunter + Engineer) to 54% (Hunter + Responder, Responder + Engineer). At HP 21, before Containment also cut a Targeted alarm's doubled hit (the card's wording): pairs 48% (Hunter + Engineer) to 59% (Hunter + Responder). Losses before the boss at 2p: 37% (was 74%). Skill gap at 2p 16 points. Alarms print two fewer dice than their d20 hits (was one fewer). Solo starts with 2 items.

**Still open:** the solo Soarcerer (41%) needs something of its own: 5 slots don't help much alone. Skill gap is lower than with three doubles (16 vs 21): fewer doubles means fewer allocation choices. Change Freeze and the dealing decisions are bot heuristics (the bot gives an item to whoever holds fewest, spends consumables freely, freezes when anything waits on the row).

Sim knobs: `ITEMS=old` (two-sided agents, shared tray), `CONSFREE=0` (consumables take slots), `PERSONAL=0` (agents help the whole crew), `KITJSON` (the deck), `SOLOSLOTS`, `QSOLO`, `SOASLOT=0`, `SOASOLO=0`, `SOAPERK=keep`, `HUNANY=0`, `ENGFLIP=fight`, `DBLMODE=pair` (`PAIR6=1`), `DRAWS=solo,crew` (`DRAWPER=1`), `LOOSE=0`, `FREEZEMIN`, `SURGEMIN`, `INTELMIN`.

### Alarms and baselining (2026-10-31)

NightBeacon CMD theming: the enemies are **alarms** (player-facing text everywhere; code still says mob), and a fight with two or more in play is a **multi-alarm** fight (the web fight header says so). The story for the new choice: the agents are learning the environment.

#### The rules now

- **Baseline it.** When an alarm is flipped from the feed (never a comeback, never the boss), on point may set the 4 dice on its Baseline line too (+1 per player past 3), all showing its main number's opposite side. Beat it with them all and tuck it under an agent in the tray: that agent gains the alarm's line until it is burned or discarded (a Soarcerer's kept burn keeps it). Empty tray: it waits for the next agent drawn. The alarm still goes on the row, and comes back with its printed dice only.
- **The six lines:**

| Alarm | Baseline dice | Baselined |
| --- | --- | --- |
| Mailer Daemon | 5 5 5 5 | The highest-Damage alarm deals 1 less. |
| Password Sprayer | 3 3 3 3 | Once a round, reroll one more die. |
| OAuth Consent Grifter | 6 6 6 6 | On point rolls one more die. |
| Living-off-the-Land Scavenger | 4 4 4 4 | Comebacks don’t hit on arrival. |
| Exfil Courier | 2 2 2 2 | Add 1 to every row roll. |
| Rootkit Implant | 1 1 1 1 | After every won fight, heal 5 split across the crew. |

- **HP 12.**
- The alarm card makes room with shorter art and the + die beside the threat dice; the Baseline line sits under the strip. The paper sheet asks for about 18 threat dice.

#### Sim (2026-10-31, `SYS=n6`, 1,500 games a row)

| Variant | 1p | 2p | 4p | Why |
| --- | --- | --- | --- | --- |
| Three alarms, 2 dice, baselined alarm leaves the row for good (HP 14) | 59 | 65 | 65 | Always baselining beat never by 12 pts at 2p: no choice. Leaving the row is most of the value. |
| Three alarms, 3 dice, it still goes on the row (HP 14) | 47 | 54 | 57 | vs never 49 / 53 / 52: a real choice at 1–2p |
| Six alarms, 3 dice (HP 14), always / never | 54 / 49 | 60 / 53 | 60 / 52 | The lines stack: +7 at 2p |
| Six alarms, 4 dice (HP 13), always / never / when healthy | 48 / 46 / 50 | 53 / 50 / 55 | 52 / 49 / 56 | Judgment beats both: kept |
| **HP 12 (kept): never / always / when healthy** | **43 / 45 / 46** | **49 / 51 / 53** | **48 / 48 / 52** | |

Each line alone (forced on, at HP 14 with 3 dice): Courier +3 at 2p, Grifter +2, Scavenger +1, Sprayer and Mailer ±0, Rootkit with heal 3 −4 (seven dice for a small heal); heal 5 brought it to −3. The bot baselines when the lowest HP is at least 80% of the start. At HP 13 the skill gap at 2p was 25 points.

**Still open:**
- The Soarcerer is weakest again solo (39%, spread 15 points): its doubles 1 and 6 match only the Grifter's and Rootkit's Baseline dice.
- The Rootkit's line is still a slight loss for a seven-die fight. Something stronger, or fewer dice for it alone, if playtests agree.
- At 4 players baselining is worth the most; the +1 die per player past 3 trims it, watch it at the table.

Sim knobs: `BASE=0` (off), `BASEPICK=always|never|bot`, `BASEDICE` (default 4), `BASEPLUS=0` (no + die past 3 players), `BASEROW=out` (a baselined alarm leaves for good), `BASES=spray,druid,...`, `BASEHP` (the bot's health line, default 0.8), `BASEHEAL` (Rootkit, default 5).

### A call for every analyst, and Evasive fixed (2026-10-31)

Three issues left open by the situations pass: the Soarcerer and Fixer were weakest solo, the Responder's card had no decision, and about 1–2% of solo games stalled.

#### What the stalls were

Not an endless guard. Every stalled game was a solo player against the **Druid** (Evasive, dice 3 3 2). Evasive said only a double hits it, and a double only takes dice showing its own number, so an analyst with no double of 2 or 3 could never hit it. The Soarcerer (doubles 1 and 6) could never hit it at all. The player guarded on doubles and bled 1 HP every few rounds until the 200-round cap. The same rule made the Soarcerer the weakest analyst: forcing a fix moved it from 41% to 63% solo before any retune.

#### The rules now

- **Evasive:** only a double can hit it. A double of another number takes out one die and is spent; a double of its number still takes two.
- **Responder:** once a fight, after you roll, pick a mob: it deals no damage this round. Replaces "your doubles sit in the middle" (the doubles 3, 4 and 6 are still on the card).
- **Fixer:** once a fight, after you roll, turn one of your dice one up or one down. Replaces the heal after every fight and the Recovery bonus.
- **Soarcerer:** the tray still holds 6. The first agent you burn each fight stays in the tray. Replaces the extra draw after every won fight.
- **Engineer:** the die turned to its opposite side counts as one die (never a double), so it can't guard either.
- **HP 14.**

#### Sim (2026-10-31, `SYS=n6`, 1,500 games a row)

Each change on its own, at HP 21 (before the retune):

| Change | Solo HUN / RES / ENG / SOA / FIX | 1p | 2p | 4p | Stalls |
| --- | --- | --- | --- | --- | --- |
| Committed rules | 47 / 49 / 51 / 41 / 42 | 46 | 53 | 50 | 34 |
| Any double hits Evasive (rejected: +19 solo) | 65 / 64 / 71 / 63 / 60 | 65 | 62 | 57 | 0 |
| A double of another number takes one (kept) | 63 / 62 / 69 / 59 / 56 | 62 | 61 | 55 | 0 |

At HP 18 with the Evasive fix, testing each analyst:

| Variant | Solo for that analyst | Verdict |
| --- | --- | --- |
| Responder stands a mob down | 55 → 61 | Kept |
| Soarcerer keeps a burn, with the extra draw | 59 → 70 (at HP 21) | Too strong |
| Soarcerer keeps a burn, no extra draw | 54 → 56 | Kept |
| Soarcerer third double (5) | 54 → 69 | Rejected |
| Fixer: heal 5 or draw an agent, after each fight | 50 → 50 | No gain: healing between fights barely matters |
| Fixer third double (5) | 50 → 68 | Rejected |
| Fixer turns a die one up or down | 50 → 55 | Kept |
| Engineer's turned die counts as one | 64 → 59 | Kept |

**At HP 14, all of it (1,200–1,500 games):** 1p 50% · 2p 50–53% · 4p 52%. Solo: Hunter 48, Responder 54, Engineer 50, Soarcerer 47, Fixer 47 (spread 7 points, was 12). Pairs 44% (Hunter + Engineer) to 62% (Responder + Soarcerer). Skill gap at 2p 21 points (was 18). Games are shorter, 11 rounds at 2p (was 15), since Evasive no longer drags on. No stalls in 7,500 solo games. Losses before the boss 69% at 2p (was 75%).

**Still open:** the Responder's stand is the strongest call (pairs with it top the table); if playtests agree, limit it to on point's damage. HP 14 is low enough that one unlucky row roll matters more; watch for that at the table.

Sim knobs: `EVASIVE=exact|one|wild`, `RESPERK=old|stand`, `SOAPERK=old|keep` (`SOADRAW`), `PATPERK=old|choose|nudge` (`PATHEAL`, `PATDRAW`), `ENGDBL=1` (the turned die keeps its double), `RESMIN` (how much the stand must save before the bot uses it, default 6).

### Situations, conditions and two analyst abilities (2026-10-30)

Asked for: more strategic decisions. Story situations that make you choose (stay and fight, or run; make a grab and roll for it), cards that adjust rolls, another look at the analyst abilities, and whether to add wild numbers.

#### The rules now

- **Situations.** Six cards, shuffled. Before every flip after the first (the boss's too), once point is picked, flip one and play it. They are the real game's situations (names, scenes, story lines) with rules rewritten for the dice:

| Situation | Kind | Options |
| --- | --- | --- |
| The Badge That Wasn’t | Stay or run | Turn the top mob face up. **Hold the room:** on point takes Exposed; win the fight, draw an extra agent. **Fall back:** it hits everyone once and goes on the row unfought (not the boss). |
| Pager Storm | Stay or run | **Ride it out:** everyone loses 2 HP. **Mute it:** the next mob sets one more threat die, a 6. |
| The Janitor’s USB | Grab | **Grab it:** on point rolls 3 dice; any pair (44%): draw 2 agents and take Focused; no pair: take Rattled. **Leave it.** |
| Dark Web Chatter | Grab | **Dig in:** on point picks 1–4 dice; any 6 (31 / 42 / 52 / 59%): draw 2 agents; none: lose 1 HP per die. **Let it go.** |
| Lateral Whispers | Event | Roll the row now; comebacks hit on arrival and join the next fight. |
| Patch Tuesday | Choice | **Take a breather:** everyone heals 2 HP. **Raid the supply closet:** draw an agent. |

- **Conditions** are cards you keep in front of you, one of each, never two of the same. **Rattled:** your next roll has no doubles. **Exposed:** next fight, each round anything hits you, take 1 more. **Focused:** once, after you roll, turn one of your dice to any number.
- **Hunter:** your 1s match any number on a mob that has come back from the row (a coin marks it the first time; it stays). Replaces "your doubles run low".
- **Engineer:** once a fight, turn one of your dice to its opposite side (1↔6, 2↔5, 3↔4). That die can't guard. Replaces "every even number is a double" (still true, and still on the card).
- **HP 21.**

#### No wild faces

No die gets a wild face. A wild face makes every die twice as likely to match a given number (2 in 6 instead of 1 in 6). That undoes the exact-number puzzle and makes the Enrichment Agent, whose whole job is "any number", pointless. Wilds come instead from things you earn and choose when to spend: Focused (from a won grab), the Hunter's 1s against comebacks, and Enrichment.

#### Sim (2026-10-30, `SYS=n6`)

**Is each choice real?** Win rate with every option forced, 2 players and solo, HP 24, 1,200–1,500 games each (about ±1.4 points of noise). An option that wins clearly more is a choice in name only.

| Option | First draft | Fixed to | 2p | 1p |
| --- | --- | --- | --- | --- |
| Badge: stay / run | stay cost 2 HP + Exposed: run won by 4–6 pts | stay: Exposed + an agent; run: the mob hits once | 54 / 55% | 46 / 48% |
| USB: grab / leave | no pair cost 2 HP + Rattled for a fight: leave won by 2–3 pts | win draws 2; Rattled lasts one roll | 56 / 57% | 51 / 48% |
| Pager: ride / mute | — | — | 55 / 54% | 49 / 48% |
| Chatter: 0 / 1 / 2 / 3 / 4 dice | — | — | 55 / 54 / 53 / 55 / 54% | 49 / 48 / 48 / 49 / 47% |
| Patch: heal / agent | — | — | 56 / 54% | 46 / 49% |

Every option now sits within about 3 points of the others, so which one is right depends on the moment rather than on the card. That's the goal. Each card flips once a game, so no single choice swings the win rate much.

**Abilities, solo at HP 24, 800 games each:**

| Analyst | Doubles only | New ability |
| --- | --- | --- |
| Hunter | 45% | 51% (1s wild on comebacks) |
| Engineer | 44% | 58% once a round: rejected · **51% once a fight** |
| Responder / Soarcerer / Fixer | 49 / 43 / 44% | unchanged |

The Engineer's turn once a round first let it make a double, and so a guard, every round. Solo games against an Evasive mob it couldn't hit stalled forever. Hence "that die can't guard" and once a fight.

**At HP 21, 400 games a row (3p 900):** 1p 43% · 2p 48% · 3p 59% · 4p 48%. Skill gap at 2p 18 points (was 12): there are more decisions for good play to win. Solo spread 12 points: Engineer 48, Hunter 46, Responder 45, Fixer 38, Soarcerer 36. Pairs 43% (Soarcerer + Fixer) to 59% (Engineer + Soarcerer). The old rules at HP 21 win 50% at 2p, so situations and abilities together roughly cancel out on balance. Each game the bot runs from about 0.25 mobs and uses Focused about 0.3 times.

**Still open:**
- Losses before the boss are 75% at 2p. Situations don't change that; the row still does the killing.
- The Soarcerer and Fixer are now the weakest solo; the Responder is the one analyst left with no decision on the card.
- About 1% of solo games stall, with or without the new abilities: a player who can't hit an Evasive mob can guard every round. The sim calls 200 rounds a loss. At the table, this needs a rule.

Sim knobs: `SIT=0` (no situations), `SITPICK=insider:run,usb:leave,chatter:2,...` (force options), `PERKS=old`, `ENGFLIP=round`, `RATTLED=fight`, `USBDRAW`, `RUNHIT=0`, `FOCUSGAIN` (default 8: how much better a Focused turn must make the round before the bot spends it).

### Always-persist row, no one-off matches, rerolls (2026-10-30)

Asked for: the Hunter can't remove row mobs for good; the row retuned for the d6 game; no matching one higher or lower, so the test shows what the printed numbers and each class's doubles do on their own; and some way to reroll.

#### The rules now

- **Every beaten mob goes back on the row, every time.** Before, a mob that had come back once was gone for good when beaten (for anyone), and the Hunter's "gone for good" line did nothing extra. Now nothing removes a mob, as in the real game minus the Hunter.
- **Row numbers three lower:** the d20 tiers map to 2–5 (top 12+), 2–4 (10–11), 2–3 (8–9), 2 (7 or less). Mailer Daemon and Password Sprayer 2–5 (28%), Living-off-the-Land Scavenger 2–4 (17%), the rest 2–3 (8%).
- **No one-higher-or-lower matches.** The Hunter and Responder perks are gone; their cards now just point at their doubles (low: 1, 2; middle: 3, 4). The Soarcerer's and Fixer's kit and heal perks stay.
- **Rerolls: once a round, each player may reroll one of their own dice** (solo: one die; the solo crew die and Triage burn dice count as yours), before it's used or turned by Enrichment. It can't be undone. Agent dice can't be rerolled. Web: **Reroll it** (X) under a selected die.
- **HP 24.**

#### Sim (2026-10-30, `SYS=n6`, 300–400 games per row)

| Row tiers | HP for ~50% at 2p | Comebacks / game (2p) | Rounds (2p) |
| --- | --- | --- | --- |
| Old, once-then-gone (before) | 25 | 4.5 | 19.7 |
| Always persist, as printed (8/7/6/5) | — | 8.2 (1% wins at HP 25) | 13.8 |
| Always persist, 2 lower | 97 | 13.9 | 30.7 |
| **Always persist, 3 lower** | 32 (perk rerolls) / **24 (everyone rerolls)** | **6.1** | **17.7** |

| Rerolls (3 lower) | HP | 1p / 2p / 4p | Solo spread |
| --- | --- | --- | --- |
| None | 44 | 41 / 50 / 51% | 7 pts |
| Hunter (own) and Responder (any crew die) as perks | 32 | 38 / 50 / 56% | 25 pts (Responder 56%, Fixer 31%): rejected |
| **Everyone, one own die a round** | **24** | **42 / 50 / 47%** (3p 55%) | **11 pts** |

Rerolls are strong: they move HP 44 → 24 and fights 21.6 → 17.6 rounds. The bot rerolls about one die a round at two players. Skill gap at 2p 12 points (random placement 38%). **Open:** losses before the boss run 75–80% at 2p; the boss is the easy part of the d6 game, so the row is doing the killing. Worth a look at the table.

Sim knobs: `ROWSHIFT` (default 3), `PERSIST` (`always`, or `once`), `NEAR=1` (one-off matches back), `REROLL` (`all`, `perks`, `0`).

### Clustered dice and two-of-a-number doubles (2026-10-30)

Playtest feedback on exact numbers: the dice felt right, the doubles didn't. "If my role doubles on 2s, it should count as two 2s, not a 2 and whatever other number." And mobs should carry repeats, like 1 2 2 2 3, so a double matters.

#### The rules now

- **A double counts as two dice showing its number.** A Hunter's double 2 takes two 2s: both under one mob, or one under each of two mobs. **Or** it guards. Never both, and a double that has taken one die can't guard. Hunter and Responder's one-off matches and the Enrichment burn work on each take.
- **Mob dice bunch round a main number** (`sim.js` `numbersFor`): main, main, the one below, the one above, main. Two dice 2 2, three 1 2 2, four 1 2 2 3, five 1 2 2 2 3. At the edges both neighbours are the inside number (main 1: 1 1 2 2 1).

  | Card | Main | Dice (1–3 players) | + per player past 3 |
  | --- | --- | --- | --- |
  | Mailer Daemon | 2 | 2 2 | 6 |
  | Password Sprayer | 4 | 4 4 | 6 |
  | OAuth Consent Grifter | 1 | 1 1 | 6 |
  | Living-off-the-Land Scavenger | 3 | 2 3 3 | 6 |
  | Exfil Courier | 5 | 4 5 5 | 6 |
  | Rootkit Implant | 6 | 5 5 6 6 | 6 |
  | The Lockjaw Syndicate | 3 | 2 2 3 3 3 3 3 4 | 6 |

  The mains spread the six mobs across the faces, so each analyst has mobs their doubles eat: Hunter the 1s and 2s, Responder the 3s and 4s, Engineer the 2s and 4s. The 5s (Exfil Courier) are nobody's double, so it's the slog.
- **One fewer threat die per mob** than its d20 hits; the boss two fewer than its two-player hits (8).
- **Bigger crews: a 6 per player past three.** Every card prints "+ ⚅ per player past 3". Solo to 3 players set the printed dice; 4 players add one 6 under every mob. Everyone's dice double on 6, so the big crew's extra die is the easiest one on the card.
- **HP 25.**

#### Why each change (sim, 2026-10-30, `SYS=n6`, 300–400 games per row)

1. **Two-of-a-number alone is weaker** than "match plus any one more": at the old dice the tune-to-50% HP rose from 28 to 46 and a two-player game went from 19 to 30 rounds. The double now needs a second die with its number.
2. **Clustering on its own barely moved pace** (28.5 vs 27.9 mob rounds a game at equal HP); it moves who's good against what.
3. **One fewer die per mob** (boss two fewer) brought pace back: 19.4 rounds at two players, the same as before.
4. **"+1 per player past two" broke big crews** under the new doubles: 3 players 36%, 4 players 19%. Each extra player added a die to every mob in play while adding one die to the roll. Past three, with a 6: 3 players 52%, 4 players 39–46%.
5. **The repeats-first pattern** (main, main, below, above) beat main, below, above: with one fewer die the three-hit mobs print two dice, and "1 2" has no repeat for a double to eat.

#### Results at 25 HP

| Crew | Win | Random placement | Skill gap | Rounds with a real dice choice | Rounds |
| --- | --- | --- | --- | --- | --- |
| 1 | 41% | 25% | 16 pts | 19% | 32.4 |
| 2 | 53% | 31% | 22 pts | 43% | 19.4 |
| 3 | 52% | | | | 16.1 |
| 4 | 39% | 26% | 12 pts | 43% | 15.6 |

Solo analysts 39–45% (spread 6). Pairs 42% (Hunter + Engineer) to 61% (Hunter + Fixer). The two-player skill gap is the biggest yet (22 points, was 15). **Open:** solo and 4 players sit 12–14 points under two players; a table test decides whether that needs a lever (solo's crew die, or 4 players' + die).

#### Tested and rejected

- **Everyone rolls two dice** (on point three): the bot can't enumerate that many dice at four players, and a two-player game tuned to 20 HP.
- **The + die as the mob's main number**, past two: 4 players 19%. As a 6, past two: 4 players 21%.
- **Solo rolls four dice**: 60% solo with the fewest real choices (14%).

#### Sim knobs

`MOBLESS` (dice fewer than the d20 hits, default 1), `BOSSLESS` (default 2), `XFROM` (players before the + die, default 3), `ENUM` (allocations the bot enumerates before it goes greedy, default 200000).

### Exact numbers (2026-10-30, history)

The user, after the symbol refactor: *"in a physical game we would actually place the dice under the card, especially when we scale up the dice needed to defeat a mob based on player count size (I don't want the '3 players add.. 4 players add...' printed on the card) it should be number, number, number + number to roll ... a bit more like how Escape the Dark Castle handles it, but I also want the numbers to be more direct as well, not 1-2 detect, 3-4 contain."*

So the symbols are gone. Every die is a plain pip d6 and reads as its number.

#### The design

- **Mob and boss cards** print, along the bottom edge, the dice to set under the card as pip faces, then **"+ ⚂ per player past 2"**: one extra number. On the table the threat dice sit just below that strip. The numbers come from `sim.js` `numbersFor(id, base)`, printed low to high: base is the mob's printed hits, or the boss's `hitsBase + bossAdd[2]`; the extra number is `numbersFor(id + '+', 1)[0]`. Solo sets the two-player dice; 3 players add the extra die once, 4 players twice. The card keeps name, domain, "back on 2–N", Damage, keyword and flavour.

  | Card | Dice | + per player past 2 |
  | --- | --- | --- |
  | Mailer Daemon | 1 2 3 | 5 |
  | Password Sprayer | 2 4 5 | 3 |
  | OAuth Consent Grifter | 1 2 4 | 5 |
  | Living-off-the-Land Scavenger | 1 3 5 5 | 3 |
  | Exfil Courier | 1 3 3 4 | 2 |
  | Rootkit Implant | 1 2 3 5 5 | 4 |
  | The Lockjaw Syndicate (boss) | 1 1 2 2 3 3 4 4 6 6 | 3 |

- **Hitting:** a rolled die takes out one threat die showing **exactly** its number. Turn the taken die aside.
- **Doubles** (unchanged numbers): Hunter 1, 2, 6; Responder 3, 4, 6; Engineer 2, 4, 6; Soarcerer 1, 6; Fixer 3, 6. Every other die (the solo crew die, the Triage agent die) doubles only on a 6. A double **either** takes its exact match **and any one more die from the same mob**, **or** guards. Never both. Agent dice can't guard or hit the boss.
- **Perks:** Hunter: against a comeback, your dice also match one higher or one lower; comebacks you finish are gone for good. Responder: the same against the highest-Damage mob, boss included. Engineer: every even number is a double. Soarcerer and Fixer unchanged.
- **Rolling:** one die each, two on point. Solo: two own dice plus the crew die. Each running Triage Agent rolls an agent die.
- **Agents:** Triage run rolls an agent die; burn: on point rolls 3 more crew dice. Enrichment run: once a round, turn one crew die to any number; burn: every die matches anything this round. Containment run: the highest-Damage mob deals 2 less (min 1); burn: one die off every mob (the boss keeps at least one). Recovery unchanged.
- **Keywords:** Evasive: only a double can hit it. Regen: at round end, if no die took one of its dice, put back one it lost. Lockjaw: +2 Damage until it has lost two dice; agent dice can't hit it. Escalating, Piercing, Targeted and Beacon unchanged.
- **Row:** the 2d6 amber pair, unchanged tiers.
- **HP 30** each.

#### Results

Bot sims, C posture, 500 games per case, 2026-10-30. `SYS=n6 N=500 HP=30 node sim.js` reproduces the exact-numbers column below; the coordinator's first run (before the Triage-burn fix, see the next section) is in brackets where it differs.

| Measure | d20 (today) | Symbol d6 (previous) | **Exact numbers** |
| --- | --- | --- | --- |
| Rounds with a real dice choice (1p / 2p / 4p) | 46 / 49 / 57% | 37 / 65 / 73% | **29 / 54 / 61%** (28 / 52 / 60) |
| Skill gap, smart minus random (1p / 2p / 4p) | 16–28 pts | 25 / 27 / 18 pts | **23 / 30 / 27 pts** (24 / 36 / 29) |
| Rounds per shift (1p / 2p / 4p) | 25 / 22 / 22 | 24 / 15 / 14 | **31 / 19 / 17** (32 / 20 / 18) |
| Win at the system's HP (1p / 2p / 4p) | | 51 / 53 / 26% | **49 / 55 / 47%** (47 / 55 / 49) |
| Solo win-rate spread across analysts | 14 pts | 14 pts | **4 pts** (6) |
| Analyst pairs, lowest to highest | 33–63% | 42–65% | **42–63%** (41–61) |
| Comebacks per shift (1p / 2p / 4p) | | 4.4 / 5.2 / 5.0 | **4.2 / 5.1 / 4.9** |

What it means, honestly:

1. **Slower than symbols.** 19 rounds a shift at 2 players against 15, about today's d20 pace. An exact number is a narrower target than a symbol that covers two faces.
2. **Fewer real choices than symbols, more than the d20 at 2–4 players** (54 vs 49% at 2p, 61 vs 57% at 4p).
3. **Skill matters more.** Smart play beats random by 23–30 points.
4. **The most even of the three.** Crew sizes now win within 8 points of each other at one HP: "+1 die per player past two" works where the old symbol tables left 4 players at 26%. Solo analysts spread 4–6 points.
5. **Solo is still the weak spot:** 29% choice, 31 rounds a shift.
6. **HP:** at 30 HP two players win 55%. The tune-to-50% search lands on 28 HP (51%). 30 is the decided value; drop it to 28 if the table finds it soft.

#### Tested and rejected

- **Two dice per analyst** (`N6DICE=2`): faster, 13.6 rounds at 2 players, but four-player rounds blow past the bot's exhaustive search (it falls back to greedy placement), so its numbers can't be trusted, and it's more dice to read every round.
- **Solo with four dice** (`N6SOLO=4`): 43 rounds a shift and 18% choice.

#### Components

Standard d6s in four colours. Nothing custom.

| Dice | Count | For |
| --- | --- | --- |
| Crew colour | 2 per player (8) | your roll; on point rolls two |
| Second colour | 3 | the solo crew die and Triage agent dice |
| Amber | 2 | the persistence row |
| Threat dice | about 16 | set under the mob cards |

Coins are only for HP now: the threat dice track hits.

**Why 16 threat dice.** The biggest card is the boss: 10 dice at 2 players, 12 at 4. The boss arrives with one last row roll, and a mob coming back with it adds 3–5 dice at 2 players. So 15 covers the boss plus the biggest comeback at 2 players, and 16 leaves one spare. A normal fight is a 3–5 die mob plus a comeback or two: 6–14 dice. At 4 players, or when several mobs come back at once, 20 covers it (boss 12 plus a 7-die Rootkit Implant would be 19).

#### Rulings made in the refactor

- **Printed order.** The card prints its dice low to high, so they're quick to set out. Order has no rule meaning.
- **Enrichment's turn** keeps what the die was: a double stays a double, a single stays single (the sim's rule; otherwise every turn would be "turn it to a 6").
- **A double's "one more"** is optional: you may take just the match. (Superseded: a double now counts as two dice showing its number.)
- **Regen** puts back the die it lost most recently.
- **Containment's burn** takes a repeated number first (it leaves the most different numbers to match), else the highest.
- **The sim's Triage burn** rolled the old symbol faces in the n6 system, so those three dice could never hit. Fixed: they roll numbers with the on-point analyst's doubles. This moves the 2p tuned HP from 30 to 28 but changes little else (the brackets in the table).

#### What changed in the files

- `sim.js`: `n6` is the default d6-family system (`SYS=d20,n6`); `SYS=d6` keeps the symbol system. New `HP` knob; `N6DICE` and `N6SOLO` documented. Triage burn fixed for n6.
- `cards.js`: no symbols, no key, no "players add". Mob and boss cards carry the bottom dice strip (`diceFor`, `slotsFor`); analyst cards show "Your doubles" as pip faces and the perk; the dice reference card shows the exact-match rule, doubles, the 6-only rule, "+1 die per player past 2" and the row.
- `paper/build.js`: the rules sheet rewritten for exact numbers; You need lists the four dice colours and the threat dice; HP 30. Still 4 pages, no overflow.
- `web/`: exact numbers throughout (see the web section).

### Standard d6 refactor (2026-10-30, history)

Superseded by [Exact numbers](#exact-numbers-2026-10-30). Kept as the record of the symbol system.

Custom symbol dice mean seven sticker sets or a custom die run. **"d6s will be easier to source, especially in a physical release."** So every die is now a normal pip d6.

#### The design

- **One key for every die:** 1–2 Detect, 3–4 Contain, 5–6 Eradicate. It's printed on every mob card and on the dice reference card.
- **Doubles by analyst.** A double removes two of that symbol from one mob, **or** guards. Never both.

  | Analyst | Doubles | Perk (unchanged unless noted) |
  | --- | --- | --- |
  | Hunter | 1, 2, 6 | Any number is wild against comebacks; comebacks they finish are gone for good |
  | Responder | 3, 4, 6 | Contain numbers (3–4) are wild against the highest-Damage mob, boss included |
  | Engineer | 2, 4, 6 | New identity: every even number is a double |
  | Soarcerer | 1, 6 | Tray +1, +1 card per won fight |
  | Fixer | 3, 6 | Heals |

- **Every other die** (the solo crew die, the Triage agent die): only a 6 is a double. Agent dice still can't guard or hit the boss.
- **Rolling:** each analyst rolls one die, on point rolls two. Solo: two of your own dice plus the crew die. Each running Triage Agent rolls an agent die. Enrichment run turns one crew die to any symbol once a round (a double stays a double); the burn makes every die wild.
- **The row on 2d6.** Roll the amber pair. A row mob comes back if the sum is at most its number. The data's d20 ranges map by tier: d20 top 12+ → back on 2–8, 10–11 → 2–7, 8–9 → 2–6, 7 or less → 2–5. The two highest-Damage comebacks still hit on arrival, and the Beacon still rolls the row.
- **HP 23** each, tuned to about 50% at 2 players.
- **Components:** standard d6s in three colours. Crew dice in one colour (2 per player covers on point), 3 dice in a second colour for the crew and agent dice, and 2 amber dice for the row. Plus coins. No stickers, no d20.

#### Results

Bot sims, C posture, 600 games per case, 2026-10-30. `SYS=d6 node sim.js` reproduces the standard-d6 column exactly.

| Measure | d20 (today) | Custom symbol dice, tuned | **Standard d6** |
| --- | --- | --- | --- |
| Rounds with a real dice choice (1p / 2p / 4p) | 46 / 49 / 57% | 55 / 66 / 72% | **37 / 65 / 73%** |
| Skill gap, smart minus random (1p / 2p / 4p) | 16–28 pts | 20–30 pts | **25 / 27 / 18 pts** |
| Rounds per shift (1p / 2p / 4p) | 25 / 22 / 22 | 19 / 15 / 14 | **24 / 15 / 14** |
| Solo win-rate spread across analysts | 14 pts | 8 pts | **14 pts** (HUN 47, RES 45, ENG 59, SOA 57, PAT 51) |
| Analyst pairs, lowest to highest | 33–63% | 39–55% | **42–65%** |
| Comebacks per shift (1p / 2p / 4p) | | | 4.4 / 5.2 / 5.0 |
| Starting HP for 50% at two players | 45 | 29 | **23** |

What it means:

1. **At 2 and 4 players it plays like the custom dice.** Choice, skill gap and pace are within a point or two.
2. **Solo is the weak spot.** Choice drops to 37% (55% with custom dice) and shifts take 24 rounds. Two own dice plus a crew die with a single double face often leaves nothing to decide.
3. **Analyst spread is back to the d20's 14 points.** Engineer and Soarcerer lead solo. The double sets are now the balance knob, and `DOUBLES_JSON` tunes them without touching code.
4. **The cost is components, not rules.** Nothing on the table needs a sticker.
5. **Crew-size scaling is still untuned.** At 23 HP, 1p wins 51%, 2p 53% and 4p only 26%, the same caveat as the custom dice.

#### Tested and rejected

- **Solo rolls three of their own dice:** 30% choice, 22-point spread, 30 rounds a shift.
- **A solo once-a-round reroll** (`SOLO_REROLL=1`): choice went from 37% to 38%. It's an extra rule for no real gain.
- **The nearest-odds 2d6 row** (`ROWMAP=near`): it collapsed every mob to 2–6 or 2–7, so nuisances and heavy hitters came back equally often. The tiered mapping keeps four tiers with the same comeback counts.

#### What changed in the files

- `sim.js`: pip d6s with per-analyst doubles are the default for `SYS=d6`, with the 2d6 tiered row. The custom dice sit behind `DICE=custom`.
- `cards.js`: the key, the doubles, `rowTop`, and pip faces drawn as real die faces. Mob and boss cards carry the key strip and "back on 2–N". Analyst cards show "Your doubles". The dice reference card shows the key, the 6-only rule, the double-or-guard rule and the row.
- `paper/build.js`: the sticker page is gone. The rules sheet covers the d6s, the key, doubles, the crew die, the 2d6 row and HP 23. The PDF is 4 pages.
- `web/`: pip dice with the symbol, per-analyst doubles, the amber pair with its sum checked against each row mob's number (a 2–12 track per row mob), and HP 23.

### Findings (custom symbol dice, history)

Bot sims on 2026-10-30. The d20 baseline is 600 games per case. The tuned d6 run is 400 games per case: solo uses the mixed die, and the Hunter and Responder dice each have a third double face.

| Measure | d20 (today) | d6, first pass | d6, tuned |
| --- | --- | --- | --- |
| Rounds with a real dice choice (1p / 2p / 4p) | 46 / 49 / 57% | 29 / 63 / 71% | **55 / 66 / 72%** |
| Skill gap: smart minus random placement (1p / 2p / 4p) | 28 / 22 / 16 pts | 20 / 24 / 19 pts | **29 / 30 / 20 pts** |
| Rounds per shift (1p / 2p / 4p) | 25 / 22 / 22 | 31 / 17 / 15 | **19 / 15 / 14** |
| Solo win-rate spread across analysts | 14 pts | 27 pts | **8 pts** |
| Analyst pairs, lowest to highest | 33–63% | 38–66% | **39–55%** |
| Starting HP for 50% at two players | 45 | 29 | 29 |

What the numbers say:

1. **More decisions.** Even against a single mob, you choose which face goes where, and whether a double hits twice or guards. Tuned d6 beats d20 on choice at every crew size, by 9–17 points.
2. **Skill matters at least as much.** Smart play beats random placement by 20–30 points with d6, against 16–28 with d20.
3. **Faster.** Tuned d6 shifts take 25–35% fewer rounds, and all the arithmetic is gone. That suits the booth promise of 10–15 minutes and the audit's single-digit-maths rule.
4. **More even analysts, but only once the dice are tuned.** The first-pass dice were badly uneven: the Hunter and Responder perks rarely fired. One extra double face each brought solo spread to 8 points and pairs to 39–55%. So the dice faces are the balance knob, and they're sensitive.
5. **Solo needs its own die rule.** Three copies of one skewed die often miss a single mob's symbols entirely: 29% choice, 31 rounds a shift. A balanced third die fixes it. That's a rule printed in the rules, so cards still match between web and print.

### Caveats (custom symbol dice, history)

- **These are bot results.** Whether matching symbols feels better than adding numbers is a question only a table can answer.
- **Crew-size scaling isn't tuned for d6.** Four players win only 27%, and solo beats two players. It reused the d20 extra-hits tables. With d6 those tables become "add N symbols for each analyst," which is a separate tuning job.
- **The Engineer's identity blurs.** Three doubles was the Engineer's whole thing, and the tuned Hunter and Responder dice now have three too. A d6 Engineer needs a new hook, for example agent dice that can roll doubles.
- **Situations aren't modelled.** The challenge cards ("roll 10+") would need d6 versions.
- **Components.** It needs 5 custom analyst dice, a balanced crew die and an agent die, plus symbol rows on every mob card. Blank d6s with stickers would do for a first test.

### Recommendation (custom symbol dice, history)

Go to a paper test:

- **Dice:** sticker sheets for 5 analyst dice, 1 crew die and 1 agent die, using the tuned faces above.
- **Cards:** 6 mob cards and 1 boss with symbol rows.
- **Rules:** a one-page rules sheet.
- **Test:** run it with the cold-read script in `docs/PLAYTEST.md` against the same group playing today's d20 Quick Shift.

Convert the real game only if the table prefers it.

### Original test setup (2026-10-30)

The first d6 test played a cut-down shift in both systems. Superseded: situations are in, the Fixer and Recon are gone, and the kit is an item deck.

#### What both systems played

Both play the same cut-down shift.

**Shared with the real game:**

- The game's real mobs, bosses, keywords, damage and persistence row ranges (v29). The d20 system rolls the d20 row die; the standard-d6 system rolls 2d6 with the tiered mapping.
- The same crew-size scaling, kit economy and tray.
- Four agent types: Triage, Enrichment, Containment and Recovery.

**Left out:** situations, off-shift and Recon.

**The bot:** in both systems it scores every legal dice allocation with the same function: kills weighted by Damage, then progress, then damage taken, with lethal damage as a disaster.

**HP:** tuned per system so that two-player crews win about 50%. Analyst spreads are only comparable at equal odds.

**The d6 translation:**

| d20 rule | d6 version |
| --- | --- |
| Mob symbol row | Set by domain: Identity leads with Detect, Endpoint with Eradicate, Network with Contain, Cloud with Detect and Eradicate |
| Hunter: +3 against comebacks | Any face is wild against a comeback |
| Responder: +3 against the biggest hitter | Contain faces are wild against the biggest hitter |
| Enrichment run | Once a round, turn one die into any symbol |
| Enrichment burn | Every die is wild this round |
| Evasive ("natural 12+") | Only a double face hits it |
| Triage Agent's die | A plain six-face die: one each of D, C, E, D, C, E |
