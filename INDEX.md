# Abyss — Index

One-page map of the system. Updated as canon evolves.

## Project

Multi-POV grounded epic, GoT-shaped trilogy. All POVs in **Velleth** in books one and two; one Forest-folk POV opens in book two. Sister-port **Hael** off-page, accessed through one POV courier. The world contains two distinct human peoples; the supernatural is regional, ritualized, contested, and never the engine. See `reference/substrate_bible.md` for author-canon; `world/canon.md` for in-world canon. The gap between them is the trilogy's payoff.

**Canon version:** v1.0 (full redesign — 2026-05-06; previous draft archived to `/archive/v0/`)
**POV count:** 0 active / 10 slots provisioned
**Active threads:** 0 (seeded)
**Inbox pending:** see `inbox/capture_log.md`

---

## Concept (one paragraph)

Velleth is an ancient walled city of ~200,000 in a clearing within a continental forest, connected to the coastal port-city Hael by the Iron Road. For 3000 years it has been at low-grade war with the Forest-folk — a different people, physically distinct, linguistically unrelated. For 200 years it has secretly paid a quarterly Tribute of human bodies, drawn from its prison-system the **Underwall**, in exchange for what the city believes is reduced raiding. This year the Tribute was refused. The Iron Road is closing. The king is dying. *Beneath* the cover-up: the Tribute is funeral work performed by the Forest-folk for the city's unmarked dead, which would otherwise feed **the Below** — the world's great anti-grave, beneath the Underwall, that both peoples have been jointly containing for three thousand years. The city has never known.

---

## File map

### Spec
- [CLAUDE.md](CLAUDE.md) — the agent operating system

### Session-start reads (CLAUDE.md §1)
- [INDEX.md](INDEX.md) — this file
- [world/canon.md](world/canon.md) — locked truths, tiered
- [got_tracking/power_map.md](got_tracking/power_map.md) — present faction balance
- [threads/_thread_status.md](threads/_thread_status.md) — active/dormant register
- [characters/_roster.md](characters/_roster.md) — POV slots
- [inbox/capture_log.md](inbox/capture_log.md) — pending captures

### World
- [world/canon.md](world/canon.md) — Tier 1/2/3 in-world canon
- [world/rules_and_physics.md](world/rules_and_physics.md) — the two peoples, magic discretion, the Below
- [world/geography.md](world/geography.md) — Velleth, the Clearing, the Iron Road, Hael, the forest
- [world/factions.md](world/factions.md) — Crown, Wall Houses, Bell Houses, Chantry, Astronomers, Underwall, Hael Council, Forest-folk
- [world/timeline.md](world/timeline.md) — both migrations → war → compact → present
- [world/culture_and_daily_life.md](world/culture_and_daily_life.md) — surface culture (sparse — TBD)

### Characters
- [characters/_roster.md](characters/_roster.md) — 10 POV slots
- `characters/[name]_sheet.md` — one per POV (Want / Need / Wound / Lie / Ghost) — none drafted yet

### Threads
- [threads/_thread_status.md](threads/_thread_status.md) — register
- `threads/thread_[name].md` — one per active thread (none drafted)
- [threads/intersections.md](threads/intersections.md) — collision points

### GoT tracking
- [got_tracking/power_map.md](got_tracking/power_map.md)
- [got_tracking/character_web.md](got_tracking/character_web.md)
- [got_tracking/consequence_chains.md](got_tracking/consequence_chains.md)
- [got_tracking/information_asymmetry.md](got_tracking/information_asymmetry.md)

### Reference
- [reference/substrate_bible.md](reference/substrate_bible.md) — author-canon (the Below, both migrations, what the Forest-folk actually are)
- [reference/survivals_index.md](reference/survivals_index.md) — folk-survivals of substrate in city culture
- [reference/tone_guide.md](reference/tone_guide.md) — registers
- [reference/stakes_ledger.md](reference/stakes_ledger.md) — death-and-cost log

### Inbox
- [inbox/capture_log.md](inbox/capture_log.md) — anti-void

### Sessions
- [sessions/world_lock.md](sessions/world_lock.md)
- [sessions/character_dev.md](sessions/character_dev.md)
- [sessions/thread_weave.md](sessions/thread_weave.md)
- [sessions/consistency_check.md](sessions/consistency_check.md)
- [sessions/scene_forge.md](sessions/scene_forge.md)
- [sessions/power_audit.md](sessions/power_audit.md)

### Archive
- `archive/v0/` — previous draft (wolves / binding / Loom-Wardens / Stilling / Founder concept), preserved as record. Not loaded by session-start protocol.

---

## What's next-session work

Five threads explicitly held open by the user as upcoming work, in roughly this order:

1. **The Below.** Author-canon working hypothesis lives in `reference/substrate_bible.md` §4. Needs to be locked before deep-Underwall scene work.
2. **Forest-folk culture.** Beyond psychopomp organization and three-faction politics, almost everything — kinship structure, daily life, settlement patterns, language family, naming, food, what their winters look like — is open. See `world/factions.md` §Forest-folk and `reference/substrate_bible.md` §3.
3. **Forest-folk motives in detail.** Three-faction structure (Keepers / Returners / Quiet Ones) is locked at high level. Specific grievances, leadership, Returner-strategy beyond the Tribute refusal and road squeeze — TBD.
4. **The Underwall.** Layout, governance, daily life, the Cellarmaster, the prisoner-society, the chirurgeon-pen, the tribute-pens. Sketched in `world/geography.md` and `world/factions.md`. Needs a session.
5. **POV motives.** The 10 slots in `characters/_roster.md` have functions and arcs at structural level; Want/Need/Wound/Lie/Ghost sheets are not drafted. A character-dev pass per POV is the unblock for any scene work.

These are the next work, not loose ends.

---

## Active CLAUDE.md amendments

- **Amendment 1 (§2 Step 0):** weight system — Heavy / Mixed / Light prompts.
- **Amendment 2 (§1):** session-scoped reads. Read once per session.
- **Amendment 3 (§3):** triage cadence — every ~15 turns, surface stale inbox items.
- **Amendment 4 (§13):** file size guardrails.
