# Proposed data schema

Store data as JSON under data/ with stable unique IDs. This is a draft contract, not verified game data.

| File | Proposed fields |
| --- | --- |
| characters.json | id, name, image, skills |
| supporters.json | id, name, rarity, color, type, image, effects |
| weapons.json | id, name, rarity, image, passiveEffects, mainSlotEffects, activeEffects |
| formations.json | id, name, image, effects, requirements |

## Shared effect structure
Suggested fields: id, name, description, conditions, values, tags. Preserve original descriptions; normalized fields supplement rather than replace them. Unknown values should remain null or absent, never invented.

Character skill variants should represent supporter-color requirements explicitly. Formation requirements should reference supporter IDs and verified upgrade requirements. Exact condition operators, color rules and upgrade terminology remain to be validated.

## Search index
Derive searchable records from entity names, skill names, effect names, descriptions, conditions and values. Each record links back to its source entity. Examples of intended queries: Critical Damage, ATK +10%, Damage against bosses, When HP is below 50%. Exact matching semantics remain open.

## Assets and provenance
Use relative paths for approved images. Keep original source identifiers where useful and record data provenance. Do not publish unreviewed extracted assets or private source paths.
