# Registro de fuentes — Destiny 2 Bow Lab

**v2 — AUDIT-001 (2026-12-26).** Taxonomía de fiabilidad redefinida. Las fuentes se añaden, no se borran; correcciones marcadas inline.

## Taxonomía de fiabilidad

| Clase | Descripción |
| --- | --- |
| `OFICIAL` | bungie.net (notas, artículos, help) leído directamente por el lab en esta sesión. |
| `OFICIAL_INDIRECTA` | bungie.net citado vía reproducción de terceros (marcar para re-verificación). |
| `MANIFEST` | Datos del Destiny 2 Manifest verificado (endpoint oficial + mirror verbatim del mismo hash de versión). |
| `BD_COMUNITARIA` | light.gg, D2Foundry, godroll.tv, DIM: bases de datos de la comunidad — útiles, NO documentación oficial. |
| `WIKI_COMUNITARIA` | Destinypedia y similares: historial editorial comunitario, puede desfasarse. |
| `GUIA_COMERCIAL` | Guías de servicios/comercio: útil para pistas, **nunca prueba empírica**. |
| `FORO_COMUNITARIO` | Reddit/foros: reportes de jugadores sin metodología verificada. |

## Fuentes verificadas directamente por el lab (OFICIAL)

| ID | Fuente | URL | Publicada | Consultada | Respalda |
| --- | --- | --- | --- | --- | --- |
| S01a | Bungie.net — Destiny 2 Update 9.7.0, chunks 0,6 (introducción, actividades, Anti-Champion 2.0, tipos de arma, buffs de arcos, buckets, Crossbows, ammo) | https://www.bungie.net/7/en/News/Article/destiny_update_9_7_0 | 2026-06-09 | 2026-12-26 | Buffs de arcos +20/40%, tabla Anti-Champion por arquetipo, Crossbows +10% vs jefes/Champs, buckets primarios/especiales, crafted→T5 |
| S01b | Bungie.net — misma URL, chunks 7–8 (exóticos + perks) | (idem) | 2026-06-09 | 2026-12-26 | Heirloom buffs (+20% miniboss/Champ, +10% boss, catalizador Incandescent), Trinity fix, HoN scorch seekers, **Adagio arcos 20→30%**, Focused Fury 25%, Full Court/LI 35%, Reservoir Burst 30%, Collective Action 30% PvE, Cascade Point (2 crits para arcos), Gun and Run (draw speed en arcos), Advanced Reflexes +5% |
| S01-URL-check | La URL de S01 responde y su contenido coincide con lo citado | (idem) | — | 2026-12-26 | Validez de la URL |
| MANIFEST-1 | Destiny 2 Manifest — endpoint oficial | https://www.bungie.net/Platform/Destiny2/Manifest/ | versión 245114.26.10.13.2000-1-bnet.66137 | 2026-12-26 | Versión vigente del Manifest |
| MANIFEST-2 | Dump verbatim del mismo manifest version (mirror GitHub `sickontuesdays/destiny-manifest-data`, extraído 2026-12-22T23:48:42Z, verificado idéntico en versión) | https://github.com/sickontuesdays/destiny-manifest-data | 2026-12-22 | 2026-12-26 | **Stats de 49 arcos, pools de perks, intrínsecos y textos oficiales** (Lightning Rod, Poison Arrows con Overload, Queen's Wrath con Barrier, Leviathan's Sigh volatile, Snareweaver, Sacred Flame/Causality, Hail Storm, Guidance Ring/Apollonic Tangent, Bolt Thrower/Bullwhacker, Probability Matrix de Lucky Raspberry, Adamantine Brace de Oathkeeper, Iaido/Unfaltering Focus, Collective Purpose), catalizadores de arcos exóticos (incl. Wish-Keeper sin catalizador), Bushido set (hash 1083114430), 55 sets con setPerks — ver `weapons/manifest/bows_extract.json` |

## Fuentes con verificación parcial (OFICIAL_INDIRECTA / pendientes de lectura directa)

| ID | Fuente | URL | Consultada | Clase | Respalda | Nota auditoría |
| --- | --- | --- | --- | --- | --- | --- |
| S02 | Bungie.net — Monument of Triumph is Live | https://www.bungie.net/7/en/News/Article/monument_of_triumph_is_live | 2026-12-26 | OFICIAL_INDIRECTA | Catalizadores 25+9, exotic armor T5, rotaciones | Cita indirecta; re-verificar en próxima sesión |
| S03 | Bungie Help — MoT Support Guide | https://help.bungie.net/hc/en-us/articles/49848696022548 | 2026-12-26 | OFICIAL_INDIRECTA | Fin de live-service, retiro de eventos | idem |
| S04 | Bungie.net — Every End is a New Beginning | https://static01.bungie.net/7/en/News/Article/d2_may_21_2026 | 2026-12-26 | OFICIAL_INDIRECTA | Anuncio de final de live-service | idem |

