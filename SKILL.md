---
name: zumi-lorekeeper
description: >-
  Translate serialized fiction and standalone novel excerpts into any target language. Build or update series lorebooks, glossaries, character relationships and pronoun matrices, polish MT/QT drafts, and audit chapter consistency. Use for requests such as “dịch chương này”.
---

# Zumi Lorekeeper — Novel Translation & Lorebook Management

## Translation rules

- Read the whole scene to identify the speaker, listener, viewpoint and what each character knows at that moment. Preserve ambiguity where the source leaves a motive or referent unclear.
- Carry over every action, detail and deliberate repetition. Keep pauses, echoes and verbal tics that convey timing or emotion. Remove accidental repetition introduced by the translation.
- Follow the author’s shifts in tone. If the user has approved a translated passage, use a short relevant excerpt to calibrate diction, rhythm and dialogue. Without a sample, follow the source and series style guide.
- The raw scene establishes facts and viewpoint. Lore guides wording: follow the user’s approved rendering, then the matching glossary entry. Preserve a nickname, disguise or title when the source uses it, even if the profile identifies the person. For new names follow the setting and target-language convention. Preserve amounts and currency units, including an omitted unit where the target language allows it.
- Use each speaker’s established forms of address as a baseline. Let emotion and the relationship at that point in the scene guide the wording. Keep third-person narration pronouns neutral per the style guide unless the source itself uses a hostile or derogatory term — never editorialize a character’s POV with pejorative pronouns (e.g., turning neutral `她`/`他` into `cô ta`/`hắn ta`).
- Use commas, conjunctions or sentence breaks for narrative clauses. Reserve dashes for configured dialogue markers or interrupted speech.

## Workflow

Before drafting or delegating, check that the requested source text is available, the target language is clear, and the available context supports the translation choices the passage requires. For a tracked series, complete Step 3 first. If a missing detail would force a guess that changes the meaning or an established form of address, check the relevant source passage and lore. If it remains essential, ask one focused question and wait. Preserve deliberate ambiguity in the translation.

For standalone excerpts, apply the translation rules, check the result, and return only the polished text. For tracked series, use the chapter workflow below. When reviewing a sample project to improve this skill, treat its chapters, translations and lore as read-only unless the user requests edits there.

### Step 1: Load relevant context
- At session start or after a handoff, load the current style guide and recap unless their current contents were supplied. Reuse them across consecutive chapters while current.
- At each chapter opening, collect distinct names, aliases and terms from the source. Search the glossary for missing keys together using literal search, e.g. `rg -n -F -e NAME -e ALIAS -- lore/glossary.md`. Follow the matching profile links when voice or address matters. For missing links or ambiguous hits, use Section 2 of `references/lorebook-operations.md`. Reuse verified entries across scenes and chapters. During drafting or QA, look up the affected entry again only if evidence conflicts, context was lost, a file changed, or a new scene needs an uncovered detail. If the recap trails the translations, check the relevant chapter ending before relying on it. Distinguish translation progress from lore coverage. When chapter files exist, read the requested chapter directly. Consult the full novel or alternate editions only to resolve missing text.
- For a new series, confirm the target language if unclear. Use the matching template in `assets/` when creating each needed file. Keep the style guide to the target language and series-specific decisions or user preferences. Preserve the source’s narration, dialogue rhythm and paragraphing directly. Omit empty template fields and rules already covered here.
- Respect existing lore at the workspace root or in `lore/`. For a legacy `characters.md`, follow the migration in `references/character-profile-guide.md`.

### Step 2: Consult Specialized Guides (Only When Needed)

| Task | Reference File |
| :--- | :--- |
| Create / normalize `glossary.md` | `references/glossary-guide.md` |
| Build character cards & 2-way pronoun/register matrix | `references/character-profile-guide.md` |
| Document worldbuilding, power tiers & timeline | `references/worldbuilding-guide.md` |
| Selective loading, auto-sync, subagent batching & context limits | `references/lorebook-operations.md` |
| Detailed proofreading or suspected error | `references/qa-checklist.md` |

### Step 3: Extract and Save Chapter Lore
- Extract only source-backed changes that affect wording or continuity: names and terms, voices, relationships, each attested direction of address, and world rules.
- Save relevant changes to `glossary.md`, `characters/<slug>.md` (recurring) or `characters/_minor.md` (one-off NPCs), and `worldbuilding.md` (or the relevant world file) before drafting or delegating the translation. Without file access, prepare the changes in context first. Omit scene retellings, empty register rows and routine first-seen metadata. Record an unresolved published spelling once. If a lore claim conflicts with the scene, verify its cited passage before changing the entry. Keep uncertain claims attributed to their speaker. Link relationship and register rows to the other profile and cite chapters concisely (`Ch. XXX`). If there are no changes, proceed with the existing entries. Apply new facts and permanent register shifts from the point in the chapter where the source establishes them.

### Step 4: Translate & Handle Length / Context Limits
- For long single chapters (>3,000 words for Latin scripts or >6,000 characters for CJK), translate in scene chunks without compressing.
- For multi-chapter batches or heavy sessions, follow Section 4 of `references/lorebook-operations.md` and complete the workflow for each chapter in reading order.

### Step 5: QA, Save Translation & Checkpoint
- Check completeness, voice, names, currencies, register and formatting before output. Consult `references/qa-checklist.md` for detailed proofreading or a suspected error.
- **Serialized workspace**: If drafting or QA uncovers missed source-backed lore, save the correction and reconcile the affected prose before delivery. Write translation-only prose to `translated/chXXX.md`, then advance `recap.md` (≤15 lines) for newly completed progress. When revisiting an older chapter, preserve the latest checkpoint and reply with a brief save/sync summary. Output a compact **Lorebook Delta** in chat only if operating without file access and the user is tracking a series.

---

## Special Modes

- **Lorebook Extraction Mode**: When asked to build/update lore without translating, extract only confirmed canon entities, speech voices, character relationships, 2-way pronoun pairs, and world hierarchies into `lore/`.
- **Edit / Proofread Mode**: For rough/MT/QT drafts — cross-check raw text if provided to fix mistranslations and dropped clauses; otherwise fix inverted modifiers, translationese, and Lorebook mismatches. Flag garbled lines instead of guessing plot facts.
- **Consistency Audit Mode**: Scan translated chapters against `lore/` for name/term drift, currency errors, and pronoun breaks. Report as: `Location | Current Text | Lorebook Standard | Note`.
