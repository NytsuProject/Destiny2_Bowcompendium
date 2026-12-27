# CURRENT_SANDBOX — Estado del sandbox de Destiny 2

**Fecha de investigación:** 2026-12-26 (re-auditado: AUDIT-001; re-verificado: VALIDATION-002)
**Versión del juego comprobada:** Update 9.7.0.6 (20-oct-2026) + actualización de mantenimiento 19-nov-2026 (sin número publicado)
**Versión del Manifest verificada:** `245114.26.10.13.2000-1-bnet.66137` (2026-12-26, vía endpoint oficial + mirror verbatim; re-verificada en VALIDATION-002) — **VALIDATION-003 (2026-12-26): re-verificación del endpoint BLOQUEADA por el entorno (egress); sin cambio confirmado → bnet.66137 sigue siendo la última verificada; deuda abierta con causa registrada (audit §V-6)**
**Última actualización de CONTENIDO:** 9.7.0 "Monument of Triumph" (9-jun-2026) — anunciada por Bungie como la última de contenido en vivo.
**Último parche de BALANCE:** 9.7.0 (9-jun-2026); 9.7.0.2 (23-jun) contiene fixes de exóticos/actividades y al menos un cambio de arma pendiente de identificación exacta.
**Último HOTFIX:** 9.7.0.6 (20-oct-2026, Eververse).
**Última actualización TÉCNICA/mantenimiento:** 19-nov-2026 (contenido de cambios desconocido — deuda abierta).
**Última información oficial disponible:** calendario dic-2026 (Iron Banner 15–22 dic; Trials resto de fines de semana), roadmap Unvaulting/Celebration (feb-2027 próximo hito anunciado).
**Responsable:** Destiny 2 Bow Lab

> **Regla tras AUDIT-001:** NO declarar el sandbox "permanentemente inmutable". Bungie comunicó explícitamente que puede publicar hotfixes por salud y estabilidad del juego, y el programa "Destiny 2 Celebration" puede traer cambios. El sandbox es estable, no congelado por contrato. Toda afirmación de estabilidad debe re-verificarse en cada sesión contra las fuentes oficiales (§8).

---

## 1. Contexto macro: el juego entró en modo legado

- Bungie anunció el 21-may-2026 que *Monument of Triumph* (9.7.0, 9-jun-2026) sería la **última actualización de contenido en vivo**; el juego permanece online y jugable, con parches de mantenimiento/hotfixes solo por salud y estabilidad. [S02][S03][S05]
- Las expansiones *Shattered Cycle* y *The Alchemist* (Year 9 planificadas) fueron **canceladas**; *Renegades* (2-dic-2025) es la última expansión completa. [S05]
- **Consecuencia para el laboratorio:** el ritmo de cambios es mínimo (hotfixes ocasionales posibles). Las builds documentadas son estables en la práctica, pero **cada sesión debe re-verificar las fuentes oficiales antes de ampliar conclusiones** (ver §8). [S03][S27]

### Historial de parches posteriores a 9.7.0 [S07][S06]

| Versión | Fecha | Cambios relevantes para arcos |
| --- | --- | --- |
| 9.7.0 | 9-jun-2026 | Actualización mayor final (ver §3–§5). |
| 9.7.0.1 | 16-jun-2026 | Conductor's Keep re-habilitado; fix Calus soft-lock. Sin cambios de armas. |
| 9.7.0.2 | 23-jun-2026 | Parche grande de bugfixes (actividades, sets de armadura, exóticos, habilidades). Una reducción de arma reportada — **detalle pendiente de verificar**. |
| 9.7.0.3 | 7-jul-2026 | Fixes de Pantheon, Duality Master, mapa Meltdown. Sin cambios de armas. |
| 9.7.0.4 | 28-jul-2026 | Set bonuses de armadura deshabilitados en Crucible; mapa Disjunction retirado de playlists. Sin notas publicadas. |
| 9.7.0.5 | 7-oct-2026 | Acción back-end contra cheaters. Sin cambios de balance. |
| 9.7.0.6 | 20-oct-2026 | Fix Eververse (Bright Dust). Sin cambios de balance. |
| (sin versión) | 19-nov-2026 | Actualización/mantenimiento (v4.04 / 1.199 en consolas). Contenido de los cambios **desconocido — pendiente de verificar**. |