## Fuentes comunitarias (re-etiquetadas en AUDIT-001)

| ID | Fuente | Clase correcta | Respalda | Nota auditoría |
| --- | --- | --- | --- | --- |
| S05 | Wikipedia — post-release content | WIKI_COMUNITARIA (terciaria, bien citada) | Cronología de expansiones | OK como cronología |
| S06 | SenseOS — patch notes guide | BD/GUIA comunitaria | Reproducción textual de sección Bows/Adagio 9.7.0 | **REEMPLAZADA por S01b (lectura directa)** — se conserva para trazabilidad |
| S07 | Guardian Sherpa — patch notes 2026 | GUIA_COMERCIAL | Lista de parches 9.7.0.1–9.7.0.6, 9.7.0.4 set bonuses fuera de Crucible | Útil; sin verificación directa aún |
| S08 | Epiccarry — MoT breakdown | GUIA_COMERCIAL | Lista de exóticos de armadura tocados; champion assignments | **Las asignaciones de champion de exóticos aquí = COMMUNITY_REPORTED** (las oficiales viven en los textos del Manifest) |
| S09 | Gaming ProMax — Best Exotic Weapons | GUIA_COMERCIAL | Estado post-9.7.0 de arcos exóticos | **TODO lo citado de aquí = COMMUNITY_REPORTED** (v1 lo trataba como empírico — error corregido) |
| S10 | GamingCY — Best Legendary Weapons | GUIA_COMERCIAL | Focused Fury/Full Court/LI | **REEMPLAZADO por S01b** |
| S11 | GeekyInc — Best Builds Dec 2026 | GUIA_COMERCIAL | Meta builds, Dawn Chorus/Galanor/Arc Souls | COMMUNITY_REPORTED |
| S12 | Destinypedia — Heirloom | WIKI_COMUNITARIA | Stats Heirloom | **Manejo 90 contradice Manifest (35)** — prevalece el Manifest; resto coincide (Imp 44, Rel 37, Vel 33, AA 27) |
| S13 | Total Apex — Heirloom Review | FORO/GUIA | Mecánica heat, valoración empírica | COMMUNITY_REPORTED |
| S14 | Destinypedia — Combat Bow | WIKI_COMUNITARIA | Lista histórica | HISTÓRICA |
| S15 | Godroll.tv — all combat bows | BD_COMUNITARIA | Catálogo de arcos | **SUPERADA por MANIFEST-2 para stats/pools** |
| S16 | Dexerto — Renegades weapons | GUIA (prensa gaming) | Perks de A Good Shout (pools) | Pools de A Good Shout pendientes de verificación Manifest |
| S17 | RetroNoob — Renegades perks | GUIA | Perks nuevos Renegades | COMMUNITY_REPORTED |
| S18 | PCGamesN — Renegades | GUIA | Gear Renegades | COMMUNITY_REPORTED |
| S19 | TheGamepost — Equilibrium loot | GUIA | Heirloom heavy/Solar | Coincide con Manifest |
| S20 | TheGamer — Armor 3.0 | GUIA (reproduce preview oficial) | Stat Weapons 0–100/101–200, set bonuses, Bushido | **Bushido ya verificado vía MANIFEST-2**; los tramos del stat Weapons siguen COMMUNITY_REPORTED hasta confirmación |
| S21/S22 | TheGamer/Lightbearer — Gear Tiers | GUIA | Tiers T1–T5 | Útil; puntos críticos ya en S01 (leído directo) |
| S23 | light.gg — set bonuses | BD_COMUNITARIA | Bushido etc. | SUPERADO por MANIFEST-2 |
| S24 | Antewise — champion chart | GUIA | Radiant/Volatile ya no aturden Barrera | CONFIRMADO también en S01 (leído directo: "weapon damage while radiant no longer stuns…") |
| S25 | OnlyFarms — champions glossary | GUIA | Stasis shatter → Unstoppable | También en S01 |
| S26–S28 | Boostroyal/CarrySquad/LFCarry | GUIA_COMERCIAL | Calendario, unvaulting | COMMUNITY_REPORTED |
| S29 | Reddit — anti-champion writeup | FORO_COMUNITARIO | Histórico pre-9.7.0 | HISTÓRICA (contexto) |
| S30 | dotesports/blueberries — Non-Denouement | GUIA | Pools ND | **Pools ND pendientes de Manifest** (crafting data) — lo citado = COMMUNITY_REPORTED |

