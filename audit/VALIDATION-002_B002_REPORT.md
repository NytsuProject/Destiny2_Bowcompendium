# VALIDATION-002 — Informe de corrección de mecánicas y optimización final de B002 "Flama Causal"

**Fecha:** 2026-12-26 · **Alcance:** `builds/B002_TICUU_SOLAR_WARLOCK.md` v2 → v3 · **Método:** Manifest `bnet.66137` (re-descargado y re-verificado vía endpoint oficial) + corroboración web con notas oficiales de Bungie y guías vigentes contrastadas contra patch notes.
**Disparador:** revisión independiente de VALIDATION-001 que detectó **3 problemas mecánicos y 1 inconsistencia de sinergias**. Postura: verificar TODO contra el Manifest antes de declarar legalidad; ningún efecto atribuido a piezas o aspectos no equipados.
**No se crea B003.** No hay pruebas en juego: todo lo no verificable queda etiquetado y con protocolo.

---

## 1. Resumen ejecutivo

| # | Problema detectado por la revisión | Resultado de la investigación | Acción en v3 |
| --- | --- | --- | --- |
| 1 | La build contabilizaba beneficios de **Touch of Flame** equipando **Hellion + Heat Rises** (3 aspectos para 2 ranuras) | **CONFIRMADO.** Solar Warlock = 2 aspectos (S37). Touch of Flame (hash 1325324426) es el tercer aspecto. Comparación A/B completa en §2 | **Configuración A (Hellion + Heat Rises) como principal**; B (Touch of Flame + Heat Rises) documentada como variante. Todos los beneficios de ToF eliminados de la config principal |
| 2 | Mods de brazos con direcciones de regeneración erróneas (Impact Induction atribuido como "granada→melee") | **CONFIRMADO.** Textos oficiales (perks del Manifest): Impact Induction = melee→granada; Momentum Transfer = granada→melee; Firepower = bajas de granada→Orbs. Con **Healing Grenade (sin daño)** Firepower y Momentum Transfer son mods MUERTOS | Brazos v3: **Impact Induction + Focusing Strike + Heavy Handed** (los tres alimentados por Celestial Fire). Comparativa completa §3 |
| 3 | **Stacks on Stacks** colocada en class item con "legalidad pendiente de verificar" | **CONFIRMADO el error.** El Manifest la asigna a `enhancements.v2_legs` (PIERNAS), no class item. Coste vigente 4 (el plug de coste 1 es dato legado) | **Stacks on Stacks → piernas**. Distribución completa de las 5 piezas con ranuras y energía, verificada por whitelists de sockets del Manifest (§4) |
| 4 | "Toda la generación de Orbs procede del arco" mientras se equipaba Firepower (orbs de granada) | **CONFIRMADA la inconsistencia.** Con Healing Grenade no hay bajas de granada → la única fuente de orbs del core era la del arco (Harmonic Siphon), pero la build atribuía una fuente muerta | Economía de orbs corregida: **arco (Siphon) = fuente primaria; Heavy Handed (melee) = fuente secundaria nueva**; extras por variante. §5 |

**Hallazgos adicionales (no pedidos por la revisión, necesarios para la coherencia):**
- **Heat Rises por sí solo** ya da la ráfaga de curación al consumir granada (texto oficial); el aporte de Touch of Flame es aplicar **restoration** a aliados en el consumo + mejorar cure/restoration de la granada. Además, su texto incluye un motor que v2 omitió: **"Final blows while airborne increase the duration of Heat Rises and grant melee energy"** → las bajas del arco EN EL AIRE devuelven energía de melee (sinergia directa arco→melee oficial, sin H-015).
- **Los plugs de coste bajo del Manifest son datos legados**: los costes vigentes de los mods (Firepower 3, Impact Induction 2, Surge 3, Stacks on Stacks 4…) son los de los plugs de coste alto, corroborados por notas oficiales (TWID 10-jul-2025) y por guía vigente contrastada contra patch notes (S42/S43). La tabla de mods de v2 mezclaba ambos.
- **Costes de stat de los fragmentos** (no contabilizados en v2): Torches **−10 Grenade**, Empyrean −10 Health, Searing +10 Class, Mercy +10 Health, Tempering −10 Class, Benevolence −10 Grenade, Char +10 Grenade.
- **Ashes to Assets** ("Super energy on grenade kills") es un mod MUERTO en esta build (Healing Grenade no mata). v2 no lo usaba; se documenta como trampa.
- El **"Orb of benevolent Solar Light"** que crea Healing Grenade NO es un Orb of Power: no activa Siphon/Stacks/Restoration (se declara explícitamente).
- **Ember of Elemental Charge** convierte los **Firesprites** (que Searing genera) en Armor Charge — sinergia documentada como alternativa en piernas.

