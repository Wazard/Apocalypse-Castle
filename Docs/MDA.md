# Apocalypse Castle — MDA Analysis

**Asymmetric 3v1 · Survivors (isometric bullet-haven / base-building) vs. Invader (a body that plays an RTS)**

Version 0.2 — design intent, not a specification. For the buildable spec, see [GDD.md](GDD.md).

---

## 0. How to read this document

MDA (Hunicke, LeBlanc & Zubek, 2004) splits a game into three layers:

| Layer | What it is | Who authors it |
|---|---|---|
| **Mechanics** | The rules, data, and actions — what the code does | Designer, directly |
| **Dynamics** | The run-time behaviour that emerges when players meet the mechanics | Nobody. It emerges. |
| **Aesthetics** | The emotional response in the player | The player experiences it |

The designer builds left-to-right. The **player experiences it right-to-left** — they feel the aesthetic, and only later notice the rules that caused it.

So this document is written **backwards**: we start from the feelings we're promising, derive the dynamics that produce those feelings, and only then specify mechanics. Any mechanic that can't trace a line back to a target aesthetic is a candidate for deletion — which, for a solo developer, is the most valuable thing this document does.

> **The one-line design brief:**
> *Three people fortify a dying castle against something that is not sending an army — it is growing one out of itself, and it is already touching the far wall.*

---

## 1. Target Aesthetics

Using LeBlanc's eight kinds of fun. Apocalypse Castle deliberately targets **different aesthetics for each side** — that's what "asymmetric" actually means, and it's stronger than most asymmetric games attempt, because the two sides are also playing different *genres*.

### 1.1 Survivors — primary aesthetics

| Rank | Aesthetic | What it feels like here |
|---|---|---|
| 1 | **Challenge** (obstacle course) | "The wall won't hold. It won't hold." |
| 2 | **Fellowship** (social framework) | "Go, I'll hold them — get the relic home." |
| 3 | **Sensation** (sense-pleasure) | The screen-filling crunch of a horde breaking on a fresh palisade. Fire taking hold in wet flesh. |
| 4 | **Discovery** (uncharted territory) | Pushing into unmapped fog knowing something is already there. |
| 5 | **Fantasy** (make-believe) | The last three defenders of a doomed keep. |

**Named target emotion: dread.** Not fear — *dread*. Fear is a jump scare; dread is the knowledge that something is coming, that it is bigger than last time, and that you cannot see how much bigger.

### 1.2 Invader — primary aesthetics

| Rank | Aesthetic | What it feels like here |
|---|---|---|
| 1 | **Expression** (self-discovery) | *You designed that monster, and you grew it out of yourself.* It has your name on it. |
| 2 | **Challenge** (obstacle course) | A hard allocation problem with a thinking opponent inside it. |
| 3 | **Fantasy** (make-believe) | You are not commanding the apocalypse. **You are the apocalypse.** |
| 4 | **Sensation** | Watching your own flesh crawl across a map you are eating. |
| 5 | **Submission** (pastime) | The RTS flow-state: grow, allocate, produce, repeat. |

**Named target emotion: cold appetite.** The Invader should never feel like they're chasing. They should feel like they're *digesting*.

### 1.3 Shared — the aesthetic both sides are promised

**Mastery / power growth.** Both sides must feel measurably stronger at minute 20 than at minute 2 — but the *shape* of the growth differs, and that difference is the engine of the whole match:

- **Survivors grow in spikes.** A weapon evolution, a completed wall, a rescued teammate. Sudden, visible, celebratory.
- **The Invader grows by accumulation.** Territory eaten, Mass consumed, the cap creeping upward. Quiet, compounding, terrifying.

> **This is the central dramatic tension of the game.** The Survivors' step-function eventually loses to the Invader's accumulation. The entire match is a race to reach the Awakening *before the curves cross*. Every mechanic in this game exists to make that crossing point legible, tense, and contestable.

---

## 2. The Aesthetic Contract

What each seat is *promised*, and therefore what a bug report of "this isn't fun" actually means.

