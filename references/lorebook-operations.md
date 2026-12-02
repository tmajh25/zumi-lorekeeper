# Lorebook Operations — Agent Protocol

Manage the novel workspace autonomously. Never offload lore bookkeeping or context slicing onto the user.

## 1. Project Folder Layout
```text
<novel-slug>/
├── lore/
│   ├── style-guide.md       # Target language, voice notes, formatting rules
│   ├── glossary.md          # Canonical terms, names, skills, currencies
│   ├── characters.md        # Character cards & 2-way pronoun/register matrix
│   ├── worldbuilding.md     # Geography, factions, power tiers, economy (or Multiverse Hub)
│   ├── worlds/              # Optional: per-world lore files for multi-world series
│   ├── recap.md             # Rolling ≤15-line checkpoint (auto-updated)
│   └── archive/             # Exited characters & resolved-arc lore
├── raw/                     # ch001.txt, ch002.txt...
└── translated/              # ch001.md, ch002.md...
```
*(Respect existing root-level lore files if the project already uses them.)*

## 2. Autonomous Selective Context Loading
Before translating `raw/chXXX`:
1. Read `lore/style-guide.md` and `lore/recap.md` in full.
2. Scan `raw/chXXX` for every character, location, faction, skill, item, and currency.
3. If `glossary.md` or `characters.md` exceeds ~200 lines, use search/grep to extract **only** entries and 2-way pronoun pairs for entities present in `raw/chXXX`.
4. Read only the relevant section of `lore/worldbuilding.md` (and `lore/worlds/<active-world>.md` listed in `recap.md`, if multi-world) when needed.
5. Read the last 2–3 paragraphs of `translated/ch(XXX-1).md` for immediate scene continuity.

## 3. Per-Chapter Auto-Sync
After translating each chapter:
1. Write clean translation-only prose to `translated/chXXX.md`.
2. Append new terms/currencies to `lore/glossary.md` (no duplicates).
3. Add new recurring characters and new/shifted 2-way pronoun pairs to `lore/characters.md`.
4. Record newly confirmed world rules/locations/tiers in `lore/worldbuilding.md`.
5. Overwrite `lore/recap.md` (strictly ≤15 lines) with last completed chapter, current arc, active scene, and cliffhanger.

## 4. Context Limits, Batching & Maintenance
Treat `lore/` on disk as the sole source of truth — never rely on chat memory.
- **Multi-chapter batches**: If subagents are available, run chapters with fresh subagent contexts (pass only the relevant `lore/` slice + `raw/chXXX`, write `translated/chXXX.md`, return Lorebook Delta, and merge into `lore/` sequentially). Without subagents, flush `lore/` + `lore/recap.md` to disk after **every** chapter.
- **Long single chapters (>3,000 words for Latin scripts or >6,000 characters for CJK)**: Translate in coherent scene chunks and append cleanly without summarizing.
- **Heavy session context**: Finish the current chapter completely, flush all `lore/` updates + `recap.md` to disk, stop at the chapter boundary, and report the exact last completed chapter (`chXXX`) for seamless resumption.
- **Periodic pruning (every ~20–30 chapters or on world transition)**: Archive exited minor characters (or finished-world locals in multi-world series) to `lore/archive/characters-archived.md`, deduplicate `glossary.md`, and keep `recap.md` ≤15 lines.

## 5. Retcons & Drift
- **Author retcon / late reveal**: Log the reveal and chapter in `characters.md`; do not retroactively alter earlier chapters unless requested.
- **Translation drift**: Lock one canonical term in `glossary.md`, then run Consistency Audit Mode across affected `translated/` files.