## 2. Corrección 1 — Aspectos: configuración A vs B

**Texto oficial de los tres aspectos (Manifest `bnet.66137`, extractado esta sesión, verbatim):**

- **Hellion (1821367741):** "Activate your class ability to summon a [Solar] Solar mortar that lobs flaming projectiles at distant targets. Targets damaged by the mortar are scorched. **Hellion damage is scaled by the enhanced benefit of the Grenade stat.**"
- **Heat Rises (3439133383):** "You can fire weapons, melee, and throw grenades while gliding. [Grenade]: Hold to consume your grenade, gaining Heat Rises and releasing **a burst of healing energy that cures nearby allies**. The strength of the burst is increased when a Healing Grenade is consumed. **Final blows while airborne increase the duration of Heat Rises and grant melee energy.**"
- **Touch of Flame (1325324426):** "Your Healing, Solar, Firebolt, and Fusion Grenades have enhanced functionality. **Healing Grenade: Improves the strength of cure and restoration effects applied. Consuming a Healing Grenade with Heat Rises also applies restoration to nearby allies.** Solar Grenade: Increases linger duration. Periodically emits blobs of lava around its perimeter. Firebolt Grenade: Increases target search radius and maximum target count. Fusion Grenade: Explodes twice."

**Corrección clave atribuida en v2:** la "ráfaga de curación al consumir" es de **Heat Rises** (ya activa en ambas configs); lo que aporta Touch of Flame es (a) cure/restoration más fuertes de la granada y (b) **restoration a aliados** al consumir. v2 atribuía ambos a ToF conHeat Rises como mero transportista — parcialmente incorrecto.

### Comparación A vs B (estimaciones, sin prueba en juego)

| Eje de la filosofía | A: Hellion + Heat Rises | B: Touch of Flame + Heat Rises |
| --- | --- | --- |
| Arco protagonista | **Igual**: el arco sigue siendo el arma de bajas/Overload en ambas; en A el mortero trabaja MIENTRAS el jugador dispara arco (presión pasiva sin soltar el arco) | Igual |
| Movilidad aérea | **Igual** (Heat Rises en ambas) | Igual |
| Combate dinámico | **A**: dive→mortar→scorch→Searing→melee→radiant→arco; bajas aéreas del arco→energía de melee (HR) | B pierde el eslabón mortero; loop más corto |
| Curación | A: dome de Healing Grenade + orbe de restoration + cure del consumo (HR) + dive + sprites (Mercy) | **B**: todo lo anterior + restoration a aliados al consumir (ToF) + cure/restoration de la granada más fuertes → mejor auto-sostenimiento y soporte |
| Habilidades frecuentes | **A**: más fuentes de scorch → Searing/Dawn Chorus procs; Focusing Strike→dive→Hellion | B: scorch solo de Celestial Fire → Searing/Dawn Chorus más lentos |
| Limpieza de enemigos | **A**: mortero = AoE pasiva + ignitions vía Dawn Chorus | B: sin mortero; limpieza 100% del arco/melee |
| Versatilidad PvE | **A**: el mortero funciona en todo contenido con adds | B: mejor en fases sin adds (jefes) y soporte puro |