**A Survivor is promised:**
1. My death is my fault, or my team's — never the dice's.
2. I can always see the threat coming, even if I can't see its scale.
3. My specific role is needed. The team is worse without *me*, not just without *a third player*.
4. Losing a fight costs me something recoverable. There is always a way back.
5. **I can hurt him.** Not just his soldiers — *him*.

**An Invader is promised:**
1. My cleverness is the primary weapon, not my APM.
2. What I built is *mine* — recognisably, expressively mine.
3. I can lose. I can be burned, severed, starved, and made to panic.
4. I never wait with nothing to do.
5. **My body is my board.** Every decision is a decision about what to become.

**Both are promised:** the last five minutes are the best five minutes.

---

## 3. The Two Central Design Problems

### 3.1 SOLVED: where dread comes from

An earlier draft of this design had the Invader as a disembodied commander, and identified a serious problem: Dead by Daylight, Evolve and Predator all generate dread from a *body* — a silhouette at the edge of the light. A god-view commander has no face, and nothing replaces it by default.

**The living body solves this completely, and better than a monster-avatar would have.** Dread now has three physical, on-map sources:

**Encroachment.** The Invader's body is *literally visible, spreading terrain*. Survivors watch flesh creep across ground they were farming ten minutes ago. The horror is cartographic and continuous: *the safe part of the map is smaller than it was, and it is smaller now than when I started this sentence.*

**Authorship.** Because the Invader designs their Brood, every horde is signed. Survivors learn to read their opponent: *"He's gone all armour again."* / *"Those are new."* An unfamiliar silhouette cresting a hill is a genuine information shock.

**Attrition.** Corpse consumption (§5.4) doesn't just kill you — it makes him *permanently bigger*. Dread becomes arithmetic: *he is two bodies larger than he was, and one of them was mine.*

Critically, the body also delivers what a disembodied commander never could: **the Survivors can attack the Invader himself.** That upgrades the entire relationship from "survive his output" to "fight him." See D3 below.

### 3.2 UNSOLVED: making the Mass Cap a real decision

> **The Mass Cap is the best idea in this design and the one most likely to fail.**

The Invader has a hard ceiling on total body Mass, allocated across three sinks (§5.2). This is meant to produce meaningfully different Invaders — the sprawling strangler vs. the compact beast.

**It fails if any of the following are true:**

- One allocation is strictly better, and every match converges to the same shape
- The optimal ratio is knowable in advance, making it a build order rather than a decision
- The player can't *see* their allocation clearly enough to reason about it
- Reallocating is so cheap that commitment is meaningless, or so expensive that a wrong early call ends the match

**Design requirements that follow from this:**

1. **Each sink must dominate in a different situation.** Sprawl wins slow maps and long games. Organs win tech races. Brood wins fights *right now*. If one is always correct, the system is decoration.
2. **The Survivors' behaviour must change the correct answer.** A turtling team should punish Brood investment. An aggressive raiding team should punish thin Sprawl. **The right allocation must depend on the opponent** — this is what makes it a decision instead of a formula.
3. **The allocation must be a single, always-visible, glanceable UI element.** Not a menu you open. The Invader should feel the shape of their own body at all times.
4. **Reallocation must be possible but taxed.** Resorption returns less Mass than was invested, and takes time. Wrong calls hurt; they don't end you.

**Playtest check:** show two experienced Invaders the same map state and ask what they'd do. **If they answer the same way, the cap has failed.**

---

## 4. Dynamics We Are Trying To Cause

Dynamics can't be coded — only invited. These are the emergent behaviours the mechanics must make likely.

| # | Desired dynamic | Serves |
|---|---|---|
| D1 | **The Splitting Decision** — the team must be in two places at once and cannot be | Fellowship, Challenge |
| D2 | **The Read** — Survivors infer his shape from what they see and pre-counter it | Discovery, Challenge |
| D3 | **The Cut** — Survivors sever a tendril and isolate everything beyond it | Challenge, Mastery, Catharsis |
| D4 | **The Allocation** — the Invader commits Mass and must live with the shape it makes | **Expression**, Challenge |
| D5 | **The Tightening** — the playable map shrinks as the body spreads | Dread, Sensation |
| D6 | **The Sacrifice Play** — one Survivor knowingly trades their life for the objective | Fellowship, Narrative |
| D7 | **The Comeback Window** — a losing side is given one visible, contestable chance | Challenge, Drama |
| D8 | **The Signature** — the Invader develops a recognisable personal style across matches | Expression |
| D9 | **The Panic Resorption** — the Invader tears down part of themselves to survive the next four minutes | Expression, Drama |

