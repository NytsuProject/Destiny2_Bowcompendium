# B002 — "Flama Causal" · Warlock Solar · Ticuu's Divination (Mark & Detonate)

- **Fecha de investigación:** 2026-12-26 · **Sandbox:** 9.7.0.6 · **Manifest:** `bnet.66137`
- **Modalidad:** PvE versátil (prioridad), con aplicación razonable en PvP
- **Advertencia de validación:** build teórica (`THEORETICALLY_VALIDATED` en estructura; componentes etiquetados inline). **No se ha probado en juego.** Las puntuaciones son estimaciones.
- **Filosofía:** movilidad aérea, marcar-detonar constantemente con el arco, explosiones en cadena, regeneración casi permanente de habilidades y curación continua — sin ceder el protagonismo del arco.

---

## 1. Build ganadora: concepto

**Warlock Solar (Dawnblade) + Ticuu's Divination + Dawn Chorus.**

El arco ES el motor de la build: el disparo desde la cadera marca hasta 3 enemigos con *Sacred Flame*; una flecha ADS detona las marcas y las explosiones encadenan entre marcados; la economía de scorch/ignition que el propio arco genera alimenta curación (Firesprites/restoration), energía de melee (Dawn Chorus) y recarga de clase. El Warlock juega aéreo (Heat Rises: dispara planeando; Phoenix Dive: descenso con curación y mortero de Hellion).

## 2. Por qué fue elegida (comparación de candidatas)

Se compararon 5 configuraciones con enfoques mecánicos distintos (todos los textos de perks/intrínsecos citados son del Manifest `bnet.66137` salvo indicación):

| Candidata | Núcleo | Fortalezas | Por qué no ganó |
| --- | --- | --- | --- |
| **A. Warlock Solar — Ticuu's + Dawn Chorus** ✔ | El arco genera marcas/detonaciones y economía scorch→curación/melee | Ciclo 100% nativo del arco; supervivencia Solar top; cobertura Overload+Unstoppable con UNA arma; PvP decente; adquisición fácil | — (ganadora) |
| B. Titan Strand — Wish-Keeper + Oathkeeper + grapple | Ataduras/telarañas + woven mail + movilidad grapple | Movilidad máxima; doble cobertura Barrier+Suspend; tanky | Requiere Lightfall + 4 runs Expert para Refits; interacción Oathkeeper×Snareweaver sin verificar (H-005); daño vs resistentes modesto; PvP débil |
| C. Hunter Void — Le Monarque + invis/devour | Veneno que se propaga + invisibilidad | Supervivencia excelente; PvP fuerte; kiosk fácil | Motor de habilidades menos nativo del arco (granada/melee alimentan el loop); un solo Champion cubierto por el arco |
| D. Hunter Arc — Trinity + Lucky Raspberry (B001) | Cadena Lightning Rod + granadas jolt | Mejor limpieza pura | Especializada en add-clear: floja vs resistentes/jefes y sin cobertura Unstoppable; motor depende de granada |
| E. Void híbrida — arco legendario (Anamnesis) + Buried Bloodline | Volatile/Devour/weaken | Sostenimiento brutal | Diluye la identidad (el sidearm exótico es co-protagonista); drop RNG del dungeon |

Rechazadas en fase temprana: Solar Hunter con arco Incandescent (supervivencia Solar del Hunter insuficiente), Stasis + Verglas Curve (perfil de daño débil en high-end), Prismatic con class item exótico (RNG de obtención + identidad diluida).

**Razones decisivas de la ganadora:** (1) único arco del juego cuyo kit convierte el arma en el sistema de habilidades completo; (2) el loop de supervivencia se cierra con bajas del propio arco (Ember of Empyrean: "Solar **weapon** or ability final blows extend…"); (3) cobertura de Overload (arquetipo Lightweight, oficial) + Unstoppable (verbo Ignition, oficial) sin cambiar de arma; (4) adquisición casi sin fricción; (5) la misma base funciona en PvP sin reconstruir.

## 3. Equipamiento completo