| S31 | light.gg — Ticuu's Divination (act. 2026-07-14) | https://www.light.gg/db/items/3260753130/ticuus-divination/ | 2026-07-14 | 2026-12-26 | Números actuales de Sacred Flame (295 PvE, 5,5 m, 3 marcas, 10s/5s), stats (draw 567), PVE 4.6/PVP 3.5, stagger/Unstoppable | BD_COMUNITARIA |
| S32 | ProGameTalk — How To Get Ticuu's (2026-05-14) | https://progametalk.com/destiny-2/how-to-get-ticuus-divination/ | 2026-05-14 | 2026-12-26 | Coste de kiosk (1 cipher + 100k glimmer + 200 datalattice + 1 asc shard), catalizador Causality Quiver | GUIA_COMERCIAL |
| S33 | GameSpot — Ticuu's Catalyst Guide (2021-02-11) | https://www.gamespot.com/articles/destiny-2-ticuus-divination-exotic-catalyst-guide-how-to-complete-points-piercing-forever-fast/1100-6487399/ | 2021-02-11 | 2026-12-26 | Quest "Points Piercing Forever" (Banshee-44), perks del catalizador | GUIA (HISTÓRICA — estado actual H-017) |
| S34 | Blueberries.gg — Wish-Keeper (act. 2026-07-31) | https://www.blueberries.gg/weapons/wish-keeper-exotic-catalyst/ | 2026-07-31 | 2026-12-26 | Wish-Keeper: Starcrossed, craftable, 4 Refits (Expert), Silkbound Slayer | GUIA_COMERCIAL |
| S34b | CFNBoost — Wish-Keeper facts (2026-11-01) | https://cfnboost.com/blog/destiny-2/guides/destiny-2-how-to-get-wish-keeper-destiny-2-cfnboost | 2026-11-01 | 2026-12-26 | Starcrossed en Pinnacle Ops (9.7.0), requiere Lightfall, Refits por runs | GUIA_COMERCIAL |
| S35 | Onlyfarms — Exotic Farming Guide (act. 2026-11-15) | https://onlyfarms.gg/guides/how-to-get-exotics-in-destiny-2/ | 2026-11-15 | 2026-12-26 | Rahool focusing, Wish-Keeper/Refits (Legend), exóticos al día | GUIA_COMERCIAL |
| S36 | Reddit r/CrucibleGuidebook — Ticuu's PvP build (2024-01) | https://www.reddit.com/r/CrucibleGuidebook/comments/zpfj5d/ | 2024-01-13 | 2026-12-26 | Mecánicas de marcaje en PvP, Wings of Sacred Dawn pairing | FORO_COMUNITARIO |
| S37 | Foros Bungie.net — fragment slots (respuesta EckyThump, 2022-05-30) | https://www.bungie.net/en/Forums/Post/261179942 | 2022-05-30 | 2026-12-26 | Aspectos Solar Warlock = 2 slots c/u → 4 fragmentos totales | OFICIAL_INDIRECTA (foro bungie.net, respuesta de mentor) |
| S38 | GamingProMax — Best Armor Mods 2026 (2026-06-18) | https://gamingpromax.com/destiny-2-best-armor-mods-every-slot/ | 2026-06-18 | 2026-12-26 | Sistema Armor 3.0 de mods: slots por pieza, Harmonic Siphon/Firepower/Impact Induction/Weapon Surge | GUIA_COMERCIAL |
| S38b | GamingProMax — Armor Set Bonuses MoT (2026-09-08) | https://gamingpromax.com/destiny-2-armor-set-bonuses-monument-of-triumph/ | 2026-09-08 | 2026-12-26 | 56 sets con bonus, dual 2-piece path, exótico no rompe set, Ghost mods 1-in-2 | GUIA_COMERCIAL |
| MANIFEST-2b | Destinypedia — Ticuu's Divination (act. 2026-10-28) | https://www.destinypedia.com/Ticuu%27s_Divination | 2026-10-28 | 2026-12-26 | Mecánica histórica mark/detonate, comparativa de darts vs arrow | WIKI_COMUNITARIA |

> Regla de uso v2 (continúa arriba). Añadidos en sesión BUILD-001 (2026-12-26): S31–S38b, MANIFEST-2b.
> Añadidos en VALIDATION-001 (2026-12-26): S40, S41; nota sobre MANIFEST (descripciones de mods modernos vacías en el dump; efectos vía S38/S40).

## Reglas de uso (v2)

1. Toda cita usa IDs; los datos del Manifest citan `MANIFEST-2` + hash/version.
2. `GUIA_COMERCIAL`/`WIKI_COMUNITARIA` nunca elevan una afirmación por encima de `COMMUNITY_REPORTED`.
3. Solo `OFICIAL` (lectura directa) o `MANIFEST` permiten `VERIFIED_FROM_OFFICIAL_DATA`.
4. `CONFIRMED_EMPIRICALLY` requiere pruebas reproducibles identificables (metodología + condiciones), no artículos.
5. Re-verificación directa programada para S02–S04 en la próxima sesión.

