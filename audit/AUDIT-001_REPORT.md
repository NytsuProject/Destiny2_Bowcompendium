# AUDIT-001 — Informe de auditoría técnica independiente

**Fecha:** 2026-12-26 · **Alcance:** todo el contenido del repositorio a 35ac426 · **Auditor:** Destiny 2 Bow Lab
**Método:** verificación directa contra notas oficiales de Bungie 9.7.0 (chunks 0, 6, 7, 8 leídos directamente), acceso real al Destiny 2 Manifest (endpoint oficial + dump verbatim del mismo hash de versión), re-auditoría de etiquetas, cálculos, equipamiento e hipótesis.

---

## 1. Información CORRECTA (confirmada por auditoría)

- **9.7.0 = última actualización mayor** (anunciada por Bungie); sequía de balance posterior (9.7.0.1–9.7.0.6 sin cambios de armas salvo 9.7.0.2 pendiente de detalle exacto). El matiz de inmutabilidad se corrigió (ver §2).
- **Buffs de arcos 9.7.0:** +20% vs base, +40% vs élites — textual en notas oficiales.
- **Anti-Champion 2.0:** tabla oficial por arquetipo (Lightweight→Overload, Precision→Barrier, High Impact/Aggressive→Unstoppable) + especializadas (incl. Dynamic/Balanced Heat→Overload).
- **Adagio arcos 20→30%** — verificado ahora por lectura DIRECTA (antes era cita indirecta).
- **Buckets de daño primarios/especiales** (30/40/15/20%) y buff Crossbows +10% vs jefes/Champions — textual.
- **Gear Tiers** y su actualización 9.7.0 (crafted/adepts → T5 vía Weapon Level Boost; "no añade perks").
- **Armor 3.0** (stats a 200, arquetipos, set bonuses 2p/4p, exóticos con stats T5 + tuning).
- **Existencia y sistema de catalizadores** (25 nuevos + 9 reworked) y **The Turncoat** en el pase.
- **Heirloom**: Solar, Heavy, dungeon Equilibrium, mecánica heat — confirmado; con buffs oficiales 9.7.0 (+20% charge rate, +20% PvE charged, +20% miniboss/Champion, +10% boss, catalizador +Incandescent).
- **Bushido set existe** con piezas por clase (Manifest) y sus textos (Iaido/Unfaltering Focus) — verificados.
- **Wish-Ender = Barrier** y su wallhack — confirmado por texto oficial del intrínseco.
- **B001 como concepto** (Trinity + Arcbolt + Lucky Raspberry + Bushido): viable — se mantiene candidata (v2).

## 2. Información INCORRECTA (corregida)

1. **"El sandbox está congelado/permanente"** — sobreafirmación de v1. Bungie se reservó hotfixes; corregido en `sandbox/CURRENT_SANDBOX.md` con desambiguación de fechas (contenido/balance/hotfix/técnica/última info).
2. **Le Monarque aturde Barrier (por Precision Frame)** — FALSO. El texto oficial de su intrínseco declara **"Strong against [Disruption] Overload Champions"** → Le Monarque = **Overload**. Corregido en catálogo exótico e informe de mecanismos.
3. **Leviathan's Breath aplica Weaken** — el texto vigente del Manifest declara **volatile** ("makes them volatile"), no Weaken. Corregido.
4. **Trinity Ghoul Lightweight draw ~567/576 ms y stats asumidos** — oficiales: **draw 700 ms, Imp 80, Acc 80**. Corregido (impacta cálculos de DPS).
5. **Draw times de arquetipos "576/684 ms históricos"** — oficiales: Lightweight 567, Precision 600–667, Longbow 767–800, Leviathan's 1328. Corregido.
6. **Heirloom: Manejo 90 (Destinypedia)** — Manifest oficial: **Manejo 35**. Además "Big Game Hunter" ya no existe como texto → **Bullwhacker**. Corregido.
7. **H-011 (Crossbow +10% aplica a Heirloom)** — **REFUTADA**: el Manifest clasifica Heirloom como Combat Bow (no existe categoría Crossbow).
8. **B001: "+15% Weapons 200 universal"** — error de cálculo: el stat Weapons distingue **0–100 (minor/major) vs 101–200 (boss/Guardian)**. Corregido en mecánicas y B001 (factor excluido hasta verificación).
9. **B001: Lucky Raspberry "recharges grenade energy on final blows"** — texto antiguo OUTDATED. Texto oficial vigente: **jolt aplicado/dañado otorga energía**. Rotación reescrita.
10. **CONFIRMED_EMPIRICALLY aplicado a guías comerciales** (Trinity one-shots, Heirloom/Leviathan stuns, etc.) — violación de la regla de evidencia. Todo degradado a `COMMUNITY_REPORTED` (ver §7/§8 y SOURCES v2).
11. **"Wish-Keeper tiene catalizador (pendiente)"** — el Manifest no tiene item de catalizador para Wish-Keeper (usa Refits). Corregido.
12. **Oathkeeper "solo hold indefinido"** — texto oficial actual incluye **bonus de daño escalado por duración del hold + AE de arcos** (rework no capturado en v1). H-005 actualizada.