| Slot | Ítem | Configuración | Fuente/estado |
| --- | --- | --- | --- |
| Energía (principal) | **Ticuu's Divination** (Exótico, Solar, Lightweight, draw 567 ms — Manifest) | Intrínsecos Sacred Flame + Causality Arrows; **catalizador Causality Quiver** (texto oficial del Manifest) | Kiosk "Exotic Archive" → `AVAILABLE_WITH_REQUIREMENTS` |
| Cinética (secundaria) | Especial cinética según contenido (ver §9 Variantes). Ejemplo base: sniper Stasis **Conspiracy Honed** (Renegades) — arquetipo/stun `UNKNOWN`, verificar | Cubre situaciones particulares (Barrera, DPS corto) | Dungeon Equilibrium → `AVAILABLE_WITH_REQUIREMENTS` |
| Pesada | **Cataclysmic** (LFR Precision, Void) — craftable, pools actualizados a paridad tier (oficial 9.7.0); rolls objetivo: Focused Fury (25% oficial) / Bait and Switch (comunidad) | DPS de jefe | Vow of the Disciple (requiere Witch Queen) → `AVAILABLE_WITH_REQUIREMENTS`; alternativa: cualquier LFR Precision |
| Exótico armadura (casco) | **Dawn Chorus** | Intrínseco **Rites of Ember** (texto oficial, ver §5) | Exótico de mundo/focusing → `AVAILABLE` |
| 4 piezas legendarias | **Set Bushido** (brazos + pecho + piernas + class item — el casco lo ocupa el exótico) | **4p legal con exótico**: el set Bushido incluye piezas de class item por clase (Bushido Bond/Cloak/Mark — Manifest) ⇒ brazos+pecho+piernas+class item = 4p → **2p Iaido + 4p Unfaltering Focus activos a la vez** (ambos bow-native) | Pinnacle Ops [S38/S20 — comunidad] → `AVAILABLE_WITH_REQUIREMENTS` |
| Arquetipos armadura | Orientar a **Grenade/Melee/Weapons** (nombres de arquetipos `UNKNOWN`; Ghost mods orientan el farming — comunidad) | — | Farming Pinnacle Ops/vendors → `AVAILABLE` |

> **Legalidad del set verificada:** 4 piezas Bushido (brazos/pecho/piernas/class item) + Dawn Chorus en el casco = 4p del set + exótico, configuración válida (el exótico no rompe el set bonus — regla oficial Armor 3.0). El 2p Iaido queda cubierto por los mismos 4p.

### Subclase (Solar — Dawnblade)

| Componente | Elección | Texto oficial (Manifest) |
| --- | --- | --- |
| Super | **Daybreak** | "Weave Solar Light into blades and smite your foes from the skies." + Dawn Chorus: los proyectiles de Daybreak **encienden** al impacto |
| Aspecto 1 | **Hellion** | "Activate your class ability to summon a Solar mortar… Targets damaged by the mortar are **scorched**. Hellion damage is scaled by the enhanced benefit of the **Grenade stat**." |
| Aspecto 2 | **Heat Rises** | "You can fire weapons, melee, and throw grenades while gliding. [Grenade]: Hold to consume your grenade, gaining Heat Rises and releasing a burst of **healing** energy…" |
| Fragmento 1 | **Ember of Empyrean** | "Solar **weapon or ability** final blows extend the duration of restoration and radiant effects applied to you." |
| Fragmento 2 | **Ember of Searing** | "Defeating scorched targets grants **melee energy** and creates a **Firesprite**." |
| Fragmento 3 | **Ember of Mercy** | "Picking up a Firesprite grants **restoration**." (+ restauración al revivir) |
| Fragmento 4 | **Ember of Torches** | "Powered melee attacks against combatants make you and nearby allies **radiant**." |
| Alternativas de fragmento | Ember of Singeing ("class ability recharges faster when you scorch targets"), Ember of Combustion ("Final blows with a Solar Super cause targets to ignite and creates a Firesprite") | — |
| Granada | **Healing Grenade** | "A grenade that cures allies on impact and creates an Orb of benevolent Solar Light, granting restoration to allies when picked up." |
| Melee | Powered melee Solar (nombre actual exacto `UNKNOWN` — verificar en juego; históricamente "Snap"/Incinerator Snap) | Alimenta Ember of Torches (radiant) |
| Habilidad de clase | **Phoenix Dive** | "Activate while midair to quickly descend and restore your health. While Daybreak is active, descend causes explosive damage and returns Super energy." — activa el mortero de Hellion (texto de Hellion: "activate your class ability") |
| Salto | Glide (Strafe/Burst) + **Heat Rises** dispara planeando | Oficial |

### Mods (era Armor 3.0)