**Decisión (aplicando el criterio de la revisión):** **Configuración A como principal** — gana en los ejes definidos por la filosofía original de B002 (arco protagonista, combate dinámico, habilidades frecuentes, limpieza, versatilidad PvE) y la curación sigue siendo fuerte por tres vías independientes (dome+orbe de la granada, dive, sprites). **Configuración B queda documentada como variante** (soporte/supervivencia máxima; además es la ÚNICA config donde las mejoras ToF de granadas Solar/Fusion/Firebolt existen — ver §7 de la build). No se contabiliza ningún efecto de Touch of Flame en la config principal.

**Nota sobre el cuarto aspecto:** Solar Warlock tiene un tercer candidato no evaluado por la revisión: **Icarus Dash** ("Activate while midair to dodge twice" — Manifest). Descartado frente a Heat Rises en la config A: Icarus Dash aporta movilidad pura sin economía (sin curación al consumir, sin energía de melee por bajas aéreas), y la filosofía de B002 ya cubre movilidad con Glide+Heat Rises+Dive. Heat Rises aporta tres efectos económicos además del vuelo.

## 3. Corrección 2 — Mods de brazos: direcciones y decisión

**Textos oficiales (perks del plug, Manifest — extractados esta sesión, verbatim):**

| Mod | Texto oficial (perk) | Dirección | Coste vigente | ¿Funciona con Healing Grenade? | ¿Funciona con Celestial Fire? |
| --- | --- | --- | --- | --- | --- |
| **Impact Induction** | "Causing damage with a **powered melee attack** reduces your **grenade** cooldown." | melee → granada | **2** | — | ✅ (Celestial Fire impacta a distancia) |
| **Momentum Transfer** | "Causing damage with a **grenade** reduces your **melee** cooldown." | granada → melee | **2** | ❌ la granada no causa daño | — |
| **Firepower** | "Your **grenade final blows** create Orbs of Power." | granada (bajas) → orbs | **3** | ❌ imposible: Healing Grenade no daña ni mata ("A grenade that **cures allies** on impact and creates an Orb of benevolent Solar Light…" — sin lenguaje de daño) | — |
| **Focusing Strike** | "Grants **class ability** energy when you cause damage with a **powered melee attack**." | melee → habilidad de clase | **2** | — | ✅ (alimenta dive→Hellion) |
| **Heavy Handed** | "Your **powered melee final blows** create Orbs of Power." | melee (bajas) → orbs | **3** | — | ✅ (Celestial Fire remata menores) |
| Bolstering Detonation | "Grants class ability energy when you cause damage with a **grenade**." | granada → habilidad de clase | 2 | ❌ (sin daño) | — |
| Grenade Kickstart | "When your grenade energy is fully expended, your Armor Charge is consumed and you gain grenade energy for each Armor Charge used." | cargas → granada | 3 | ✅ (cualquier lanzamiento) | — |
| Melee Kickstart | "When your melee energy is fully expended, your Armor Charge is consumed…" (9.7.0: se activa al gastar cada carga completa de melee) | cargas → melee | 3 | — | ✅ |

**v2 tenía dos errores:** (1) atribuía a Impact Induction la dirección granada→melee (que es Momentum Transfer) y la usaba en la rotación como "granada daña→melee" — imposible con Healing Grenade; (2) equipaba Firepower (bajas de granada→orbs) con una granada que no puede matar.

**Comparativa de combinaciones (criterio: máximo beneficio con granada = Healing Grenade y melee = Celestial Fire, que son las seleccionadas):**

- **Opción elegida — Impact Induction (2) + Focusing Strike (2) + Heavy Handed (3) = 7 energía:** las tres convierten el ÚNICO canal de daño melee/granada (Celestial Fire) en los tres recursos de la build: granada (Induction), dive/Hellion (Strike) y Orbs (Heavy Handed). Ninguna consume Armor Charge → el Surge de piernas mantiene todas las cargas.
- Opción descartada — Impact Induction + Focusing Strike + Grenade Kickstart (7): el Kickstart consume cargas por cada cast de granada, compitiendo con Surge; el regen de granada ya está cubierto (stat 100 + Induction + Bomber).
- Opción descartada (v2) — Momentum Transfer + Firepower: **dos mods muertos** con Healing Grenade.
- Nota 9.7.0 (S42, corrobora notas oficiales): Melee Kickstart ahora se activa al gastar cada carga de melee completa (no solo a cero).