| S40 | builders.gg — "Ticuu's Argent Ignitions" Solar Titan build (era MoT, 2026-08-02) | https://builders.gg/destiny/dim-builds/xfspfgq/ticuu-s-argent-ignitions | 2026-08-02 | 2026-12-26 | Textos vigentes de mods Armor 3.0 (Solar Weapon Surge/Stacks on Stacks/Charged Up con Armor Charge), Embers con stats (+10), uso de Ticuu's con fuentes externas de scorch (Khepri's Horn/Consecration) | BD_COMUNITARIA (build indexada) |
| S41 | Reddit r/destiny2 — "Ticcu's Solar Integration" (2022-09-14) | https://www.reddit.com/r/destiny2/comments/xdq0t2/ | 2022-09-14 | 2026-12-26 | **PROPOSICIÓN de rework (NO mecánica vigente)**: el único texto que afirma "Sacred Flame aplica 3 scorch stacks" — usado como EVIDENCIA EN CONTRA de H-015 (demuestra que en 2022 las detonaciones NO aplicaban scorch) | FORO_COMUNITARIO (propuesta) |

### Añadidos en VALIDATION-002 (2026-12-26)

| ID | Fuente | URL | Pub. | Consulta | Afirmación que respalda | Clase |
| --- | --- | --- | --- | --- | --- | --- |
| S42 | FullBoosts — "Destiny 2 Armor Mods Guide: Mod List, Energy, Armor Charge" (2026-11-25) | https://fullboosts.com/blog/destiny-2/articles/destiny-2-armor-mods-guide-list-energy-armor-charge | 2026-11-25 | 2026-12-26 | Costes vigentes de mods por ranura (Firepower 3, Impact Induction 2, Momentum Transfer 2, Heavy Handed 3, Surge 3, Stacks on Stacks 4 en piernas, Orbs of Restoration 2, Solar Resistance 2, Sniper DR 3, Bomber/Outreach 1, Distribution 3, Harmonic Siphon 1); energía 10 (T1–3) / 11 (T4–5); 4 sockets por pieza (1 general + 3 de ranura); reglas de Armor Charge (orbs→cargas por defecto, hold/spend/adjust); Melee Kickstart 9.7.0 | BD_COMUNITARIA (contrastada contra notas oficiales 9.0.0.1/9.5.0/9.7.0/9.7.0.1) |
| S43 | Bungie TWID — "This Week In Destiny 07/10/2025" | https://www.bungie.net/7/en/News/Article/twid_07_10_2025 | 2025-07-10 | 2026-12-26 | OFICIAL: "+10 stat mods = 3 energía, +5 = 1"; Font mods +20/+40/+50; Recuperación 70→15; Enhanced Athletics; cambios de ammo | OFICIAL (leída vía búsqueda; cita textual en resultado) |
| MANIFEST-3 | Bungie API Manifest (endpoint + mirror re-descargado, VALIDATION-002) | https://www.bungie.net/Platform/Destiny2/Manifest/ | `bnet.66137` | 2026-12-26 | Textos verbatim de Hellion/Heat Rises/Touch of Flame/Embers/Healing Grenade/Celestial Fire; perks de mods con plugCategoryIdentifier + energyCost (plugs legados vs vigentes); whitelists de sockets (DestinySocketTypeDefinition: v2_general + v2_<slot> por pieza); estructura Bushido (EquipableItemSet 1083114430); investmentStats de fragmentos (Torches −10 Grenade, etc.) | MANIFEST |

### Añadidos en EXPLORATION-001 (2026-12-26)

