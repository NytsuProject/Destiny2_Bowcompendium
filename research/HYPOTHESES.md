# Registro de hipótesis — Destiny 2 Bow Lab

**v2 — AUDIT-001 (2026-12-26).** Regla de la auditoría: una página comercial que repite una afirmación NO la confirma; lo máximo que otorga es `COMMUNITY_REPORTED`.

| ID | Hipótesis | Estado tras auditoría | Evidencia / plan | Act. |
| --- | --- | --- | --- | --- |
| H-001 | Los buffs 9.7.0 de arcos (primario 30/40% + arco 20/40%) se acumulan multiplicativamente (no como bucket aditivo único). | **HYPOTHESIS** (sin cambios) | Solo la palabra "additional" en notas oficiales. Plan: test de daño en juego contra Manifest, o estudio comunitario con capturas de la era 9.7.0. | 2026-12-26 |
| H-002 | El 2p Iaido (Bushido) se activa con cada draw completo del arco (healing por kill tras full draw). | **THEORETICALLY_VALIDATED (texto)** | Texto oficial del Manifest: "Final blows with freshly drawn or reloaded weapons heal you." — "freshly drawn" aplica por el texto; magnitud del heal pendiente de juego. | 2026-12-26 |
| H-003 | Heirloom y Leviathan's Breath aturden Unstoppable. | **HYPOTHESIS (debilitada)** | Los textos VIGENTES del Manifest (Bolt Thrower: "High power explosive bolts"; Leviathan's Sigh: knockback + volatile) NO declaran stun. Las afirmaciones de dic-2025 (Destinypedia/Total Apex) son `COMMUNITY_REPORTED`/posiblemente `OUTDATED`. La regla oficial High-Impact→Unstoppable SÍ aplica a A Good Shout/Submersion/Opaque Hourglass (High-Impact Frame confirmado en Manifest). Plan: tooltip en juego + test vs Champion. | 2026-12-26 |
| H-003b | Leviathan's Breath aturde por su mecánica concusiva (knockback) aunque el texto no lo declare. | **HYPOTHESIS** | Test en juego vs Champion Unstoppable. | 2026-12-26 |
| H-004 | Trinity Ghoul con catalizador one-shottea menores y encadena Lightning Rod casi permanente en contenido ≤ Master. | **COMMUNITY_REPORTED** (degradado desde CONFIRMED_EMPIRICALLY) | Fuentes comerciales post-9.7.0 [S09]; base perk oficial: precision kills → cadena. El rol del catalizador ("cualquier kill Arc") sin re-verificación. Plan: reproducir con modelo de daño vs salud de menores por dificultad. | 2026-12-26 |
| H-005 | Oathkeeper permite "storing" de ataduras de Wish-Keeper (sinergia máxima de control). | **HYPOTHESIS (actualizada)** | Texto oficial actual de Adamantine Brace: hold indefinido + **bonus de daño escalado por duración de hold + AE de arcos** (rework confirmado por Manifest). La interacción con Snareweaver sigue sin evidencia. Plan: test con Wish-Keeper + Oathkeeper. | 2026-12-26 |
| H-006 | Stat Weapons: 0–100 = daño vs minor/major; 101–200 = daño vs boss/Guardian + bricks; acumulación multiplicativa con Radiant. | **HYPOTHESIS (estructura)** / el reparto por tramos es `COMMUNITY_REPORTED` (fuente que reproduce preview oficial EoF) | Falta confirmación oficial directa de umbrales/% y del modelo de acumulación. Plan: tooltips en juego + test por categorías. **v1 de B001 aplicó +15% universal — error corregido.** | 2026-12-26 |
| H-007 | Weaken amplifica el DoT del veneno de Le Monarque. | **HYPOTHESIS** | Sin evidencia. Plan: test con/sin Weaken. | 2026-12-26 |
| H-008 | Ticuu's Divination como motor de ignitions Solar (mark/detonate + Dawn Chorus). | **THEORETICALLY_VALIDATED (estructura)** | Kit verificado por Manifest (Sacred Flame/Causality Arrows/Causality Quiver) + Rites of Ember (Dawn Chorus) oficial. El componente scorch-de-Sacred-Flame se separa en H-015. Ciclo documentado en `research/SYNERGIES_TICUU_IGNITION.md`; base de B002. Pendiente: prueba en juego. | 2026-12-26 |
| H-009 | Wish-Keeper + Oathkeeper = mejor control de campo entre arcos (suspend masivo + hold de ataduras). | **HYPOTHESIS** | Snareweaver (texto oficial) + Oathkeeper rework. Falta evidencia de la interacción y del pool actual de Strand. | 2026-12-26 |
| H-010 | Heavy bows (A Good Shout/Submersion/Opaque Hourglass) son la vía para "bow DPS" contra jefes; reciben el bucket Heavy del stat Weapons. | **HYPOTHESIS (reforzada)** | Manifest confirma: High-Impact Frame + Heavy ammo + RPM 80 + stat Ammo Generation. Regla oficial: High Impact → **Unstoppable** (cobertura de Champion extra). Falta: DPS real, reservas, bricks. | 2026-12-26 |
| H-011 | El +10% vs jefes de "Crossbows" aplica a Heirloom. | **REFUTED** (como regla de tipo) | El Manifest clasifica Heirloom como Combat Bow (categoría "Bows", sin categoría Crossbow). En su lugar, Heirloom recibió **buffs específicos del arma en 9.7.0** (+10% boss, +20% miniboss/Champion) — texto oficial. | 2026-12-26 |
| H-012 | Los set bonuses siguen activos fuera de Crucible (9.7.0.4 solo los retiró de PvP). | **THEORETICALLY_VALIDATED** sobre fuentes [S07] | Confirmar en juego con Bushido 4p en dungeon. | 2026-12-26 |
| H-013 (nueva) | Le Monarque aturde Overload con cualquier perfect draw (no solo precision), y su veneno escala con el buff de arcos 9.7.0. | **HYPOTHESIS** (la cobertura Overload está en el texto oficial; la semántica exacta del stun y el escalado del veneno, no) | Texto oficial: "Fires poison arrows on perfect draw. Strong against [Disruption] Overload Champions." Plan: test vs Overload Champion. | 2026-12-26 |
| H-014 (nueva) | El catalizador de Trinity Ghoul ("cualquier kill con daño Arc dispara Lightning Rod") sigue vigente tal como se conoce históricamente. | **HYPOTHESIS** | El Manifest solo trae el texto genérico del item catalizador; la nota 9.7.0 solo fix de ammo. Plan: extraer perk del catalizador del Manifest (socket del arma masterworked) o test en juego. | 2026-12-26 |