## 4. Corrección 3 — Stacks on Stacks y legalidad completa de la distribución de mods

**Verificación de ranura (Manifest):** `Stacks on Stacks` plugCategoryIdentifier = `enhancements.v2_legs` → **PIERNAS**. Texto del perk: "Picking up an Orb of Power grants you **1 additional stack** of Armor Charge." (implica además que los orbs otorgan Armor Charge por sí mismos — base corroborada por guía S42). Costes en el dump: 1 y 4 → **vigente = 4** (regla de plugs legados, ver §6).

**Whitelists de sockets (verificado en `DestinySocketTypeDefinition` del Manifest):** cada pieza tiene **1 socket general** (`enhancements.v2_general`: stat mods) + **3 sockets específicos de ranura** (`v2_head`/`v2_arms`/`v2_chest`/`v2_legs`/`v2_class_item`) + socket de tuning (T5). Confirmado sobre piezas Bushido reales (p. ej. Bushido Robes 2046361909: 12 sockets, categorías ARMOR MODS/ARMOR PERKS/COSMETICS) y corroborado por S42 ("one general socket for a stat mod and three that only take mods for that slot").

**Energía:** Armor 3.0 = 10 en T1–T3 y **11 en T4/T5** (S42/S43; coherente con sandbox §2.1). Energía del casco exótico: UNKNOWN exacto tras el fix 9.7.0.1 (exóticos post-EoF corregidos; rolls de Collections pueden diferir) — el presupuesto del casco (4) cabe en cualquier caso.

### Distribución final de mods de las 5 piezas (v3, todo equipable a la vez)

