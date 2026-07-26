# Apocalypse Castle — Game Design Document

Version 0.2 · Solo development · Target: PC (Steam), Early Access

Companion document: [MDA.md](MDA.md) — the *why*. This document is the *what* and the *when*.

> **All numeric values in this document are first-pass tuning starting points, not balance decisions.** They exist so the game can be built and felt. Expect every one of them to change.

---

## 1. At a Glance

| | |
|---|---|
| **Genre** | Asymmetric competitive multiplayer (3v1) |
| **Survivor experience** | 3D isometric bullet-haven · resource gathering · base building |
| **Invader experience** | RTS played *as a living body* — no units you own, only parts of yourself |
| **Setting** | Dark fantasy, grim medieval |
| **Match length** | 25–30 minutes |
| **Structure** | 3 day/night cycles, then an endgame race |
| **Platform** | PC first (Steam). *Not mobile — see §11.4* |
| **Engine** | Unity 6, URP |
| **Team** | Solo |
| **Business model** | Premium or F2P + cosmetics; all gameplay content earnable |

### 1.1 The Pitch

Three survivors hold a dying castle. Somewhere in the wilds is a relic that will wake it — and a woken castle kills what besieges it. They have to find that relic, drag it home, and survive long enough for the stones to open their eyes.

Against them is one player who is not commanding an army. **They are the thing outside the walls.** The Invader is a mass of dark flesh with a fixed capacity, and everything they have — every claimed acre, every growth, every creature — is grown out of their own body and counts against that same total. Spread wide and you strangle the map but have nothing left to strike with. Stay compact and you can field horrors, but you starve.

And they want that relic too.

### 1.2 The Hook

> **Two players, two genres, one map, one objective — and one of the players *is the map*.**

The Survivors play a frantic action game. The Invader plays a cold allocation puzzle about what to *become*. Neither can win by ignoring the other, because the Invader's territory is his flesh — which means the Survivors can burn it, cut it, and sever it.

---

## 2. Fiction

**The Castle** is not a building. It is something enormous and old that was persuaded to hold a shape, a long time ago, in exchange for something nobody wrote down. It has been asleep for centuries and the garrison has been maintaining a corpse. It can be woken. Waking it is not safe — but it is *survivable*, which is more than the alternative.

**The Relic** is the key to that sleep. It was buried away from the castle deliberately, by people who understood exactly what they were locking, and it has spent a long time in the dark being wanted.

**The Invader** has no name and no face. It is a mass of dark flesh that arrived, found the world edible, and began. It does not build — it *grows*. It does not command soldiers — it extrudes them, and when they die that meat is simply gone. It has a ceiling, because everything alive has a ceiling, and the only way it has ever found to raise that ceiling is to eat something that was recently a person.

It wants the relic destroyed, because a woken castle is the only thing on this continent that can digest *it*.

**Tone:** grounded, cold, materially grim. Mud, iron, wet stone, bad weather, and a horizon that is closer than it was yesterday. Not gore-horror; **attrition-horror**. The scariest object in the game is a ledger.

---

## 3. Match Anatomy

### 3.1 Timeline

| Phase | Duration | Survivors | Invader | Pressure |
|---|---|---|---|---|
| **Cycle 1 — Day** | 4:00 | Gather, first walls, scout | First Sprawl, first Organs | Minimal |
| **Cycle 1 — Night** | 2:00 | Hold the gate | Probe defences, gather intel | Light |
| **Cycle 2 — Day** | 4:30 | Push out, 3 relic sites revealed | Expand, Tier-2 growth | Moderate |
| **Cycle 2 — Night** | 2:30 | Real siege begins | First committed assault | Real |
| **Cycle 3 — Day** | 4:00 | Relic located, contested | Fight for map control | High |
| **Cycle 3 — Night** | 3:00 | Everything is on fire | Tier-3 Brood online | Severe |
| **Endgame** | 4:00–6:00 | Awakening **or** counter-attack | Desecration **or** final assault | Terminal |

**Base runtime ≈ 20:00 + endgame ≈ 25–27 minutes.**

### 3.2 Day and Night

**Day** — resource nodes are safe-ish; visibility is long; Brood mostly holds territory rather than pushing. Survivors gather, build, scout, burn back Sprawl, and take ground.