| H-015 (BUILD-001) | Las detonaciones de Sacred Flame (Ticuu's) aplican scorch — activa el bucle Ember of Searing/Empyrean/Dawn Chorus desde el arco. | **HYPOTHESIS / COMMUNITY_REPORTED** (builds históricas de ignitions con Ticuu's) | Test en juego: marcar→detonar→observar scorch y procs de Searing. Central para B002. | 2026-12-26 |
| H-016 (BUILD-001) | Phoenix Dive activa el mortero de Hellion (Hellion: "activate your class ability" — Phoenix Dive es habilidad de clase). | **THEORETICALLY_VALIDATED (texto oficial)** | Confirmar en juego que cualquier habilidad de clase (incl. dive) invoca el mortero. | 2026-12-26 |
| H-017 (BUILD-001) | La quest del catalizador de Ticuu's ("Points Piercing Forever", Banshee-44) sigue disponible/obtenible en 9.7.0.6. | **HYPOTHESIS** | Verificar en juego (Banshee-44 / catálogo de misiones exóticas). | 2026-12-26 |

## Hipótesis archivadas / refutadas

- **H-011 → REFUTED** (2026-12-26): Heirloom no es tipo Crossbow en el Manifest; sus buffs de jefe son específicos del arma. Se conserva la entrada para trazabilidad.
- **(v1) "Le Monarque = Barrier por arquetipo" → OUTDATED** (2026-12-26): el texto oficial del intrínseco declara Overload. Documentado en `weapons/EXOTIC_BOWS.md`.
- **(v1) "Leviathan's Breath aplica Weaken" → OUTDATED**: el texto vigente declara volatile.

## Deuda de investigación vinculante (actualizada)

- Extraer pools de fabricación de Non-Denouement y textos de origin traits (SandboxPatternDefinition/plugsets profundos).
- Extraer textos de perks de catalizadores de arcos (plugs del socket de catalizador con arma masterworked en datos).
- Stats y sockets de Service of Luzaku (hash 4284533075).
- Pasada de subclases 2026 (aspectos/fragmentos Arc/Strand/Solar/Stasis vigentes).
- Tests de H-001/H-006 (acumulación) — requieren evidencia de juego.