## 3. Información SIN evidencia suficiente (degradada / pendiente)

- Catalizador de Trinity Ghoul "cualquier kill Arc dispara Lightning Rod" → `COMMUNITY_REPORTED` (H-014).
- Trinity one-shot de menores → `COMMUNITY_REPORTED` (H-004).
- Stuns de Heirloom/Leviathan's ("Strong against Unstoppable" de dic-2025) → no presentes en textos vigentes del Manifest → `HYPOTHESIS` (H-003/H-003b).
- Tramos/valores exactos del stat Weapons (0–100/101–200 y magnitudes) → `COMMUNITY_REPORTED` (H-006) hasta confirmación oficial directa.
- Pools de perks de Non-Denouement (crafting) y de A Good Shout/Submersion/Opaque Hourglass → pendientes de extracción profunda del Manifest; lo citado = `COMMUNITY_REPORTED`.
- Subclase Arc Hunter (aspectos/fragmentos de v1) sin re-verificación 2026 → pendiente.
- Afirmaciones de S02–S04 (oficiales) aún vía cita indirecta → re-verificación directa programada.

## 4. Errores de cálculo (detectados y corregidos)

- **+15% universal del stat Weapons** aplicado en v1 de B001 y en `MECHANICS_BOW_DMG_9_7_0.md` → corregido por categorías (§2 del documento; factor excluido de cálculos hasta H-006).
- **DPS de Trinity sobreestimado** por draw asumido (567 vs 700 ms real) → estimaciones ajustadas (−0.5 en dañolimpieza, −0.5 consistencia).
- Modelos de acumulación H-001: sin cambios de estado (correctamente presentados como rango [aditivo, multiplicativo]).
- Regla conservada: NUNCA sumar multiplicadores sin modelo verificado.

## 5. Errores de equipamiento (detectados y corregidos)

- **Slot de Lucky Raspberry:** correcto en v1 (manos Hunter) — confirmado en Manifest (hash 419976111 y variantes Armor 3.0).
- **Compatibilidad de 5 piezas:** Bushido 4 + exótico — legal (set items confirmados por clase en Manifest).
- **Bushido 2p/4p:** textos oficiales verificados; disponibilidad vía Pinnacle Ops (fuente: S20/GUIA; confirmación de farming pendiente — deuda).
- **Heirloom Manejo 90 → 35** (Manifest prevalece sobre wiki).
- **Wish-Keeper sin catalizador** (Refits en su lugar).
- **Mods y costes:** sin asignación verificada aún (declarado en B001 v2 como pendiente, no como hecho).

## 6. Datos pendientes del Manifest (bloqueos y accesos)

