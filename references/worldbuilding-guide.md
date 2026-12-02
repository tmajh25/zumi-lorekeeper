# Worldbuilding & Setting Guide

Use this guide when creating or updating `worldbuilding.md` to prevent lore contradictions across long series.

## 1. Modular Sections to Track
1. **Setting Overview**: Era, cultural flavor, and naming anchor (Western → English/Western names; Eastern → culturally fitting rendering).
2. **Geography**: Place hierarchy (*Continent → Empire → City / Sect → Landmark*) and consistent suffix conventions.
3. **Factions & Rank Ladders**: Exact rank order from lowest to highest.
4. **Power / Magic / Game System**: Exact tier ladder (lowest → highest), energy source name, and system UI formatting rules.
5. **Economy & Currencies**: Original real-world or fictional currencies + in-world exchange rates (never convert to another currency).
6. **Timeline & World Rules**: Confirmed historical dates/eras and hard rules/taboos referenced in-story.

## 2. Discipline Rules
- **Confirmed canon only**: Record only what has been revealed up to the current chapter; mark character theories as *(unconfirmed)*.
- **Rank ladders & bullets over essays**: Keep entries factual and scannable so tier comparisons and faction alignments can be verified in seconds.
- **No duplication**: Exact term spellings live in `glossary.md`; relationships and hierarchies live here.

## 3. Multi-World Series (Infinite Flow / Quick Transmigration / Multiverse)
Only split when a novel spans multiple distinct worlds or realms with separate rules:
- **Keep `lore/worldbuilding.md` as the Hub**: Record overarching rules (Main Space, System, cross-world currencies like *Points*) and a short index of visited worlds.
- **Create one file per world at `lore/worlds/<world-slug>.md`** (e.g., `world-01-western-fantasy.md`, `world-02-xianxia.md`): Each world file holds its own **naming anchor** (Western vs. Eastern), power ladder, factions, and local currencies so worlds never clash.
- **Load only Hub + Active World**: Track the current world in `lore/recap.md` (`Active World`) and ignore finished worlds unless referenced in a flashback or return arc.
