# Ruse

**Ruse** is a Partiful-style invite and party-orchestration web app for **in-person murder mystery parties** (and, eventually, other interactive dress-up social deduction nights). A host picks a mystery theme, shares a link (standalone **or** dropped straight into an existing Partiful/group chat), and guests claim a role. On the night of the party, phones stay in pockets except for the highest-signal story beats: each guest's private role, starting clue, side-quest mission, room-wide story beats, and the final vote.

People should be able to say **"throwing a Ruse this weekend"** or **"doing a Ruse"** the way they talk about throwing a party.

This document is the v1 product and architecture brief, updated on Dec 22, 2026 after a 12-agent adversarial review and founder sign-off on its tactical fixes. It captures the **locked v1 decisions**, the **engine-first knowledge-graph design**, the **lean solo-dev deployment baseline**, and the **open questions** still up for review and playtesting. Where a technical or game-design choice is still a candidate, it is marked explicitly.

---

## Table of contents

1. [Product overview and core thesis](#1-product-overview-and-core-thesis)
2. [Design principles](#2-design-principles)
3. [Roles, scaling, and information boundaries](#3-roles-scaling-and-information-boundaries)
4. [End-to-end user experience and timeline](#4-end-to-end-user-experience-and-timeline)
5. [Core game mechanics and engine-first mystery model](#5-core-game-mechanics-and-engine-first-mystery-model)
6. [Theme direction and v1 scope vs. roadmap](#6-theme-direction-and-v1-scope-vs-roadmap)
7. [Architecture, messaging, and zero-spoiler security baseline](#7-architecture-messaging-and-zero-spoiler-security-baseline)
8. [Open questions and trade-offs to review](#8-open-questions-and-trade-offs-to-review)
9. [Content and staged playtest plan](#9-content-and-staged-playtest-plan)
10. [Glossary](#10-glossary)

---

## 1. Product overview and core thesis

### What Ruse is

Ruse exists to make throwing an unforgettable in-person murder mystery **effortless to organize and thrilling to play**:

- The host picks a curated theme and gets a link—either as a **Standalone Invite** or as a **Sidecar Link** pasted directly into an existing Partiful event or group chat.
- Guests join in seconds (no app install, no duplicate RSVP details in Sidecar mode) and receive an immediate **casting tease** (character name, vibe, and dress-code cue)—never clues, missions, or killer alignment.
- Easy cancellation tracking lets guests tap **Drop Out** or hosts tap **Mark Out** anytime, and **nothing is dealt until check-in closes and the host starts the party**.
- At party start, checked-in players privately receive their secret alignment, starting half-fact clue, personal mission, and (at larger sizes) a social circle/booth assignment.
- **Phones progress the story naturally**—delivering the most important private info, flexible round transitions, and a quick secret ballot—without pulling guests out of face-to-face conversation.

### What Ruse is not

- A remote, online, or screen-staring murder mystery.
- An app full of in-game photo scavenger hunts, live feeds, or phone minigames that compete with the room.
- A fully generative "AI invents an unreviewed mystery from scratch at runtime" product.
- A host-as-game-master experience requiring the host to read spoilers or memorize a script *(an optional GM/narrator mode is preserved for future stories)*.
- A fixed-cast boxed kit that breaks when 2 people cancel or a surprise `+1` walks through the door.

### Core thesis

Our working hypothesis (no source found yet; playtests must confirm it) is that murder mystery parties fail in practice because of **logistics, headcount fragility, and information leaks**, not because people dislike the premise:

1. **Frictionless host & guest flow.** Zero app store install. Works standalone or as a Sidecar to Partiful/group chats. Host plays spoiler-free by default.
2. **Engine-first adaptability.** A formal knowledge graph and piece-distribution model built before story prose lets one theme scale cleanly across **8–24 checked-in players** without authoring 24 shallow, isolated characters.
3. **In-person social energy.** Phones deliver the highest-signal beats and get pocketed. The host reads the key moments aloud (opening, round changes, reveal) so the room stays together. Speaker audio can come later if parties miss it.
4. **Solvable, tense, and funny.** Multi-killer templates (with zero Mad-Libs flatness), half-fact clues, and mischievous missions keep everyone talking and scheming—even under attrition or lying.

### Future format breadth & print export

Murder mystery is **v1**. By modeling worlds around generic propositions, holders, phases, liar counts, and ballot predicates (`RulePack`), the same data contract is positioned to host future interactive dress-up formats (**Heists, Traitors/Saboteurs, Scandals**) and **printable sealed-envelope fallback kits** without a second authoring system. Neither is runtime v1 scope.

### Monetization (undecided; do not block v1)

v1 stays free for friends and playtests with zero billing wall. Clean architectural seams (`entitlement_tier` on party records) preserve future options:

- **Free flagship Theme #1** to seed word-of-mouth + **paid Party Pass** (e.g., `$19–$29` for Theme #2+, fresh killer-seed host replays, optional opt-in SMS add-on, or printable PDF heirloom packs)
- **Host subscription** (if frequent/venue hosts emerge)

---

## 2. Design principles

| Principle | Meaning for Ruse |
| --- | --- |
| **Natural phone balance** | Phones aren't banned—they exist strictly to **distribute invites, hold the most important private info, and progress the story**. Cut any feature that keeps guests scrolling instead of talking. |
| **Host can play spoiler-free** | Default host views expose operational state only (RSVPs, cancellations, check-ins, headcount, round reminder, card relink). Never alignment, clues, missions, or the solution. *(Optional GM/narrator mode tracked for later stories.)* |
| **Zero guest-count lock-in (8–24p)** | Engine adapts from 8 to 24 checked-in players using `Seat × Lens` expansion and pre-verified tier templates—no fixed cast required at setup. |
| **Nothing dealt until start** | Alignments, clues, and missions are **never** assigned at RSVP. Guest `Drop Out` + Host `Mark Out` keep headcount clean; ghost RSVPs can't break the game. |
| **Phase-gated secrecy** | Early casting reveals vibe/costume only. Alignment, clues, missions, and the solution unlock strictly by phase, enforced server-side. |
| **Private, speakable clues** | Clues are short, paraphrasable half-facts anchored on concrete sensory/object nouns—never numeric timestamps or screenshot walls. Guests who know the same fact get differently worded cards, and no two private clues match. The killer's card has the same shape, so flashing a screen proves nothing. |
| **Solvable under attrition *and* lying** | Redundancy must survive both silent/absent players (`k` crash faults) and coordinated lying (`b` Byzantine faults). |
| **Authoring-time AI + human review** | AI drafts structured graphs and atomic cards offline; automated linters/solvers verify logic; a human reviews once before publishing immutable static templates. No live unreviewed mystery generation. |
| **Flexible, un-stalled pacing** | Rounds are loose and host-paced (not rigid classroom bells), and timers only remind the host; they never advance a round or close a vote. |
| **Zero-SMS v1** | Web links + 1-tap host copy/share into existing group chats, avoiding A2P 10DLC carrier hoops, TCPA liability, and SMS pumping costs before product-market fit. |

---

## 3. Roles, scaling, and information boundaries

### People & roles

| Role | Who | Notes |
| --- | --- | --- |
| **Host** | Person throwing the Ruse | Picks theme, shares Standalone or Sidecar link, marks cancellations/latecomers, triggers start, advances rounds loosely, approves blind link resets. Can play spoiler-free as a normal Player. |
| **Guest** | Anyone invited | Opens link, joins (or taps **Drop Out** if canceling), gets a casting tease, checks in on arrival. |
| **Player** | Checked-in guest (incl. playing host) | Dealt into a `Seat × Lens` slot at party start with private alignment, half-fact clue, mission, and (when `N ≥ 12`) booth assignment. |
| **Murderer (`culpritId`)** | 1 checked-in player inside a killer-capable Seat | Learns they are the murderer at party start. Receives a `BLUFF_ASSET` cover card shaped exactly like an innocent's clue and diversion mission. Wins if the room fails to convict them. |
| **Accomplice (`accompliceIds[]`)** | **Off at launch at every size.** Later: 1 at `14p+` (whether `21–24p` gets a second is open) | **Day-1 engine/solver parameter (`b = 1 + |accompliceIds|`)**, in the data model from the start, but switched on **only after a one-killer party of 14 or more has worked**. Mafia-style co-conspirator: knows who the Murderer is and shares the guilty side's plot to deflect heat (exact win interaction if voted out instead of the Murderer is finalized in playtest). |
| **Innocent** | Every other dealt player | Does not know the killer. Gets a mischievous, character-motivated side quest and honest half-fact clue(s). Wins by convicting the Murderer. |
| **Gossip / Tabloid Stringer (`GOSSIP`)** | Anyone who arrives after the deal, or before it when no role is free | Never modifies the active clue graph, never killer-eligible, **receives zero ground mystery atoms**. Gets fun, zero-leak social prompts/rumor lines and a cameo moment (e.g., calling out 1 suspect for a brief defense before voting). Excluded from the official ballot denominator. |

### Secrecy matrix (enforced in data access & notifications, not just copy)

| Information | Pre-Party (After Join) | Night-Of Check-In | After Party Start | After Reveal |
| --- | --- | --- | --- | --- |
| Theme premise, date/place, public Casting Wall *(first name, Seat/Lens title, 3-word vibe)* | Host & guests | Same | Same | Same |
| Own private bio, acting cues, dress-code detail | Own guest only | Same | Same | Discussable |
| Alignment (`innocent` / `murderer` / `accomplice`) | Hidden from everyone (incl. host) | Hidden | Own player only *(Accomplice also knows Murderer)* | Revealed |
| Starting half-fact clue / `BLUFF_ASSET` | Hidden | Hidden | Own player only | Discussable |
| Personal mission | Hidden | Hidden | Own player only | Optional |
| Round drops / `PUBLIC_NEWSFLASH` / Booth assignment (`N ≥ 12`) | Hidden | Hidden | Assigned players / room per drop | Part of evidence trail |
| Solution (culprit, motive, means, opportunity, ending) | Hidden | Hidden | Hidden (except guilty side knows role) | Revealed |

**Cancellation & late-add rules:**
- **Guest `Drop Out` / Host `Mark Out`:** Instant status flip on the website so headcount stays accurate even if a guest canceled in Partiful or by text (Partiful provides no automatic sync API for private events).
- **`+1` before the start:** Gets a full role if one is free, since nothing has been dealt yet; otherwise joins as `GOSSIP`.
- **`+1` or latecomer after the start:** Enters immediately as a playable `GOSSIP` role—zero graph rewrite, zero awkward "you can't play."

---

## 4. End-to-end user experience and timeline

```text
Host setup (Standalone /i/<slug> OR Sidecar /s/<slug>)
  → Guest joins & gets instant casting tease (+ 1-tap Drop Out / Host Mark Out)
  → Arrival check-in + host headcount (no GPS)
  → Party start: check-in closes → secret deal (host reads the opening aloud)
  → Loose Round 1 → Loose Round 2 [→ optional Round 3]
  → Open debate → Secret phone vote [→ if tied: defense + revote]
  → Reveal (+ optional post-game debrief / next-party share)
```

### Step 1 — Host setup (two entry modes)
1. Host picks a theme and gets a private host link (a long random token; no email login in v1). Anyone holding that link controls the party, so it is never shared with guests.
2. Host chooses one shareable link mode:
   - **Standalone Invite (`/i/<slug>`):** Full event page (date, location, RSVP, public Casting Wall, dress-code hype).
   - **Partiful / Group-Chat Sidecar (`/s/<slug>`):** Minimal 5-second drop-in link pasted into an existing Partiful event or group chat. Guests enter their first name and get cast immediately—**no re-entering date, time, or address**.
3. Optional overrides tucked away: round count (default **2**, max **3**), loose round-duration reminder.
4. Host gets **1-tap copy/share message cards** to paste into their own group chat (`$0`, uses host's real phone number).

### Step 2 — Join, Rolling Instant Casting & Cancellation Tracking
- Replacing the rigid `T-48h` cutoff, guests who join receive an **immediate** casting tease (Seat + vibe + dress-code cue—**no clues, missions, or alignment**), matching how friends actually RSVP (often in the last 36 hours).
- Public **Casting Wall** shows first name + character title + costume vibe (full acting bios remain private).
- **Cancellations are first-class:** Guests see an obvious **`Can't make it? Drop out`** button on their page; Host Lobby has a 1-tap **`Mark Out`** toggle beside every guest to mirror any Partiful/text cancellation.
- **Zero-install return-to-card:** Each guest receives a private link, plus an optional `.ics` (iOS, personal-calendar warning) / Google Calendar public-only link (Android). There are **no recovery codes**: they are guessable, and rate limits would let someone on the same Wi-Fi lock a guest out. If a guest loses their card, the host taps **Reopen Card** and shows a one-use QR that expires in 5 minutes. The guest scans it on a non-host phone, and the old phone shows "Card moved". The host never sees the card.

### Step 3 — Arrival check-in & host headcount start
- **No GPS / location-based check-in** (fails indoors, scary permission prompts). Guests tap **`I'm Here`** on arrival; Host Lobby groups everyone cleanly into `In Room` / `On the Way` / `Marked Out`.
- **Host headcount:** Guests do not tap Ready. When the room is gathered, the host sees "14 here, 2 missing", confirms or fixes the list, and taps **Start**. The game needs at least 8 players. A 10-second countdown allows an undo.
  - There is no auto-start; it would fire while the host is still cooking.
  - The host can mark someone here if their phone is dead. Anyone not dealt in who turns up later joins as `GOSSIP`.

### Step 4 — Party start (secret deal) & host-read opening
- **Host reads the opening aloud:** a short script on the host's phone sets the crime and the vibe, and ends *"Read it. Pocket it. Glasses up."* Guests may speak a clue, write it down, or ask a friend to repeat it. Nobody is penalised for asking to see a screen, because that would punish Deaf guests and non-native speakers. The same text appears on every guest's phone.
- **Secret deal** issued strictly to checked-in Players: private alignment, **1 short speakable half-fact clue** (`14–22` words, with a spoken fact of at most 14), optional Booth tag (`N ≥ 12`), and personal mission.
  - **Tap to show, tap to hide.** The card hides itself after 20 seconds by default, or 60, 200, or never. The mission arrives with the first card.

### Step 5 — Flexible rounds (default 2, optional 3)
- **Loose, host-paced transitions**—no harsh classroom buzzer forcing mid-sentence cutoffs. Host taps **Next Round** when energy peaks; a reminder appears if a round runs long, but only the host moves the night on.
- Players mingle, interrogate, withhold, or spin in their own words. Differently worded cards and a same-shaped `BLUFF_ASSET` neutralize *"show me your phone."*
- **Round drops:**
  - **Every size (`8–24p`):** exactly **three `PUBLIC_NEWSFLASH` clues** for the whole night, on top of one private clue per player in each of the first two rounds. Announcements are read aloud by the host and shown on every phone. By default one lands in Round 1 and two in Round 2. There are no extra hints: the rest has to come from talking to each other, which gives the murderer a real chance.
  - **`N ≥ 12`:** `3–4p` **Rotating Rumor Booths** add smaller conspiratorial circles. They are for conversation only; the logic never relies on a booth.

### Step 6 — Debate, hybrid vote, tie-break revote & reveal
1. **Open room debate (3–5 min):** Freeform accusations and alibis (`GOSSIP` may get 1 brief spotlight prompt to force a live alibi plea).
2. **Quick secret phone ballot:** Avoids drunk bandwagon collapse and handles large rooms cleanly. *(Candidate to test: shortlist of suspects with ≥2 oral/tap seconds vs. open ballot.)*
3. **Clear winner vs. tie-break revote:**
   - **Clear single leader wins** (replaces strict `>50%` majority, which breaks easily in 16–24p split votes where the killer walks by default).
   - **Only a tie for first triggers a second vote.** The tied suspects each give a brief live defense, followed immediately by a **revote between them**. (Revisit the trigger when accomplices are added.)
   - Second tie → **guilty side escapes**.
4. **Synced Reveal:** Host-read reveal, shown on every phone at the same time, naming the culprit, motive, means, opportunity, and the key turning-point clue (plus any side-scandals exposed for laughs!).

---

## 5. Core game mechanics and engine-first mystery model

Ruse is designed **engine-first**: a generalizable knowledge-graph and piece-distribution layer built before story prose.

### Decoupling Actors (`Seat`) from Users (`Player`): `Seat × Lens`
Instead of writing 24 isolated characters (276 pairwise relationships to audit), each theme defines **8 Core Suspect Seats** (only **28 seat pairs**), expanding organically from 8 to 24 players via three pre-authored Lenses:

| Lens | Active Headcount | Role Relationship | Why It Scales Cleanly |
| --- | --- | --- | --- |
| **Principal (`0`)** | `8–24p` | Named Seat headliner. Only **4 of 8 Seats** are authored as Killer-Capable (rotates across themes). | Human reviewer vets **8 deep arcs**, constant from 8 to 24 players. |
| **Confidant (`1`)** | `9–16p` | Inner-circle tie to the Principal (lawyer, assistant, chef, PR handler), sharing Seat color/aesthetic. | Short delta brief + private leverage secret *against* their Principal. Built-in comedy duo. |
| **Shadow (`2`)** | `17–24p` | Outsider orbiting the Seat (uninvited ex, auditor, disgruntled vendor, estranged cousin). | Knows Seat dirt + 1 cross-Seat vendetta. Keeps player #19 central, never an NPC filler. |

- **No-show safety:** If a Principal cancels, their Confidant/Shadow preserves the Seat aesthetic and witness world. If an entire Seat goes empty, runtime excludes it (if killer-capable) or emits a 1-line `AbsenteeNotice` card (never a dangling reference).
- **Drunk-proof cognitive cap:** Guests track **8 Seats** first, then narrow down *which person inside the guilty Seat* acted.

### Shared Seat Conspiracy (Multi-Killer Without Mad-Libs)
- **Phase-0 Independence invariant:** Public casting briefs are 100% identical regardless of which killer is selected (`∀k₁,k₂ ∈ K: Brief(k₁) ≡ Brief(k₂)`).
- **Any Lens (`0/1/2`) inside a killer-capable Seat can be the culprit**, sampled uniformly over eligible checked-in players who have not opted out (`1/|U_elig|`) so guests can't meta-game *"only Principals kill."*
- **Private villain opt-out:** After roles are cast, everyone is asked the same question: *"Someone here will secretly be the villain. I'd rather not be."* The answer can change until the deal, and nobody else sees it, including the host.
- To avoid flat Mad-Libs prose when a Confidant or Shadow kills, each killer-capable Seat shares **1 physical access object + 1 collective Seat crisis**, paired with **3 crisp 2-sentence per-Lens twist endings** (`4 × 3 = 12` bespoke endings).

### Knowledge Graph (`CEKG-IR`) & `<1 ms` Verifier

Key concepts (exact TypeScript types & CI specs documented in the engineering blueprint):

- **Ground `Atom`s** (`|Atoms| ≤ 192`): finite predicates (`at`, `carries`, `leg_motive`, `refutes`, `micro_has`) tagged by `EpistemicTier` (`HARD_FACT`, `MICRO_TRAIT`, `SOFT_RUMOR`, `BLUFF_ASSET`).
- **Half-fact join operator (`OBS ⋈ KEY`):** Each `OBS` announcement ties an unnamed person `α` to a **concrete sensory/object `joinKey`** (e.g., `"cedar flask"`, `"emerald signet"`), and each private `KEY` rules named people out for that same object. Neither uses exact `HH:MM` timestamps, which rot under paraphrasing.
- **Anti-speedrun via True Red Scandals (UAHs):** Rather than meaningless noise/red herrings (which frustrate players), decoys are **real side-crimes** (forged documents, petty theft, regifted heirlooms) forming unfalsified alternative hypotheses in R1 until Round 2 clues clear them of *murder* while paying off the joke at reveal.
- **Cold-Read Secret Lock-In** *(candidate v1 anti-speedrun lever)*: End-of-R1 silent suspect guess (revealed post-finale only) gives innocents a personal incentive not to dump deductions instantly.
- **Shame-Gated Half-Facts:** Clues paired with an embarrassing personal admission (*"Saw [Seat] in the study—while you were swiping a letter yourself"*) create comedy and perhaps some withholding (unproven). Every line is skippable, and none may involve affairs, bodies, health, identity or money trouble. A past affair is allowed only as fictional backstory, disclosed before joining, with a character nobody is playing.
- **Clue shapes:** Announcements are observations (`OBS`: *"Someone carried the crate crimper upstairs"*). Private clues are keys (`KEY`: *"Neither the appraiser nor the sommelier ever touched the crate crimper"*). A suspect is cleared only by joining the two.
- **No two alike:** Guests never hold the same clue word for word.
  - *The fact stays true.* Each private clue clears its own pair of people (three people once an accomplice is in play). Several guests can clear the same person, but no two cards name the same set.
  - *The small stuff varies.* Voice, wording and harmless scene details (what music was playing, what was spilled) may differ or even clash between guests, as honest memories do. A card may misremember these details, but it must never misstate the names or the object that decide the case.
  - *Why not vary the facts too?* With one killer, a single false clue that clears the killer breaks the case every time. In solver tests on sample cards, true-but-different clues plus three announcements survived up to three silent innocents at every size from 8 to 24.
  - *It helps the murderer.* If clues were copies, the one card nobody else had would expose the killer. When every card is different, theirs does not stand out, and a mismatched detail is not proof of a lie.
- **`BLUFF_ASSET` Structural Parity:** The killer's cover card is `KEY`-shaped like every innocent's card, with the same length range, and never clears its own holder. A blind sort of bluffs and real cards must score near chance before a theme ships.
- **Person-level verifier (`b` liars, `k` silent innocents):**
  - Assume each player in turn is the culprit, run Horn closure, and eliminate on contradiction. Then repeat with every combination of liars and silent guests removed. (Checking the 253 silent pairs alone would test silence, never lying.) The review's prototype took under 1 ms at 24 players.
  - **Booths prove nothing by themselves:** `|g| ≥ k_g + 2·b_g + 1` needs four people for one liar plus one silent guest, so a 3-person booth fails. Each innocent must instead be cleared by at least `b + k` different honest players.
  - **Round 1 gate:** with all Round 1 clues pooled, at least four suspects must remain.
  - *Accepted limit:* one honest guest badly misquoting a clue can still break the logic. The one-killer game relies on people repeating names and objects accurately.
- **Hybrid Static + Live Binding:** CI offline-compiles **person-level tier templates** (`152` with standard Seat filling, before accomplices, because any Lens in a killer-capable Seat can be the culprit; ~2 KB each). Runtime start performs an `O(N)` bijective bind onto checked-in guests + `<1 ms` 5-gate verification (bounded swap-repair or `N-1` fallback only if a full Seat vanished).

### Authoring-Time AI + Single-Pass Human Review Pipeline
One theme totals **`~140` short atomic cards** (`8` briefs, `16` Lens deltas, `16` base half-facts, `40` patch clues, `24` micro-traits, `12` parity `BLUFF_ASSET`s, `12` True Red Scandal hooks, `12` 2-sentence endings):
1. **Automated structural gates (0 human min):** 5-gate verifier across `N=8..24`, Phase-0 independence, red-herring depth check, timestamp regex ban.
2. **Automated AI lints (0 human min):** **Blind-Solver LLM** (adding any one card must not raise the true killer's odds above their starting level; a flat `0.25` limit only equals the odds among four known killer Seats) + **Drunk-Paraphrase Round-Trip** (`extract_atoms(paraphrase(c)) == c.atoms`).
3. **1 Human Review Pass (~8–12 hrs/theme, estimate):** Base brief grid + 4 git-style Killer Delta Diffs + linter-flagged borderline cards + 1 simulated playthrough per killer. Future optional party tweaks (inside jokes, nicknames) sit strictly in isolated `flavorSlots` (zero re-verification).

### Format-Extension Readiness (`RulePack` Contract)
Swapping `Ω`, `b`, `legPredicates`, and `winPredicate` generalizes the exact same data contract to **Heist** (`(u*, hide_loc*)`), **Traitors/Saboteurs** (`{u₁, u₂}`), and **Scandal/Mole** (`u*`) without rewriting the core graph verifier. *(Only the `uint32` murder-mystery runtime ships in v1.)*

---

## 6. Theme direction and v1 scope vs. roadmap

### Theme catalog direction

| Slot | Working Direction | Status & Rationale |
| --- | --- | --- |
| **Theme #1 (Flagship)** | **Knives Out–inspired Collector's Estate Gathering** | **Locked direction (title & story open).** **Ruse** is the app's name. This mystery's own title is undecided; `EVERYTHING MUST GO` is a candidate (trademarks unchecked). An eccentric collector summons an eclectic mix of guests to an upscale estate evening. Asking everyone to dress a notch fancier gives the room cinematic weight—while leaving room for fun contrasting wild-card characters (e.g., skeptical PI, exhausted private chef, shady appraiser, loyal-but-bitter caretaker/nurse, uninvited ex, obsessive archivist, cold-blooded attorney, underground forger). Bridges naturally to future Heist packs. |
| **Theme #2 (Next)** | **Michelin Kitchen / Last Service** *(working title: `LAST SEATING`)* | **Top #2 candidate.** High-tension culinary world (*The Bear × The Menu*)—estate chef can even serve as a subtle universe cameo. |
| **Seasonal Drop** | **Après-Ski Chalet ("Snowed In")** | **Held for winter seasonal pack (Nov–Feb).** Too seasonal/visually muted to be the flagship evergreen theme. |
| **Catalog #4+** | **1920s Speakeasy** | Demoted (heavy boxed-game cliché & costume-prop friction). |

### v1 MVP Scope

| Area | In Scope (v1) | Deferred / Out of Scope (v1) |
| --- | --- | --- |
| **Entry & Invites** | Standalone `/i/<slug>` + Sidecar `/s/<slug>`, instant rolling casting tease, public Casting Wall, 1-tap `Drop Out` + Host `Mark Out`, 1-tap host copy/share | Automated Partiful API sync (unavailable), automated A2P SMS |
| **Check-in & Start** | Tap check-in, host headcount and Start, **deals only after check-in closes** | GPS/location check-in |
| **Engine** | `CEKG-IR` schema, `Seat × Lens` (`8–24p`), `accompliceIds[]` + `b` parameter in model/solver, `4×3` Shared Seat Conspiracy, offline tier templates + `<1 ms` live check, zero-atom `GOSSIP` | Runtime Heist/Traitor/Scandal modes, live unreviewed AI mystery generation |
| **Guilty Scaling** | Engine supports `b=1..3`; **one killer (`b=1`) first at `8–13p`, then at `14p+`**; accomplices switch on later | Accomplices before a one-killer `14p+` party has worked |
| **Pacing & Phone Balance** | Short speakable cards, tap-to-show cards, no two clues alike, three announced clues, `BLUFF_ASSET` parity, loose 2–3 rounds, **host reads aloud**, quick secret ballot + **tie-break defense & revote** | Speaker audio (added later if parties miss it), extra hints, in-game photo-scavenger/camera missions, live Fit-Check feeds during play, complex mid-game rumor markets/currencies, per-round live scoreboards |
| **Host Role** | Spoiler-free playing host by default | Optional Host-as-GM / narrator mode (kept in mind for later stories) |
| **Ops & Extras** | Lean solo-dev web deployment, zero-spoiler security, print-ready IR seam, entitlement seam | Printable PDF renderer, physical props mode, billing/payments, Air-Gapped QR AES reveal (`v1.1`), creator marketplace (`v2/v3`) |

---

## 7. Architecture, messaging, and zero-spoiler security baseline

> [!NOTE]
> The baseline below reflects the first-round solo-dev trade-space study (Dec 2026 verified pricing). Treat specific vendor choices as the **recommended baseline to validate**, not immutable dogma.

### Messaging & Identity Trade-Space Summary (16-Person Party, Verified Dec 2026)

| Channel Mix | Cost / Party | 1 party/mo | 25/mo | 250/mo | 2,500/mo | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Full SMS game (Twilio 10DLC, clean GSM-7) | `$3.54` (`$6.50–8.50` `[est]` w/ emoji/R3) | `$6.19` *(+$19.50 setup)* | `$91.22` | `$896.80` | `$8,867.65` *(+$500 short code)* | **No** (emoji UCS-2 trap + huge cost) |
| Web + 3-Beat SMS (Twilio / Telnyx 10DLC) | `$0.68` / `$0.45` | `$3.33` / `$3.05` | `$19.66` / `$13.85` | `$181.25` / `$123.60` | `$1,712` / `$1,136` | **v2 paid add-on** (`2%` COGS on `$19–$29` pass, guest self-opt-in!) |
| WhatsApp 3-Beat *(Oct 2026: no free 24h window)* | `$0.45` | `$0.45+` | `$11.34+` | `$113.40+` | `$1,134.00+` | Later if UK/EU/LATAM grows |
| RCS 3-Beat (Telnyx US Agent) | `$0.59 + $100/mo` | `$100.59` | `$114.85` | `$248.50` | `$1,585.00` | **No** for lean v1 |
| **Pure Web + Host `sms:` Share** | **`$0.008`** | **`$0.01`** | **`$0.19`** | **`$1.90`** | **`$19.00`** | **v1 Winner** (`$0` A2P, `$0` TCPA risk!) |

- **Why no host-entered SMS invites:** Under US TCPA rules (`$500–$1,500`/unsolicited text; *Capital One* 2025 denied Section 230 immunity on refer-a-friend blasts), typing friends' numbers into Ruse for system-sent texts creates real legal liability. Host-triggered native `sms:` / Share Sheet sends from the host's own number at `$0`.
- **iOS Web Push reality:** Still requires manual *Add to Home Screen* on iOS Safari (~5–15% reach)—treat as bonus only, never as primary wake-up.
- **Identity:** Both hosts and guests use private links holding a random 128-bit token (`/h/<party_id>#k=…`, `/j/<player_id>#k=…`). The server stores only a SHA-256 hash, so a link can be revoked by changing one row. Real browsers store the token and strip `#k=` from the address bar; in-app browsers keep it so guests are not locked out. Lost cards use the one-use QR in Step 2.

### Lean Solo-Dev Stack Baseline
- **Cloudflare Workers + D1 (SQLite) + Static SPA, with polling (approved Dec 22, 2026):** One vendor, one deploy, no WebSockets or Durable Objects in v1. Move to Durable Objects only if D1 p95 latency passes 200 ms on a live Saturday, more than ~150 parties run at once, or a mechanic truly needs under 2 seconds of sync.
  - Compute cost: **`$0/mo`** at 25 parties/mo, about **`$13–15/mo`** at 2,500 (computed worst case, every phone kept open). Buy the `$5` plan before growth: the free daily request limit covers about six worst-case parties.
  - No audio files in Party #1. If speaker audio is added, every party gets the same generic files; a per-killer file would give the killer away by its name, length or size.
- **Spotty Wi-Fi transport:** Phones poll every 10 s while visible (3 s during a vote) and not at all while hidden, and refresh the moment they wake. Offline phones keep the last card, never prefetch a later round, and show "Not sent yet" on an unsent vote.
- **State machine:**
  ```text
  draft → inviting → check_in_open → in_progress → voting → [runoff] → revealed
  ```
  Every change is one guarded database step keyed on `(party_id, epoch)`, so double taps and stale phones cannot advance a party twice. Only the host moves phases (a vote may also close once everyone has voted). Optional `rsvp_locked` state is removed from the default path in favor of rolling instant casting.

### Zero-Spoiler Security Hardening
- **`host_cap ≠ player_cap`:** Playing host uses a separate guest capability through the exact same projection path; `host_cap` only reads operational aggregates.
- **Build-time public/secret R2 split:** `themes/{id}/public.json` (CDN) vs. `themes/{id}/{sha256}/secret_core.json` + per-template files (private Worker binding only); CI greps `dist/client` for secret leakage.
- **No SSR hydration leaks:** Static SPA shell (zero `__NEXT_DATA__` / serialized state).
- **Uniform responses:** Every role gets the same JSON keys and the same number of cards. Responses are `Cache-Control: private, no-store`. (Fixed 4096-byte padding was dropped: the BREACH attack it targeted needs reflected input, which Ruse does not have.)
- **In-app browsers:** Detect IG/iMessage/Gmail WebViews and prompt *Open in Safari/Chrome*. Several sessions may use one link until it is moved.
- **Notification parity:** Byte-identical titles/bodies (`≤30ch / ≤48ch`) across roles; OG previews are always placeholder crests.
- **Role-blind exits:** Leaving looks identical for every role. If the host is told, the guest's clue appears as an "unverified statement"; if they leave quietly, nothing appears. A killer who leaves is never replaced and can still be convicted.
- **Privacy:** Delete guest data within 7 days of the reveal, and tell guests that the database provider's recovery history can hold it for up to 30 more days.
- *Known honest limits:* Revoking a link cannot wipe a card already cached on a stolen phone, and a host determined to peek could use a second browser (detectable, not preventable).

### Conceptual Content Model
`Theme` · `RulePack` · `Seat` · `Lens` · `Atom` · `HornRule` · `ClueCard` · `KillerPatch` (`sharedAccessPool` + `lensTwists`) · `MissionDef` · `GossipDeck` · `DealManifest` (`~300 B`, pinned `themeHash`, bit-for-bit replayable) · `Party` · `Player` · `Round`.

---

## 8. Open questions and trade-offs to review

These remain intentionally open for the next deep multi-angle review swarm and playtests:

1. **Theme #1 specifics:** Title (candidate: `EVERYTHING MUST GO`), collector victim premise, setting, 8 Core Seats, eclectic wild-card lineup, 4 killer-capable conspiracies, and tone calibration (stylish dark comedy vs. sharper noir thriller vs. campy fun).
2. **Exact phone-balance boundary:** Which mechanics earn phone time (Cold-Read Lock-In? Shortlist tapping? Written mission reminder?) vs. stay 100% verbal/room-based?
3. **Accomplice gameplay rules (`14–24p`):** When the room votes out an Accomplice instead of the Murderer, is it *"Wrong Trigger — Guilty side wins"*, or does it reveal the Accomplice and trigger one final vote? Does the Murderer know the Accomplice at start too, or one-way?
4. **Ballot & runoff tuning:** Open shortlist vs. `≥2`-seconds gate; abstentions & dead-battery voters.
5. **Pacing mechanics & anti-speedrun:** Cold-Read Lock-In in v1 vs. v2; loose round lengths & reminder timing; whether three announced clues are right at every size; how far incidental details can vary before guests feel cheated; whether `3–4p` booths at `N ≥ 12` add energy or split the room awkwardly.
6. **Gossip / `GOSSIP` role boundaries:** Exact fun-to-noise balance for late `+1`s so they feel included without distracting from the mystery or cluttering the host.
7. **Post-reveal & growth loop:** What keeps post-reveal fun and shareable *without* turning the party into a phone app? (e.g., minimal post-game summary card, optional crew/next-host handoff).
8. **Reviewed on paper, not yet tested with people:** Accessibility & neurodivergence / loud-room readability, stranger/workplace psychological safety (alcohol/harassment/shame-gated clue boundaries), minors/family/legal/privacy/photo consent, i18n/non-US guests, abuse/trolling on Sidecar name entry, and creator/content authoring ergonomics & burn-out.
9. **Still awaiting a founder decision:** booths from 8 players, the accomplice endgame, and a cap of one or two accomplices.

---

## 9. Content and staged playtest plan

1. **Stage 0 — In-app trial (about 8 friends, `b=1`):** Test the app and the Theme #1 story together, because ease of use is part of the product. Guests join by link, check in, get cards on their own phones and play both rounds; the vote can be a show of hands. A one-page printed sheet exists only as an outage backup.
2. **Stage 1 — Party #1, single-killer live MVP (`8–13p`, `b=1`):** `CEKG-IR`, person-level verifier (with `b` parameterized from Day 1), one complete crime, and minimal web party loop (`Standalone` + `Sidecar`, `Drop Out` / `Mark Out`, tap-to-show cards, flexible rounds, host-read beats, plurality + tie-break revote).
3. **Stage 2 — Grow the same game (`14–24p`, still one killer):** Take Theme #1 to 16 players, then 24. All 24 characters are designed up front, so growth adds content rather than a rewrite. Validate `3–4p` booths and `Gossip` latecomers.
4. **Stage 3 — Accomplice (`14–24p`, `b≥2`):** Once a one-killer party of 14 or more has worked, switch the Accomplice on and test Mafia-style collusion.
5. **Stage 4 — Catalog & monetization validation:** Polish Theme #2 (*Last Seating* — Michelin kitchen) + seasonal Winter drop (*Snowed In*), test optional paid Party Pass / Telnyx opt-in SMS add-on / optional GM mode.

**Core claims every playtest must stress:**
- Phones move the story forward naturally without creating awkward head-down lulls.
- Host plays completely spoiler-free without breaking flow.
- Sidecar join, `Drop Out`, `Mark Out`, and late `+1` `GOSSIP` handle real flaky RSVPs effortlessly.
- Players paraphrase clues rather than flashing phones; `BLUFF_ASSET` parity holds up.
- Anti-speedrun pacing holds even when eager players share openly; zero dead R1 slump.
- Plurality + tie-break defense & revote feels dramatic and fair.
- Every Seat × Lens feels rich and funny—player #19 never feels like an NPC.

---

## 10. Glossary

| Term | Meaning |
| --- | --- |
| **Ruse** | The product and the party itself ("throwing a Ruse"). |
| **Standalone / Sidecar** | `/i/<slug>` full invite vs. `/s/<slug>` 5-second drop-in link pasted into Partiful or a group chat. |
| **Seat × Lens** | Scaling model: 8 core Suspect Seats × 3 Lenses (`Principal`, `Confidant`, `Shadow`) = 8–24 players without 24 isolated bespoke arcs. |
| **Shared Seat Conspiracy** | Each killer-capable Seat shares 1 access object & crisis + 3 short per-Lens endings (multi-killer without Mad-Libs). |
| **Accomplice (`b` param)** | Optional Mafia-style co-conspirator for `14–24p` (`b = 1 + |accompliceIds|`); in the model from Day 1, switched on after a one-killer party of 14 or more has worked. |
| **Gossip / `GOSSIP`** | Drop-in role for post-deal latecomers, or earlier `+1`s when no role is free. Zero ground mystery atoms, excluded from official vote denominator. |
| **Half-fact clue (`OBS ⋈ KEY`)** | Incomplete speakable card anchored on concrete sensory/object `joinKey` nouns. |
| **True Red Scandal (UAH)** | Real non-murder side-crime acting as an Unfalsified Alternative Hypothesis in R1, refuted in R2 with a reveal joke. |
| **Shame-Gated Half-Fact** | Clue paired with an embarrassing personal admission so sharing has social friction and comedy. |
| **`BLUFF_ASSET` Parity** | Killer cover card, `KEY`-shaped like innocent clues, so showing a phone proves nothing. |
| **No two alike** | Private clues are all true and all different: each clears its own set of people, with varied wording and harmless details. |
| **Audio Spine** | Possible later add-on: generic speaker cues. In Party #1 the host reads aloud. |
| **`PUBLIC_NEWSFLASH`** | A true clue announced to the whole room. Exactly three per party at every size. |
| **Rumor Booths** | `3–4p` social mingling circles active at `N≥12` for side clues/leverage. |
| **`CEKG-IR` / `DealManifest`** | Engine-first knowledge graph IR + ~300 B deterministic manifest shared by live UI and future print export. |
| **RulePack** | Config layer (`Ω`, `b`, `legPredicates`, `winPredicate`) letting future formats (Heist, Traitors, Scandal) share the engine contract. |

---

## Document status

Updated Dec 22, 2026 after the 12-agent adversarial review. Folded in: the review's tactical fixes, Cloudflare Workers + D1 with polling, host-read beats, app and story tested together, three announced clues at every size, and no two private clues alike. Decisions still open are listed in section 8. Solver figures come from sample cards, not finished Theme #1 content.
