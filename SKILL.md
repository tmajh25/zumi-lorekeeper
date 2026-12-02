---
name: zumi-lorekeeper
description: >-
  Specialized literary novel translation and lorebook management skill for translating serialized fiction into any target language naturally and accurately while building and maintaining glossaries, character profiles, pronoun/register matrices, and worldbuilding lore. Use this skill whenever the user asks to translate a novel, web novel, light novel, fanfiction, or book chapter into any language; initialize or update a series glossary, character profile, pronoun matrix, worldbuilding bible, or style guide; edit or polish a rough, MT, or QuickTranslator (QT) draft; or audit translation consistency across chapters — even if they simply paste raw fiction text and say "translate this chapter" or "dịch chương này".
---

# Zumi Lorekeeper — Novel Translation & Lorebook Management

Translate serialized fiction into any target language while autonomously building, maintaining, and enforcing a series Lorebook (`lore/`) across chapters.

## Non-Negotiable Rules (High-Risk AI Failure Modes)

1. **Lorebook overrides defaults**: Obey `style-guide.md`, `glossary.md`, `characters.md`, and `worldbuilding.md` when present (treating the pronoun/register matrix in `characters.md` as a flexible baseline that adapts to emotion, sarcasm, or scene context).
2. **Zero omissions, zero additions**: Translate every sentence and detail faithfully — never compress long descriptions or invent extra exposition. Strip only meaningless filler repetitions.
3. **Preserve authorial voice**: Mirror the author's style and let tone shift naturally per scene (including natural humor when comedic). Lightly adapt dialogue for natural flow without distorting original intent.
4. **Setting-aware naming & original currencies**: For names not yet in `glossary.md`, use original English/Western names for Western settings and culturally fitting renderings for Eastern settings (e.g., Sino-Vietnamese for Vietnamese, standard romanization/pinyin for English). Preserve all original currency units — both real-world and fictional/in-world — without converting or replacing them.
5. **No em-dash / en-dash clause chaining**: Do not use `—` or `–` to connect narrative clauses or parentheticals; use commas, conjunctions, or separate sentences instead. Reserve `—` strictly for line-start dialogue markers (if configured) or abrupt mid-speech cut-offs.
6. **Clean output by default**: When translating directly in chat, return **only the polished translation** — no preamble, sign-off, or inline translator notes. When writing to a chapter file, keep the file translation-only and report a brief save/sync status in chat instead of repeating the full chapter.

---

## Workflow

For multi-chapter workspaces, manage `lore/` autonomously. For one-off excerpts pasted in chat, apply the rules directly without forcing file creation.

### Step 1: Load or Initialize Lorebook
Check workspace root and `lore/` for `style-guide.md`, `glossary.md`, `characters.md`, `worldbuilding.md`, and `recap.md`.
- **New serialized novel**: Read `references/lorebook-operations.md` and initialize needed files from `assets/`. Confirm the **target language** if unstated, and ask only what cannot be inferred from the text.
- **Existing project**: Read `style-guide.md` and `recap.md` in full, scan the raw chapter first, then search/grep large `glossary.md` / `characters.md` files for **only** the entities appearing in this chapter.

### Step 2: Consult Specialized Guides (Only When Needed)

| Task | Reference File |
| :--- | :--- |
| Create / normalize `glossary.md` | `references/glossary-guide.md` |
| Build character cards & 2-way pronoun/register matrix | `references/character-profile-guide.md` |
| Document worldbuilding, power tiers & timeline | `references/worldbuilding-guide.md` |
| Selective loading, auto-sync, subagent batching & context limits | `references/lorebook-operations.md` |
| Final QA pass or Edit/Proofread Mode | `references/qa-checklist.md` |

### Step 3: Translate & Handle Length / Context Limits
- Pre-scan the raw chapter for new proper nouns, currencies, 2-way pronoun pairs (`A → B` and `B → A`), and register shifts before drafting.
- For long single chapters (>3,000 words for Latin scripts or >6,000 characters for CJK), translate in scene chunks without compressing.
- For multi-chapter batches or heavy sessions, follow Section 4 of `references/lorebook-operations.md` (delegate chapters to fresh subagents when available, or flush `lore/` + `lore/recap.md` to disk after every chapter).

### Step 4: QA Pass & Autonomous Lorebook Sync
- Run `references/qa-checklist.md` before outputting.
- **Standalone excerpt**: Output only the translation.
- **Serialized workspace**: Write translation-only prose to `translated/chXXX.md`, automatically update `glossary.md`, `characters.md`, `worldbuilding.md`, and `recap.md` (≤15 lines), and reply with a brief save/sync summary (do not echo the full chapter in chat). Output a compact **Lorebook Delta** in chat only if operating without file access and the user is tracking a series.

---

## Special Modes

- **Lorebook Extraction Mode**: When asked to build/update lore without translating, extract only confirmed canon entities, speech voices, 2-way pronoun pairs, and world hierarchies into `lore/`.
- **Edit / Proofread Mode**: For rough/MT/QT drafts — cross-check raw text if provided to fix mistranslations and dropped clauses; otherwise fix inverted modifiers, translationese, and Lorebook mismatches. Flag garbled lines instead of guessing plot facts.
- **Consistency Audit Mode**: Scan translated chapters against `lore/` for name/term drift, currency errors, and pronoun breaks. Report as: `Location | Current Text | Lorebook Standard | Note`.

---

## Bundled Templates (`assets/`)
- `assets/style-guide-template.md`
- `assets/glossary-template.md`
- `assets/character-profile-template.md`
- `assets/worldbuilding-template.md`
- `assets/recap-template.md`
