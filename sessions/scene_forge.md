# Scene-Forge Session

Structured scene generation. CLAUDE.md §6.

## When to use
- When the user explicitly requests scene drafting (prose mode, the 20% of the system's work)
- Loads `reference/tone_guide.md` and `reference/stakes_ledger.md` automatically (CLAUDE.md §2 LOAD table)

## Protocol (provisional)

### Phase 1 — Prep (architect mode)
1. Identify POV (must be sheeted; if not, abort and run character-dev session first)
2. Load POV's character sheet and read it. Specifically Want / Need / Wound / Lie / Ghost.
3. Load POV's information state from `got_tracking/information_asymmetry.md` — confirm what they know, don't know, suspect.
4. Identify the scene's structural function:
   - What thread is this advancing?
   - What asymmetry is in play (what does the reader know that the POV doesn't, or vice versa)?
   - What is the smallest event that delivers the function? (Compress aggressively.)
5. Identify register from `reference/tone_guide.md`.
6. Run the four anti-cliché checks on any new characters or descriptions.
7. If there's a death or permanent consequence: run stakes ledger checks (CLAUDE.md §9).
8. Identify any survivals (`reference/survivals_index.md`) that surface in this scene — register them as the scene is drafted.

### Phase 2 — Draft (ghostwriter mode, only when explicitly authorized)
9. Draft prose in identified register.
10. Stay inside POV interiority (no drift to omniscient).
11. No therapy-speak. No psychologically-modern interior vocabulary unless the POV is the rare reformist intellectual case.

### Phase 3 — Audit (back to architect mode)
12. Re-read draft. Run structural checks:
    - Did the POV act only on info they have?
    - Did any other thread's character behave consistently with their own info state?
    - Any cliché creep?
    - Any survivals that should have been used and weren't?
13. Capture in CAPTURE BLOCK:
    - Tracker updates (power, info-asymmetry, character web, consequence chains)
    - Survivals registered
    - Any new canon proposals
