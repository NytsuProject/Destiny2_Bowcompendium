# B001 — Trinity Ghoul · Arc Hunter · Add-clear PvE

- **Fecha de investigación:** 2026-12-26
- **Versión del sandbox:** 9.7.0.6 (balance congelado desde 9.7.0)
- **Modalidad:** PvE general — limpieza de grupos (strikes, ops, dungeons de dificultad media, ondas de adds en raids)
- **Clase/Subclase:** Hunter / Arc
- **Identidad:** el arco ES el arma de limpieza. Trinity Ghoul con catalizador convierte cada kill con daño Arc en un disparo de Lightning Rod que encadena a todo el grupo; la build alimenta el loop con granadas Arcbolt y energía de granada.

> **Advertencia de validación:** build teórica (nivel parcial `THEORETICALLY_VALIDATED`). Varios componentes dependen de hipótesis marcadas (H-001, H-002, H-006) y de verificaciones pendientes señaladas inline. Las puntuaciones son **estimaciones**.

## Equipamiento completo

| Slot | Ítem | Rol | Fuente/estado | Verificación |
| --- | --- | --- | --- | --- |
| Energy (principal) | **Trinity Ghoul** + catalizador | Motor de add-clear (Lightning Rod) | Exotic Kiosk `AVAILABLE`; catalizador pendiente de re-verificación post-9.7.0 | `VERIFIED_FROM_OFFICIAL_DATA` (obtención) |
| Kinetic | Sniper **Disruption Frame** con perks de utilidad (p. ej. roll con Shoot to Loot/Kill Clip según pool) | Cobertura **Barrier** (oficial: Disruption Sniper → Barrier) + daño puntual | Nightfalls/world `AVAILABLE_WITH_REQUIREMENTS` | `VERIFIED_FROM_OFFICIAL_DATA` (asignación de stun) |
| Heavy | LFR Precision legendaria (reserves +30% en 9.7.0) | DPS de jefe/champions grandes | Raids/focusing `AVAILABLE` | `VERIFIED_FROM_OFFICIAL_DATA` (buff 9.7.0) |
| Exótico armadura | **Lucky Raspberry** (manos, Hunter) | Loop de granada Arcbolt | Exótico clásico `AVAILABLE` — **tocado por tuning 9.7.0; dirección del cambio UNKNOWN** [S08] | `HYPOTHESIS` en su función actual |
| Armadura legendaria | Set **Bushido** (Pinnacle Ops) — 2p o 4p según defensa necesaria | 2p Iaido: healing por kills con "freshly drawn" (H-002); 4p: reducción de daño por kills con arco | Pinnacle Ops farming `AVAILABLE` | `VERIFIED_FROM_OFFICIAL_DATA` (texto del set) |

### Legalidad
- Exótico único (Lucky Raspberry) ✔ · Set Bushido 4 piezas + 1 exótico ✔ (5 slots) · Mods: sin conflicto documentado. Verificación de energía total de mods **pendiente** (modelo Armor 3.0, 11 energía por pieza en T4+).

### Distribución de armadura (Armor 3.0)
- Arquetipos con **Weapons** como stat principal; objetivo **Weapons 200** (H-006: +15% daño de arma) usando tuning socket de T5.
- Stat secundario según supervivencia deseada (Health). D2ArmorPicker-style optimización: deuda de pasada dedicada.

## Subclase (Arc Hunter)

- **Super:** Arc Staff (mobility de limpiar olas) — alternativas pendientes de comparación.
- **Aspectos:** Lethal Current / Flow State — **nombres vigentes y valores exactos pendientes de re-verificación del sandbox 2026** (posibles cambios post-EoF/Renegades no levantados aún).
- **Fragmentos (candidatos, verificación pendiente):** Spark of Ions (energía de granada por kills jolted), Spark of Amplitude (orbs amplified), Spark of Resistance, Spark of Feedback. 
- **Habilidades:** Arcbolt Grenade (necesaria para el loop), Dodge marksmen/gambler según preferencia.

## Rotación de combate (ciclo de activación)

