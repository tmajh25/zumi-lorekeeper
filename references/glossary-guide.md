# Glossary Creation & Normalization Guide

Use this guide when building, expanding, or auditing `glossary.md`.

## 1. Scope (What to Track)
Record only entities that must stay locked across chapters:
- Proper nouns (characters, aliases, titles, factions, locations).
- System & world terms (skills, cultivation/magic tiers, artifacts, monsters, unique concepts).
- Currencies & measurements — both real-world (*yen, won, yuan, dollar*) and fictional/in-world (*Credit, Galleon, Mora, gold coins, spirit stones, system coins...*).
- Recurring character catchphrases or motif phrases.

**Do NOT add**: common real-world brands/memes/apps with standard translations (e.g., Mercedes-Benz, Ultraman), everyday slang or idioms, one-off background items (random food/cigarette brands), or plot phrases with numbers. Only add a term if translating it differently in a later chapter would break continuity.

## 2. Standardization Rules
1. **Setting & target language** (unless `style-guide.md` overrides):
   - **Western / Sci-Fi settings**: Use original English/Western names (*Arthur, Elysium, Guild*), even if raw text is in Chinese, katakana, or Hangul.
   - **Eastern / Xianxia / Wuxia / Murim settings**: Use culturally fitting renderings for the target language (e.g., Sino-Vietnamese for Vietnamese; standard pinyin/romanization for English).
2. **One rendering per term and sense**: Match the original and any aliases before adding an entry. Record each nickname with its own rendering in the aliases or notes field. Use the existing schema in older glossaries. Qualify distinct meanings, namesakes or world-specific uses so lookup returns the right entry.
3. **Never convert currencies**: Use the established target-language rendering of the original unit and preserve the amount. Keep an omitted unit implicit when the wording allows.
4. **Deliberate revisions only**: If an already-published canonical term must change, add a dated or chapter-specific revision note and run Consistency Audit Mode on prior chapters.

## 3. Per-Chapter Extraction
1. Scan the raw chapter for proper nouns, bracketed system terms, titles, and currencies.
2. For new glossaries, group rows into `## Characters`, `## Places & Factions`, and `## Terms & Currencies` (preserve existing schema in older glossaries). Link recurring characters to `characters/<slug>.md` and minor NPCs to `characters/_minor.md`, e.g. `江勤 | [Giang Cần](characters/giang-can.md) | Male; 老江 → Lão Giang`. Include gender (`Male / Female / Unknown`) in the notes/aliases column for quick lookup. Verify link targets, including archived profiles.
3. Match against `glossary.md`: reuse existing canonical terms, merge aliases into existing rows, and append only genuinely new entries.