**Night** — Survivor vision radius contracts hard. Braziers and lit structures become the only reliable sight. Brood gain an aggression bonus. **Sprawl grows at double rate**, so the map is measurably smaller at dawn than it was at dusk.

> **Design intent:** day is *your* game, night is *his*. The transition should be dreaded. Give it 15 seconds of warning, a horn, and a lighting shift the player feels in their stomach.

### 3.3 Win Conditions

**Survivors win by:**
- Installing the Relic in the Castle Heart and protecting it through the **Awakening** (5:00).

**Invader wins by:**
- Destroying the Castle Heart, **or**
- Permanently eliminating all three Survivors (all lives consumed), **or**
- Carrying the Relic to a **Desecration Organ** and completing **Desecration** (5:00).

### 3.4 The Relic Race

The relic is **contested, not owned** — either side can hold it. This is the mechanism that keeps a lead from being safe (MDA §6, F6).

| | |
|---|---|
| **Reveal** | 3 candidate sites marked at Cycle 2 Day. Scouting a site confirms or eliminates it. |
| **Carrying (Survivor)** | Movement −25%, actives disabled, position broadcast to the Invader. |
| **Carrying (Invader)** | Requires a **Bearer** Brood — slow, unarmed, expensive in Mass, highly visible, must be escorted. |
| **Dropping** | Dropped on death/kill. Anyone can pick it up. It never despawns. |
| **Installing / Desecrating** | Both take 5:00, both interruptible, both broadcast a permanent map marker to *everyone*. |
| **Interruption** | Progress pauses when contested and decays at 25% rate. It does not reset. |

> **Why the Invader needs a fragile Bearer and a fixed Desecration Organ:** without both, an Invader who grabs the relic at minute 12 simply wins, and the Survivors have no target to attack. The Bearer makes theft a *vulnerable operation* that costs real Mass; the Organ makes the counter-attack a *place you can go*. This is the game's designated comeback window — protect it in balance changes.

---

## 4. Survivor Gameplay

### 4.1 Control & Combat

3D isometric, WASD movement, camera locked to a fixed rotation with a small look-ahead offset.

- **Primary weapon: auto-firing.** The player never aims it. It selects targets by proximity/priority and fires on its own cadence. Movement is the skill.
- **Actives: 2–3, manually used.** Aimed or placed. Traps, blasts, barriers, dashes. This is where skill expression and clutch plays live.
- **No dodge-roll i-frames.** Positioning is the defensive verb. This keeps the game readable under network latency (§8.3).

**Why this split:** auto-attack survives packet loss gracefully — a 90 ms hitch in an auto-firing game is invisible; in a twin-stick game it's a missed shot. It's also dramatically cheaper to tune, which matters at solo scale.

### 4.2 In-Match Progression

Classic bullet-haven loop. Kills drop **Emberdust**, auto-collected in a small radius. Emberdust levels you; each level offers **3 upgrade choices from a pool of 4 weighted by your role**.

- Weapons level 1→5, then **evolve** at max with the right passive equipped.
- Target: ~12–15 level-ups per match. A visible spike roughly every 90 seconds.
- Upgrades reset every match. Nothing here is meta-progression.

### 4.3 Roles

**Hard asymmetric** — each role can do something the others cannot. But every role retains **baseline competence in all three pillars** (fight / gather / build) so a team never loses at character select (MDA §6, F8).

| Role | Owns | Unique verb | Weakness |
|---|---|---|---|
| **Warden** | Fortification & denial | Places **advanced structures**, including the **Ward-brazier** — the only permanent anti-Sprawl tool. Repairs at 3×. | Lowest damage; slow |
| **Reclaimer** | Logistics & scouting | **Relic-sense** (directional ping at range). Carries corpses at full speed. 2× carry capacity. | Fragile; weak sustained DPS |
| **Bulwark** | Violence & severing | Highest DPS and crowd control. **Revives at 2× speed.** Best sustained damage against Sprawl — the team's cutting tool. | Cannot build advanced structures; poor gatherer |

Only the Warden can permanently deny ground. Only the Reclaimer can find the relic quickly. Only the Bulwark can cut a tendril in reasonable time or hold a breach. **A team without one of these feels it.**

### 4.4 Resources & Building

**One gathered resource: Materials.** Spent on structures, repairs, *and* resurrections.

> Deliberately one resource with three sinks. The tension — *do we rebuild the wall or bring him back?* — is worth more than the depth a second resource would add, and costs a fraction of the UI and tuning work.