| Pieza | Socket | Mod | Coste | Efecto (texto oficial del perk) |
| --- | --- | --- | --- | --- |
| Casco (Dawn Chorus) | head 1/3 | **Harmonic Siphon** | 1 | "Rapid Solar weapon final blows create an Orb of Power" (harmonic = elemento del Super: Solar ✓ = Ticuu's) |
| Casco | general | **+10 Grenade** | 3 | +10 Grenade (compensa el −10 de Ember of Torches) |
| Brazos (Bushido) | arms 1/3 | **Impact Induction** | 2 | melee→granada (ver §3) |
| Brazos | arms 2/3 | **Focusing Strike** | 2 | melee→habilidad de clase (ver §3) |
| Brazos | arms 3/3 | **Heavy Handed** | 3 | bajas de powered melee→Orbs (ver §3) |
| Brazos | general | **+10 Grenade** | 3 | +10 Grenade |
| Pecho (Bushido) | chest 1/3 | **Solar Resistance** | 2 | "Reduces incoming Solar damage from combatants" |
| Pecho | chest 2/3 | **Sniper Damage Resistance** | 3 | "Reduces incoming damage from combatants that are at long range" (swap por contenido: Concussive Dampener 3 — AoE; Melee DR 3) |
| Pecho | general | **+10 Class** | 3 | +10 Class |
| Piernas (Bushido) | legs 1/3 | **Solar Weapon Surge** | 3 | "Your Solar weapons gain a small bonus to damage while you have any Armor Charge. Your Armor Charge now decays over time." (→ daño del ARCO) |
| Piernas | legs 2/3 | **Orbs of Restoration** | 2 | "Picking up an Orb of Power grants a small amount of energy to your ability with the least energy" |
| Piernas | legs 3/3 | **Stacks on Stacks** | 4 | "Picking up an Orb of Power grants you 1 additional stack of Armor Charge" — **ranura corregida a PIERNAS** |
| Piernas | general | **+5 Grenade** | 1 | +5 Grenade |
| Class item (Bushido) | class 1/3 | **Bomber** | 1 | "Reduces grenade cooldown when using your class ability" (dive→granada) |
| Class item | class 2/3 | **Outreach** | 1 | "Reduces melee cooldown when using your class ability" (dive→melee) |
| Class item | class 3/3 | **Distribution** | 3 | "Reduces all ability cooldowns when using your class ability near targets" (dive→todo) |
| Class item | general | **+10 Class** | 3 | +10 Class |

**Presupuesto de energía por pieza (total usado):** casco 4 · brazos 10 · pecho 8 · piernas 10 · class item 8. **Todo ≤ 10 → legal incluso en armadura T1–T3 (10); sobra margen en T4/T5 (11).** ✓ **LEGALIDAD DECLARADA SOLO TRAS ESTA COMPROBACIÓN** (ranuras por whitelist + costes vigentes + energía).

**Sockets libres documentados (no rellenar por rellenar):** casco head 2/3 y 3/3 (opciones si se quieren: Solar Targeting 3 PvP, Dynamo 3 Super, Power Preservation 3 cooperativo — **Ashes to Assets 3 está MUERTO aquí**: requiere bajas de granada); pecho chest 3/3 (Concussive Dampener 3 / Melee DR 3 / Charged Up 3 / Emergency Reinforcement 3 según contenido); las magnitudes exactas de los efectos (p. ej. % de Surge o DR por variante menor/mayor) **UNKNOWN** — no cuantificables desde el Manifest ni las notas leídas.

## 5. Corrección 4 — Economía de Orbs

Fuentes reales de Orb of Power en la build v3 (config principal):

| Fuente | Mecánica | Dependencia del arco | Estado |
| --- | --- | --- | --- |
| **Harmonic Siphon** (casco) | Bajas RÁPIDAS con arma Solar → Orb | **Directa** (Ticuu's = Solar; las bajas del sniper cinético A499 y del LFR Void NO cuentan) | Oficial (perk "Rapid Solar weapon final blows create an Orb of Power") |
| **Heavy Handed** (brazos) | Bajas de powered melee → Orb | Indirecta (Celestial Fire) — **fuente secundaria nueva en v3** | Oficial |
| Ember of Wonder (variante dive-heavy) | Bajas rápidas por ignitions Solar → Orb | Indirecta (ignitions de Daybreak/mortero) | Oficial (texto extraído) |
| Speaker's Sight (variante de casco) | Curar aliados ocasionalmente → Orb | No | Oficial (VALIDATION-001) |
| Power Preservation (variante head) | Bajas del Super → orbs extra | No (Daybreak) | Oficial |

- **Firepower sale del equipo** (muerto con Healing Grenade). La frase de v2 "Loop de Orbs 100% bow-driven" era inconsistente (equipaba Firepower) y pasa a: **"la economía de Orbs es arco-primaria (Siphon) + melee-secundaria (Heavy Handed)"**.
- **El "Orb of benevolent Solar Light" de Healing Grenade NO es un Orb of Power** (otorga restoration al recogerlo; no alimenta Stacks/Surge/Restoration). Declarado explícitamente para evitar el mismo error en futuras revisiones.
- Consumo de las cargas: **Solar Weapon Surge** (arma Solar = el arco) retiene cargas (bonus mientras haya cualquier carga); **Orbs of Restoration** convierte cada orb en energía para la habilidad más descargada. Tope base de Armor Charge: UNKNOWN (verificar en juego; Charged Up añade +1 por copia — no equipado en core).

## 6. Nota de datos: plugs legados vs vigentes en el Manifest

El Manifest `bnet.66137` contiene DOBLE registro de muchos mods (p. ej. Firepower coste 1 y 3; Impact Induction 1 y 2; Stacks on Stacks 1 y 4; Solar Siphon 1 y 3). Comprobación cruzada: los **costes vigentes son los de los plugs de coste alto**, corroborados por (a) guía vigente nov-2026 contrastada contra notas oficiales 9.0.0.1/9.5.0/9.7.0/9.7.0.1 (S42) y (b) TWID oficial 10-jul-2025 que re-precifó stat mods (+10 = 3, +5 = 1) (S43). La tabla de v2 usaba varios costes legados (todo a "1"). Los plugs deprecados (`build_perk` "This perk has been deprecated") siguen identificables aparte. Las magnitudes de efecto entre variantes de coste no aparecen en ningún texto disponible → **UNKNOWN** (etiquetado; los textos de efecto verificados son idénticos en ambas variantes).

## 7. Tabla de cambios v2 → v3 (con justificación y fuentes)

| # | Cambio | Justificación | Fuente |
| --- | --- | --- | --- |
| 1 | Aspectos: se elimina Touch of Flame de la config principal (Hellion + Heat Rises se mantienen); se documenta variante B | 3 aspectos > 2 ranuras; efectos de ToF no contabilizables | Manifest (2 aspectos, S37; textos ToF/Hellion/HR) |
| 2 | Todos los beneficios de ToF eliminados de la config principal (granada vuelve a texto base) | Aspecto no equipado | Manifest (texto base de Healing Grenade y de Heat Rises) |
| 3 | Añadido al ciclo: bajas aéreas del arco → energía de melee (Heat Rises) + cure de aliados al consumir (HR base) | Texto oficial omitido en v2 | Manifest (Heat Rises 3439133383) |
| 4 | Brazos: Firepower y (el uso de) Impact Induction corregidos → Impact Induction + Focusing Strike + Heavy Handed | Direcciones de regeneración oficiales; Firepower/Momentum Transfer muertos con Healing Grenade | Manifest (perks de plugs) |
| 5 | Stacks on Stacks: class item → **piernas**; coste corregido 1 → **4** | plugCategory `v2_legs`; plug de coste 1 = legado | Manifest + S42/S43 |
| 6 | Costes de TODOS los mods corregidos a vigentes (Surge 3, Orbs of Restoration 2, Solar Resistance 2, Sniper DR 3, Bomber/Outreach 1, Distribution 3, Harmonic Siphon 1) | Plugs legados vs vigentes | Manifest + S42 (contrasted con notas oficiales) + S43 |
| 7 | Class item: añadidos Bomber + Outreach + Distribution (dive→granada/melee/todo) — antes sin mods | El dive es el botón central (Hellion/curación/movilidad); los tres mods son oficiales y baratos | Manifest (perks) |
| 8 | Pecho: Solar Resistance 1→2, Sniper DR 1→3 (costes vigentes); tercer socket documentado con swaps | Costes vigentes | S42/S43 |
| 9 | Economía de Orbs corregida (arco-primaria + melee-secundaria; Firepower fuera; orbe de curación ≠ Orb of Power) | Consistencia mecánica | Manifest (perks + texto de Healing Grenade) |
| 10 | Stats: contabilizados los costes de stat de los fragmentos (Torches −10 Grenade, Empyrean −10 Health, Searing +10 Class, Mercy +10 Health); mods de stat +10=3/+5=1; compensación de Grenade por mods | investmentStats de fragmentos y precios oficiales de stat mods | Manifest (investmentStats) + S43 |
| 11 | Rotación corregida (direcciones de mods, dive triple valor, bajas aéreas→melee) | Coherencia con 1–8 | — |
| 12 | Puntuación Regeneración 8.5 → 9.0 (estimación); resto sin cambios | La economía de habilidades ahora está 100% respaldada por textos oficiales (en v2, 2 mods y 1 sinergia eran ficticios) | — |
| 13 | Protocolos de prueba actualizados (nuevos tests H-020/H-021, mods, Distribución/Bomber) | Verificación pendiente del usuario | — |

## 8. Protocolos de prueba en juego (pendientes — NADA probado en juego)

1. **H-015 (scorch de detonaciones)** — sin cambios (VALIDATION-001 §10.1): probablemente falsa; B002 v3 no depende de ella.
2. **H-016 (dive→Hellion):** Phoenix Dive → ¿aparece el mortero? (texto lo infiere; sin confirmación en juego).
3. **H-017 (catalizador):** Banshee-44 → ¿"Points Piercing Forever"?
4. **H-020 (nueva — procs múltiples de Celestial Fire):** Celestial Fire tiene 3 proyectiles; ¿Impact Induction/Focusing Strike se activan por CADA impacto (mayor regen) o una vez por cast? Test: lanzar Celestial Fire a 3 objetivos vs 1 y medir el cooldown de granada/habilidad de clase con y sin mods.
5. **H-021 (nueva — ignitions del mortero):** ¿el scorch del mortero de Hellion acumula hasta generar ignitions en menores/mayores (sin Daybreak)? Observar detonaciones sobre packs afectados solo por el mortero (condiciona las variantes Wonder/Blistering/Char).
6. **Mods (verificación de la tabla v3):** con la distribución equipada: (a) matar 3+ enemigos rápido con el arco → ¿1+ Orb?; (b) matar con Celestial Fire → ¿Orb (Heavy Handed)?; (c) dive cerca de enemigos → ¿bajan cooldowns de granada/melee/ambas (Bomber/Outreach/Distribution)?; (d) con una carga: ¿el daño del arco sube (Surge)?; (e) recoger orb con habilidades bajas → ¿sube la más baja (Restoration)?
7. **Iaido 2p** (sin cambios — VALIDATION-001 §10.4).
8. **Cobertura Barrier de Mykel's Reverence** (H-019 — sin cambios).
9. **Stats Weapons** (H-006 — sin cambios).
10. **Tope de Armor Charge:** ¿cuántas cargas máx. sin Charged Up? (condiciona variantes con Charged Up/Kickstarts).

## 9. Limitaciones (acumuladas)

1. Nada probado en juego (esta sesión tampoco). Todos los efectos de mods citan texto oficial del Manifest, pero **magnitudes** (%, por-hit stacking, decay rates) UNKNOWN.
2. Energía del casco exótico tras 9.7.0.1: UNKNOWN exacto (el presupuesto usado cabe en cualquier caso documentado).
3. Stats finales dependen de arquetipos de armadura (aleatorios), tuning de T5 (stat aleatorio) y Ghost mods — los objetivos son alcanzables pero no garantizables pieza a pieza.
4. H-015 probablemente falsa (heredada); H-016/H-017/H-018/H-019/H-020/H-021 abiertas.
5. Unstoppable sigue sin cobertura fiable sin Super; Barrier requiere swap a Refurbished A499.
6. Firepower/Momentum Transfer/Bolstering Detonation/Ashes to Assets documentados como INCOMPATIBLES con la granada seleccionada — no reutilizarlos sin cambiar la granada.

## 10. Fuentes nuevas (esta sesión)

- **MANIFEST-3:** Manifest `bnet.66137` re-verificado vía endpoint oficial (2026-12-26) + mirror re-descargado; extracción de textos verbatim de Hellion/Heat Rises/Touch of Flame/Embers, perks de mods con slots/costes, whitelists de sockets (DestinySocketTypeDefinition), estructura de piezas Bushido (DestinyEquipableItemSetDefinition 1083114430) y investmentStats de fragmentos.
- **S42:** FullBoosts — "Destiny 2 Armor Mods Guide" (2026-11-25, consultado 2026-12-26): costes vigentes por ranura corroborados contra notas oficiales 9.0.0.1/9.5.0/9.7.0/9.7.0.1; energía 10/11; sockets 1+3; nerf de Font/Recuperación; Melee Kickstart 9.7.0. `BD_COMUNITARIA` (contrastada con notas oficiales).
- **S43:** Bungie TWID 2025-07-10 (oficial, leído vía búsqueda): "+10 = 3 energía, +5 = 1"; Font +20/40/50; Recuperación 70→15; Enhanced Athletics. `OFICIAL`.
- Fuentes previas: S37 (2 aspectos), S40/S41 (VALIDATION-001), S31–S38b (BUILD-001).