1. **Apertura:** granada Arcbolt al grupo → kills de granada activan **Lightning Rod** (catalizador: cualquier kill con daño Arc lo dispara).
2. **Cadena:** Lightning Rod mata con daño Arc → más Lightning Rod → limpieza en cascada. El arco solo necesita kills de precisión directos cuando la cadena no alcanza.
3. **Recarga del loop:** Spark of Ions devuelve granada por kills jolted; Lucky Raspberry mantiene la granada (verificar post-9.7.0).
4. **Champion Overload:** el propio Trinity (Lightweight) lo aturde al golpear.
5. **Champion Barrier:** swap a sniper Disruption (o队友); si el swap molesta, el sistema Bushido compensa la ventana expuesta.
6. **Jefe:** LFR; el arco vuelve a ser primario entre fases.
7. **Mantenimiento:** sin buffs permanentes que cuidar (no depende de Radiant/Weaken externos para su rol de limpieza) — build de consistencia por diseño.

## Cálculos (estimaciones con H-001 sin resolver)

- Daño relativo de Trinity vs menor (vs pre-9.7.0): **1.60×–1.68×** (modelo B/A) → 1.84×–1.93× con Weapons 200.
- vs élite: **1.80×–1.96×** → 2.07×–2.25× con Weapons 200.
- Conclusión operativa: en el rango de salud de menores de strikes/ops, la cadena one-shottea (H-004, confirmado empíricamente por [S09]); en GM la cadena de Lightning Rod mantiene uptime de control pero los élites requieren 2–3 hits — **pendiente de cuantificar contra salud real de GM**.
- DPS de arco vs jefe: NO es el rol de esta build (ver B00x futura de heavy bows, H-010).

## Cobertura de Champions / debuffs aportados

| Champion | Respuesta |
| --- | --- |
| Overload | Trinity Ghoul intrínseco ✔ |
| Barrier | Sniper Disruption Frame ✔ (complemento) |
| Unstoppable | ❌ no cubierto — limitación declarada |
| Debuffs al equipo | ninguno estructural (los jolts de Lightning Rod ayudan al control) |

## Limitaciones y debilidades

1. No cubre Unstoppable; no aporta debuff de daño al equipo.
2. Depende de kills con daño Arc (inherente al diseño — en salas con pocos adds el loop se apaga).
3. Lucky Raspberry: estado post-tuning-9.7.0 desconocido → riesgo de que el motor de granada haya cambiado.
4. Sin datos de DPS absolutos (Manifest pendiente); las comparaciones con otras builds de limpieza son relativas.
5. Bajo rendimiento vs jefes por diseño (compensado con LFR).

## Alternativas

- **Sin Lucky Raspberry (o si el tuning lo rompió):** Shinobu's Vow (Arcbolt mejorado + 2ª granada) — no tocado por el tuning list de 9.7.0; pierde el auto-recarga del exótico pero el loop sobrevive con Spark of Ions.
- **F2P / sin expansiones:** Trinity Ghoul es de Kiosk ( requiere engramas legacy/kiosk — verificar coste actual); subclase Arc base disponible para todos.
- **Más supervivencia:** Bushido 4p en vez de 2p; sacrificio de velocidad de loop mínima.

## Nivel de validación (estimaciones 0–10)

| Dimensión | Estimación | Nota |
| --- | --- | --- |
| Daño (add-clear) | 9 | con catalizador y buff 9.7.0 |
| Limpieza de grupos | 9.5 | Lightning Rod en cascada |
| Control | 6 | Overload sí; resto no |
| Supervivencia | 6.5 | Bushido + movilidad Hunter |
| Consistencia | 8 | loop simple, sin condicionales frágiles |
| Jefes | 3 | por diseño; no es su rol |
| Alta dificultad (GM) | 6 | pendiente de cuantificar élites |
| Facilidad de ejecución | 7 | timing de granada + draw |
| Dependencia externa | 4 | no requiere debuffs de equipo |

## Fuentes
[S01][S08][S09][S20][S23] — detalle y fechas en `sources/SOURCES.md`. Hipótesis citadas: H-001, H-002, H-004, H-006 (`research/HYPOTHESES.md`).