Nodes are placed **outside** the castle, deliberately, and are **contested** — Sprawl covering a node lets the Invader draw from it too. Safety and income are mutually exclusive.

| Structure | Cost | Notes |
|---|---|---|
| Palisade wall | Low | Blocks Brood; burns |
| Stone wall | High | Warden only; slow to build |
| Gate | Medium | Survivors pass, Brood don't |
| Brazier | Low | Night vision radius; **slows Sprawl growth nearby** |
| Arrow turret | Medium | Warden only; needs line of sight |
| **Ward-brazier** | High | Warden only; **permanently prevents Sprawl regrowth in radius** |

Structures are placed in a build mode with ghost preview and grid snapping. Build time is real — you stand there and it goes up.

### 4.5 Fighting the Body

Because the Invader is terrain, Survivors need verbs that fight terrain. **These are first-class mechanics, not flavour.**

| Verb | Tool | Effect | Counterplay |
|---|---|---|---|
| **Burn** | Fire — any role, cheap, plentiful | Clears Sprawl fast. It regrows. | Regenerative mutation; rain/wet ground |
| **Deny** | Ward-brazier (Warden) | Sprawl cannot regrow in radius | Expensive; static; destructible |
| **Sever** | Sustained damage at a chokepoint | **Isolates everything beyond it** — Organs go dormant, income stops | Invader thickens key tendrils with Mass |
| **Raid** | Assault on an Organ or the Core | Destroys stored Mass. **Core damage lowers his Mass Cap.** | It's deep inside him and he lives there |

**Severing is the Survivors' highest-skill play.** The body is contiguous — Sprawl grows outward from the Core and Organs only survive while connected. Cutting a narrow tendril at a chokepoint therefore strands everything past it. It should be hard, deliberate, require the team to commit, and feel like surgery.

### 4.6 Lives, Downs, and Corpses

Each Survivor has **3 lives**.

```
0 HP → DOWNED (crawl, 45s bleed-out, teammate revive = 5s, no life spent)
     → CORPSE (physical object)
         ├─ carried home → resurrect at Castle (8s, costs Materials) → 1 life spent
         └─ Hauler drags it into the body → Charnel Organ → 90s consumption
                 ├─ raided in time → recovered → resurrect as above
                 └─ consumed → LIFE PERMANENTLY DESTROYED
                                + INVADER MASS CAP +15 PERMANENTLY
```

**Non-negotiable rule: a dead player is never a spectator.** While downed or corpsed, the player keeps a limited camera and a low-bandwidth comms ping, so they can still contribute information. The recovery path is *always* live and *always* on the map.

---

## 5. Invader Gameplay — The Body

The Invader is one organism. They do not own units; they have **parts**. Everything they have is grown from themselves and counts against the same total.

### 5.1 Interface

God-view camera over their own body. Free camera, drag-select, control groups, minimap, growth and Brood-design panels. Fog of war — they see what their Sprawl and Brood cover.

**No hero unit. No avatar to pilot.** Their presence in the world is the body itself: territory, growths, and the creatures they extrude.

### 5.2 Mass — the core system

Two numbers, and the whole game lives between them.

| | |
|---|---|
| **Mass Cap** | The maximum body size. Raised permanently by consuming corpses, growing the Core, and slow passive growth. **Lowered by Core damage.** |
| **Mass** | Current body. Regenerates toward the Cap at a rate set by resource nodes under Sprawl. |

**Every point of Mass sits in exactly one of three sinks:**

| Sink | Buys | Wins when | Vulnerable to |
|---|---|---|---|
| **Sprawl** | Territory, vision, income rate, reach | The match goes long | Fire, severing, ward-braziers |
| **Organs** | Tech tier, production rate, special functions | You need a capability spike | Raids; goes dormant if severed |
| **Brood** | Living creatures, right now | You need force on a point immediately | Being killed — that Mass is *destroyed* |

> **The central relationship:** Mass in Sprawl and Organs is *stored* — it works for you and can be resorbed. Mass in Brood is *spent* — it acts immediately, and when those creatures die, that Mass is gone. **Every creature the Invader sends to die is a piece of themselves they chose to burn.**

**Saturation pressure — an important emergent property.** Income is capped by the Cap. An Invader sitting at maximum Mass is *wasting income every second*. The cheapest way to make room is to spend Brood, and Brood that dies frees capacity that regenerates for free.

