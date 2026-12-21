# Ruse

**Ruse** is a Partiful-style invite and party-orchestration app for **in-person murder mystery parties**. A host picks a mystery theme, shares an invite link, and guests RSVP. On the night of the party, each guest gets a private phone view of their character, clues, and side-quest mission. The party itself is played face-to-face in the same room.

People should be able to say **"throwing a Ruse this weekend"** or **"doing a Ruse"** the way they talk about throwing a party.

This document is the product brief for first-round technical architecture and design. It records the complete product vision, game structure, mechanics, UX timeline, v1 vs. v2 scope, and open design questions. It does **not** pick a tech stack, name vendors, or invent implementation. Treat the technical section as requirements, constraints, and decisions still to evaluate.

---

## Table of contents

1. [Product overview and core thesis](#1-product-overview-and-core-thesis)
2. [Design principles](#2-design-principles)
3. [Roles and information boundaries](#3-roles-and-information-boundaries)
4. [End-to-end user experience and timeline](#4-end-to-end-user-experience-and-timeline)
5. [Core game mechanics and hybrid mystery engine](#5-core-game-mechanics-and-hybrid-mystery-engine)
6. [v1 MVP scope vs. v2 and future roadmap](#6-v1-mvp-scope-vs-v2-and-future-roadmap)
7. [Requirements and constraints for architecture](#7-requirements-and-constraints-for-architecture)
8. [Open technical and product design questions](#8-open-technical-and-product-design-questions)
9. [Content and playtest plan](#9-content-and-playtest-plan)
10. [Glossary](#10-glossary)

---

## 1. Product overview and core thesis

### What Ruse is

Ruse is an invite app that **orchestrates** an in-person murder mystery party:

- The host creates a party, picks a curated mystery theme, and shares a Partiful-style invite link.
- Guests RSVP from that link.
- At the RSVP deadline, each guest receives a **role-playing brief**: who they are playing, how to act, and what to wear. Nobody yet knows who the murderer is, and nobody receives clues or missions.
- On the night of the party, guests check in. When the host starts the game, each checked-in guest privately receives their secret alignment, starting clue, personal mission, and (when the roster is large enough) a group assignment.
- The app paces the night: host-triggered rounds with a backup timer, private clue delivery, group clue drops, a final accusation and vote, and a reveal.

Each guest's phone is a **private information channel**. The game itself happens in conversation, accusation, and performance among people in the same room.

### What Ruse is not

- A remote, online, or screen-staring murder mystery.
- A fully generative "AI writes a new mystery from scratch for every party" product.
- A host-as-game-master experience that requires the host to study a script, memorize spoilers, or run the mystery by hand.
- A fixed-cast boxed game that only works for an exact guest count.

### Core thesis

Murder mystery parties fail in practice because of **logistics and information control**, not because people dislike the premise:

- Hosts do not want to write, print, stuff envelopes, or spoil the mystery for themselves.
- Guest lists change. People RSVP, no-show, or arrive late.
- Fixed-cast kits break when the headcount is wrong.
- If everyone stares at a phone or a shared screen, the party dies.

Ruse's job is to make the mystery **easy to throw and fair to play**:

1. **Frictionless host flow.** In the default path, the host signs up, picks a theme, and shares an invite link. The host does **not** pre-select a fixed guest count. The host **never sees spoilers**, so the host can play too. Advanced settings exist, but they are optional overrides tucked away from the default path.
2. **In-person first.** The game **must** be played face-to-face in the same room. The app handles frictionless deployment, private information delivery, and pacing.
3. **Adaptable mystery.** The engine is built for real parties: unknown final headcount, late adds, no-shows, and latecomers. It adapts the deal to the people who actually check in, without rewriting the core mystery into nonsense.
4. **Solvable, social, and funny.** The mystery must stay tightly balanced and logically solvable. Clues are half-facts that click together in conversation. Side-quest missions give everyone a reason to act a little shady.

### In-person first, with a future print fallback

The intended play mode is: everyone is in the same physical space, phones stay private, and clues are shared in players' own words.

Keep an **optional future print-out / no-phone fallback** in mind while designing the mystery engine and content model. That mode is **not** v1. The data model should still be able to express roles, clues, missions, and round drops as content that could later be rendered as printable sheets and sealed envelopes, rather than as logic that only exists inside a live phone UI.

### Monetization (undecided; do not block v1)

Monetization is **TBD**. Two candidates to keep in mind for future architecture:

- **Pay-per-party** (theme pack / party unlock)
- **Host subscription**

v1 should not depend on a chosen billing model. Architecture should leave a clean place to attach either model later (party entitlement, theme access, host account), without requiring it to ship the core loop.

---

## 2. Design principles

These principles should constrain product and architecture decisions.

| Principle | Meaning for Ruse |
| --- | --- |
| **In-person first** | Play happens in the room. The app delivers private info and pacing. Guests should not need to stare at screens to play. |
| **Host can play** | The host can join their own party as a player. Default host views must not leak murderer identity, clues, missions, or the solution. |
| **Zero guest-count lock-in** | The host does not pick a fixed cast size up front. The engine scales across a supported player range and adapts at check-in. |
| **Secrecy by phase** | What a person is allowed to know changes over time. Early phases build hype without spoiling the game. The secret deal happens at party start. |
| **Private by default** | Alignment, personal clues, and missions are visible only to the player who owns them. Clues are shared conversationally, not by showing screens. |
| **Solvable under attrition** | Losing a guest, a no-show, or a quiet player must not make the mystery unsolvable. Critical facts need redundant routes. |
| **Anti-speedrun pacing is a research focus** | Small groups or open sharers should not be able to solve the mystery immediately. The exact mix of staged clue unlocks and controlled clue noise is an open game-design / playtesting question, not a locked rule. Whatever mix is chosen, the mystery must remain solvable, with redundant routes, once the intended evidence is in play. |
| **Structured, not brittle; guided, not freeform** | Themes are authored templates with adaptable roles and a parameterized clue graph. Not a single hardcoded script, and not unconstrained LLM improvisation. |
| **Default path is simple** | Sign up → pick theme → share link. RSVP deadline, round count, and future physical-prop mode are optional advanced settings. |
| **Pacing that cannot stall** | The host advances rounds when the room is ready. A fallback timer advances the game if people lose track of time. |
| **v1 is the core loop** | Ship the end-to-end party night with one flagship theme. Scoring, print mode, props, and monetization are tracked, not blockers. |

---

## 3. Roles and information boundaries

### People

| Role | Who | Responsibilities |
| --- | --- | --- |
| **Host** | The person throwing the Ruse | Creates the party, picks the theme, shares the invite, optionally sets advanced settings, starts check-in / the party, triggers rounds, and can manually check in late guests. The host can play too and must not receive spoilers. |
| **Guest** | Anyone invited | Opens the invite link, RSVPs, receives a role brief at the deadline, checks in on arrival, plays in person, and votes at the end. |
| **Player** | A checked-in guest. The host can play and, if checked in, is dealt in as a player. | Receives the secret deal at party start and participates in rounds, missions, accusation, and the vote. |
| **Murderer** | Exactly one player, assigned at party start | Knows they are the murderer once the game starts. Receives tailored diversion / lie objectives. Wins by avoiding a majority vote. |
| **Innocent** | Every other player | Does not know who the murderer is. Receives a mischievous, character-motivated side quest. The innocents (the general public) win if they correctly vote out the murderer. |

There is one murderer in the v1 design. Do not assume multiple killers unless a later playtested theme explicitly requires it.

### Who may know what, and when

This secrecy split is a hard product requirement. Architecture must enforce it in data access, notifications, and UI—not only in copy.

| Information | Before RSVP deadline | After RSVP deadline, before party start | After party start | After reveal |
| --- | --- | --- | --- | --- |
| Theme / party details / invite | Host and invited guests | Same | Same | Same |
| Character name, short bio, personality / acting cues, costume guidance | Hidden | Each RSVP'd guest sees **their own** brief | Same, plus play continues from that identity | May be discussed after the reveal |
| Whether the player is the murderer | Hidden from everyone, including the host | Still hidden from everyone | Each player privately learns **their own** alignment. The murderer knows they are the murderer. | Revealed |
| Starting personal clue | Hidden | Hidden | Each player privately sees their own clue | May be discussed / revealed as part of the solution |
| Personal mission | Hidden | Hidden | Each player privately sees their own mission | Optional to discuss after the game |
| Group assignment | Hidden | Hidden | Assigned players see their group | Not secret after assignment, but the app should not need to broadcast other groups' private clues |
| Group clue drops | Hidden | Hidden | Delivered to the relevant group each round | Part of the evidence trail |
| Solution (killer, motive, means, opportunity) | Hidden from host and guests | Hidden | Hidden, except the murderer knows they did it | Revealed after the vote |
| Other players' private clues, missions, and alignments | Hidden | Hidden | Hidden unless a player chooses to share in conversation | Reveal may summarize the solution |

**Host-specific rule:** the host never sees spoilers in the default product. Host controls (start party, advance round, manual check-in, end vote) must work without exposing the mystery solution or any player's secret deal.

**Guest-specific rule:** a guest sees only their own brief, and later only their own deal, plus group information that belongs to their assigned group.

**Late-add rule:** a guest added after the RSVP deadline can still receive a role brief through a **flex slot** without rewriting the core mystery.

**No-show rule:** murderer, clues, and missions are **not** assigned until check-in closes and the party starts. People who RSVP'd but never check in are not dealt into the live game.

---

## 4. End-to-end user experience and timeline

Default path, in order. Advanced settings may change deadlines, round count, and (later) physical-prop mode. They must not be required to throw a Ruse.

```text
Host setup → Invite & RSVP → RSVP deadline: role brief reveal
    → Night of party: arrival check-in → Host starts party: secret deal
    → Round 1 → Round 2 [→ optional Round 3] → Final accusation & vote → Reveal
```

### Step 1 — Host setup

1. Host creates an account.
2. Host picks a mystery theme.
   - v1 starts with **1 polished theme**. Theme #1 is leaning toward an **Après-Ski Chalet ("Snowed In")** setting.
   - The content plan expands to **3 refined, playtested themes**. A **1920s Speakeasy** is the likely Theme #2.
3. Host may optionally open advanced settings:
   - RSVP deadline (default: **2 days before the party**; host-customizable)
   - Round count (**2–3**; default **2**)
   - Future: physical prop mode
4. Host receives a **shareable invite link**.

Default host flow must not require:

- Choosing a fixed guest count
- Reading the solution
- Assigning characters by hand
- Configuring rounds, groups, or clue logic

Account creation is required for the host. Guest account requirements are an open design question (see [§8](#8-open-technical-and-product-design-questions)); the product intent is a Partiful-style low-friction invite, not an App Store install wall.

### Step 2 — Invite and RSVP

1. Host shares the invite link (text, group chat, email, or any channel the host already uses).
2. Guests open the link and RSVP **before the RSVP deadline**.
3. The invite experience should feel like a party invite: what the event is, when and where, and a clear RSVP action. It should not dump game mechanics or spoilers.

Guests who have not RSVP'd by the deadline do not receive a role brief in the normal path. Late adds after the deadline are handled in Step 3.

### Step 3 — Pre-party role brief reveal (at RSVP deadline)

When the RSVP deadline hits, **all RSVP'd guests** receive their **role-playing brief**:

- Character name
- Short bio
- Personality / acting cues
- What to wear (costume guidance)

Purpose: build hype in the days before the party. Guests can plan a costume and start getting into character.

**Crucial secrecy split at this stage:**

- Nobody knows if they are the murderer.
- Nobody receives clues.
- Nobody receives missions.
- The host does not receive a spoiler packet.

**Late adds after the RSVP deadline** must be accommodated cleanly via **flex slots**, without rewriting the core mystery. A late add should be able to receive a character brief that fits the theme. The live deal (alignment, clues, missions) still waits until party start and is based on who actually checks in.

### Step 4 — Arrival check-in (night of the party)

Guests check in when they arrive.

Intended check-in methods to support in the product design:

- Guest-initiated check-in from their phone (for example, tapping a notification)
- Location-based check-in as a possible assist
- **Manual check-in** by the host (or an equivalent host control) for guests who are running late but still want to be dealt into the game, so they do not hold up the start

Check-in exists because the live roster is what the engine deals against.

**No-shows are handled cleanly** because murderer, clues, and missions are assigned only after check-in closes and the party starts:

- The engine adapts to the **actual checked-in roster**.
- It uses **flex characters** and **multi-route clue graphs**.
- It pushes updated instructions to players' phones.

A guest who RSVP'd and received a role brief, then no-shows, simply is not in the live deal. The remaining players still get a solvable mystery.

A latecomer who is manually checked in before the deal can still be included. The exact cutoff—whether a latecomer can join after the secret deal—is an open product question (see [§8](#8-open-technical-and-product-design-questions)). v1 must at least support manual check-in **before** party start so late arrivals do not stall the room.

### Step 5 — Party start (secret deal)

When the host starts the party, **every checked-in guest privately receives**:

1. **Secret alignment:** `innocent` or `the murderer`. The murderer knows who they are once the game starts.
2. **Starting personal clue:** designed as a **half-fact**.
3. **Personal mission:**
   - Innocents: a mischievous side quest
   - Murderer: tailored diversion / lie objectives
4. **Group assignment:** used to break up larger parties and create alliances and misplaced trust.
   - Example: for 10 players, **2 groups of 5**
   - Optional / adaptable for smaller groups

The deal is private. The app must not show one player's alignment, clue, or mission to anyone else, including the host.

After the deal, players should be able to put the phone down and start talking.

### Step 6 — Rounds (default: 2 rounds, customizable 2–3)

During each round, players:

- Mingle
- Interrogate each other
- Trade information **in person**

**No screen sharing.** Clues are shared conversationally, in players' own words. The product should discourage or refuse "show them your phone" as the intended way to play. A player may choose to lie, withhold, or paraphrase; that is part of the game.

**Host-triggered pacing with backup timer:**

- The host triggers the next round from their phone when the room is ready.
- A fallback timer exists so the game never stalls if people lose track of time.
- Timer duration defaults are an open design question; the requirement is that a timer exists and can advance the game without host action.

**Group clue drops:**

- Each round, groups receive a **shared clue**.
- A group clue is a reframed or complementary piece of evidence that pairs with individual half-fact clues.
- The drop nudges the room closer to the truth.
- Players still decide whether and when to reveal what they know.
- **Pacing research:** round and group drops are one place to test anti-speedrun pacing. See [Anti-speedrun pacing](#anti-speedrun-pacing-open-game-design-and-playtesting-focus).

Round loop:

```text
Round begins
  → players talk in person
  → group clue drop (timing within the round is a design detail; the drop belongs to that round)
  → host taps "next round" OR backup timer fires
  → next round, or final accusation if this was the last round
```

Default is **2 rounds**. Host may customize to **3**. v1 must support host-triggered advance plus backup timer for this 2–3 round range.

### Step 7 — Final accusation and reveal

After the final round:

1. Players make their cases based on gathered evidence.
2. The group holds a **fluid final vote**. The vote should not be overly rigid. The product needs a way to capture the outcome, but the social accusation is the point; do not over-formalize the room into a silent app ritual unless playtests demand it.
3. The app reveals the solution.

**Win conditions (v1):**

| Outcome | Winner |
| --- | --- |
| The murderer **avoids a majority vote** | **The murderer wins** |
| The guests **correctly vote out the murderer** | **The general public (guests) win** |

Exact ballot UX (named vote vs. host-confirmed room decision, who counts toward the majority, abstentions, ties) is an open design question. The v1 rule to implement against is: the murderer wins if they avoid a majority vote; the innocents win if the murderer is correctly voted out.

After the reveal, the party can talk through clues, missions, and who was lying. v1 does not require scoring.

### Timeline summary

| When | What guests receive | What stays secret |
| --- | --- | --- |
| Invite / RSVP | Party invite | Everything about roles and the mystery |
| RSVP deadline | Own role-playing brief (name, bio, acting cues, costume) | Alignment, clues, missions, solution |
| After deadline, before party | Same brief; late adds get flex-slot briefs | Alignment, clues, missions, solution |
| Arrival | Check-in confirmation | Alignment, clues, missions, solution |
| Party start | Own alignment, starting half-fact clue, mission, group assignment | Other players' secrets; full solution |
| Each round | Own continued private info; group clue drop for own group | Other groups' drops until players share them in person; solution |
| After final round | Vote / accusation flow | Solution until reveal |
| Reveal | Solution and win/loss | — |

---

## 5. Core game mechanics and hybrid mystery engine

### Hybrid scenario design

Ruse sits **between hardcoded and fully generative**.

| Approach | Why it is not enough |
| --- | --- |
| Completely hardcoded script | Cannot scale smoothly across guest counts, late adds, or no-shows. |
| Purely freeform LLM-generated mystery | Hard to keep tightly balanced, funny, and logically solvable. |

The engine is built around:

- **Structured theme templates**
- **Adaptable core vs. flex roles**
- **A parameterized clue graph**

A theme is authored content with a known solution and a designed evidence structure. Runtime logic adapts that structure to the party that actually happens. Generation or AI assistance, if used at all, is a supporting tool for personalization or variation inside those constraints—not the source of truth for solvability.

### Build the solution first

Authoring and runtime generation both follow the same order:

1. **Solution first:** killer, motive, means, and opportunity.
2. **Then distribute facts** across:
   - individual starting clues
   - later individual or group evidence as the theme requires
   - group clue drops

The room should be able to reconstruct the solution from conversation by the end of the night. The app is not a quiz with a hidden answer key that no combination of clues can reach. How much of that graph is available at Round 1 start, and how much noise sits in the graph, is an open pacing question. See [Anti-speedrun pacing](#anti-speedrun-pacing-open-game-design-and-playtesting-focus).

### Multi-route clue graph and solvability

The clue graph must support **multiple routes** to the murderer.

Requirements:

- More than one path of combined facts should be able to identify the murderer.
- **Every critical fact has redundancy**, so losing a guest or having a quiet player never breaks solvability.
- The graph is **parameterized** by the checked-in roster: which roles are in play, which clues were dealt, and which group drops will fire.
- After adapting to no-shows or a smaller/larger checked-in set, the remaining dealt clues plus scheduled group drops must still leave at least one complete route to the solution, and preferably multiple routes.

A useful design test: if one player never speaks, or one RSVP'd guest never arrives, can the remaining players still solve it by combining what they have once the intended evidence is in play? If the answer is no, the graph is too brittle.

Anti-speedrun pacing must not weaken this guarantee. Withholding clues or adding noise is only useful if the mystery is still solvable, through multiple routes, after the room has the evidence it is supposed to have.

### Anti-speedrun pacing (open game-design and playtesting focus)

This is an **open game-design and playtesting research focus**, not a locked solution.

Players are meant to be somewhat guarded with their clues. That social friction may not be enough on its own. In **smaller groups**, or in any room with near-perfect information sharing, players could solve the mystery almost immediately and end the party early.

The product goal is to keep the night going long enough for interrogation, missions, and accusation. The exact mechanism is still to be tested. Two main levers to playtest:

1. **Staged clue-graph completeness across rounds.** Withhold decisive linking clues until Round 1 or Round 2 drops, especially for smaller groups. Round 1 starting clues would then be for narrowing suspects, testing alibis, and uncovering contradictions, while the linking evidence arrives later.
2. **Controlled clue noise / red herrings.** Mix ambiguous or non-decisive clues into the graph so even full sharing requires deduction rather than instant elimination.

These levers can be tested separately or together. Party size is a likely tuning input: smaller groups may need stricter staging, more noise, or both. Playtests should decide the mix.

Whatever mix wins:

- The mystery must remain **logically solvable**.
- **Multi-route solvability and redundancy** still apply once the intended evidence is in play, so a no-show or quiet player cannot break the night.
- Noise must create deduction work. It must not make the true route unreachable or unfairly punish careful players.
- Architecture should be able to represent both levers: clue unlock timing by round and party size, and clues that are ambiguous or non-decisive without being required for the solution.

A useful playtest probe: if every player immediately pooled every clue currently in hand, could the room prove the murderer with little deduction? If yes, try more staging, more controlled noise, or both, then retest.

### Core roles vs. flex roles

Themes need two kinds of characters:

- **Core roles:** carry essential story structure and critical facts. The mystery still makes sense if the party is at the low end of the supported range, as long as core coverage is preserved by the adaptation rules.
- **Flex roles / flex slots:** absorb extra guests and late adds. Flex characters belong in the theme and can hold redundant or complementary facts, side texture, and missions. Adding or removing a flex character must not require rewriting the core mystery.

Late adds after the RSVP deadline are assigned through flex slots. No-shows are handled by dealing only the checked-in roster and re-routing facts through the remaining core/flex graph and group drops.

The supported player-count range for the flagship theme is a content and design decision that must be stated explicitly before implementation (minimum and maximum checked-in players). Architecture should treat player count as an input to the engine, not as a host-selected constant.

### Half-fact clues

Individual clues are **incomplete on their own**.

A half-fact becomes useful when combined with:

- another player's clue, or
- a group clue drop

This is the main social engine of the night:

- Players have a reason to talk.
- Players have a reason to withhold.
- No single phone screen contains the solution.
- The murderer can muddy a half-fact without being the only person in the room with a motive to be cagey.

Clue text should be written so a player can **say it in their own words**. It should not depend on showing a screenshot.

### Group assignments and group clue drops

For larger parties, players are split into groups (example: 10 players → 2 groups of 5). Groups create:

- Alliances
- Misplaced trust
- A smaller circle in which a shared clue can land

For smaller groups, assignment is optional or adapted (for example, one group, or no split). The engine must not require a group split that leaves the party unplayable.

Each round, each group receives a shared clue that reframes or complements individual half-facts. Group clues are shared with that group; they are not automatically public to the whole room. Whether and when a group tells the rest of the party is a player decision.

Group drops are also a candidate vehicle for anti-speedrun pacing: later linking evidence, controlled noise, or both. Which mix to use is a playtesting question.

### Mischievous side-quest missions

Missions keep the room socially even:

- **Innocents** receive character-motivated, mischievous side quests. Everyone feels slightly shady and has a reason to act suspiciously.
- That creates **natural cover for the murderer** without making innocent missions feel like unfair sabotage of the mystery.
- **The murderer** receives tailored diversion / misdirection missions: lie objectives and actions that help them avoid a majority vote.

Missions are personal and private. Completing them is part of the fun of playing a character. v1 does not need to score mission completion.

Mission design constraints:

- An innocent mission must not require that player to know who the murderer is.
- An innocent mission must not make the mystery unsolvable (for example, by forcing destruction of the only copy of a critical fact).
- A murderer mission should create suspicion and confusion, not give the murderer a second hidden win condition in v1.

### One murderer, private alignment

At party start, exactly one checked-in player is the murderer. That player is told. Everyone else is innocent and is not told who the murderer is.

The murderer still has a character, a clue, a mission, and possibly a group. They play the same social game, with extra knowledge and extra diversion goals.

### Host pacing

The host is the room's timekeeper, not the game master of the mystery.

- Host starts the party (which triggers the secret deal).
- Host advances rounds when the room is ready.
- Backup timer prevents a stall.
- Host can manually check in a late guest before the deal.
- Host should see operational state: who has RSVP'd, who has checked in, which round is active, whether the timer is running. Host should not see alignments, clues, missions, or the solution.

### Conversation rules the product should reinforce

- Share clues in your own words.
- Do not pass the phone around as the way to "show evidence."
- You may withhold or spin what you know.
- The goal of talk is to assemble half-facts into a case before the final vote.
- Talk should require deduction. Instant elimination from a full dump of starting clues is a pacing failure to test against, not the intended night.

---

## 6. v1 MVP scope vs. v2 and future roadmap

### v1 — bare-bones MVP

v1 focuses **strictly on the core loop, end to end**, with **1 flagship hybrid theme**.

In scope for v1:

| Area | v1 requirement |
| --- | --- |
| Host setup | Account, theme pick (1 flagship theme), shareable invite link. Advanced settings may include RSVP deadline and 2–3 rounds if cheap; they must not block the default path. |
| Invite and RSVP | Guests open the link and RSVP before the deadline. |
| RSVP deadline reveal | Role-playing brief only: name, bio, acting cues, costume. No alignment, clues, or missions. |
| Late adds | Flex-slot accommodation without rewriting the core mystery. |
| Check-in | Arrival check-in plus **manual check-in** for late guests. |
| Roster adaptation | Deal against the checked-in roster using flex characters and multi-route clue graphs; push updated instructions to phones. |
| Secret deal | Alignment, starting half-fact clue, personal mission, group assignment when applicable. |
| Rounds | Default 2 host-triggered rounds, customizable to 3, with backup timer. |
| Group clue drops | Shared group clue each round. |
| Anti-speedrun pacing | Open playtesting focus: staged clue-graph completeness, controlled clue noise / red herrings, or both. v1 should be able to try these levers; it should not freeze one rigid recipe before playtests. |
| Play constraint | In-person, conversational clue sharing; no screen-sharing as the intended mechanic. |
| Host secrecy | Host can play; host never sees spoilers. |
| Finale | Fluid final accusation and vote; majority-vote win conditions; reveal. |
| Content | 1 polished, scalable, adaptable theme. Theme #1 is leaning toward an Après-Ski Chalet ("Snowed In") setting. |

v1 success means a host can throw a real party and a room can play the mystery from invite through reveal without the host seeing spoilers and without the night collapsing when someone no-shows or arrives late.

### v2 and future ideas — track, do not block v1

These are real product ideas. Design the v1 model so they can be added later. Do not make them prerequisites for the MVP.

#### Per-round secret guesses and scoring

Players privately guess who the murderer is on their phone each round. They earn points, revealed after the fact, for early correct guesses. This also gives players a natural reason **not** to blurt out the solution immediately.

#### Mission bonuses and end-of-night achievements

Points for completing missions, group participation, and fun post-game awards.

#### Print / no-phone fallback mode

Printable role sheets and sealed round envelopes, for parties that want the mystery without phones.

#### Advanced host physical prop mode

Optional list of simple physical props to buy or hide ahead of time.

#### Rule variations

Playtest variations such as:

- Individual guessing vs. group voting
- Light competitive group scoring

#### Monetization

Pay-per-party packs vs. host subscription.

#### Theme catalog growth

After the flagship theme is playtested, create 1–2 more flexible theme plans and compare how slight rule variations perform with real playtesters. Target: **3 refined, playtested themes**.

Theme direction, not locked:

- **Theme #1:** leaning toward an **Après-Ski Chalet ("Snowed In")** setting. Strong seasonal hook and an effortless dress code.
- **Theme #2:** likely a **1920s Speakeasy**.

### Explicitly out of scope for v1

- Fully generative mysteries with no authored clue graph
- Host-facing spoiler tools / game-master console that reveals the solution
- Required physical props
- Required scoring, achievements, or per-round ballots
- Print mode
- Payments

Web vs. native client strategy is an open architecture question, not a v1 product cut. Whatever client is chosen, guest invite friction must stay close to a Partiful-style shareable link.

---

## 7. Requirements and constraints for architecture

This section is for the first-round technical design. It states what the system must be able to do. It does not prescribe frameworks, databases, or vendors.

### Product constraints

1. **In-person party.** The live game assumes co-presence. Remote play is out of scope.
2. **Phone as private channel.** Each player needs a private view. Shared-screen play is not the design.
3. **Guest friction must stay low.** The invite is a link. Evaluate any design that asks guests to install an app against Partiful-style zero-install sharing.
4. **Host is a player.** Authorization and UI must support a host who also holds a secret role.
5. **No fixed guest count at setup.** Player count is discovered through RSVP and finalized at check-in, within a theme's supported range.
6. **Phase-gated secrets.** Role briefs, secret deals, round drops, and the solution unlock at different times. Leaking across phases is a product bug.
7. **Anti-speedrun pacing is researchable.** The engine and content model must be able to test staged clue unlocks and controlled clue noise. Neither lever is locked as the v1 recipe. Solvability and redundancy still apply once the intended evidence is in play.
8. **House-party networks are unreliable.** Spotty Wi-Fi and distracted guests are normal. The night cannot depend on perfect connectivity at the exact second of a clue drop, but the design still needs a credible delivery path.
9. **One flagship theme in v1, catalog later.** Content structure must support additional themes without rewriting the party lifecycle.
10. **Future print mode.** Content should be representable as discrete briefs, clues, missions, and round packets.
11. **Future monetization.** Host account and party objects should be able to gain entitlement later.

### Functional capabilities the system must support

**Party lifecycle**

- Create party, select theme, set optional deadline and round count, mint invite link
- RSVP before deadline
- Lock RSVP, issue role briefs
- Accept late adds into flex slots
- Open check-in, record guest check-in, allow manual check-in
- Close check-in / start party, run roster adaptation, issue secret deal
- Run 2–3 rounds with host advance and backup timer
- Issue group clue drops
- Collect a final vote outcome and reveal the solution

**Mystery engine**

- Load a theme template
- Map RSVP'd guests to core and flex roles for briefs
- After check-in, adapt the live cast to checked-in players
- Assign exactly one murderer
- Deal half-fact clues, missions, and groups
- Support playtesting of staged clue unlocks by round and party size
- Support playtesting of controlled clue noise / red herrings
- Guarantee multi-route solvability for the dealt graph once the intended evidence is in play
- Schedule group drops that complement dealt half-facts

**Privacy and access**

- Per-player secret payloads
- Host operational views without spoilers
- No cross-player read of private clues, missions, or alignment before reveal

**Notifications / messaging**

The product needs reliable delivery for at least:

- Invite links (may be host-shared rather than system-sent)
- RSVP confirmation
- RSVP-deadline role briefs
- Arrival check-in prompts
- Party-start secret deal
- Round / group clue drops
- Reveal

Which of these are push, SMS, email, or in-app is an open decision. The requirement is that guests actually receive the time-critical beats.

### Suggested party state machine (requirements view)

Names can change. The states and transitions cannot be skipped without breaking the secrecy split.

```text
draft
  → inviting            host has link; guests can RSVP
  → rsvp_locked         deadline hit; role briefs issued; late adds use flex slots
  → check_in_open       night of party; guests check in; host can manually check in latecomers
  → in_progress         host started party; secret deal issued; rounds running
  → voting              final accusation / vote
  → revealed            solution and winners shown
```

Required transition rules:

- Role briefs may be issued only at/after RSVP lock, and must not include alignment, clues, or missions.
- Secret deal may be issued only when the party starts, and only to checked-in players.
- Round clues may be issued only during `in_progress`, to the correct audience.
- Solution may be issued only at reveal.
- Manual check-in must be possible for late guests so the start is not blocked; whether check-in can still add a player after `in_progress` begins is undecided and must be called out in the design.

### Conceptual content model (not a schema)

The first-round design should propose a real schema. The product needs at least these concepts:

- **Theme:** title, premise, tone, supported player range, round structure, costume/world guidance
- **Solution:** killer role, motive, means, opportunity, reveal text
- **Role:** core vs. flex, name, bio, acting cues, costume guidance, mission templates for innocent vs. murderer
- **Fact:** a unit of truth in the solution graph
- **Clue:** a half-fact or group drop that expresses one or more facts, with audience (player, role, or group) and unlock phase/round
- **Clue graph:** routes from dealt clues + group drops to the solution; redundancy metadata for critical facts; optional staging metadata for later unlocks and party-size gating
- **Decisive linking clue:** a clue that completes one or more solution routes; a candidate to withhold until a later round drop
- **Noise / red-herring clue:** an ambiguous or non-decisive clue that adds deduction work without being required for the true solution
- **Party:** host, theme, schedule, deadline, round count, invite link, state
- **Guest / player:** RSVP status, check-in status, assigned role, private deal
- **Round:** index, timer, host-advance, group drops issued

AI-assisted personalization, if proposed, must sit on top of this authored structure. It must not be the only record of who the killer is or why the mystery is solvable.

### Non-functional constraints to evaluate

- **Correctness of secrecy** over cleverness of generation
- **Idempotent phase transitions** (deadline job runs twice; host double-taps start; guest opens the link on two devices)
- **Roster changes** close to start time
- **Clock / timer authority** (whose clock advances the round)
- **Auditability for playtests** (what was dealt, without exposing that audit to the host during play)
- **Cost of messaging**, especially SMS
- **Abuse and spoiler risk** (forwarded screenshots, host inspecting network traffic, guessable invite links)

---

## 8. Open technical and product design questions

First-round technical architecture should evaluate these questions and recommend answers. Do not treat any option below as already chosen.

### 8.1 Web app vs. native app

Decide the client strategy for host and guests.

Evaluate:

- **Guest install friction.** Partiful-style zero-install link vs. App Store / Play Store download. Guests are party invitees; install friction can kill RSVP and check-in.
- **Host experience.** The host needs reliable controls on the night of the party. Does that require a native app, or is a mobile web host view enough?
- **Push notifications vs. SMS.** Native apps make push easier; mobile web push is uneven across platforms. SMS reaches people without an install and has cost and compliance overhead.
- **Offline / spotty Wi-Fi reliability at house parties.** What must work if the venue network is poor? Cached private briefs? SMS fallback? Native local storage?
- **Cost and speed to v1.** One web codebase vs. native clients vs. a hybrid.
- **Future print mode** does not decide the client, but the live client should not be the only place content can be rendered.

The recommendation should state the v1 client for guests and for the host separately if those answers differ.

### 8.2 Messaging and notifications (SMS / email / push)

Decide how Ruse reliably delivers:

- Invite links
- RSVP-deadline role briefs
- Arrival check-in prompts
- Party-start secret deal
- Round clue drops
- Reveal

Evaluate:

- Which events are host-shared vs. system-sent
- Push vs. SMS vs. email vs. "open the same invite link again"
- **SMS cost** at party scale (one host, many guests, several beats per night)
- **Carrier / A2P compliance** tradeoffs for application-to-person SMS in the US and any other launch markets
- What happens if a guest never opts into notifications
- Whether time-critical night-of messages need a fallback channel
- Spoiler risk in notification previews (a lock-screen preview must not reveal alignment, clues, or that someone is the murderer)

v1 needs a delivery plan that works for a real party, even if the long-term channel mix changes.

### 8.3 Real-time game orchestration and check-in

Design the live-night control plane.

Evaluate:

- The party **state machine**: pre-party → RSVP lock → check-in → active rounds → vote → reveal
- Who is allowed to trigger each transition
- **Latecomer manual check-in** and the cutoff for being dealt in
- **Dynamic roster pivoting** when checked-in count differs from RSVP count
- How updated instructions are pushed to phones after adaptation
- Host-triggered round advance vs. **backup timer** authority, clock source, and what happens if the host is offline
- Concurrent actions: two devices, double start, timer fire at the same moment as host advance
- Whether guests need a live connection during rounds or can fetch the current private state when they open the app
- How the final vote is captured without making the accusation overly rigid
- How reveal is synchronized so the murderer is not outed by a partial UI update

The design should include the state machine, the check-in rules, and the failure cases for a house party.

### 8.4 Hybrid mystery engine data model

Propose a schema and runtime approach for:

- Theme templates
- Core vs. flex roles
- Facts, half-fact clues, and group clue drops
- Clue graphs and **multi-route solvability checks**
- **Anti-speedrun pacing levers:** staged clue unlocks by round and party size; controlled clue noise / red herrings
- Parameterization by checked-in roster
- Late-add flex slots that do not rewrite the core mystery
- Mission templates for innocents vs. the murderer
- **AI-assisted personalization**, if any: what it may rewrite (names, flavor, costume color) vs. what it must never invent (solution, critical facts, win conditions)

The design should answer:

- How a theme author encodes redundancy
- How the engine proves, or at least checks, that a dealt game is solvable once the intended evidence is in play
- How content authors can toggle staged unlocks, party-size gating, and noise clues for playtests without rewriting the theme
- How group count and group membership are chosen from player count
- How the flagship theme's min/max player counts are represented
- How content can later be exported to print packets without a second authoring system

### 8.5 Additional product questions the architecture should not silently assume

These are undecided. Call them out; do not bury a choice.

| Question | Why it matters |
| --- | --- |
| Do guests need accounts, or only a magic invite link? | Friction vs. returning to a private brief across devices |
| If the host plays, are they dealt in exactly like any other checked-in guest? | Product intent is that the host can play and never sees spoilers; confirm deal, check-in, and vote treatment |
| What is the supported player range for the flagship theme? | Engine parameterization, group rules, flex-slot count |
| Can a latecomer join **after** the secret deal? | Mid-game roster changes are much harder than pre-start manual check-in |
| What are default round length and backup-timer duration? | Pacing and host UX |
| How is the final vote collected? | App ballot vs. host confirmation of a room vote; ties; abstentions |
| What happens on a tie? | v1 win conditions say majority; ties need a rule |
| Are group assignments shown as named teams, and can players see who is in other groups? | Alliances vs. secrecy |
| When in the round does the group clue drop fire? | Immediately at round start vs. mid-round vs. end of round |
| How should anti-speedrun pacing work? | Open playtesting focus. Test staged clue-graph completeness across rounds, controlled clue noise / red herrings, or both. Smaller groups and open-sharing rooms are the stress cases. |
| If staging is used, when do decisive linking clues unlock, and how strict is gating for smaller groups? | Candidate lever: withhold linking clues until Round 1 or Round 2 drops |
| If noise is used, how much ambiguity is fun deduction vs. unfair confusion? | Noise should force deduction even under full sharing, without making the true route unreachable |
| What identity does a guest use (phone, email, display name)? | Invites, check-in, notifications |
| Is location-based check-in in v1 or only tap-to-check-in plus manual check-in? | Permissions, privacy, false check-ins |
| How are costume / brief updates handled if a late add changes nothing vs. if a no-show would have been a core role? | Briefs go out before the live deal; briefs must remain valid after adaptation |

### 8.6 Anti-speedrun pacing

This is an open game-design and playtesting question, not a locked mechanic. See [Anti-speedrun pacing](#anti-speedrun-pacing-open-game-design-and-playtesting-focus).

Evaluate and playtest:

1. **Staged clue-graph completeness across rounds:** withhold decisive linking clues until Round 1 or Round 2 drops, especially for smaller groups.
2. **Controlled clue noise / red herrings:** mix ambiguous or non-decisive clues into the graph so even full sharing requires deduction rather than instant elimination.

The architecture should be able to try either lever, or both, without rewriting the party lifecycle. Solvability and redundancy remain required once the intended evidence is in play.

---

## 9. Content and playtest plan

Build and playtest **1 mystery theme** first, with scalable adaptable roles.

Initial theme direction:

- **Theme #1** is leaning toward an **Après-Ski Chalet ("Snowed In")** setting. It is a strong seasonal hook, and the dress code is effortless.
- **Theme #2** is likely a **1920s Speakeasy**.

Then:

1. Create **1–2 more flexible theme plans**.
2. Compare how **slight rule variations** perform with real playtesters.
3. Refine toward **3 playtested themes**.

Playtests should specifically stress the product claims:

- Host can play without seeing spoilers
- Guests can play from a link with low friction
- Role briefs at the RSVP deadline create hype without leaking the murderer
- No-shows and late manual check-in still produce a solvable night
- Half-fact clues cause conversation rather than screen-sharing
- Anti-speedrun pacing: small groups or open sharers should not solve the mystery immediately. Compare staged clue-graph completeness, controlled clue noise / red herrings, and combinations of the two
- Whatever pacing mix is used, the mystery remains solvable, with redundant routes, once the intended evidence is in play
- Innocent missions create cover without making the mystery unfair
- Two rounds are enough; three rounds are optional
- Majority vote and reveal feel clear
- The room can finish the game even if someone is quiet

Anti-speedrun pacing is part of flagship-theme playtesting, not a v2-only idea. Capture which lever, or which mix, kept the night going without making the mystery unsolvable.

Rule variations to compare later (v2 / playtest track, not v1 blockers):

- Individual guessing vs. group voting
- Light competitive group scoring
- Per-round secret guesses

---

## 10. Glossary

| Term | Meaning |
| --- | --- |
| **Ruse** | The product; also the party itself ("throwing a Ruse"). |
| **Theme** | A curated murder mystery pack: premise, roles, solution, clue graph, missions, costume guidance. |
| **Role-playing brief** | Pre-party packet issued at the RSVP deadline: character name, bio, acting cues, costume. No alignment, clues, or missions. |
| **Core role** | A character that carries essential story structure for the theme. |
| **Flex role / flex slot** | An adaptable character used to absorb extra guests or late adds without rewriting the core mystery. |
| **RSVP deadline** | When RSVP closes and role briefs go out. Default: 2 days before the party. Host-customizable. |
| **Check-in** | Night-of confirmation that a guest is present and will be dealt into the live game. |
| **Manual check-in** | Host (or equivalent) action that deals in a late guest so the party can start. |
| **Secret deal** | Party-start private delivery of alignment, starting clue, mission, and group assignment. |
| **Alignment** | `innocent` or `murderer`. Assigned at party start, not at RSVP. |
| **Half-fact clue** | An incomplete personal clue that becomes meaningful when combined with another clue or a group drop. |
| **Group clue drop** | Shared evidence issued to a group during a round. |
| **Mission** | Private side quest. Innocents get mischievous character objectives; the murderer gets diversion / lie objectives. |
| **Clue graph** | The structured map of facts, clues, and routes that make the mystery solvable. |
| **Anti-speedrun pacing** | Open playtesting focus: keep small groups or open sharers from solving the mystery immediately. Candidate levers are staged clue-graph completeness and controlled clue noise. |
| **Staged clue-graph completeness** | Candidate pacing lever: withhold decisive linking clues until later round/group drops, especially for smaller groups. |
| **Decisive linking clue** | A clue that completes a solution route. A candidate to withhold until a later round drop. |
| **Clue noise / red herring** | An ambiguous or non-decisive clue mixed into the graph so full sharing still requires deduction rather than instant elimination. |
| **Multi-route solvability** | The requirement that more than one combination path can reach the murderer, with redundancy on critical facts, once the intended evidence is in play. |
| **Backup timer** | Fallback round clock that advances the game if the host does not. |
| **Majority vote** | v1 public win condition: innocents win if they correctly vote out the murderer; the murderer wins by avoiding that majority. |
| **Print / no-phone fallback** | Future mode using printable role sheets and sealed round envelopes. |

---

## Document status

This README is the product source of truth for Ruse at the start of technical design. Implementation, stack selection, and vendor choices come after the open questions in [§8](#8-open-technical-and-product-design-questions) have been evaluated. If a later design decision conflicts with the secrecy split, in-person play, host-as-player rule, multi-route solvability, or v1 core loop, the conflict should be treated as a product change, not an implementation detail. Anti-speedrun pacing remains an open playtesting focus: staged clue unlocks, controlled clue noise, or both.
