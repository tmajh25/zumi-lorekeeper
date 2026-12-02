# Glossary Creation & Normalization Guide

Use this guide when building, expanding, or auditing `glossary.md`.

## 1. Scope (What to Track)
Record only entities that must stay locked across chapters:
- Proper nouns (characters, aliases, titles, factions, locations).
- System & world terms (skills, cultivation/magic tiers, artifacts, monsters, unique concepts).
- Currencies & measurements — both real-world (*yen, won, yuan, dollar*) and fictional/in-world (*Credit, Galleon, Mora, gold coins, spirit stones, system coins...*).
- Recurring character catchphrases or motif phrases.

## 2. Standardization Rules
1. **Setting & target language** (unless `style-guide.md` overrides):
   - **Western / Sci-Fi settings**: Use original English/Western names (*Arthur, Elysium, Guild*), even if raw text is in Chinese, katakana, or Hangul.
   - **Eastern / Xianxia / Wuxia / Murim settings**: Use culturally fitting renderings for the target language (e.g., Sino-Vietnamese for Vietnamese; standard pinyin/romanization for English).
2. **Strictly one canonical term**: Never split a term into two variants across chapters. Log in-story nicknames or alternate names in **Aliases / Variants** instead of creating duplicate rows. For multi-world series, tag world-specific terms in **Usage Note** (e.g., `[World 1]` vs. `[Global]`) so terms from different worlds do not collide.
3. **Never convert currencies**: Lock the exact unit name in `glossary.md` and preserve it verbatim.
4. **Deliberate revisions only**: If an already-published canonical term must change, log it in the Change Log and run Consistency Audit Mode on prior chapters.

## 3. Entry Schema

| Original Term | Canonical Translation | Category | Aliases / Variants | Usage Note | First Seen |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Raw term` | `Canonical term` | Character / Skill / Item / Location / Currency / Term | Alias if any | 1-line rule | Ch. 1 |

## 4. Per-Chapter Extraction
1. Scan the raw chapter for proper nouns, bracketed system terms, titles, and currencies.
2. Match against `glossary.md`: reuse existing canonical terms, merge aliases into existing rows, and append only genuinely new entries.