### 4.1 The dynamic that saves the design: The Cut (D3)

The greatest structural risk in this game is that **the two sides play parallel games that never touch**. Survivors sit in a castle fighting spawned units; the Invader plays a base-builder against a timer. Neither actually opposes the other — they oppose each other's *output*. That's a co-op wave-defence game with a human wave-generator, and it will feel hollow in both seats.

**The living body is the fix, because it is a target.**

The body is contiguous. Sprawl grows outward from the Core, Organs can only exist on Sprawl, and everything depends on connection. So a Survivor strike team that burns through a narrow tendril at a chokepoint **severs everything beyond it** — Organs go dormant, income stops, and the Invader must either fight to reconnect or resorb the lost tissue at a loss.

This single mechanic produces:

- A reason for Survivors to *leave the castle and attack* (defeats turtling)
- A reason for the Invader to defend *terrain*, not just objectives
- Map topology that matters — chokepoints become strategic geography for both sides
- The single most cathartic moment available to a Survivor team
- A skill ceiling: knowing *which* tendril to cut is deep, readable expertise

**Combined with the corpse economy (§5.4), it means Survivors have two standing reasons to be on the offensive.** Guard both.

---

## 5. Mechanics

Each mechanic is listed with the dynamic it invites and the aesthetic it ultimately serves. **If a mechanic below cannot name its aesthetic, it should not be built.**

### 5.1 Survivor mechanics

| Mechanic | Dynamic | Aesthetic |
|---|---|---|
| Auto-firing primary weapon; player controls only movement | Positioning-as-skill; readable under packet loss | Sensation, Challenge |
| 2–3 **manual actives** (placed traps, aimed blasts, barriers) | Skill expression, clutch moments | Expression, Challenge |
| In-match weapon levelling & evolution on pickup | Growth in visible spikes | Mastery |
| **Hard asymmetric roles** (Warden / Reclaimer / Bulwark) | D1 Splitting Decision | Fellowship |
| Resource gathering at map nodes, carried home | D1, D5 — forces exposure | Challenge, Dread |
| Base building: walls, braziers, turrets, gates | Spatial authorship, sunk-cost defence | Expression, Challenge |
| **Fire, ward-braziers, and severing** — anti-body tools | D3 The Cut | Mastery, Catharsis |
| Downed → revive → corpse → resurrect chain | D6 Sacrifice Play | Fellowship |
| Fog of war; the body visible at all times through fog | D5 Tightening | Dread |

### 5.2 Invader mechanics — the body

The Invader is a single organism. Everything they have is *part of them*.

| Mechanic | Dynamic | Aesthetic |
|---|---|---|
| God-view camera over their own body | Cold, distributed predation | Fantasy |
| **Mass Cap** — a hard ceiling on total body size | D4 The Allocation | **Expression**, Challenge |
| **Sprawl** — spreading flesh: territory, vision, income | D5 Tightening | Fantasy, Sensation |
| **Organs** — structures, grown only on Sprawl | Tech and production commitment | Challenge |
| **Brood** — detached creatures, built from **chassis + mutations** | D8 Signature, D2 The Read | **Expression** |
| Contiguity requirement — everything connects to the Core | D3 The Cut | Challenge, Vulnerability |
| **Resorption** — reclaim Mass at a loss | D9 Panic Resorption | Expression, Drama |
| Corpse consumption **raises the Mass Cap permanently** | Attrition dread | Fantasy, Mastery |
| Core growth/damage raises/lowers the Cap | Gives Survivors a strategic target | Challenge |

#### The three sinks

All Mass sits in one of three places. This is the game's core strategic axis, running from *strategic* to *lethal*:

| Sink | Buys | Wins when | Vulnerable to |
|---|---|---|---|
| **Sprawl** | Territory, vision, income rate, reach | The match goes long | Fire, severing, ward-braziers |
| **Organs** | Tech tier, production rate, special functions | You need a capability spike | Raids; dormant if severed |
| **Brood** | Living creatures, right now | You need force on a point immediately | Being killed — Mass is *gone* |

> **The essential tension:** Mass in Sprawl and Organs is *stored* — recoverable, working for you, but passive. Mass in Brood is *spent* — it acts immediately, and when those creatures die, that Mass is destroyed. **Every unit the Invader sends to die is a piece of themselves they chose to burn.**
>
> This single relationship gives the Invader something no conventional RTS has: attacking always costs them body. It makes their aggression feel like a *decision about self*, and it makes a failed assault genuinely devastating rather than merely inefficient.

### 5.3 The two Survivor answers to a body

Because the Invader is terrain, Survivors need verbs that fight terrain:

| Verb | Tool | Effect | Counterplay |
|---|---|---|---|
| **Burn** | Fire (any role) | Fast, cheap, temporary — Sprawl regrows | Regenerative mutation; wet ground |
| **Deny** | Ward-brazier (Warden only) | Permanently prevents regrowth in a radius | Expensive; static; can be destroyed |
| **Sever** | Sustained damage at a chokepoint | Isolates everything beyond: Organs dormant, income stopped | Invader thickens key tendrils with Mass |
| **Raid** | Direct assault on Organs or Core | Destroys stored Mass; Core damage lowers the Cap | It's deep in his territory and he lives there |

**Severing is the crown jewel.** It should be hard, deliberate, and require the team to commit — and it should feel like surgery.

### 5.4 The corpse economy

The Survivors' bodies are the Invader's most valuable resource, because they're the only thing that raises his ceiling.

```
Survivor at 0 HP
        │
        ▼
   [ DOWNED ]  ── teammate revives (fast, in place) ──► back up, life not spent
        │
        │ bleed-out timer expires
        ▼
   [ CORPSE ]  (a physical object on the ground)
        │
        ├── teammate carries corpse home ──► resurrect at Castle (slow, costs Materials)
        │                                    ► one life spent
        │
        └── Brood Hauler drags it back into the body
                    │
                    ▼
            [ CHARNEL ORGAN ]  ── Survivors raid and recover it ──► resurrect as above
                    │
                    │ consumption timer expires
                    ▼
            LIFE PERMANENTLY DESTROYED
            + INVADER'S MASS CAP PERMANENTLY RAISED
```

**Why this earns its complexity — it produces five dynamics at once:**

1. **It gives Survivors a second reason to attack.** (D3) Alongside severing.
2. **It gives the Invader a reason to commit Brood.** Trading efficiently at range raises no ceiling; he must physically take bodies and hold ground.
3. **It makes attrition compounding and dreadful.** Each Survivor consumed doesn't just reduce the team — it *permanently enlarges him*. The two curves bend toward each other with every death.
4. **It makes the Charnel Organ the tensest object in the game.** A raidable location with a visible countdown, deep in hostile flesh.
5. **It creates the game's best stories.** "We got him back with four seconds left."

**The trap to avoid:** a snatched player must never be a spectator. The recovery path must be *always live* — which is precisely why the Charnel Organ is a raidable place on the map and not an abstract counter in the UI.

---

## 6. Degenerate Dynamics — the anti-patterns to watch

Every asymmetric game dies to one of these. Naming them now means you can playtest *for* them instead of discovering them after launch.

