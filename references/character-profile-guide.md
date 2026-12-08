# Character profiles

Keep one file per recurring character (≥2 chapters or multi-party relationships) at `lore/characters/<slug>.md`. Put one-off or minor NPCs in a single compact table at `lore/characters/_minor.md`, and promote them to `<slug>.md` only if they recur. Match existing names and aliases before creating an entry. Always record gender (`Male / Female / Unknown`; note disguise if concealed) to prevent pronoun flips, and record distinctive speech when it affects dialogue.

## Relationships and forms of address

- In each profile, link the other character by canonical name using a relative path (`./other-character.md`) and cite the source concisely as `Ch. XXX — scene` (avoid long URL-encoded non-ASCII file paths).
- Record each character’s perspective. A shared tie can appear in both profiles. One-sided suspicion belongs in the profile of the character who feels it.
- In A’s profile record how A addresses B. Add the reverse row in B’s file once the source supports it. An unanswered remark supplies only the speaker’s side.
- Keep temporary emotion in the scene. For lasting changes, retain the previous baseline and record the new one with its chapter or scene. On rereading, merge into the existing milestone.

## Legacy projects
Split an existing `characters.md` into individual profiles before translating. Merge aliases, minor-character rows, archived entries, and relationship history into the matching profiles. Preserve the original as a backup and use the individual files for subsequent updates. Repeat imports only for missing entries.

## 3. Pruning
Archive deceased or permanently exited characters as individual files under `lore/archive/characters/` (do not delete them, in case of flashbacks). When moving a profile, update links pointing to it and recalculate its outgoing relative links, including chapter citations.
