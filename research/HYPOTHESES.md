# Registro de hipótesis — Destiny 2 Bow Lab

> Toda hipótesis aquí es trabajo en curso. Nada de esto debe citarse como hecho confirmado.
> Estados: HYPOTHESIS → (THEORETICALLY_VALIDATED | REFUTED | CONFIRMED_EMPIRICALLY | CONFIRMED_IN_GAME) → (OUTDATED).

| ID | Hipótesis | Estado | Plan de verificación | Actualizada |
| --- | --- | --- | --- | --- |
| H-001 | Los buffs 9.7.0 de arcos (primario 30/40% + arco 20/40%) se acumulan como multiplicadores independientes y no como bucket aditivo único. | HYPOTHESIS | Test de daño en juego vs Manifest (con/sin buffs, blanco de nivel conocido); o encontrar estudio comunitario de 9.7.0 con capturas. | 2026-12-26 |
| H-002 | El 2p **Iaido** (set Bushido) se activa con **cada draw completo** del arco (no solo tras reload), creando un loop de healing por disparo en arcos. | HYPOTHESIS | Texto exacto del perk en light.gg/D2Foundry; test en juego con arco y sin arco. | 2026-12-26 |
| H-003 | Heirloom (Balanced Heat) aturde **Unstoppable** (declara su intrínseco) a pesar de la regla general Balanced Heat → Overload de la tabla 9.7.0; igualmente Leviathan's Breath aturde Unstoppable. | HYPOTHESIS (parcialmente CONFIRMED_EMPIRICALLY por fuentes secundarias) | Verificar en juego con un Champion Unstoppable; revisar tooltip de arma. | 2026-12-26 |
| H-004 | Con el buff 9.7.0, Trinity Ghoul con catalizador one-shottea menores estándar y dispara Lightning Rod en cadena casi permanente en contenido ≤ Master. | CONFIRMED_EMPIRICALLY (fuentes [S09]) | Reproducir lógicamente con el modelo de daño; validar threshold vs salud de menores en GM. | 2026-12-26 |
| H-005 | Oathkeeper (Titan) sigue funcional para Wish-Keeper/retención de tensado y NO fue tocado por el tuning pass 9.7.0; su sinergia con Wish-Keeper (suspend) permite "storing" de ataduras. | HYPOTHESIS | Buscar cambios de Oathkeeper en notas 2025-2026; verificar interacción Oathkeeper×Wish-Keeper vigente. | 2026-12-26 |
| H-006 | El stat **Weapons a 200** aplica su +15% a arcos primarios/exóticos y se acumula de forma multiplicativa con Radiant. | HYPOTHESIS (dato de stats de [S20] VERIFIED_FROM_OFFICIAL_DATA-parcial) | Confirmar el efecto del stat en tooltip en juego; test multiplicativo. | 2026-12-26 |
| H-007 | El veneno de Le Monarque escala con Weaken (Weaken amplifica el DoT del veneno). | HYPOTHESIS | Test en juego (veneno con/sin Weaken). | 2026-12-26 |
| H-008 | Ticuu's Divination es viable como motor de ignitions Solar post-9.7.0 (scorch de hip-fire → ignitions; sinergia con Dawn Chorus rework). | HYPOTHESIS | Documentar mecánica exacta de Sacred Flame/Causality en 9.7.0; test de generación de ignitions. | 2026-12-26 |
| H-009 | Wish-Keeper + Oathkeeper + builds Strand de suspend ofrecen la mejor cobertura de control de campo entre los arcos (suspend aturde Unstoppable y congela el campo). | HYPOTHESIS | Investigar aspectos actuales de Strand y tuning post-EoF/Renegades. | 2026-12-26 |
| H-010 | Los arcos High-Impact (heavy) legendaria (A Good Shout, Opaque Hourglass, Submersion, Mercury-A?) reciben el bucket "Heavy" (+10% daño Heavy del stat Weapons) y son la vía para un "bow DPS" legítimo contra jefes medianos. | HYPOTHESIS | Verificar ammo/elemento/draw de cada uno; test DPS vs targets estándar de la comunidad. | 2026-12-26 |
| H-011 | El +10% vs jefes/Champions de Crossbows aplica a Heirloom (tipo Crossbow) además de su bucket de arco. | HYPOTHESIS | Tooltip + test vs boss dummy. | 2026-12-26 |
| H-012 | Los set bonuses siguen activos fuera de Crucible sin restricciones en GM/dungeons/raids (9.7.0.4 solo los sacó de Crucible). | THEORETICALLY_VALIDATED sobre fuentes [S07] | Confirmar en una run de dungeon con Bushido 4p. | 2026-12-26 |

## Hipótesis archivadas / refutadas

(ninguna todavía)

## Deuda de investigación vinculante

- Extraer stats de todos los arcos del **Manifest de Bungie API** (draw time, impacto, pools de perks legales, origin traits) para poblar las tablas del catálogo con `VERIFIED_FROM_OFFICIAL_DATA`.
- Verificar catalizadores de los 9 arcos exóticos.
- Revisar los chunks restantes de las notas 9.7.0 para perks y exóticos de armadura.
