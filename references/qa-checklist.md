# Self-Edit & QA Checklist

Check only high-risk AI translation failure modes before delivering output:

## 1. AI Habits & Translationese
- **Em-dash (`—`) / en-dash (`–`) chaining**: Replace narrative clause-connecting dashes with commas, conjunctions, or separate sentences. Keep `—` only for line-start dialogue markers (if configured) or abrupt speech cut-offs.
- **Redundant pronouns & possessives**: Cut repeated subject pronouns/possessives carried over from source grammar.
- **Unnatural passive & mechanical tense/article fillers**: Rewrite stiff passive clauses and strip tense/article fillers that add no meaning.
- **Repetitive clichés & calques**: Render source images idiomatically (*"a smile appeared on her face"*, *"inhaled a breath of cold air"*, etc.) while retaining recurring motifs.
- **Repetition**: Compare with the source before trimming. Preserve stammers, callbacks and repetition used for emphasis or comedy.
- **Reversed modifiers (QT/MT drafts)**: Fix inverted noun-modifier chains.

## 2. Lorebook & Accuracy
- **Zero drift**: Check each rendering against the approved entry for this identity, alias and world. Preserve the name or title available to the viewpoint character at this scene.
- **Original currencies preserved**: Keep both real-world and fictional/in-world currencies exact — never convert or substitute.
- **Pronoun & register coherence**: Use each speaker’s file in `characters/` as the default baseline (`A → B` and `B → A`) to catch accidental drift, while allowing natural shifts driven by emotion, sarcasm, conflict, or public/private context.
- **No editorialized pejorative pronouns**: Keep third-person narration pronouns neutral when the source pronoun is neutral — do not downgrade `她`/`他` into judgmental pronouns (e.g., `cô ta`, `hắn ta`, `gã`) unless the source wording is explicitly hostile or contemptuous.
- **Completeness**: Confirm no sentence, beat, or detail was skipped, compressed, or invented.