> **This means a full Invader is a pressured Invader.** Being at capacity naturally pushes toward aggression rather than passive accumulation — an enormously valuable property in a game that would otherwise reward sitting still. Preserve it.

**First-pass values:**

| | |
|---|---|
| Starting Mass Cap | 100 |
| Passive Cap growth | +2 / minute |
| Cap per corpse consumed | **+15, permanent** |
| Core growth stage | +20 Cap (costs Mass + 60s) |
| Cap lost per Core stage destroyed | −10 |
| Sprawl cost | 1 Mass/tile, **+0.1 per tile of distance from Core** |
| Organ cost | 8–25 Mass |
| Brood cost | 2 (Crawler) – 20 (Bastion) Mass |
| **Resorption tax** | Returns **60%** of invested Mass; Sprawl 5s/tile, Organs 15s |

Distance-scaled Sprawl cost is the primary brake on map-flooding (MDA §6, F9). Far expansion should be a genuine investment, not a default.

### 5.3 Organs

Grown only on Sprawl, and **dormant while severed from the Core**.

| Organ | Function |
|---|---|
| **Core** | The origin. Sets the Mass Cap. Loss = defeat. Can be grown in stages. |
| **Maw** | Draws income from a resource node under Sprawl. |
| **Spire** | Unlocks growth tiers (tech). |
| **Womb** | Produces Brood. Multiple Wombs = parallel production. |
| **Charnel** | Consumes corpses → permanent Cap increase. Raidable. |
| **Desecration Organ** | Relic win condition. Visible to everyone once grown. |

### 5.4 Brood design — the signature system

**This is the Invader's core fantasy and the most important system in the game** (MDA §3.1). They don't pick units from a list. They *assemble* them.

**Chassis** (the body — pick one):

| Chassis | Role | Mass |
|---|---|---|
| **Crawler** | Cheap swarm. Fast, fragile, numerous. | 2 |
| **Brute** | Melee tank. Slow, high HP, breaks structures. | 8 |
| **Spitter** | Ranged. Outranges turrets. Very fragile. | 7 |
| **Hauler** | Corpse retrieval. Unarmed, fast, fragile. | 4 |
| **Bastion** | Siege. Anti-structure only, near-useless vs. Survivors. | 20 |

**Mutations** (0–3 per design, each adds Mass and growth time):

| Mutation | Effect |
|---|---|
| Carapace | +Armour, −Speed |
| Frenzy | +Speed, +Attack rate, −HP |
| Bile | Death explosion, area denial |
| Burrow | Passes under walls; cannot attack while burrowed |
| Gravid | Spawns 2 Crawlers on death |
| Regenerative | Heals out of combat |
| Warded | Reduces projectile damage; no melee benefit |

A **design** is saved as a named template and grown from any Womb. Designs can be edited mid-match, but **re-teching costs Mass and time** — punishing enough that a counter-picked Invader must actually feel the panic (MDA D4), cheap enough that they're never locked into a loss.

> **Player-authored naming.** Let the Invader name their designs, and surface that name in the Survivors' kill feed. *"You were killed by GRANDMOTHER."* This costs almost nothing to build and does more for the Invader's presence than any amount of art. **Do not cut this.**

### 5.5 Growth Tiers (tech)

Three tiers, gated by Spires and Mass. Tier 2 ~Cycle 2, Tier 3 ~Cycle 3. Unlocks chassis, mutations, Organs, and Sprawl upgrades.

**Wide and shallow, not deep** — the Invader should make 6–8 meaningful decisions per match, not 40. This is a 25-minute game, not StarCraft.

### 5.6 Sprawl

Sprawl is the Invader's body extended across terrain. It:
- Grants vision
- Enables Organs (they can only exist on it)
- Draws income via Maws on covered resource nodes
- Slows and lightly damages Survivors standing on it
- Is **visible to Survivors at all times, including through fog**

That last point is deliberate. Sprawl is the game's dread-meter and must be readable from the Survivors' camera at a glance (MDA §3.1).

**Sprawl must be contiguous back to the Core.** This is what makes severing possible, and it's the mechanical basis of the game's best Survivor play (§4.5).

---

## 6. Meta Progression

### 6.1 Roster

Launch target: **6 Survivors (2 per role) + Invader cosmetic/chassis customisation.**

