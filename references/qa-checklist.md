# Self-Edit & QA Checklist

Check only high-risk AI translation failure modes before delivering output:

## 1. AI Habits & Translationese
- **Em-dash (`—`) / en-dash (`–`) chaining**: Replace narrative clause-connecting dashes with commas, conjunctions, or separate sentences. Keep `—` only for line-start dialogue markers (if configured) or abrupt speech cut-offs.
- **Redundant pronouns & possessives**: Cut repeated subject pronouns/possessives carried over from source grammar.
- **Unnatural passive & mechanical tense/article fillers**: Rewrite stiff passive clauses and strip tense/article fillers that add no meaning.
- **Repetitive clichés & calques**: Vary overused body-language calques (*"a smile appeared on her face"*, *"inhaled a breath of cold air"*, etc.) instead of repeating literal phrasing.
- **Meaningless filler repetitions**: Remove empty verbal padding without deleting actual facts or imagery.
- **Reversed modifiers (QT/MT drafts)**: Fix inverted noun-modifier chains.

## 2. Lorebook & Accuracy
- **Zero drift**: Every proper noun, skill, item, and location matches `glossary.md` 100% (or follows setting-based naming: Western → English/Western; Eastern → culturally fitting rendering).
- **Original currencies preserved**: Keep both real-world and fictional/in-world currencies exact — never convert or substitute.
- **Pronoun & register coherence**: Use `characters.md` as the default baseline (`A → B` and `B → A`) to catch accidental drift, while allowing natural shifts driven by emotion, sarcasm, conflict, or public/private context.
- **Completeness**: Confirm no sentence, beat, or detail was skipped, compressed, or invented.