| ID | Fuente | URL | Pub. | Consulta | Afirmación que respalda | Clase |
| --- | --- | --- | --- | --- | --- | --- |
| S44 | Reddit r/destiny2 — "Best PvE Le Monarque build?" | https://www.reddit.com/r/destiny2/comments/1v2t639/best_pve_le_monarque_build/ | 2026-07-21 | 2026-12-26 | Loop Monarque+Gyrfalcon vigente (veneno+vólatil+weaken); "Monarque = uno de los mejores usos de Gyrfalcon"; alternativas Graviton Forfeit/Fortune's Favor | FORO_COMUNITARIO |
| S45 | light.gg — Gyrfalcon's Hauberk (act. 2026-09-27) | https://www.light.gg/db/items/461841403/gyrfalcons-hauberk/ | 2026-09-27 | 2026-12-26 | Volatile Rounds 9 s PvE / 3 s PvP al salir de invis; finisher invisible → +35% daño 6 s + overshield reserva (500% regen clase; 40 HP/10 s al desplegar) | BD_COMUNITARIA |
| S46 | Destinypedia — Caliban's Hand (act. 2026-11-17) + Reddit r/DestinyTheGame (2026-06-17) | https://www.destinypedia.com/Caliban%27s_Hand | 2026-11-17 | 2026-12-26 | Perk actualizado en patch 9.7.0 (scorch ticks→melee energy; ignition kills refund melee + overflow); comunidad: funciona con cualquier melee (exótico universal) | WIKI (transcripción) + FORO |
| S47 | Destiny2Hub — "Le Monarque 2026 Guide" | https://www.destiny2hub.com/articles/destiny-2-le-monarque-and-its-catalyst-remain-a-poison-powerhouse-in-2026.html | 2026-10-01 | 2026-12-26 | Catalizador Unrelenting (curación por bajas rápidas +20 recarga/estabilidad, 400 kills); obtención por kiosk Monument (requiere contenido legacy) | GUIA_COMERCIAL |
| S48 | Reddit r/DestinyTheGame — "Stasis Hunters are the secret winners of the final update" | https://www.reddit.com/r/DestinyTheGame/comments/1u3xoyf/ | 2026-06-12 | 2026-12-26 | Rework Stasis 9.7.0: shards intrínsecos; Grim Harvest re-trabajado (Frost Armor por shard; shatter con armas Stasis/Kinetic; daño→dodge energy); Shatter Grenade nueva; mods de artefacto de arco (Argent Quiver etc.) — TODO por verificar en juego salvo los textos ya vistos en Manifest | FORO_COMUNITARIO |
| S49 | TheGamer — "Stasis Keywords, Aspects, and Fragments Explained" (act. 2024-06) | https://www.thegamer.com/destiny-2-stasis-aspects-fragments-keywords/ | 2024-06-04 | 2026-12-26 | Frost Armor 4,5% DR/stack, máx 5 (8 con Rime); slow: Verglas 100/flecha PvE, Winter's Shroud 60; Renewal: enemigos dentro del Duskfield hacen 50% menos daño | GUIA_COMUNITARIA |
| S50 | builders.gg — builds Arc/Strand actuales (Trinity/Shinobu, Gifted Conviction, Abeyant+WK) | https://builders.gg/destiny/dim-builds/uvwz43q/trinity-ghoul | 2025–2026 | 2026-12-26 | Semántica de Bolt Charge (stacks por daño sostenido; rayo a máximos; stack→melee energy); Gifted Conviction (Tempest Strike→explosivos jolt + DR); Woven Mail ≈45% DR | BD_COMUNITARIA |
| S51 | Blueberries.gg — Trinity Ghoul + Catalyst (act. 2026-07-31) | https://www.blueberries.gg/weapons/destiny-2-trinity-ghoul/ | 2026-07-31 | 2026-12-26 | Catalizador Forked Lightning: Lightning Rod por cualquier baja con daño Arc; 400 kills; obtención del arma (RNG/Xur, sin kiosk) | GUIA_COMERCIAL |
| S52 | Reddit r/destiny2builds — "Bowbowbow-bow-bowbowbow" | https://www.reddit.com/r/destiny2builds/comments/1ujic1c/ | 2026-06-30 | 2026-12-26 | Estado de arcos legendarios por elemento (Non-Denouement/Voltshot; Point of the Stag rotativo IB); mods de artefacto que potencian arcos (35% primary bows); Trinity NO aplica jolt | FORO_COMUNITARIO |

### Añadidos en BUILD-003 (2026-12-26)

| ID | Fuente | URL | Pub. | Consulta | Afirmación que respalda | Clase |
| --- | --- | --- | --- | --- | --- | --- |
| S53 | Artefactos MoT multi-fuente: NeonLightsMedia "All Artifact Perks" (2026-12-23) + Gamerant (2026-06-19) + d2eg.xyz Endgame Index + ThePsychDr (9.7.0.3 + known-issues) | https://www.neonlightsmedia.com/blog/destiny-2-monument-of-triumph-all-artifacts-guide | 2026-06→12 | 2026-12-26 | Sistema de artefacto 2.0 (7 slots; tiers 1/2/3 con límites); **Implement of Curiosity** (Bows/Swords/Micro-Missiles): Semi-Auto Striker (precisión de arco→Armor Charge <2 cargas), Argent Quiver (recarga de arco consume carga→+daño/recarga 3 tiros; bug de recarga en Known Issues de Bungie), Elemental Daze, Reload at Range (Encrypted Data Disk) | BD_COMUNITARIA (4 fuentes independientes contrastadas) |
| S54 | Reddit r/DestinyTheGame — "Why does one class have 4 Void Fragment slots?" | https://www.reddit.com/r/DestinyTheGame/comments/t54p8w/ | 2022-03-02 | 2026-12-26 | Los aspectos otorgan ranuras de fragmento: Trapper's Ambush 1; Stylish Executioner y Vanishing Step 2 c/u → Stylish+Vanishing = 4 ranuras | FORO_COMUNITARIO (estructura coherente con Manifest: sockets de subclase) |

### Añadidos en VALIDATION-003 (2026-12-26)