- **Acceso logrado:** endpoint `https://www.bungie.net/Platform/Destiny2/Manifest/` (versión `245114.26.10.13.2000-1-bnet.66137`) + dump verbatim del mismo hash vía mirror GitHub (host permitido). Verificación de igualdad de versión realizada.
- **Extracto persistido:** `weapons/manifest/bows_extract.json` (49 arcos, intrínsecos, catalizadores, sets; procedencia en `weapons/manifest/PROVENANCE.md`).
- **No accesible:** descarga directa de los SQLite `.content` de bungie.net desde bash (host bloqueado por el entorno: solo github/codeload/api.github/npm/pypi). Si el mirror desaparece, se necesita acceso de red de bash a `www.bungie.net`.
- **Pendientes de extracción:** (a) pools de fabricación de Non-Denouement y raid bows (SandboxPatternDefinition → plugsets de crafting); (b) textos de perks de catalizadores de arcos (plugs de socket de catalizador); (c) stats/sockets de Service of Luzaku (hash 4284533075); (d) textos de origin traits individuales; (e) daño por flecha por arquetipo (StatGroup/InvestmentDamage) para DPS absolutos.
- **Hallazgo de sistema:** `breakerType` es null para todos los arcos — el stun de Champion ya no vive en ese campo (coherente con Anti-Champion 2.0); las asignaciones oficiales están en la tabla de notas + textos intrínsecos de exóticos.

## 7. Hipótesis que se MANTIENEN (con estados actualizados)

