# Lorebook Operations — Agent Protocol

Manage the novel workspace autonomously. Never offload lore bookkeeping or context slicing onto the user.

## 1. Project Folder Layout
```text
<novel-slug>/
├── lore/
│   ├── style-guide.md          # Target language, voice notes, narration pronouns, formatting
│   ├── recap.md                # Rolling ≤15-line checkpoint (progress, active world & active characters)
│   ├── glossary.md             # 3-section canonical table: Characters / Places & Factions / Terms & Currencies
│   ├── characters/
│   │   ├── _minor.md           # Single compact table for one-off / minor NPCs (promote when recurring)
│   │   └── <slug>.md           # Recurring / plot-relevant characters only
│   ├── worldbuilding.md        # Geography, factions, power tiers, economy (or Multiverse Hub)
│   ├── worlds/                 # Optional: per-world lore files for multi-world series
│   └── archive/                # Exited characters & resolved-arc lore
├── raw/                        # Or keep existing `chapters/` folder as-is
└── translated/                 # Zero-padded filenames: ch001.md..ch999.md (or ch0001.md for 1000+ ch.)
```
*(Respect existing root-level lore files or an existing `chapters/` raw folder without renaming.)*

## 2. Autonomous Selective Context Loading
Before translating `raw/chXXX`:
1. Use the current style guide and recap. Reload on a fresh session, after context loss, or when newer edits are available. A checkpoint just written in this session is already available.
2. Scan `raw/chXXX` for every character, location, faction, skill, item, and currency. Open profiles listed under `Active characters` in `recap.md` directly when they appear in the scene.
3. Group lookups for missing terms and relevant profile entries (checking `lore/characters/_minor.md`, `<slug>.md`, and `lore/archive/characters/` for flashbacks). Reuse verified entries during drafting and QA. A change of listener, alias, time or world calls for another lookup only when the applicable entry is missing or in doubt.
4. Read only the relevant section of `lore/worldbuilding.md` (and `lore/worlds/<active-world>.md` listed in `recap.md`, if multi-world) when needed.
5. If the opening depends on the previous scene and the recap is insufficient, read the last 2–3 paragraphs of `translated/ch(XXX-1).md` for immediate scene continuity.

For a missing profile link or glossary miss, batch-search the unresolved spellings and any known canonical names across the character profiles, including the archive or legacy file. Use workspace search or fixed-string search restricted to those paths. Confirm identity in the heading or aliases: another character’s relationship row may mention the same name. Resolve namesakes using the role, world and scene. Read the relevant voice notes or speaker-to-listener rows from the confirmed profiles together. For missing world terms, search the hub and the relevant world file. Check source context before adding a new entry.

## 3. Per-Chapter Lore and Checkpoint

Before drafting a translation or handing off a chapter for translation, complete these steps from the raw chapter:

1. Save new terms and original currencies to `lore/glossary.md`. Reuse canonical entries and avoid duplicates.
2. Save recurring characters (≥2 chapters or multi-party ties) in `lore/characters/<slug>.md`, and put one-off/minor NPCs in `lore/characters/_minor.md` (promote to `<slug>.md` if they recur). Link other characters in relationship and register rows via relative profile paths. Cite chapters concisely as `Ch. XXX` (avoid long URL-encoded non-ASCII file paths). Update each character's voice and their side of each pronoun pair in their own file; record permanent shifts with the chapter label while retaining the earlier baseline.
3. Save newly confirmed world rules, locations, and power tiers to `lore/worldbuilding.md` or the relevant world file. Apply reveals where they occur in the source.

Write only files with applicable changes. If the source introduces no new lore, translate using the existing entries. Without file access, prepare the same updates in context before drafting.

After QA, save clean prose to `translated/chXXX.md`. When the saved chapter advances translation progress, update `lore/recap.md` (strictly ≤15 lines) with last translated chapter, last lore-synced chapter, current arc, active world (if multi-world), links to `Active characters` currently in scene, and cliffhanger. On retry, reconcile existing entries with the source and check the saved translation before advancing a stale checkpoint. Preserve later scene state when revisiting earlier work.

## 4. Context Limits, Batching & Maintenance
Use saved lore for continuity across sessions. Verify disputed facts against the raw scene and apply current user-approved terminology.
- **Multi-chapter batches**: Process chapters in reading order. If using subagents, the coordinating agent saves the chapter's Lorebook changes first, then hands off the updated lore slice and `raw/chXXX` to a fresh translation subagent. Apply any source-backed corrections before saving the final translation. Finish the chapter and advance its checkpoint before starting the next chapter.
- **Long single chapters (>3,000 words for Latin scripts or >6,000 characters for CJK)**: Translate in coherent scene chunks and append cleanly without summarizing.
- **Heavy session context**: Finish the current chapter completely, flush all `lore/` updates + `recap.md` to disk, stop at the chapter boundary, and report the exact last completed chapter (`chXXX`) for seamless resumption.
- **Periodic pruning (every ~20–30 chapters or on world transition)**: Archive exited minor characters (or finished-world locals in multi-world series) as individual files under `lore/archive/characters/`, deduplicate `glossary.md`, and keep `recap.md` ≤15 lines.

## 5. Retcons & Drift
- **Author retcon / late reveal**: Log the reveal and chapter in the affected character’s profile; do not retroactively alter earlier chapters unless requested.
- **Translation drift**: Lock one canonical term in `glossary.md`, then run Consistency Audit Mode across affected `translated/` files.