| # | Failure dynamic | Why it happens | Counter-mechanic |
|---|---|---|---|
| **F1** | **Turtling** — Survivors never leave the castle | Leaving is pure downside | Severing (D3); corpse recovery; resources and relic are off-site |
| **F2** | **Snowball** — one early kill decides the match | Corpse consumption raises the Cap, which wins more fights | Recovery window; Core raiding lowers the Cap; catch-up scaling |
| **F3** | **Kingmaking / benching** — a dead player watches for 15 min | Permadeath in a 3-player team | Downed→corpse chain; 3 lives; recovery always possible; downed players keep camera + ping |
| **F4** | **Parallel play** — the two games never interact | Genre gap | **The body is a target** (D3); contested relic; corpse economy |
| **F5** | **Solved allocation** — one Mass split always wins | The three sinks aren't situational enough | §3.2. Each sink must dominate in a different situation, and Survivor behaviour must change the answer |
| **F6** | **The obvious loss** — both sides know the outcome 10 min early | Accumulation vs. step-function crossing too early | Relic race stays live; Desecration is visible; D7 |
| **F7** | **APM tax** — the Invader wins on clicks, not thinking | RTS microing | Brood AI competent by default; reward allocation over micro |
| **F8** | **Role hostage** — team loses at character select | Hard asymmetric roles | Every role retains baseline competence in all three pillars |
| **F9** | **Sprawl spam** — Sprawl is so cheap the map is flesh by minute 10 | Territory generates income which buys territory | Sprawl cost scales with distance from Core; thin Sprawl severs easily |
| **F10** | **Fire trivialises the body** | Burning is cheap and Sprawl is soft | Fire is temporary; regrowth is fast; permanent denial requires Warden investment |

**F5 and F6 deserve special attention.** F5 is the failure of the game's best idea (§3.2). F6 is structural: a 3v1 where one side accumulates is *inherently* prone to being decided early and then taking ten more minutes to admit it. **The Relic race is your primary defence** — as long as the relic is live and contestable, no lead is safe. Guard that property in every balance change.

---

## 7. Tuning Levers

When something feels wrong, these are the dials — ordered from *cheapest to change* to *most disruptive*.

**Pace**
- Day/night duration ratio · Brood aggression curve · Sprawl growth rate

**Attrition**
- Lives per Survivor · Bleed-out duration · Charnel consumption timer · Resurrect cost · **Cap gain per corpse**

**The Cap (highest leverage, handle carefully)**
- Starting Mass · Cap growth over time · Cap gain per corpse · Cap loss per Core damage · Resorption tax rate

**Sink economics**
- Sprawl cost per tile (and its scaling with distance) · Organ costs · Brood costs · Regrowth rate

**Space**
- Map size · Chokepoint density (**directly controls how viable severing is**) · Distance from castle to nearest node · Relic site count

**Drama**
- Awakening duration · Desecration duration · Relic carry penalty

> **Rules of thumb:**
> - Match feels *flat* → adjust Drama and Space.
> - Match feels *unfair* → adjust Attrition.
> - Every Invader plays the same → adjust **Sink economics**, not the Cap.
> - Touch **the Cap** last. It has the widest blast radius in the game.

---

## 8. How You'll Know It Worked

Playtest instrumentation and post-match questions, mapped to the aesthetics they validate.

| Target | Telemetry signal | Question to ask a playtester |
|---|---|---|
| Dread | Time Survivors spend outside the castle drops sharply after cycle 2 | *"When were you most nervous, and what caused it?"* |
| Expression (Invader) | **Variance in end-of-match Mass allocation across players** | *"What kind of Invader were you this match?"* |
| The Cap works (§3.2) | Two good Invaders, same map state, different plans | *"What would you have done differently?"* |
| Fellowship | Revive/recovery attempts per match ≥ 2 | *"Did anyone do something for you?"* |
| The Read (D2) | Survivor build/active choices shift in response to his shape | *"What was he going to do next?"* |
| The Cut (D3) | **≥ 1 severing attempt per match** | *"Did you ever go after him directly?"* |
| Mastery | Both sides' power metrics rise; curves cross in the final third | *"When did you feel strongest?"* |
| No F4 | ≥ 1 Survivor raid into the body per match | *"Did you ever go on the offensive?"* |
| No F6 | Time-of-perceived-decision vs. actual match end | *"When did you know how it would end?"* |

**The two most important playtest questions:**

> **Ask Survivors: *"Tell me about the Invader."***
> If they describe **a person making decisions** — or better, *a thing with a shape* — the design works. If they describe **a difficulty setting**, it doesn't, and no amount of art, audio, or content will fix it, because the problem is mechanical.

> **Ask Invaders: *"What did you decide to be?"***
> If they can answer in one sentence — *"wide and starving, all Sprawl, I was going to strangle them"* — the Mass Cap is doing its job. If they shrug, §3.2 has failed and the game's best idea is inert.