- **⚠️ Oficial (Manifest):** los mods clásicos de arco (**Bow Targeting, Bow Dexterity, Bow Reserves**), Recuperation, Bomber e Insulation están **deprecados** ("no longer functions"). No usar guías antiguas.
- Sugerencia (nombres/slots según guía comunitaria 2026 [S38]; verificar en juego):
  - **Casco:** Harmonic Siphon (bajas rápidas con arma del elemento del Super → Orbs; Ticuu's es Solar = coincide con Daybreak).
  - **Brazos:** Impact Induction (daño de granada → energía de melee; alimenta el loop de Dawn Chorus) o Firepower.
  - **Pecho:** (mod defensivo/unflinching vigente — nombre exacto `UNKNOWN`).
  - **Piernas:** Solar/energy **Weapon Surge** (recoger Orbs → +daño de arma de energía — el arco).
  - **Class item:** utilidad (`UNKNOWN`).
  - Socket general: mods de stat según §4.
- Verificados vivos en el Manifest: Heavy Handed, Impact Induction, Bolstering Detonation, Absolution, Radiant Light, Solar Siphon.

## 4. Estadísticas objetivo (sistema Armor 3.0, 6 stats)

| Stat | Objetivo | Justificación |
| --- | --- | --- |
| **Grenade** | 100 | Hellion escala oficialmente con el stat Grenade; la granada curativa vuelve antes |
| **Melee** | 80–100 | Dawn Chorus devuelve melee por daño de scorch/ignition; el melee pone Radiant (Torches) |
| **Class** | 80–100 | Phoenix Dive (curación + mortero) es el botón de movilidad/seguridad |
| **Weapons** | 80–100 | Daño del arco vs minor/major (tramo 0–100 según H-006 — `COMMUNITY_REPORTED`) |
| **Health** | 40–60 | Lo cubre la curación continua (restoration/granada/dive) |
| **Super** | bajo | Daybreak es herramienta situacional; no construir alrededor |

Con tuning socket de piezas T5 (−5/+5) para cerrar los objetivos. No perseguir máximos absolutos: la sinergia (Hellion+Dawn Chorus) pesa más que 5 puntos de stat.

## 5. Funcionamiento — sinergias detalladas

**Motor del arco (oficial):** hip-fire dispara 3 proyectiles teledirigidos que marcan hasta 3 objetivos con Sacred Flame (duración 10 s PvE según light.gg [S31]); una flecha ADS **detona** las marcas al instante (Causality Arrows); los marcados explotan también **al morir** y cuando otra explosión de Sacred Flame los alcanza ⇒ reacciones en cadena. Con el catalizador **Causality Quiver** (texto oficial): el perfect-draw de precisión que detona aumenta el daño de las flechas temporalmente, y golpear a un no-marcado refresca la duración de las marcas restantes.

**Economía Solar (textos oficiales):**
1. Las detonaciones/mortero/día-roto producen **scorch** (aplicación de scorch por Sacred Flame: `COMMUNITY_REPORTED` — H-015; el mortero de Hellion y Daybreak scorch son oficiales).
2. Bajas de scorched → **Ember of Searing**: energía de melee + Firesprite.
3. Firesprite → **Ember of Mercy**: restoration.
4. Bajas con el arco (arma Solar) → **Ember of Empyrean**: extienden restoration y radiant ⇒ **el bucle de curación se sostiene matando con el arco**.
5. Daño de scorch/ignition → **Dawn Chorus (Rites of Ember)**: energía de melee; melee → **Ember of Torches**: **radiant** (+daño de arma — valor exacto `COMMUNITY_REPORTED`) ⇒ más daño de arco ⇒ más scorch ⇒ más melee.
6. **Phoenix Dive** (movilidad + curación) activa el **mortero de Hellion** (texto oficial de Hellion: "activate your class ability") — dive agresivo sobre un grupo = scorch de área + curación propia.
7. **Heat Rises** permite marcar/detonar **planeando** (combate aéreo) y consumir la granada como cura de área si no hay objetivos para la Healing Grenade.

## 6. Rotación de combate

1. **Inicio:** acércate disparando desde la cadera (marcas), mientras planeas/strafes — el hip-fire de Ticuu's no necesita puntería fina.
2. **Primera sinergia:** perfect-draw ADS sobre un marcado ⇒ detonación ⇒ si hay otros marcados cerca, cadena ⇒ scorch por todas partes.
3. **Mantenimiento:** los muertos dejan Firesprites (Searing) → recógelas planeando (Mercy = restoration); el melee regenerado (Dawn Chorus) se gasta en cuanto está (Torches = radiant); la granada curativa se lanza al equipo o se consume (Heat Rises).
4. **Recuperación de habilidades:** granada daña → melee (Impact Induction); scorch/ignition daña → melee (Dawn Chorus); melee → radiant → arco mata más rápido; bajas de arco → extienden restoration (Empyrean). Todo alimenta todo.
5. **Si pierdes el ciclo:** Phoenix Dive (cura + mortero con scorch) reinicia la economía; Healing Grenade como red de seguridad; los morteros de Hellion siembran scorch sin apuntar.
6. **Enemigos resistentes:** detonación perfect-draw (daño máximo) + melee radiant + si aguanta, granada + mortero + repito marcado. El DoT de scorch suma mientras reposiciono.
7. **Contra un jefe:** mantengo marcas para el control y el radiant; fase de daño → Cataclysmic (LFR) con Focused Fury; Daybreak si hay adds. El arco sigue siendo el arma de transición y add-clear.

## 7. Evaluación por contenido (estimaciones)

- **Strikes/normal:** sobresaliente; cadenas constantes.
- **Grupos/oleadas:** sobresaliente (3 marcas × cadenas × mortero).
- **Mayores/majors:** muy buena (detonación perfect-draw + DoT scorch + radiant).
- **Mundo abierto:** sobresaliente (aéreo, movilidad, sin munición de arco).
- **GM/alta dificultad:** buena con ajustes (§9); sin prueba en juego — el Umbral de daño vs élites de GM no está cuantificado.
- **Dungeons/raids:** sólida en add-clear y supervivencia; DPS de jefe depende del heavy.
- **Campeones:** Overload ✔ (arquetipo, oficial) · Unstoppable ✔ (Ignition, oficial) · **Barrera ✘** (swap a especial — §9).
- **Solo:** excelente autonomía (curación triple vía: granada, sprites, dive).
- **Coop:** aporta Orbs (Siphon), restoration a aliados (granada/Mercy), radiant (Torches) al equipo cercano.
- **PvP:** aplicable sin reconstruir (Ticuu's PvP: marca 5 s; detonación castiga peeks [S36]); variante recomendada en §9.

## 8. Adquisición (ruta ordenada)

1. **Ticuu's Divination** — Kiosk "Exotic Archive" (Torre). Coste reportado [S32]: 1 Exotic Cipher + 100.000 Glimmer + 200 Microphasic Datalattice + 1 Ascendant Shard → `AVAILABLE_WITH_REQUIREMENTS`. Sin expansión requerida.
2. **Catalizador (Causality Quiver)** — históricamente quest "Points Piercing Forever" de Banshee-44 [S33 histórico]; estado actual en 9.7.0.6: `UNKNOWN` (H-017) — comprobar en el juego; el arma funciona sin catalizador (pierde el refresco de marcas y el buff de daño).
3. **Dawn Chorus** (casco Warlock) — exótico de mundo / Rahool focusing / engrams [S35 — comunidad] → `AVAILABLE`.
4. **Subclase Solar** — kit base (aspects/fragments de Solar disponibles a todos) → `AVAILABLE`.
5. **Set Bushido 4p** (brazos/pecho/piernas/class item) — farmeo Pinnacle Ops [S38/S20 — comunidad] → `AVAILABLE_WITH_REQUIREMENTS` (grind). Con él: Unfaltering Focus (reducción de daño por bajas de arco) + Iaido (cura por bajas con draw fresco).
6. **Cataclysmic** — Vow of the Disciple (Witch Queen); craftable, pools actualizados y paridad tier (oficial 9.7.0); raid en rotación featured con T5 farmable → `AVAILABLE_WITH_REQUIREMENTS`. Alternativa sin raid: cualquier LFR Precision del pool.
7. **Especial cinética** — opciones del pool actual → `AVAILABLE` (elegir por contenido).
8. Nada de lo esencial es `UNAVAILABLE`.

## 9. Variantes

- **Barrera dominante (GM):** cinética con arquetipo Precision/Adaptive o sniper **Disruption** (oficial: Barrier); p. ej. sniper Stasis de Equilibrium (verificar arquetipo `UNKNOWN`).
- **DPS de jefe:** fragmentos → Ember of Singeing (por Combustion/Empyrean según preferencia); casco de set Bushido NO (exótico fijo); heavy LFR + tu especial favorito; mantener marcas para adds en fases intermedias.
- **Supervivencia máxima (GM/solo):** fragmento Torches → Mercy ya está; añadir Singeing para dive/rift más frecuente; priorizar Health en tuning.
- **Máxima movilidad:** Heat Rises + Icarus Dash como 2º aspecto (renuncias a Touch of Flame/Hellion según slot — evaluar en juego).
- **PvP:** mismo núcleo (Ticuu's marca 5 s; castiga peeks); fragmentos → Combustion/Tempering; exótico alternativo clásico de esta build: Wings of Sacred Dawn [S36 — comunidad]; granada curativa sigue siendo top.

## 10. Limitaciones

1. **Barrera sin cobertura propia** (requiere swap o compañero).
2. **DPS de jefe modesto con el arco** (por diseño de la clase de arma) — el heavy es obligado en fases largas.
3. **Marcas limitadas a 3 objetivos** por disparo de hip-fire; cadenas requieren proximidad entre marcados.
4. **H-015 (scorch de Sacred Flame) sin verificar** — si las detonaciones no aplican scorch, el buce de Searing/Empyrean depende del mortero (Hellion) y del Super; la build sigue funcionando pero pierde parte del loop.
5. **Movilidad terrestre de Warlock** inferior a Hunter/Titan-grapple; la movilidad aquí es aérea (glide+dive).
6. **Hip-fire no apunta a voluntad** (teledirigido a los 3 más cercanos al retícula).
7. Mods de armadura de arco deprecados: no hay "Bow Dexterity" que acelerar el draw; el draw 567 ms es fijo salvo perks del propio juego (p. ej., Collective Purpose no aplica — es origin de raid TFS).
8. Sin pruebas en juego por parte del lab: todas las cifras de daño son de bases de datos comunitarias [S31] y las puntuaciones, estimaciones.

## 11. Validación (niveles por componente)

| Componente | Nivel |
| --- | --- |
| Kit Ticuu's (mark/detonate/catalizador texto) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` + números de daño `COMMUNITY_REPORTED` [S31] |
| Dawn Chorus (Rites of Ember) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Aspectos/fragmentos Solar (Hellion, Heat Rises, Empyrean, Searing, Mercy, Torches, Combustion, Singeing, Phoenix Dive, Daybreak, Healing Grenade) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Slots de fragmentos (4 con aspectos de 2 slots) | `VERIFIED_FROM_OFFICIAL_DATA` (respuesta oficial en foros Bungie.net [S37]) |
| Scorch de Sacred Flame → loop completo | `COMMUNITY_REPORTED` / `HYPOTHESIS` (H-015) |
| Radiant ~+20% daño de arma | `COMMUNITY_REPORTED` |
| Números de explosión (295 PvE / 5,5 m) | `COMMUNITY_REPORTED` (light.gg, actualizado 2026-07-14) |
| Cobertura Overload (Lightweight) y Unstoppable (Ignition) | `VERIFIED_FROM_OFFICIAL_DATA` (notas 9.7.0 leídas directamente [S01]) |
| Mods Armor 3.0 (slots/nombres) | `COMMUNITY_REPORTED` [S38] + deprecados confirmados por Manifest |
| Rendimiento real del ciclo | **HYPOTHESIS** — pendiente de prueba en juego |

## 12. Fuentes

- [S01] Notas oficiales 9.7.0 (lectura directa, chunks 6–8): buffs de arcos, Anti-Champion 2.0, Adagio.
- [MANIFEST-2] `weapons/manifest/bows_extract.json` + extracción de esta sesión: textos oficiales de Ticuu's (Sacred Flame/Causality Arrows/Causality Quiver), Dawn Chorus (Rites of Ember), aspectos/fragmentos Solar, Phoenix Dive/Daybreak/Healing Grenade, stats de Ticuu's (draw 567, Imp 68, Acc 32), deprecación de mods.
- [S31] light.gg — Ticuu's Divination (actualizado 2026-07-14): números de Sacred Flame, PVE 4.6/PVP 3.5, stagger/Unstoppable.
- [S32] ProGameTalk (2026-05-14): coste de kiosk y catalizador.
- [S33] GameSpot (2021, histórico): quest del catalizador "Points Piercing Forever".
- [S35] Onlyfarms (2026-11-15): obtención de exóticos/Rahool.
- [S36] r/CrucibleGuidebook (2024, comunidad): uso de Ticuu's en PvP y mecánicas de marcaje.
- [S37] Foros Bungie.net (respuesta de EckyThump, 2022): 2 slots por aspecto Solar Warlock → 4 fragmentos.
- [S38] GamingProMax (2026-06-18): slots/nombres de mods Armor 3.0.
- [S20/S39] TheGamer/GamingProMax: stats Armor 3.0 y set bonuses.

Detalle y fechas de consulta: `sources/SOURCES.md`.
