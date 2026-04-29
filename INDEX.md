# Abyss — Index

One-page map of the system. Updated as canon evolves.

## Project

Multi-POV medieval fantasy trilogy. All POVs in **Velleth** [TBD: name]. Sister-city **Hael** [TBD: name] visible but never POV. Wolves, binding, buried Founding. See `reference/substrate_bible.md` for author-canon; `world/canon.md` for in-world canon.

**Canon version:** v0.3 (city-lore consolidation pass — 2026-04-28; full architectural and cultural articulation)
**POV count:** 0 active / 10 slots provisioned
**Active threads:** 0
**Inbox pending:** see `inbox/capture_log.md` (Q4, Q10 closed; Q2, S1 partially scoped); naming session is the next bottleneck

---

## File map

### Spec
- [CLAUDE.md](CLAUDE.md) — the agent operating system itself

### Session-start reads (CLAUDE.md §1)
- [INDEX.md](INDEX.md) — this file
- [world/canon.md](world/canon.md) — locked truths, tiered
- [got_tracking/power_map.md](got_tracking/power_map.md) — present faction balance
- [threads/_thread_status.md](threads/_thread_status.md) — active/dormant register
- [characters/_roster.md](characters/_roster.md) — POV slots
- [inbox/capture_log.md](inbox/capture_log.md) — pending captures

### World
- [world/canon.md](world/canon.md) — Tier 1/2/3 in-world canon
- [world/rules_and_physics.md](world/rules_and_physics.md) — Day/Night Rule, traverse arithmetic, the Stilling, binding-craft
- [world/geography.md](world/geography.md) — Velleth, Hael, Cleared Ring, forest, plain
- [world/factions.md](world/factions.md) — Crown, Chantry, Forsworn, Old Observance, hidden Loom-Wardens, Hael
- [world/timeline.md](world/timeline.md) — original peoples → alliance → catastrophe → working → present
- [world/culture_and_daily_life.md](world/culture_and_daily_life.md) — architecture, time, death, taboo, food, dress, music, language, names

### Characters
- [characters/_roster.md](characters/_roster.md) — 10 POV slots
- `characters/[name]_sheet.md` — one per POV (Want / Need / Wound / Lie / Ghost)

### Threads
- [threads/_thread_status.md](threads/_thread_status.md) — register
- `threads/thread_[name].md` — one per active thread
- [threads/intersections.md](threads/intersections.md) — collision points

### GoT tracking
- [got_tracking/power_map.md](got_tracking/power_map.md)
- [got_tracking/character_web.md](got_tracking/character_web.md)
- [got_tracking/consequence_chains.md](got_tracking/consequence_chains.md)
- [got_tracking/information_asymmetry.md](got_tracking/information_asymmetry.md)

### Reference
- [reference/substrate_bible.md](reference/substrate_bible.md) — **author-canon only.** The buried mythic layer (Founding, original peoples, Loom-Wardens, the Stilling). Each fact tagged `knowable-to-Velleth-POV: yes/no/conditional`. Never narrated directly.
- [reference/survivals_index.md](reference/survivals_index.md) — registry of substrate→present surfacings (relics, proverbs, gestures, recipes, architecture, crops, longing-sickness)
- [reference/tone_guide.md](reference/tone_guide.md) — biblical / Quiroga / F&H / Frieren registers
- [reference/stakes_ledger.md](reference/stakes_ledger.md) — planted-deaths checklist

### Sessions (CLAUDE.md §6)
- [sessions/world_lock.md](sessions/world_lock.md)
- [sessions/character_dev.md](sessions/character_dev.md)
- [sessions/thread_weave.md](sessions/thread_weave.md)
- [sessions/consistency_check.md](sessions/consistency_check.md)
- [sessions/scene_forge.md](sessions/scene_forge.md)
- [sessions/power_audit.md](sessions/power_audit.md)

### Inbox
- [inbox/capture_log.md](inbox/capture_log.md) — stray captures awaiting triage

---

## Spec extensions (now integrated into CLAUDE.md)

- `reference/substrate_bible.md` — author-canon layer (CLAUDE.md §4)
- `reference/survivals_index.md` — surfacings registry
- `knowable-to-Velleth-POV: yes/no/conditional` flag on every substrate fact (CLAUDE.md §5.2)
- `[FLAG — POV LEAK]` tag for substrate-leak violations (CLAUDE.md §11)

## Active CLAUDE.md amendments

- **Amendment 1 (§2 Step 0):** weight system — Heavy / Mixed / Light prompts. Light prompts collapse the CAPTURE BLOCK to one line.
- **Amendment 2 (§1):** session-scoped reads. Read once per session, not once per turn.
- **Amendment 3 (§3):** triage cadence — every ~15 turns, surface stale inbox items.
- **Amendment 4 (§13):** file size guardrails. Split-thresholds for canon, substrate, survivals, inbox, power-map.