| ID | Fuente | URL | Pub. | Consulta | Afirmación que respalda | Clase |
| --- | --- | --- | --- | --- | --- | --- |
| S55 | Bungie — "Dev Insights - Abilities & Armor Preview" (artículo oficial, 3.º Dev Insights pre-MoT) | https://www.bungie.net/7/en/News/Article/dev_insights_abilities_armor_preview | 2026-06-04 | 2026-12-26 | **Verbatim bajo Void → Volatile Rounds:** "Now increases weapon damage versus Champions by 10%. / Weapon damage with volatile rounds no longer stuns Barrier Champions. / Note: Weapon archetypes now govern weapon-based Champion stuns." Corrobora el mapa de verbos de subclase (los arquetipos solo gobiernan stuns de ARMA) | **OFICIAL** (leído vía búsqueda con texto completo; contenido íntegro en resultado de búsqueda) |
| S56 | Bungie Forums (report + respuesta de la comunidad con conocimiento del cambio) + Reddit r/DestinyTheGame hilo del Dev Insights | https://www.bungie.net/ur/Forums/Post/265292434 · https://www.reddit.com/r/DestinyTheGame/comments/1twsco6/ | 2026-06-24 / 2026-06-04 | 2026-12-26 | Confirmación de que la retirada del anti-Barrera por keywords (Radiant/Destabilizing/Volatile) es **comportamiento intencional** post-9.7.0 ("It's intended behaviour"; "they gave radiant and destabilizing rounds extra damage to champions"); sin reversiones publicadas después | OFICIAL_COMUNITARIO (foro oficial de Bungie + hilo de anuncio) |
| S57 | Bungie Help — "Destiny 2 Known Issues and Vital Information" (Monument of Triumph; última act. de la sección 7-jul-2026) | https://help.bungie.net/hc/en-us/articles/39007140765204 | 2026-07-07 | 2026-12-26 | **Bug OFICIAL:** "The Argent Quiver artifact perk is not giving bows bonus reload speed." Además: tras 9.7.0.2 "all artifacts had their selected perks reset"; "The Kindling Trigger artifact perk is only applying to one enemy hit at a time by Ticuu's Divination projectiles"; "Overpenetration from weapon perks can function inconsistently" | **OFICIAL** |
| S58 | light.gg — Argent Quiver (Artifact Perk, item 2659604386, API Season 29/MoT) | https://www.light.gg/db/items/2659604386/argent-quiver/ | act. 2026-06-22 | 2026-12-26 | Texto verbatim del perk: "Reloading a Bow consumes one stack of Armor Charge, granting increased damage and reload speed for your next 3 shots or until you stow your Bow." Marca "DOES stack with similar mods"; MODIFIED 6/22/2026 | BD_COMUNITARIA (lectura directa de la API/Manifest) |
| S59 | LFCarry — "Collective Obligation Exotic Guide" (post-9.7.0.6) | https://lfcarry.com/guides/destiny-2-collective-obligation-exotic-guide | 2026-12-08 | 2026-12-26 | El loop Gyrfalcon sigue descrito en dic-2026 como "Exiting Invisibility with Gyrfalcon's Hauberk grants instant Volatile Rounds" — **sin distinguir expiración natural vs ruptura manual** → H-023 sigue abierta sin evidencia nueva en ningún sentido | GUIA_COMERCIAL (solo para vigencia del reporte comunitario, no para mecánica) |

### Añadidos en GUIDE-003 (2026-12-26) — investigación de adquisición para la guía HTML