Unlock paths — all three lead to the same content:
1. **Play** — soft currency earned per match, win or lose
2. **Story quests** — multi-match objective chains that also deliver the fiction
3. **Direct purchase** — a time shortcut

> **Hard rule: every gameplay-affecting unlock must be earnable through play.** Paid access is a shortcut only, never exclusive. In an asymmetric competitive game, any hint of pay-to-win is fatal — the accusation alone does the damage, whether or not it's true. This is Dead by Daylight's model and it is the correct one.

### 6.2 Story Quests

Persistent objective chains completed across multiple matches ("Sever a tendril three times", "Win with no permanent deaths"). Each completion delivers a fragment of the fiction and a roster unlock.

Cheap to build — objective tracking plus text — and it converts grinding into narrative. Strong return on effort for a solo developer.

### 6.3 Monetisation

Cosmetics: Survivor skins, Brood chassis skins, **Sprawl colour/texture variants**, Castle banners. **No gameplay effect. Ever.** No loot boxes.

---

## 7. Art Direction

**Constraint first:** this is a solo project. Art direction is a scoping decision before it is an aesthetic one.

- **Stylised, not realistic.** Hand-painted-ish textures, strong silhouettes, low-to-mid poly. Ages well, hides asset weakness, achievable solo.
- **Modular kits.** Castle and terrain from a small tiling kit. One good kit beats fifty bespoke props.
- **Palette discipline.** Survivor world = cold desaturated stone, warm firelight. The body = a single saturated hostile hue that appears nowhere else. If it's that colour, it is him.
- **Sprawl is the most important visual system in the game.** It must read instantly at isometric distance, animate as it grows, show damage and burning states clearly, and make **thin tendrils visually obvious as thin** — because that readability is what makes severing a skill rather than a guess. Budget real time here; it is not decoration.
- **Silhouette is the readability contract.** Chassis must be distinguishable at isometric distance in one glance. Mutations must alter the silhouette visibly — Carapace changes the outline, not just the texture.

**Audio.** The body should be audible: wet, breathing, low. Distant Womb production from off-screen. The horn at nightfall. The unmistakable sound of a Hauler dragging a body away. **And the sound of Sprawl burning should be enormously satisfying** — it is the Survivors' main catharsis.

---

## 8. Technical Design

### 8.1 Stack

| | |
|---|---|
| Engine | Unity 6, URP (already configured) |
| Netcode | **FishNet** + Steam transport (recommended — §8.2) |
| Transport | Steam Networking Sockets (free NAT punch + relay) |
| Horde sim | C# Jobs + Burst. **Not full DOTS.** |
| Horde rendering | GPU instancing / BatchRendererGroup + vertex animation textures |
| Sprawl | Grid/tilemap-backed simulation, **not** individual GameObjects |

### 8.2 Network Architecture

**Server-authoritative, host-based (listen server).**

- Steam Networking Sockets gives NAT traversal and relay **at no hosting cost** — decisive for a solo developer. Dedicated servers later, if the game earns them.
- **The host should be the Invader** — they hold the most simulation state and the largest entity count, which minimises replication. The latency advantage is real but least harmful on the strategy side, where reaction time matters less than decision quality.
- Server owns: Brood positions, HP, all damage resolution, Sprawl grid, Mass, objective state.
- Clients own: their own input and prediction of their own character only.

### 8.3 The Two Hard Technical Problems

**A. The horde.** Bullet-haven enemy counts (200+) meeting 4-player networking.

1. **Do not replicate Brood transforms.** Replicate spawn/despawn/order events plus a shared flow field; clients simulate movement locally from identical inputs. Server sends periodic corrective snapshots for drift.
2. **Never network projectiles.** Spawn locally from a seeded RNG; the server resolves hits authoritatively and replicates only the *outcome*.
3. **Hard cap concurrent Brood** (start at 250 server-side). The Mass Cap conveniently gives you a *design-level* limiter for free — escalate threat, not count.
4. **No Animator components on Brood.** Vertex animation textures with GPU instancing — the single largest performance win available.
5. **Aggressive LOD and culling** outside Survivor cameras.

**B. Sprawl.** A large, continuously-changing, contiguity-checked territory grid replicated to four clients.