- Eventos estacionales **retirados**: Dawning, Festival of the Lost, Guardian Games, Solstice. Algunas armas de eventos se obtienen por engrams de un vendedor del Monument of Triumph. [S02][S27]
- Programa de **unvaulting** ("Unvaulting Pass 1"): Red War, Curse of Osiris, Warmind, Forsaken, sus strikes, 5 raids y la Menagerie volverán gratis para todos; pre-producción hasta ~ene/feb-2027 y ~12 meses de producción → objetivo temprano-2028. [S28]
- Diciembre 2026: sin Dawning; Iron Banner 15–22 dic-2026; Trials en los demás fines de semana incl. Navidad y Año Nuevo. [S27]

---

## 2. Sistemas fundamentales vigentes (era Edge of Fate + MoT)

### 2.1 Gear Tiers (armas y armaduras) [S21][S22][S01]

- Toda arma/armadura legendaria post-Edge-of-Fate cae con tier 1–5 (marcado con pips).
- **Armas:** T2 = perks mejorados; T3 = 2 perks por columna (+ desbloquea Enhanced Weapon Mods); T4 = componentes mejorados (cañones/cargadores); T5 = origin trait mejorado, 3 perks por columna (drops orgánicos), cosméticos únicos.
- **Armadura:** el tier define el total de stats (T5 = 75 por pieza) y socket de tuning (−5/+5 o +1 a los tres stats más bajos); T4+ = 11 de energía de mods.
- **9.7.0:** las armas fabricadas (crafted) y los Adepts de raid con Reshape **pueden alcanzar el poder de Gear Tier 5** vía mesa de fabricación; en la pantalla del arma hay socket de "Tier Up" (cuesta Glimmer, Ascendant Alloys, Enhancement Prisms). La subida de tier **no añade perks/columnas**: solo mejoras de tier y cosméticos. [S01]
  - Nota oficial: "Only weapons with an Enhanced Intrinsic can achieve the additive stat boost based on the weapon's Gear Tier." [S01]
- **Armadura exótica:** desde 9.7.0, toda armadura exótica tiene stats Tier 5 y acceso a tuning mods (retroactivo a todo lo obtenido post-EoF, salvo rolls de Collections). Las armas exóticas **no tienen tiers**. [S02][S08]
- Los drops pre-Edge-of-Fate no son tiered (salvo la ruta de actualización descrita arriba). [S21]

### 2.2 Armor 3.0 — stats, arquetipos y set bonuses [S20][S23][S08]

- Los stats de armadura escalan hasta **200**. Cada pieza cae con 3 stats según su arquetipo (6 arquetipos originales + **6 nuevos en 9.7.0** con pareos de stats distintos; los Ghost mods pueden orientar el farming). [S08]
- Stat **Weapons** (0–200): 0–100 gobierna recarga, manejo y **daño de armas vs menores y mayores PvE**; 101–200 añade munición por bricks y **daño de armas vs Guardians y jefes PvE**. A 200: +10% recarga, +10% manejo, **+15% daño de arma (Primary/Special)** o +10% (Heavy), +5% vs Guardians, +100% bricks de munición doble. [S20] — **CRÍTICO para builds de arco** (ver `research/MECHANICS_BOW_DMG_9_7_0.md`).
- **Set bonuses** (2 piezas y 4 piezas de un mismo set; siempre activos): con 5 slots se puede usar set de 4 + exótico, o dos sets de 2 + exótico. [S20]
  - Sets conocidos: TechSec (PvE, daño Kinético vs escudos), **Bushido (Pinnacle Ops — 4p: kills con arco/escopeta/espada reducen daño entrante, extensible)**, Last Discipline (Crucible), Twofold Crown (Trials), Aion Renewal/Adapter (Kepler), Lustrous (Solstice, evento retirado), Collective Psyche (Desert Perpetual), Shrewd/Thriving Survivor (Lawless/Renegades). [S20][S23]
  - 9.7.0.4: **set bonuses deshabilitados en Crucible.** [S07]
- Transmog: desde 9.7.0 se pueden aplicar ornaments de armadura legendarios (y de cualquier rareza) sobre piezas exóticas; visibles solo en PvE. [S02][S03]

### 2.3 Artefactos 2.0 [S01][S24]

