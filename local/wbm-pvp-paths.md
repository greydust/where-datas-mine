# WBM PvP attunement paths

All 172 keys in the requested JSON resolve to client pools. Grouping by descriptionId (defaulting to the key) gives 36 descriptions. Ranges below are inclusive.

| Client path and WBM tag | Disc description IDs | Pendant description IDs |
|---|---|---|
| 13 SilkbindWings | 232300–232302, 243003–243005, 253103, 253107 | 232400–232402, 243103–243105, 253203, 253207 |
| 15 BellstrikeBolt | 232700–232702, 243403–243405, 253503, 253507 | 232800–232802, 243503–243505 |
| 1 BellstrikeSplendor | 321303, 321307 | — |
| 14 BamboocutDraught | 323303, 323307 | — |
| 1 BellstrikeSplendor, 6 BellstrikeUmbra, 7 StonesplitMight, 15 BellstrikeBolt | — | 253603, 253607 |

- 321303 Legion Crusher is only in disc pool 2213 (1).
- 253103 Rippling Dew is in 1531 (13). Identical CN text recurs at 263103 through 323103 in increments of 10000, including pool 2231. WBM affix-map.json already maps those aliases to pvpAttunement253103.
- 253603 itself is in 1536 (15). The JSON also points 322003, 322103, 322203 and 323603 to it from pools 2220, 2221, 2222 and 2236 respectively. Same pattern for suffix 07. These spear effects are shared across four paths, not universal.

## Universal effects absent from the requested JSON

CN type 2, liupai_id 0. All 36 IDs below are absent. Each row lists effect families in ID order, then repeats them in the same order with enhanced effects.

| Pool | Slot | IDs | Effect families |
|---|---|---|---|
| 2208 | Weapon | 320800–320811 | Guard break bonus Qi damage, guard break vulnerability, counter Tenacity, counter follow-up Qi damage, execution stamina, execution resource recovery and healing synergy |
| 2209 | Helm | 320900–320905 | Successful escape grants Tenacity, restores stamina, or increases Qi damage |
| 2210 | Chest | 321000–321005 | Damage reduction while staggered or controlled, against Mystic Skills, or against Martial Arts |
| 2211 | Greaves | 321100–321105 | Successful dodge restores Qi, HP, or stamina |
| 2212 | Bracers | 321200–321205 | Successful deflection restores resource (精元), restores Qi, or increases Qi damage |

## Evidence

WDM internal export/where-builds-meet-global-verified/2026-12-12_15-42-23-615_+0000-291rHV/wwm-attunements-cn.json, CN manifest 94a090d784fc4f1d5dd479ee818d024d3da0c1e6889f89a236da94cdb28f09d9. Join normal equip_determin_group (type 2) via det_group to equip_toning_group.id, then map_pairs first elements to WBM affix keys. Use liupai_id for path, affixTexts for wording and WBM data/attunement.json for tag spelling. These are pool memberships. The client recommends matching paths and lists others too (internal notes/attunement-option-rules.md, root57). CN coverage alone does not establish Global availability.

## Global Lite follow-up

Global Lite confirms all 36 universal affixes in pools 2208–2212. See wbm-universal.json for the picker and wbm-universal-all.json for all 342 explicit path-zero IDs across tiers. Each has a distinct passive ID. Avoid displaying every tier as a separate picker choice. Groups 10–16 lack an explicit path and are excluded.

Source is WDM internal export/global-lite/2026-12-11-a88da978, matching the installed MANIFEST SHA256 a88da97870e9fdf9c4e806665650d9e1f7afc48fcd49371a2ebaeca81cb35fe6. In gameplay/tuning.json join normal type 2 liupai_id 0 pools as above to equip_affix_config.affix_des. Match exact decimal reference in locale-raw.sqlite records and sources, preferring decoded diff over base. All 12 locales present. Slot names 1110200–1110204 correspond in order to both weapon hands, helm, armor, greaves and bracer using WBM official/import-map.json slot spelling. This confirms table presence, not live availability.