1. **Grid-backed, not object-backed.** Sprawl is a 2D tile array with per-tile state. Never a GameObject per tile.
2. **Replicate diffs, not the grid.** Send only changed tiles, batched per tick.
3. **Contiguity via incremental flood-fill.** A full connectivity check every frame is unaffordable. Maintain connected-component IDs and re-run flood-fill only from the edit site when tiles are added or destroyed. **Severing detection is just a component-ID split** — cheap if you maintain it incrementally, brutal if you don't.
4. **Render via a single mesh or shader over the grid**, driven by a texture of tile states. Growth, burning and damage become shader work, not object work.

> Prototype **B** early. It is unusual enough that it deserves a dedicated spike before content depends on it.

### 8.4 Two Interfaces, One Codebase

The Survivor and Invader clients share a world simulation but almost no UI or input code. Build them as **two distinct presentation layers over one authoritative simulation** from the first commit. Retrofitting this separation later is expensive; establishing it early costs almost nothing.

---

## 9. Production Plan

Ordered to keep the game **playable and testable by one person at every single phase.** That constraint drives everything.

### Phase 0 — Combat Feel · offline, greybox
One Survivor, auto-attack, dumb spawner, no netcode, no art. **Exit: it is fun to move and shoot for 3 minutes with programmer art.** If this fails, nothing downstream saves it.

### Phase 1 — The Body · offline
Sprawl grid, growth, contiguity, severing, Mass and the Cap, Organs, one Brood chassis. Driven by a simple script, not a player. **Exit: burning and severing Sprawl is satisfying, and severing visibly hurts the body.**

> This is the technical spike for §8.3B and the design spike for MDA §3.2 at the same time. Do it before anything is built on top of it.

### Phase 2 — The Bot Invader ⭐
Build the Invader as **AI first**, before the human Invader interface exists. Full simulation — Mass allocation, growth tiers, Brood design, corpse hauling — driven by a bot.

> **The most important strategic decision in the plan.** It means:
> - You can playtest the entire game alone from here on
> - The game is shippable as solo/co-op PvE even if PvP never finds a population
> - You need this AI anyway — disconnects, tutorial, practice mode
> - It de-risks the genre's single greatest threat (§10, R1)
>
> Most asymmetric multiplayer games die of empty lobbies. This ordering makes an empty lobby survivable.

### Phase 3 — Vertical Slice · still offline
1 map · 3 Survivors (one per role) · 3 chassis + 4 mutations · full 3-cycle arc · relic race · corpse economy · win/loss. **Exit: a complete match against the bot is genuinely fun and you immediately want another.** Do not proceed until this is true.

### Phase 4 — Netcode
3-player co-op vs. the bot Invader. Solve horde and Sprawl replication against a game already proven fun.

### Phase 5 — The Human Invader
God-view interface, Mass allocation UI, Brood design UI, naming. Now it's 3v1.

### Phase 6 — Content & Meta
Roster to 6, remaining chassis and mutations, story quests, progression, cosmetics, second map.

### Phase 7 — Early Access
Ship with PvE and PvP both viable.

> **Deliberately not scheduled in weeks.** Solo timelines estimated at this distance are fiction. Use exit criteria, not dates.

---

## 10. Risk Register

| # | Risk | Sev | Mitigation |
|---|---|---|---|
| **R1** | **Population collapse** — 3v1 needs 4 concurrent players; asymmetric games queue badly | **Critical** | Bot-first (Phase 2). PvE is a shipped mode, not a fallback. Bots backfill disconnects and short queues. |
| **R2** | **Horde + Sprawl replication cost** | **Critical** | §8.3. Spike Sprawl in Phase 1, horde netcode in Phase 4, both against hard perf budgets. |
| **R3** | **Scope — this is two games** | **Critical** | Shared simulation, two thin presentation layers (§8.4). Cut list (§11.1). Phase gates with exit criteria. |
| **R4** | **The Mass Cap doesn't produce different Invaders** | **Critical** | MDA §3.2. Test explicitly: two good Invaders, same state, different plans. Tune sink economics, not the Cap. |
| **R5** | **Parallel play** — the two sides never meaningfully interact | High | Severing + corpse economy give Survivors two standing reasons to attack. Playtest for raids. |
| **R6** | **Balancing two genres against each other** | High | The bot Invader gives infinite consistent playtests. Instrument from Phase 3. |
| **R7** | **Invader is unfun to lose as** — 1 player, 3 opponents, all the blame | High | They must always be *doing* something. Saturation pressure (§5.2) helps. Test Invader retention explicitly. |
| **R8** | **Severing is either trivial or impossible** | High | Directly controlled by map chokepoint density — a level-design dial, so tune it there first, not in combat numbers. |
| **R9** | **Pay-to-win perception** | High | §6.1. Everything earnable. Communicate loudly and early. |
| **R10** | **Corpse-snatching feels like griefing** | Medium | Recovery always possible; Charnel always raidable; downed players keep camera + ping. |
| **R11** | **Mobile pipeline scope creep** | Medium | Remove the mobile RP config (§11.4). |
| **R12** | **Art asset volume** | Medium | Modular kits, stylised direction, asset store for non-signature content. |