- Los 7 artefactos históricos están **disponibles a la vez**, sin rotación; los mods se guardan en los loadouts.
- **Los mods Anti-Champion fueron eliminados de los artefactos** (movidos a intrínseco por arquetipo).
- Los mods de artefacto están **deshabilitados en Crucible competitivo** (Glory, Trials). [S01]
- ~~Deuda de verificación: catálogo completo de mods de los 7 artefactos relevantes para arcos~~ — **Parcialmente resuelto en BUILD-003 (2026-12-26):** modelo 2.0 corroborado (7 slots; tiers 1/2/3 con límites) y catálogo del artefacto **Implement of Curiosity** (Bows/Swords/Micro-Missiles: Semi-Auto Striker, Argent Quiver + known-issue de recarga, Elemental Daze, Reload at Range) documentado con multi-fuente [S53] — `COMMUNITY_REPORTED`; catálogo completo de los 7 artefactos sigue en deuda.

---

## 3. Anti-Champion 2.0 [S01][S24][S25]

Cada arma tiene un stun de Champion **intrínseco por arquetipo**; basta disparar y golpear. Los exóticos reciben asignaciones individuales (no heredan de su arquetipo necesariamente). Radiant y Volatile Rounds ya **no** aturden Barrera; ahora aumentan el daño vs Champions. Verbos con interacción: Overload ← Slow/Jolt/Suppress; Unstoppable ← Shatter/Blind/Ignition/Suspend. **Re-corroborado en VALIDATION-003 (2026-12-26)** con la fuente primaria Dev Insights "Abilities & Armor Preview" (4-jun-2026 [S55], verbatim: "Weapon damage with volatile rounds no longer stuns Barrier Champions" + "+10% versus Champions") y foro oficial Bungie (24-jun-2026 [S56], "intended behaviour", sin reversiones hasta 9.7.0.6) → H-030 `OUTDATED`; H-031 (suppress→Overload) promovida a `VERIFIED_FROM_OFFICIAL_DATA` por este mapa de verbos [S01].

**Asignación oficial por arquetipo (notas 9.7.0):** [S01]

| Arquetipo base | Efecto |
| --- | --- |
| Aggressive / High Impact | Unstoppable |
| Precision / Adaptive | Barrier |
| Lightweight / Rapid-Fire | Overload |

Arquetipos especializados (selección oficial): Support AR→Overload, Adaptive Burst LFR→Barrier, Disruption Sniper→Barrier, Caster Sword→Barrier, Vortex Sword→Overload, Wave Sword→Unstoppable, Rocket-Assisted Sidearm→Unstoppable, Aggressive Burst SMG/Pulse→Unstoppable, **Dynamic Heat Weapons→Overload, Balanced Heat Weapons→Overload**.

**Aplicado a arcos (interpretación del laboratorio):**