| ID | Estado nuevo |
| --- | --- |
| H-001 (acumulación de buffs) | HYPOTHESIS |
| H-003 / H-003b (stuns Heirloom/Leviathan's) | HYPOTHESIS (debilitada: textos actuales no lo declaran) |
| H-004 (Trinity one-shots) | COMMUNITY_REPORTED |
| H-005 (Oathkeeper×Wish-Keeper) | HYPOTHESIS (actualizada con rework de Oathkeeper) |
| H-006 (stat Weapons por tramos) | HYPOTHESIS (estructura) / COMMUNITY_REPORTED (valores) |
| H-007 (Weaken×veneno) | HYPOTHESIS |
| H-008 (Ticuu ignitions) | HYPOTHESIS (reforzada por textos oficiales del kit) |
| H-009 (Wish-Keeper control) | HYPOTHESIS |
| H-010 (heavy bows DPS) | HYPOTHESIS (reforzada: High-Impact+Heavy+Unstoppable por arquetipo) |
| H-012 (set bonuses fuera de PvP) | THEORETICALLY_VALIDATED |
| H-013 (nueva: Le Monarque Overload semántica/escalado) | HYPOTHESIS |
| H-014 (nueva: catalizador Trinity vigente) | HYPOTHESIS |
| H-002 (Iaido con draws) | THEORETICALLY_VALIDATED (texto oficial; magnitud pendiente) |

## 8. Hipótesis que se DESCARTAN (refutadas/archivadas)

- **H-011 → REFUTED:** Heirloom no es tipo Crossbow en el Manifest (categoría "Bows"); sus buffs de jefe son específicos del arma (notas 9.7.0). Conservada para trazabilidad.
- **"Le Monarque = Barrier" → OUTDATED** (afirmación de v1, no hypothesis formal): texto oficial = Overload.
- **"Leviathan's aplica Weaken" → OUTDATED:** texto vigente = volatile.
- **"Wish-Keeper con catalizador pendiente" → REFUTED:** no existe tal catalizador en el Manifest.
- **CONFIRMED_EMPIRICALLY por fuentes comerciales (v1) → RECLASIFICADO a COMMUNITY_REPORTED** (afectaba H-004 y partes de EXOTIC_BOWS v1).

## 9. Correcciones REALIZADAS (archivos)

| Archivo | Cambio |
| --- | --- |
| `sandbox/CURRENT_SANDBOX.md` | Desambiguación de fechas; eliminación de la sobreafirmación de inmutabilidad; perks verificados con lectura directa (Adagio, Focused Fury, Full Court/LI, Reservoir Burst, Collective Action, Cascade Point, Gun and Run, Advanced Reflexes); notas oficiales de exóticos 9.7.0 (Heirloom/Trinity/HoN); deudas actualizadas (catalizadores resueltos, Oathkeeper resuelto parcial); Manifest version registrada |
| `weapons/EXOTIC_BOWS.md` | Reescrito (v2): stats oficiales del Manifest, correcciones Le Monarque/Leviathan's/Heirloom/Trinity, tabla oficial de stuns, catalizadores confirmados (incl. Wish-Keeper sin catalizador) |
| `weapons/LEGENDARY_BOWS.md` | Reescrito (v2): 45 arcos con draw times/elementos/ammo/fuentes oficiales, arquetipos con draw oficial, pools verificados, origin traits relevantes, stat Ammo Generation para heavy bows |
| `weapons/manifest/bows_extract.json` (NUEVO) | Extracto oficial del Manifest (49 arcos + textos + catalizadores + Bushido) con procedencia |
| `weapons/manifest/PROVENANCE.md` (NUEVO) | Procedencia, verificación de frescura, limitaciones de acceso, pipeline |
| `research/MECHANICS_BOW_DMG_9_7_0.md` | Corrección del stat Weapons por categorías; draw times oficiales; cobertura de Champions con evidencia oficial; reglas de acumulación separadas |
| `research/HYPOTHESES.md` | Re-auditoría H-001..H-014 con estados nuevos y evidencia; refutados archivados |
| `builds/B001_TRINITY_GHOUL_ARC_HUNTER.md` | Re-auditada (v2): Lucky Raspberry jolt-driven, stats oficiales de Trinity, corrección de cálculos, rotación reescrita, veredicto: mantener como candidata |
| `sources/SOURCES.md` | Reescrito (v2): taxonomía de fiabilidad (OFICIAL/MANIFEST/BD_COMUNITARIA/WIKI/GUIA/FORO), fuentes leídas directamente, re-etiquetado completo |
| `AGENTS.md` (NUEVO) | Documento de entrada obligatorio que remite a PROTOCOL.md + nota honesta de arquitectura |
| `sandbox/history/2024-2026_timeline.md` | Sin cambios de contenido (histórico correcto); quedará reflejado en ACTIVITY_LOG |
| `ACTIVITY_LOG.md` | Sesión 2 (AUDIT-001) añadida |

## 10. Deudas técnicas pendientes (priorizadas)

1. Re-verificación directa de S02–S04 (artículos oficiales citados indirectamente).
2. Extracción de pools de fabricación (Non-Denouement y raid bows) y textos de perks de catalizadores de arcos desde el Manifest (SandboxPatternDefinition + plugs).
3. Stats/sockets de Service of Luzaku y textos de origin traits individuales.
4. Confirmación de tramos/valores del stat Weapons (H-006) — tooltips/tests.
5. Tests de acumulación (H-001) con evidencia de juego.
6. Pasada de subclases 2026 (aspectos/fragmentos vigentes por subclase) — bloquea la subida de validación de B001 y las builds futuras.
7. Identificar el contenido exacto de 9.7.0.2 (posible nerf de arma) y del mantenimiento del 19-nov-2026.
8. Disponibilidad real de Bushido (fuente de farming confirmada) y de los arcos "Events" (Submersion/King Orfeo/Fortunate Star) vía vendor del Monument.
9. Salud de URLs de la mitad de fuentes comunitarias (re-chequeo programado en próxima sesión; S01/S02–S04/MANIFEST ya verificados hoy).
10. Daño por flecha por arquetipo desde el Manifest (StatGroup) para cálculos DPS absolutos.

---

**Declaración de publicación:** ver `ACTIVITY_LOG.md` (Sesión 2) — incluye el estado exacto de publicación de este commit (rama de sesión vs `main`) y la capacidad que requiere el entorno para publicar directamente en `main`.