---

## 11. Scope Control

### 11.1 The Cut List

If time runs short, cut **in this order**. Written now, while thinking clearly, so it can be followed later while panicking.

1. Second map
2. Cosmetics beyond a starter set
3. Roster 6 → 4 (one per role, plus one duplicate role)
4. Chassis 5 → 3 (Crawler, Brute, Hauler)
5. Mutations 7 → 4
6. Growth tiers 3 → 2
7. Story quests → simple play-based unlocks
8. Ranked/matchmaking → lobby browser + friends only

### 11.2 Never Cut

These carry the design. Cutting any of them produces a different, worse game — not a smaller one.

- **The Mass Cap and its three sinks** — it is the Invader's entire decision space
- **Sprawl contiguity and severing** — the only thing that makes the Invader attackable
- **The corpse economy raising the Cap** — it is what makes attrition compound
- **Brood design (chassis + mutations)** — the Invader's expressive fantasy
- **Player-authored Brood names in the kill feed** — nearly free, enormous character
- **The relic race being genuinely two-sided** — the sole defence against decided-early matches
- **Hard asymmetric Survivor roles** — without them it's a co-op shooter with extra steps
- **Sprawl visible through fog** — the dread-meter

### 11.3 Explicitly Out of Scope for 1.0

Ranked/competitive seasons · map editor · replays/spectator · voice chat (use Steam's) · console ports · more than 3 Survivors per match · Invader vs. Invader modes.

### 11.4 Kill the Mobile Pipeline

The project currently ships both `PC_RPAsset` and `Mobile_RPAsset` render pipeline configurations. **Delete the mobile pipeline.**

A god-view body-management interface with fog of war, growth menus, control groups and Brood design does not work on a phone, and maintaining a second render path costs real time on every visual feature — including the Sprawl shader, which is the game's most expensive visual system — for a platform this game cannot target. Removing it now is free; removing it in eighteen months is not.

---

## 12. Open Questions

Decisions not yet made. Listed so they're made deliberately rather than by accident.

**About the Mass Cap (highest priority — this is the design's keystone):**

1. **Does Brood Mass return on death, or is it destroyed?** This document assumes **destroyed**, which makes aggression a real sacrifice and creates saturation pressure. The alternative (slow return) is gentler but flattens the decision considerably.
2. **Is the Cap visible to Survivors?** Showing it is enormous strategic information and kills some dread. *Leaning: show Sprawl coverage as a readable proxy; never the raw number.*
3. **Can the Invader exceed the Cap temporarily at a penalty?** A "bloat" state — over-cap for burst power, with bleed damage — would be dramatic and risky. Possibly a Tier-3 unlock rather than a base rule.
4. **Does Core growth compete with the three sinks, or is it separate?** If it competes, raising your ceiling costs present power — a good tension. *Leaning: it competes.*

**Everything else:**

5. **Map count and size at ship.** One large map, or two smaller? Chokepoint density is now a *balance* parameter (R8), so map design carries more weight than usual.
6. **Does the Castle Heart have HP, or must the Invader occupy it?** Occupation creates better final fights than a health bar.
7. **Reconnection.** If the Invader drops at minute 15, does the bot take over mid-match? *(Phase 2 makes this cheap — take it.)*
8. **Voice comms.** Survivor teamwork assumes communication. Is a ping wheel sufficient? *Leaning: it must be — solo-queue has to be viable.*
9. **Free-to-play or premium?** F2P helps R1 (population) enormously and complicates R9 (P2W perception).
10. **Does the Invader get a concede option?** A losing 1v3 lasting eight more minutes is a retention problem (R7).