| Arco | Arquetipo | Stun | Estado |
| --- | --- | --- | --- |
| Lightweight Frame (p. ej. Trinity Ghoul, Ticuu's, Verglas Curve) | Lightweight | **Overload** | `VERIFIED_FROM_OFFICIAL_DATA` (arquetipo base) + [S08] lista a Trinity Ghoul como Overload |
| Precision Frame (p. ej. Le Monarque, Wish-Ender, Wish-Keeper) | Precision | **Barrier** | `VERIFIED_FROM_OFFICIAL_DATA` (arquetipo base) + [S09] confirma Wish-Ender Anti-Barrier |
| Heavy/Aggressive bows (Leviathan's Breath, Heirloom) | propio | **Unstoppable** (Leviathan's según [S09]; Heirloom por su intrínseco Bolt Thrower [S12][S13]) | `CONFIRMED_EMPIRICALLY` — pendiente confirmación oficial |

- Caso Heirloom: es un **Balanced Heat Weapon** (regla general → Overload) pero su intrínseco declara "Strong against Unstoppable Champions" [S12][S13][S01]. Los exóticos tienen asignación individual, así que prevalece lo declarado en el arma. → Hipótesis de trabajo H-003.
- Stasis: el daño de **Shatter aturde Unstoppable** (revertido oficialmente en 9.7.0). [S01]
- Los proyectiles con capacidad Anti-Barrier ahora **sobre-penetran escudos de combatientes**. [S01]

---

## 4. Cambios de armas 9.7.0 relevantes para arcos (textual de notas oficiales) [S01]

### Bows
- General:
  - **Increased damage versus base combatants by an additional 20%.**
  - **Increased damage versus elite combatants by an additional 40%.**
- Lightweight: fix de visualización de draw time (Whispering Slab reprise).

### Buckets de daño PvE (contexto oficial) [S01]
- Legendary Primaries: **+30%** vs base.
- Exotic Primaries: 30% → **40%** vs base.
- Non-Blaster Primaries: **+15%** vs élites.
- Blaster Primaries: 15% → **20%** vs élites.
- Special: **+20%** vs élites (excluye snipers, rocket pulses, rocket sidearms, Choir of One).
- **Crossbows: +10% vs jefes y Champions** + mejora de recogida de bolts en bulk. Los Crossbows son un tipo de arma propio en el sandbox actual (ver Heirloom en `weapons/EXOTIC_BOWS.md`).
- Rocket Pulses: nerfeados en serio (−10% PvE, −25% vs jefes, −25% radio, −25/33% gen. de Super).
- Fusions: buffs de scalar (Precision +20%, High Impact +15%, Adaptive +10%, Rapid-Fire +7%).
- LFR: +10% vs jefes/Champions (legendaries); reserves de Precision LFR ~+30%.

### Ventajas (perks) [S01] — **verificado DIRECTAMENTE contra notas oficiales (chunks 7–8 leídos el 2026-12-26)**
- **Adagio: bonus de daño en arcos sube de 20% a 30%** ("Increased the damage bonus on Shotguns and Bows from 20% to 30%"; Hand Cannons baja a 27%). `VERIFIED_FROM_OFFICIAL_DATA`
- **Focused Fury: 20% → 25%** y umbral de activación 50% → 35% del cargador. `VERIFIED_FROM_OFFICIAL_DATA`
- **Full Court y Lasting Impression: 25% → 35%.** `VERIFIED_FROM_OFFICIAL_DATA`
- **Reservoir Burst: 25% → 30% (33% enhanced).** `VERIFIED_FROM_OFFICIAL_DATA`
- **Collective Action: +20% → +30% vs PvE** (11% vs jugadores; duración por pickup variable). `VERIFIED_FROM_OFFICIAL_DATA`
- **Cascade Point:** en arcos se activa con **2 críticos** con otras armas. `VERIFIED_FROM_OFFICIAL_DATA`
- **Gun and Run** (origin Gambit, rework): *"on Bows, this briefly improves draw speed"*. `VERIFIED_FROM_OFFICIAL_DATA`
- **Advanced Reflexes** (origin Dreaming City): +5% daño mientras activo. `VERIFIED_FROM_OFFICIAL_DATA`
- Deuda: lista completa de cambios de perks 9.7.0 (chunks restantes).

### Notas oficiales 9.7.0 para arcos EXÓTICOS (chunks 7–8, lectura directa)
- **Heirloom:** +20% charge rate · +20% daño de charged shots PvE · −7% heat de charged shots · **+20% vs miniboss/Champion · +10% vs boss** · **catalizador añade Incandescent**.
- **Trinity Ghoul:** solo fix ("kills with Lightning Rod chains were not granting ammo progress"). Sin rework de catalizador en 9.7.0.
- **Hierarchy of Needs:** seekers aplican +15 (+5) scorch; catalizador +hip-fire accuracy; tracking oculto de seekers guiado por daño de precisión.
- **Wish-Keeper:** sin cambios listados en los chunks revisados.

### PvE vs PvP
- PvP 9.7.0: kills/asistencias con Special/Heavy y Supers añaden un tercio menos al medidor de munición; glaive melee −20%; mods de artefacto desactivados en competitivo; habilidades con 2+ cargas empiezan con 1. [S01][S06]
- Cambios directos a arcos en PvP **no aparecen** en las secciones revisadas (salvo Adagio, que aplica en ambos modos).

---

## 5. Exóticos 9.7.0 [S01][S02][S08][S09]

- **Todos los armas exóticas tienen catalizador**: 25 nuevos + 9 existentes que antes daban solo stats ahora dan perks reales. Los catalizador masterworked antes de jun-2026 con los 9 rework activan su perk automáticamente. [S09][S02]
- Pase Triumphant Rewards Pass: permanente, con Exotic Hand Cannon **The Turncoat** en pista gratuita. [S03]
- Exóticos destacados del ciclo Renegades/MoT: Praxic Blade (espada exótica cinética, Renegades), **Heirloom** (arco/crossbow exótico, Renegades), The Turncoat (HC), Cull's Shadow (fusión de veneno, misión Oblation), Fafnir (LFR Void con Weaken), rework de Jade Rabbit y Khvostov, nerf de Telesto y Rocket Pulses. [S05][S09]
- Exóticos que **perdieron** terreno en 9.7.0: todos los Rocket Pulse Rifles; Telesto (cluster reducido, gen. de habilidades limitada); Vex Mythoclast perdió la interacción Radiant de overcharge (recibió rework con ignitions en LFR precision — verificar). [S09]

### Exóticos de armadura tocados por el tuning pass 9.7.0 [S08]
(Solo lista; los detalles de cada cambio son deuda de verificación.)

- **Hunter:** Caliban's Hand, Shards of Galanor, Wormhusk Crown, Mothkeeper's Wraps, FR0ST-EE5, Shinobu's Vow, Raiden Flux, Lucky Pants.
- **Titan:** Hallowfire Heart, No Backup Plans, Pyrogale Gauntlets, Cadmus Ridge Lancecap, Point-Contact Cannon Brace, Helm of Saint-14, Severance Enclosure.
- **Warlock:** Nezarec's Sin, Skull of Dire Ahamkara, Crown of Tempests, Dawn Chorus, Mantle of Battle Harmony, Astrocyte Verse, Contraverse Hold, Nothing Manacles.

Cambios reportados por la comunidad (nivel `CONFIRMED_EMPIRICALLY`, verificar en notas textuales): [S11]
- Dawn Chorus (rework 9.7.0): aumenta el daño de ignitions que causas con scorch y devuelve energía de melee al golpear con ellas.
- Arc Souls: jolt con cooldown de 4 s y rango reducido 30→24 m.
- Shards of Galanor + Blade Barrage: +10% daño de detonación de cuchillas, blast mayor, scorch en cada impacto; Galanor gana explosión diferida; bug de daño multiplicado en jefes congelados corregido en 9.7.0.1.

---

## 6. Actividades y obtención (era MoT) [S01][S03]

- **Raids y dungeons pre-EoF actualizadas:** tiered armor con set bonuses, tiered weapons de dungeons con nuevos origin traits, perks pools actualizados y crafted raid weapons actualizables a paridad tier. [S01][S02]
- **Rotación semanal**: 2 raids + 2 dungeons featured con loot farmable (T5 armor/Deepsight; Master añade Adepts). Dungeons no-featured dan T3 en Standard y T5 en Master. [S01]
- **Feats/Reward Grades** en raids/dungeons (Grades 0–5 → cantidad/calidad de recompensas T3–T5). [S01]
- **Pantheon 2.0** permanente (Calus Resplendent, Morgeth Surpassing, gauntlet completo). **Distortions**: destino rotativo por hora con desafío y recompensas de mayor tier. [S01][S02]
- SRL y Heavy Metal de vuelta; Crucible con matchmaking más rápido; Iron Banner cada 4 semanas con focusing y nuevo sistema Cipher. [S02]
- Portal deprecado; las Ops viven en el Director. [S01]
- Vault 1.000 → 1.300 slots; loadouts 12 → 20. [S08]
- **Attune Anywhere**: attunement de armas desde el inventario (1 por tipo de actividad soportada); aumenta significativamente el drop del arma elegida. [S05]

---

## 7. Deuda de verificación (pendientes de comprobar)

1. Contenido exacto del parche/hotfix del 19-nov-2026 y de 9.7.0.2 (posible reducción de arma). [S06][S07]
2. ~~Lista completa de cambios de perks de 9.7.0~~ — Parcialmente resuelto en AUDIT-001 (Adagio, Focused Fury, Full Court, LI, Reservoir Burst, Collective Action, Cascade Point, Gun and Run verificados con lectura directa; quedan chunks por catalogar).
3. ~~Catalizadores concretos de cada arco exótico~~ — RESUELTO en AUDIT-001 vía Manifest: existen catalizadores para Trinity Ghoul (3457865914), Le Monarque (466834938), Wish-Ender (3457865915), Leviathan's Breath (2362217257), Ticuu's (3978937353), Verglas (2689511581), Hierarchy of Needs (122307549), Heirloom (1040380121 + Attunement). **Wish-Keeper NO tiene catalizador** (usa Refits). Textos de los perks de catalizador de arcos clásicos pendientes (solo Heirloom-Incandescent verificado en notas).
4. ~~Confirmación oficial del stun de Leviathan's Breath y Heirloom~~ — En AUDIT-001 se determinó que los textos vigentes del Manifest NO declaran stuns para estos dos arcos (las afirmaciones de dic-2025 eran de fuentes secundarias). Estado: H-003/H-003b (HYPOTHESIS). Los textos de exóticos que SÍ declaran stun: Le Monarque (Overload/Disruption) y Wish-Ender (Barrier/Shield-Piercing).
5. Estado de **Oathkeeper** (Titan) — RESUELTO PARCIALMENTE en AUDIT-001 vía Manifest: texto oficial vigente "Adamantine Brace: Bow perfect draw can be held indefinitely. Gain a bonus to the Bow's damage when released, based on how long perfect draw was held. Provides a moderate benefit to the airborne effectiveness stat of Bows." — el exótico hoy otorga daño escalado por hold + AE. Verificar si el tuning 9.7.0 lo tocó (no apareció en chunks revisados).
6. Estado actual de los reworks de subclases 2025-2026 (Stasis/Solar/Arc/Strand tras EoF y Renegades) y de Prismatic. — **Parcialmente resuelto en EXPLORATION-001 (2026-12-26):** kits vigentes (aspectos/melees/granadas/fragmentos) de Void/Strand/Arc/Stasis/Solar extraídos del Manifest para las 3 clases (ver `research/GROUNDED_BOW_BUILDS_EXPLORATION.md`); rework Stasis 9.7.0 documentado por comunidad (H-026, por tooltips); detalles de Prismatic siguen en deuda.
7. Catálogo completo de sets de armadura con set bonuses y sus requisitos de obtención (falta la lista completa de light.gg).
8. Detalles de *Service of Luzaku* — parcialmente resuelto: hash oficial 4284533075 existe en el Manifest como Combat Bow; stats/sockets pendientes de extracción (AUDIT-001). Los arcos Mercury-A, Opaque Hourglass, Submersion, King Orfeo, Anamnesis, Fortunate Star, Neoptolemus II, Lunulata-4b ya tienen stats/pools en `weapons/manifest/bows_extract.json`.
9. Dónde compra/focaliza el jugador los arcos de eventos retirados (vendor del Monument — armas de Dawning/FotL/GG/Solstice por engrams).
10. ~~Verificar contra Manifest/API los stats base~~ — RESUELTO en AUDIT-001: `weapons/manifest/bows_extract.json` contiene los 49 arcos con stats oficiales del Manifest `bnet.66137`. Deuda menor: pools de fabricación (Non-Denouement), textos de origin traits individuales y stats de Service of Luzaku.

## 8. Referencias oficiales

- Destiny 2 Update 9.7.0 — https://www.bungie.net/7/en/News/Article/destiny_update_9_7_0 (leído directamente el 2026-12-26: introducción, actividades, Anti-Champion 2.0, sección de armas con **Bows** y **Crossbows**).
- Monument of Triumph is Live — https://www.bungie.net/7/en/News/Article/monument_of_triumph_is_live
- Every End is a New Beginning (21-may-2026) — https://static01.bungie.net/7/en/News/Article/d2_may_21_2026
- MoT Support Guide (Bungie Help) — https://help.bungie.net/hc/en-us/articles/49848696022548
- Registro completo con fechas de consulta: `sources/SOURCES.md`.
- AUDIT-001 (2026-12-26): chunks 7–8 de notas 9.7.0 leídos directamente (exóticos + perks); Manifest leído vía endpoint oficial + mirror verbatim (`weapons/manifest/bows_extract.json`).
- VALIDATION-002 (2026-12-26): Manifest re-verificado (`bnet.66137`). **Hallazgo de datos:** el dump contiene DOBLE registro de plugs de mods (costes legados coste-1 junto a los vigentes coste 2–4); los costes vigentes se corroboraron con notas oficiales (TWID 10-jul-2025: stat mods +10=3/+5=1) y S42. Whitelists de sockets verificadas: cada pieza = 1 socket general (`v2_general`) + 3 específicos (`v2_head/arms/chest/legs/class_item`) + tuning (T5).

> Regla del laboratorio: este documento se actualiza, nunca se reescribe de cero; los cambios históricos van a `sandbox/history/`.