| ID | Fuente | URL | Pub. | Consulta | Afirmación que respalda | Clase |
| --- | --- | --- | --- | --- | --- | --- |
| S60 | Commemoration multi-fuente: godroll.tv lista craftables + skycoach "Best PvE Weapons" (2026-08-20) + Gamingcy (2026-11-16) + Destructoid (2024) | https://godroll.tv/weapons/craftable · https://skycoach.gg/blog/destiny/articles/best-pve-weapons-guide | 2024→2026 | 2026-12-26 | **CORRECCIÓN A B003:** Commemoration (MG Void Adaptive 450) procede del raid **Deep Stone Crypt (Beyond Light)**: drop del encuentro final (Taniks, The Abomination); cache final por 60 Spoils of Conquest; craftable con 5 Deepsight (red borders); rotator week permite farmeo libre del encuentro final. **NO es de Vow of the Disciple** (error en B003 v1/v2 §2/§10 corregido) | BD_COMUNITARIA (3 fuentes independientes convergentes 2026) |
| S61 | Refurbished A499: Blueberries.gg + Games.gg + Sportskeeda + Deltia's; item/vendor data | https://www.blueberries.gg/weapons/refurbished-a499-god-rolls/ · https://games.gg/destiny-2/guides/destiny-2-refurbished-a499-god-rolls/ · https://www.light.gg/db/items/3661051060/refurbished-a499/ · https://www.light.gg/db/vendors/1649420209/mechanic-deoriks/ | 2025-12→2026-08 / API actual | 2026-12-27 | A499 requiere Renegades; Lawless Frontier/campaña; reputación Pikers; Rank 2 abre Gear Shop con compra directa por Credits. **La ficha item lo clasifica como Legendary / ImagePower / Sniper Rifle con Disruption [Shield-Piercing]; ocupa la ranura Power/Pesada, no Kinetic.** No se sostiene Rank 5 = Tier 5 garantizado. Comparte ranura con Commemoration. | BD_COMUNITARIA + API/Manifest-backed (slot/perk), pasos de actividad respaldados por guía oficial Lawless Frontier |
| S62 | Bushido: GameRant + DotEsports + TheGamer + Destiny Wiki | https://gamerant.com/destiny-2-d2-how-where-get-farm-bushido-armor-set-monument-of-triumph/ · https://dotesports.com/destiny/news/bushido-armor-set-destiny-2 · https://destiny.wiki/wiki/Bushido_Greaves | 2025-08→2026-06 | 2026-12-27 | Bushido de Hunter: piezas brazos/piernas mediante Zavala → Focused Decoding → Armor. Coste comunitario listado: 1 Vanguard Engram + 3 Vanguard Ciphers + 15.000 Glimmer por pieza; no fijar números de página del menú, confirmar coste actual en UI. 2p Iaido cura por final blows con armas recién disparadas/recargadas. | BD_COMUNITARIA (precio sujeto a confirmación en juego) |
| S63 | Gyrfalcon/Rahool: Bungie Update 9.0.0.1 + respuesta de BNGHelp3 en Help Forum + bases de datos de armor pool | https://www.bungie.net/7/en/News/Article/destiny_update_9_0_0_1 · https://www.bungie.net/en/Forums/Post/264902896 | 2025-07-15 / 2025-07-31 | 2026-12-27 | Bungie eliminó Rahool Reputation Track y habilitó Novel focusing de armaduras exóticas de expansiones anteriores sin rank reset [S68]. Respuesta oficial de soporte indica 1 Exotic Engram + 1 Exotic Cipher para Novel Decryption. Antiguo requisito Rank 16 / reset de reputación = OUTDATED. Verificar el entitlement y el coste que muestre la UI de la cuenta. | OFICIAL (patch notes + respuesta cuenta de soporte Bungie); Witch Queen pool respaldado por API/datos |
| S64 | Catalizador Monarque: Destinypedia "Exotic Catalyst" (2026-11-12) + Blueberries "Catalysts" (act. Heresy, 2025-02-08) | https://www.destinypedia.com/Exotic_Catalyst · https://www.blueberries.gg/weapons/destiny-2-catalysts/ | 2025-02→2026-11 | 2026-12-26 | Catalizador de Le Monarque: **drop aleatorio por completar actividades de playlist** (Strikes/Crucible/Gambit, igual probabilidad); objetivo **700 kills** con el arma; otorga **Unrelenting** (regeneración por bajas rápidas; Guardias y combatientes poderosos cuentan x2+) y **+20 Recarga / +30 Estabilidad**; requiere Forsaken Pack (arma y catalizador) | BD_COMUNITARIA (2 fuentes + S47) |
| S65 | Sportskeeda — "Destiny 2 returning player guide 2026" (2026-06-12) | https://www.sportskeeda.com/mmo/destiny-2-returning-player-guide-2026-power-cap-activities-gear-tier-start | 2026-06-12 | 2026-12-26 | **Sistema vigente:** artefacto se selecciona **al final de la pantalla de inventario, lado izquierdo, bajo el Ghost**; 7 artefactos, **solo 1 activo**; perks se guardan en loadouts; poder máx 550; New Light Kits en Ikora (300 poder); Monument of Triumph: pilares de la Torre con **Legendary Marks** de triumphs. **Subclases Light (Void incl.): habilidades, aspectos, fragmentos, granadas, supers, melees y esquivas se compran en **Ikora → "Grow your Light"** por Glimmer | GUIA_COMERCIAL (multi-sección, coincidente con S66) |
| S66 | GameRant — "Every Artifact & Their Perks in Monument of Triumph" (2026-06-19) + NeonLightsMedia (2026-12-23, ya en S53) | https://gamerant.com/destiny-2-all-artifacts-best-perks-monument-of-triumph/ | 2026-06-19 | 2026-12-26 | 7 artefactos disponibles; **Implement of Curiosity** (Reclamation): elementos Solar/Stasis/Strand/Kinetic — armas **Bows/Swords/Micro-Missiles**; reglas de slots: T1 en los 7 slots, T2 solo en las últimas 5, T3 máx 2; perk columnas por artefacto | BD_COMUNITARIA |


### Añadidos en GUIDE-004 (2026-12-27)

| ID | Fuente | URL | Pub. | Consulta | Afirmación que respalda | Clase |
| --- | --- | --- | --- | --- | --- | --- |
| S67 | Bungie Help — Destiny 2: Forsaken Pack Guide | https://help.bungie.net/hc/en-us/articles/360049202531-Destiny-2-Forsaken-Pack-Guide | Vigente; consultada 2026-12-27 | 2026-12-27 | Forsaken Pack incluye 3 Forsaken Ciphers en la sección Forsaken del Monument to Lost Lights; cada cipher se canjea por un arma exótica Forsaken disponible en el archivo. | OFICIAL |
| S68 | Bungie — Update 9.0.0.1 + respuesta de BNGHelp3 en Bungie Help Forum | https://www.bungie.net/7/en/News/Article/destiny_update_9_0_0_1 · https://www.bungie.net/en/Forums/Post/264902896 | 2025-07-15 / 2025-07-31 | 2026-12-27 | Rahool Reputation Track eliminado; Novel focusing de armaduras exóticas de expansiones anteriores disponible inmediatamente sin rank reset. Respuesta BNGHelp3 indica 1 Exotic Engram + 1 Exotic Cipher para Novel Decryption. | OFICIAL (notas de actualización + respuesta cuenta de soporte) |
| S69 | Bungie — Dev Insights: Lawless Frontier Guide | https://www.bungie.net/7/en/News/article/lawless_frontier_guide | 2025-12-02 | 2026-12-27 | Renegades: Lawless Frontier, Tharsis Outpost, jobs, contratos, cofres, Dark Matter Ingots, reputación de sindicatos y exfiltración para preservar loot. | OFICIAL |
| S70 | Light.gg — Refurbished A499 item + Mechanic Deoriks vendor/rank rewards | https://www.light.gg/db/items/3661051060/refurbished-a499/ · https://www.light.gg/db/vendors/1649420209/mechanic-deoriks/ | API actual | 2026-12-27 | Refurbished A499 es Legendary / ImagePower / Sniper Rifle con Disruption [Shield-Piercing]. Piker Rank 2 abre Gear Shop para compra por Credits. **A499 ocupa Power/ranura pesada y no puede equiparse junto a Commemoration.** | BD COMUNITARIA / Manifest-backed API data |
| S71 | Destiny Wiki — Commemoration Pattern Triumph | https://www.destiny.wiki/wiki/Commemoration_(triumph) | Vigente; consultada 2026-12-27 | 2026-12-27 | Commemoration: Taniks, encuentro final de Deep Stone Crypt; cache final por 60 Spoils; patrón de 5 extracciones Deepsight; Beyond Light para acceder a la raid. | BD COMUNITARIA |
| S72 | Destiny Wiki — Bushido armor acquisition / Iaido | https://destiny.wiki/wiki/Bushido_Greaves | Vigente; consultada 2026-12-27 | 2026-12-27 | Bushido mediante Zavala Focused Decoding → Armor; coste listado 1 Vanguard Engram + 3 Vanguard Ciphers + 15.000 Glimmer por pieza; elegir piezas Hunter. | BD COMUNITARIA; coste sujeto a UI |
| S73 | Bungie Help — Monument of Triumph FAQ + Guardian Ranks | https://help.bungie.net/hc/en-us/articles/50100493304468--13-Monument-of-Triumph-FAQ · https://help.bungie.net/hc/en-us/articles/19985032189972-Guardian-Ranks | 2026 / vigente | 2026-12-27 | Arc/Solar/Void Aspects, Fragments y elementos de subclase Light se obtienen con Ikora por Glimmer; Guardian Ranks pueden desbloquear funciones permanentes como Armor Modifications. No se fija un rango por mod sin validar UI actual. | OFICIAL |
| S74 | Light.gg — Le Monarque Catalyst | https://www.light.gg/db/items/466834938/le-monarque-catalyst/ | API actual | 2026-12-27 | Catalizador de Le Monarque: 700 objetivos, Unrelenting, +20 Reload Speed y +30 Stability. El drop de playlist sigue siendo COMMUNITY_REPORTED. | BASE DE DATOS COMMUNITY / API |
| S75 | Bungie Update 9.7.0 + Light.gg artifact perk data + Bungie Known Issues | https://www.bungie.net/7/en/News/Article/destiny_update_9_7_0 · https://www.light.gg/db/items/2659604386/argent-quiver/ · https://www.light.gg/db/items/3153265452/semi-auto-striker/ · https://help.bungie.net/hc/en-us/articles/39007140765204 | 2026-06→07 | 2026-12-27 | Artifact 2.0 (siete artefactos disponibles); texto de Argent Quiver/Semi-Auto Striker; Bungie listó un bug de bonus de recarga para Argent Quiver. No se contabiliza un valor numérico de daño no medido. | OFICIAL + BASE DE DATOS COMMUNITY/API |
