# B003 — "Sombra en Veneno" · Hunter Void · Le Monarque × Gyrfalcon's Hauberk

- **v3 — GUIDE-003 (2026-12-26).** Corrección de adquisición auditada para la guía HTML [S60]: **Commemoration procede de Deep Stone Crypt (Beyond Light)** — Taniks (encuentro final), 60 Spoils en la cache final, craftable con 5 Deepsight — **NO de Vow of the Disciple** (error de la v1/v2). Refinamientos de adquisición: Monarque = kiosko con Forsaken Pack + catalizador por playlists (700 kills [S64]); Gyrfalcon = Rahool Novel Decryption/Solo Lost Sectors con conflicto de fuentes documentado [S63]; Bushido = Zavala Focused Decoding desde 9.7.0 [S62].
- **v2 — VALIDATION-003 (2026-12-26).** Revisión contra notas oficiales: **Volatile Rounds ya NO aturden ni atraviesan Barrier Champions desde 9.7.0** (retirado por Bungie [S01/S55/S56]; VR otorga +10% de daño vs Campeones). Tabla de campeones corregida (§8): Barrier = swap obligatoria a A499. H-030 → `OUTDATED`; H-031 (suppress→Overload) promovida a `VERIFIED_FROM_OFFICIAL_DATA`; H-032 refinada (texto verbatim + bug oficial de recarga). Protocolo A/B/C de Gyrfalcon (H-023) documentado SIN ejecutar (sin acceso al cliente en esta sesión).
- **v1 — BUILD-003 (2026-12-26).** Desarrollo de la finalista F1 de `research/GROUNDED_BOW_BUILDS_EXPLORATION.md` (selección del usuario). Estilo: **combate terrestre, ágil, agresivo, por reposicionamiento** — sin vuelo, sin Heat Rises/Icarus, sin bajas aéreas. **No probada en juego**; etiquetas por componente.
- **Sandbox:** 9.7.0.6 · **Manifest:** `bnet.66137` (re-verificado vía endpoint oficial en esta sesión)
- **Modalidad:** PvE versátil priorizada (strikes → GM); PvP aplicable con ajustes
- **Ciclo central:** esquiva→invisibilidad → salir disparando (Volatile Rounds) → Le Monarque (veneno + vólatil) → debilitamientos → bajas → nueva invisibilidad.

---

## 1. Identidad y concepto

**Hunter Nightstalker (Void) + Le Monarque (exótico, energía, Void) + Gyrfalcon's Hauberk (exótico pecho) + Bushido 2p Iaido.**

El arco **es** el motor: sus impactos de precisión generan Armor Charge (artefacto), su veneno esparce el debuff que alimenta la invisibilidad, y sus bajas cierran el ciclo. Las habilidades no sustituyen al arco: la esquivia lo re-posiciona, el humo lo protege y el finisher lo potencia. Todo el combate ocurre en el suelo — la invisibilidad se usa para ENTRAR, CASTIGAR y DESAPARECER, no para flotar.

**El debuff ("weaken") es la moneda del build**: se genera por (a) granada Vortex (Echo of Undermining), (b) Snare Bomb (melee), (c) tether del Super. Cualquier baja sobre un objetivo debilitado/suprimido/vólatil → Stylish Executioner → invisibilidad → Volatile Rounds → más explosiones. **El build NO depende de que el veneno cuente como "weaken" (H-022 sin verificar)**: hay tres fuentes de weaken con texto oficial.

## 2. Equipamiento completo (v1)

| Slot | Ítem | Configuración | Fuente/estado |
| --- | --- | --- | --- |
| Energía (PRINCIPAL) | **Le Monarque** (Exótico, Void, **Precision Frame**, draw **600 ms** — Manifest; Impact 68, Estabilidad 46, Manejo 54, Recarga 40) | Poison Arrows: perfect draw → flechas de veneno; precision hits aturden y **esparcen veneno**; intrínseco **Overload** [Manifest]. Catalizador: **Unrelenting** (curación por bajas rápidas +20 recarga/estabilidad [S47 — comunidad]) | Kiosk Monument to Lost Lights (requiere contenido legacy [S47 — comunidad; verificar]) → `AVAILABLE_WITH_REQUIREMENTS` |
| Cinética (secundaria) | **Refurbished A499** (sniper cinético, Renegades) — intrínseco oficial **"Disruption [Shield-Piercing] — Strong against Barrier Champions"** [Manifest, VALIDATION-001] | Cobertura Barrier por swap + daño preciso | Renegades → `AVAILABLE_WITH_REQUIREMENTS` |
| Pesada | **Commemoration** (MG Void, Rapid-Fire→**Adaptive 450 RPM** [S60]) — recibe Volatile Rounds de Gyrfalcon (arma Void) | Limpieza pesada con VR; swap Unstoppable: cualquier pesada **High-Impact/Aggressive** (regla oficial 9.7.0) | **Deep Stone Crypt** (Beyond Light) [S60 — corrección v3; antes figuraba Vow of the Disciple por error] → `AVAILABLE_WITH_REQUIREMENTS` |
| Exótico (pecho) | **Gyrfalcon's Hauberk** — "See Me, Feel Me" [Manifest; cifras S45 — comunidad]: **al salir de invisibilidad → Volatile Rounds (9 s PvE / 3 s PvP)**; finisher invisible → **+35% daño de armas (6 s)** + overshield de reserva (desplegado por la habilidad de clase: 40 HP/10 s [S45]) | Pivote del ciclo: esquiva→invis→VR | Engramas exóticos / focusing Rahool / Solo Lost Sector rotation [S45] → `AVAILABLE` |
| Brazos + Piernas | **Bushido** (2 piezas) → **2p Iaido**: "Final blows with freshly drawn or reloaded weapons heal you" [Manifest] | Con un arco, cada kill tras draw fresco cura (sinergia directa arco↔supervivencia) | Pinnacle Ops [S38/S38b — comunidad] → `AVAILABLE_WITH_REQUIREMENTS` |
| Arquetipos armadura | Class/Grenade/Melee altos (ghost mods orientan) | T4/T5 recomendadas (11 energía; T5 tuning) | Farming → `AVAILABLE` |

### Legalidad (verificada)
- **Exótico único** (Gyrfalcon pecho) + Bushido solo en brazos/piernas → **2p Iaido legal** (4p imposible con pecho exótico — restricción documentada; alternativa de set: ver §12).
- Subclase: **2 aspectos** (Stylish Executioner + Vanishing Step → **4 ranuras de fragmento**: Stylish y Vanishing otorgan 2 cada una; Trapper's Ambush otorgaría solo 1 [S54 — comunidad, estructura oficial de aspectos]).
- Fragments: Echoes = fragmentos Void agnósticos de clase ✓.
- Mods: ranuras por whitelists del Manifest (1 general + 3 específicas/pieza); costes vigentes; energía por pieza ≤ 10 (§5) → legal en T1–T3 (10) y T4/T5 (11). Todo equipable simultáneamente ✓.
- Armas: Monarque (energía) + sniper cinético (kinetic) + MG (pesada) — sin conflictos de slot ✓.

## 3. Subclase (Nightstalker — Void)

| Componente | Elección | Texto oficial (Manifest) / justificación |
| --- | --- | --- |
| Super | **Shadowshot: Moebius Quiver** | "Tether foes to a Void Anchor, **dramatically weakening and suppressing** them… Fire two volleys of three Void Arrows… Shadowshot makes targets **volatile** and deals increased damage to tethered targets. **Defeating tethered targets creates Orbs of Power.** **While the Super is active, dealing damage increases the damage of your Void Arrows and Bow weapons.**" → debuff + vólatil + orbs + **buff directo al ARCO**. Alternativa: Deadfall (anclas-trampa, rango/duración) para control defensivo |
| Aspecto 1 | **Stylish Executioner** (2 slots de fragmento) | "Defeating a **weakened, suppressed, or volatile** target grants **Invisibility and Truesight**. After performing a Stylish Execution, your next melee attack while invisible weakens targets." |
| Aspecto 2 | **Vanishing Step** (2 slots de fragmento) | "**Dodging makes you invisible.**" → invisibilidad INCONDICIONAL: el ciclo nunca depende de bajas para empezar |
| Granada | **Vortex Grenade** | "A grenade that creates a Vortex that pulls targets inward and continually damages those trapped inside." + Echo of Undermining → **weaken** (alimentador principal de Stylish, texto oficial) + puede matar → Firepower/Harvest |
| Melee | **Snare Bomb** | "Throw a Smoke Bomb that attaches to surfaces… detonates into a disorienting smoke cloud, **weakening** nearby targets. Targets within the smoke cloud take **damage over time**. Upon deployment, makes nearby allies invisible." → weaken terrestre + DoT + escape |
| Clase | **Gambler's Dodge** | "Dodge to perform a deft tumble… generating melee ability energy. Energy gain is scaled by your Melee stat. Dodging near enemies increases the energy gain." → con Vanishing Step = invis on-demand + devuelva Snare Bomb |
| Salto | Triple Jump (convencional; movimiento, no combate aéreo) | — |

**Fragmentos (4 ranuras — Stylish 2 + Vanishing 2):**

| Fragmento | Coste de stat (Manifest) | Función en el ciclo |
| --- | --- | --- |
| **Echo of Undermining** | −10 Grenade | "Your Void grenades weaken targets" → WEAKEN OFICIAL → Stylish siempre alimentado (independiente de H-022) |
| **Echo of Starvation** | −10 Class | "Picking up a Void Breach or an Orb of Power grants **Devour**" → curación+granada por cada recogida |
| **Echo of Harvest** | 0 | "Defeating **weakened** targets creates an **Orb of Power and a Void Breach**" → cierra la economía de Orbs/Breaches Y alimenta Devour |
| **Echo of Obscurity** | +10 Class | "Finisher final blows grant Invisibility" → encadena con Gyrfalcon (finisher invisible → buff +35% + overshield de reserva → dodge lo despliega) |

Alternativas evaluadas: Persistence (buffs más largos pero **−10 Class/Weapons/Health** — carísimo para un build que vive del dodge), Instability (granada kills→VR; segunda fuente de VR; +10 Melee), Cessation (finisher→volatile burst), Domineering (para granada Suppressor), Expulsion (+10 Super), Vigilance, Reprisal (Super energy rodeado), Remnants (duración Vortex). Compensación de stats: Undermining −10 Grenade + Starvation −10 Class vs mods (+10 Grenade brazos, +5 Grenade class item) y Obscurity +10 Class.

## 4. Artefacto (sistema 2.0 — 7 artefactos disponibles simultáneamente [Sandbox §2.3])

Elección recomendada: **Implement of Curiosity** (arco/espada/micro-misiles [S53 — comunidad multi-fuente]):

| Perk | Tier | Efecto | Rol en B003 | Evidencia |
| --- | --- | --- | --- | --- |
| **Semi-Auto Striker** | T1 | Tiros de precisión con **arcos**/snipers/scouts generan Armor Charge si tienes <2 cargas | Monarque crit-ea constantemente → recarga la economía de cargas SIN depender solo de Orbs | S53 (multi-fuente) — `COMMUNITY_REPORTED` |
| **Argent Quiver** | T3 | Recargar un arco consume 1 Armor Charge → **+daño y recarga para los siguientes 3 tiros o hasta guardar el arco** [S58 — texto verbatim]; se apila con mods similares [S58]; el ~35% de daño (d2eg [S53]) **NO confirmado**; **bug oficial: la parte de recarga no aplica** [S57 — Known Issues 7-jul-2026] | El arco recarga tras cada disparo → ventana de 3 tiros potenciados casi permanente | Mecánica `COMMUNITY_REPORTED` (texto verbatim [S58]) — NÚMERO sin medir (H-032; protocolo audit §V-4) |
| Flex (T2): Shoulder to Shoulder / Elemental Daze | — | DR cerca de aliados / aturdir Champion→explosión+debuff | Según actividad (solo vs fireteam; campeones) | S53 — `COMMUNITY_REPORTED` |

⚠️ **No se contabiliza ningún número del artefacto en el ciclo de la build** (todo S53 — comunidad, con número de Argent Quiver sin confirmar). Alternativa de artefacto: **Encrypted Data Disk** (Lawless: Kinetic/Void/Arc) con **Reload at Range** (precision hits con arcos → recarga apilable) — verificado existencia por S53. Configuración exacta de tiers/columnas = verificar en juego (H-025).

## 5. Mods (completa, legal — costes vigentes del Manifest corroborados en VALIDATION-002)

| Pieza | Socket | Mod | Coste | Efecto (texto oficial del perk) | Dirección |
| --- | --- | --- | --- | --- | --- |
| Casco (exótico) | head 1/3 | **Harmonic Siphon** | 1 | "Rapid [Void — elemento del Super] weapon final blows create an Orb of Power" | Monarque (Void ✓) → Orbs |
| Casco | head 2/3 | **Ashes to Assets** | 3 | "Gain bonus Super energy on grenade kills" | Vortex SÍ mata → válido aquí |
| Casco | general | **+10 Class** | 3 | +10 Class | Dodge uptime |
| Brazos (Bushido) | arms 1/3 | **Focusing Strike** | 2 | "Grants class ability energy when you cause damage with a powered melee attack" | Snare Bomb → dodge |
| Brazos | arms 2/3 | **Impact Induction** | 2 | "Causing damage with a powered melee attack reduces your grenade cooldown" | Snare Bomb DoT → granada |
| Brazos | arms 3/3 | **Firepower** | 3 | "Your grenade final blows create Orbs of Power" | Vortex SÍ mata (a diferencia de Healing Grenade) |
| Brazos | general | **+10 Grenade** | 3 | +10 Grenade (compensa −10 de Undermining) | |
| Pecho (exótico) | chest 1/3 | **Harmonic Resistance** | 1 | Reduce daño entrante del elemento del Super (Void) | el más barato para nuestro daño recibido |
| Pecho | chest 2/3 | **Sniper Damage Resistance** | 3 | "Reduces incoming damage from combatants that are at long range" | swap: Concussive Dampener 3 (AoE) |
| Pecho | chest 3/3 | **Concussive Dampener** | 3 | "Reduces incoming area-of-effect damage from combatants" | swap por contenido (Melee DR 3) |
| Pecho | general | **+10 Class** | 3 | +10 Class | |
| Piernas (Bushido) | legs 1/3 | **Void Weapon Surge** | 3 | "+daño de armas Void con Armor Charge (decay)" | **el ARCO y la MG** |
| Piernas | legs 2/3 | **Orbs of Restoration** | 2 | "Orb → energía a la habilidad con menos energía" | |
| Piernas | legs 3/3 | **Stacks on Stacks** | 4 | "Orb → +1 stack adicional de Armor Charge" | ranura PIERNAS (corregida en VALIDATION-002) |
| Piernas | general | **+5 Class** | 1 | +5 Class | |
| Class item (Bushido) | class 1/3 | **Reaper** | 3 | "Shortly after using your class ability, your next weapon final blow spawns an Orb of Power" | dodge→invis→siguiente kill del ARCO→Orb |
| Class item | class 2/3 | **Distribution** | 3 | "Reduces all ability cooldowns when using your class ability near targets" | dodge entre enemigos = regen total |
| Class item | class 3/3 | **Powerful Attraction** | 2 | "Class ability pulls in nearby Orbs of Power" | dodge recolecta Orbs → Devour/Charge |
| Class item | general | **+5 Grenade** | 1 | +5 Grenade | |

**Energía por pieza:** casco 7 · brazos 10 · pecho 10 · piernas 10 · class item 9 → **todo ≤ 10 → legal en T1–T3 (10) y T4/T5 (11)** ✓. **Mods muertos/evitados en este build:** Momentum Transfer (granada→melee — redundante: Gambler's ya devuelve melee; útil si se cambia la esquiva), Grenade Kickstart/Melee Kickstart (consumen Armor Charge que Argent Quiver/Surge necesitan), Bomber (sin dive; dodge no es habilidad de cast), Bow mods clásicos (deprecados — Manifest).

**Nota de economía de Armor Charge (los mods comparten cargas):** generan → Semi-Auto Striker (precisión del arco), Siphon (bajas rápidas Void), Firepower (bajas de granada), Reaper (post-dodge), Stacks on Stacks (+1/orb). Gastan → **Argent Quiver** (1 carga por recarga → 3 tiros potenciados; prioridad). Surge no gasta (bonus con ≥1 carga). Distribución equilibrada: siempre quedan cargas para Surge.

## 6. Estadísticas objetivo

| Stat | Objetivo | Canales | Justificación |
| --- | --- | --- | --- |
| **Class** | **90–100** | Arquetipo + mods (+10/+10/+5) + Obscurity (+10) − Starvation (−10) | **Dodge = motor de invisibilidad**; Distribution/Bomber/Focusing Strike lo devuelven; Reserva Overshield usa la habilidad de clase |
| **Grenade** | **90–100** | Arquetipo + mods (+10/+5) − Undermining (−10) | Vortex+Undermining = alimentador de weaken; Firepower/Harvest lo cierran |
| **Weapons** | **60–80** | Arquetipo + tuning + ghost | +daño de Monarque (H-006 sin resolver — no maxear hasta verificar); Argent Quiver suma por su cuenta |
| **Melee** | **50–70** | Resto + Instability/Exchange si se usan | Snare Bomb + Gambler's se reciclan; mods de brazos lo alimentan |
| **Health** | **40–60** | Resto | Devour + Iaido + overshields cubren; DR del Bushido es por bajas, no por stat |
| **Super** | **30–40** | Resto | Moebius situacional (pero potente: buff de arco) |

Tuning T5 (+5 al stat aleatorio o balanced). Estimaciones: rendimiento decreciente sin cuantificar (H-006 abierto).

## 7. Ciclo de combate (rotación detallada)

**Estado estable (grupo de enemigos):**
1. **Entrada:** acércate TERRESTRE (sprint/cubiertas); cerca del grupo → **Gambler's Dodge → invisibilidad** (Vanishing Step) → reposiciona tras el flanco.
2. **Sal disparando** (mitigación H-023: no dejes expirar la invis) → **Volatile Rounds activos ~9 s** (S45).
3. **Perfect draw de Monarque a la cabeza:** veneno esparcido por precision hits + **vólatil aplicado por flecha** → explosiones en cadena en el grupo. Cada tiro de precisión alimenta Semi-Auto Striker (Armor Charge) y cada recarga puede activar Argent Quiver (3 tiros potenciados).
4. **Granada Vortex** al núcleo del grupo → **weaken** (Undermining) → bajas de granada → Firepower (Orb) + Harvest (Orb+Breach por debilitados).
5. **Baja sobre debilitado/vólatil → Stylish → nueva invisibilidad** (ICD ~2 s [S44]). Recoge Orb/Breach al pasar (o dodge con Powerful Attraction) → **Devour** (Starvation) + Armor Charge.
6. **Reaper:** tras el dodge, tu siguiente baja de ARCO genera otro Orb → Stacks on Stacks acumula → Surge (daño del arco) + Argent Quiver.
7. **Iaido:** cada kill tras draw fresco del arco cura (2p Bushido) + Devour + veneno = supervivencia en contacto.
8. **On the Prowl:** entrar en invisibilidad marca un objetivo prioritario → mátalo → nube de humo debilitante (invis para ti/aliados) + recarga/estabilidad + energía de granada/melee/clase → el ciclo se retroalimenta.

**Mantenimiento del ciclo:**
- **Sin kills disponibles (fase de boss/adds escasos):** dodge → invis incondicional (Vanishing Step) = VR SIEMPRE disponible bajo demanda; Vortex+Undermining debilita sin matar; Snare Bomb debilita por DoT → prepara el siguiente kill.
- **Con super:** tether Moebius (weaken+suppress+volatile+orbs) → el volleys + arco con buff de daño limpian; mataba tethered→orbs.
- **Finisher (objetivo marcado/major):** finisher invisible → **+35% daño 6 s + overshield de reserva** (Gyrfalcon) + **invis de nuevo** (Obscurity) → el siguiente dodge despliega el overshield (40 HP/10 s [S45]).
- **Puntos de fallo y recuperación:** (a) invis cortada por daño → Devour + Iaido + dodge re-invis inmediato; (b) dodge vacío → Distribution (dodge cerca de enemigos) + Focusing Strike + Powerful Attraction; (c) sin granada → Snare Bomb + Impact Induction; (d) VR expirado sin kills → re-esquiva (no hay dependencia de kills para VR); (e) rodeado → Snare Bomb + Expulsion? (no equipado) → Dodge-out + smoke; (f) ICD de Stylish (~2 s) → mantén el veneno/vólatil trabajando mientras.

## 8. Cobertura de Campeones

| Champion | Cobertura | Fuente | Estado |
| --- | --- | --- | --- |
| **Overload** | **Le Monarque (intrínseco)**: "Precision hits with poison arrows stun the combatant" + regla Lightweight→Overload; **respaldo**: Suppress/Slow/Jolt aturden Overload [S01 — mapa oficial de verbos 9.7.0; H-031 promovida a `VERIFIED_FROM_OFFICIAL_DATA` en VALIDATION-003] | Manifest + S01 | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST + PATCH NOTES)` |
| **Barrier** | **Swap obligatoria a Refurbished A499** (Disruption→Shield-Piercing intrínseco [Manifest]). ~~VR de Gyrfalcon atraviesa y aturde Barrier~~ — **RETIRADO por Bungie en 9.7.0** [S01/S55/S56 — oficial]: desde esa actualización VR solo "+10% daño vs Campeones" (aplica a Monarque/MG mientras VR esté activo, pero NO sustituye el stun de Barrier) | S01/S55/S56 (oficial) + Manifest (A499) | H-030 `OUTDATED` (VALIDATION-003) / A499 `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| **Unstoppable** | Sin verbo Void nativo (Ignition/Shatter/Blind/Suspend). Mitigación: swap a pesada **High-Impact/Aggressive** (regla oficial 9.7.0) o apoyo del fireteam; Elemental Daze amplifica stuns (artefacto, comunidad) | Notas 9.7.0 + S53 | Limitación declarada |

## 9. Evaluación teórica por contenido (sin pruebas en juego)

- **Contenido normal/strikes:** excelente — el loop no se apaga; veneno+vólatil limpian grupos enteros por crítica.
- **Legend/Master:** muy bueno — tres fuentes de weaken, Devour+Iaido mantienen salud; ICD de Stylish exige gestión; sniper A499 para majors si se prefiere no gastar el buff de finisher.
- **Grandmaster:** sólido con ajustes (resistencias modulables, Suppressor para Overload backup, DR de Bushido por bajas de arco; Umbral de daño vs GM sin cuantificar — declarado). Riesgo: estar pegado para dodge-refund (Distribution) en GM es más peligroso.
- **Sectores perdidos (solo):** muy buena — invisibilidad=aggro-control, Devour autónomo, Champions con Overload nativo+Barrier (swap).
- **Dungeons/raids:** add-clear y supervivencia fuertes; DPS de jefe depende del heavy + ventana de finisher (+35%) + Moebius (buff de arco); el rol "fantasma" molesta poco en raids si el fireteam necesita revive-flight.
- **Grupos numerosos:** sobresaliente (veneno esparce por precision hits + volatile en cadena + Vortex).
- **Jefes:** modesto con el arco (primary); plan: tether→finisher buff→Surge/Argent Quiver→poison ticks→heavy swap. No es una build de DPS de jefe.

### Puntuaciones (estimaciones justificadas — NO resultados de prueba)

| Criterio | Nota | Justificación |
| --- | --- | --- |
| Protagonismo del arco | **9.5** | El arco genera las cargas (precisión→artifact), el debuff perpetuo (veneno) y la mayoría de las bajas; solo el finisher-buff no es del arco |
| Diversión y dinamismo | **9.5** | Loop entra-castiga-desaparece con decisiones de posicionamiento constantes; explosiones de veneno+vólatil visibles y frecuentes |
| Movilidad (terrestre) | **9** | Dodge = movimiento evasivo+invis; sprint/cubiertas/slide; cero dependencia del aire |
| Supervivencia | **9** | Devour (orbs/breaches), Iaido (cura por kill del arco), invisibilidad (aggro-escape), overshield de reserva (finisher→dodge), 2-3 DR mods |
| Control de grupos | **9** | Vortex (reúne+debuff), humo (weaken+DoT), tether (weaken+suppress), veneno esparcido |
| Daño vs objetivos resistentes | **7.5** | Veneno+bólatil escalan bien vs majors pero no hay burst propio; buff finisher +35% y Moebius mejoran; jefe = heavy |
| Frecuencia de habilidades | **9.5** | Dodge/grenade/melee se reciclan entre sí; Distribution+Focusing+Induction+Powerful Attraction |
| Facilidad de mantener el ciclo | **8.5** | Múltiples puntos de re-entrada (dodge incondicional), PERO bugs/ICD (H-022/H-023) y gestión de cargas añaden fricción hasta verificar |
| Versatilidad | **8** | Excelente en add-clear/supervivencia/solo; flojo en DPS de jefe puro y Unstoppable |

## 10. Adquisición (ruta ordenada)

1. **Le Monarque** — Kiosk "Monument to Lost Lights" (Requiere contenido legacy Forsaken [S47 — comunidad; verificar requisitos vigentes en juego]).
2. **Catalizador Unrelenting** — drop aleatorio al completar playlist (Strike/Gambit/Crucible [S47 — comunidad]); completado con kills del arma (número exacto UNKNOWN).
3. **Gyrfalcon's Hauberk** — engramas exóticos/focusing Rahool/rotación de Solo Lost Sectors [S45].
4. **Refurbished A499** — Renegades (pool; verificar fuente exacta en juego).
5. **Commemoration** — **Deep Stone Crypt (requiere Beyond Light)** [S60 — CORREGIDO en v3: la v1/v2 lo atribuyó erróneamente a Vow of the Disciple]: drop del encuentro final (Taniks, The Abomination) con rotación semanal; cache final del raid por **60 Spoils of Conquest**; **craftable** con 5 Deepsight (red borders) → patrón en la Enclave. Alternativa: cualquier MG Void/LFR de tu pool.
6. **Bushido brazos+piernas** — Pinnacle Ops [S38/S38b — comunidad].
7. Mods: Guardian Ranks; Artifact: Implement of Curiosity disponible junto a los demás (sistema 2.0).
8. Nada esencial es `UNAVAILABLE`. Elemento de mayor requisito: Forsaken legacy para el kiosk (si el usuario no lo posee → alternativa Monarque temporal: Under Your Skin/Anamnesis (Void Precision legendarios) — el loop funciona degradado sin veneno esparcido: perdería H-022/veneno-perpetuo pero mantiene VR/Invis/Undermining).

## 11. Variantes y adaptaciones

- **PvP:** Descent: Echo of Persistence por Harvest (invis más larga); Trapper's Ambush por Stylish? (no — Stylish ok; cambiar Vortex por Suppressor o Axion); St0mp-EE5 por Gyrfalcon? (VR pierde el eje del build — mantener Gyrfalcon; VR 3 s PvP); Monarque es top-tier en PvP por sí.
- **GM/supervivencia:** Concussive Dampener + Elemental Resistances por Sniper DR; Obscurity→Vigilance (overshield por kill con escudos depletados); Renewal no aplica (Stasis). Ghost: arquetipo Class.
- **Cooperativo:** Trapper's Ambush por Vanishing Step (humo invisibiliza aliados; PERO pierde dodge-invis incondicional y 1 slot de fragmento) — trade-off documentado; On the Prowl brinda utilidad de equipo.
- **DPS burst (dungeon boss):** Suppressor por Vortex + Domineering (suppress→weapon stat+reload) y Moebius Quiver con buff de arco.
- **Sin expansión legacy (Monarque no disponible):** Under Your Skin (Void Precision legendary) + mismo build → loop VR/invis/Devour intacto, pierde veneno perpetuo y H-022/Overload intrínseco (Overload pasa a suppress/super).

## 12. Limitaciones y debilidades

1. **H-022 sin verificar** (veneno→Stylish): MITIGADO por diseño — Undermining/Snare/tether dan weaken con texto oficial. Si H-022 se confirma, el loop se vuelve aún más auto-suficiente.
2. **H-023 (bug de Gyrfalcon)**: dejar expirar la invis no otorga VR → la rotación especifica SIEMPRE salir disparando. Si el bug se corrige, la gestión se simplifica.
3. **Cobertura de Barrier y Unstoppable = swap obligatoria** — desde 9.7.0 las Volatile Rounds ya no aturden ni atraviesan Barrier Champions [S01/S55 — oficial]; Barrier se cubre con swap a A499 (intrínseco verificado) y Unstoppable con swap de pesada High-Impact/Aggressive. Nota positiva: VR otorga +10% de daño vs Campeones mientras esté activo [oficial].
4. **DPS de jefe modesto** con el arco (primary) — heavy obligado; no es una build de boss DPS.
5. **ICD de Stylish (~2 s [S44 — comunidad])**: la invisibilidad cadencia limita procs consecutivos.
6. **Catalizador de Monarque** (número exacto de kills, fuente vigente) UNKNOWN [S47 — comunidad].
7. **Números del artefacto** (Argent Quiver 35%, bug de recarga) COMMUNITY_REPORTED [S53].
8. **Absolutamente nada probado en juego por el lab** — protocolos en el informe de auditoría §6.

## 13. Validación por componente

| Componente | Nivel |
| --- | --- |
| Le Monarque (kit, draw 600, intrínseco Overload, spread por precision) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Catalizador Unrelenting + obtención | `COMMUNITY_REPORTED` [S47] |
| Gyrfalcon (VR on-exit; finisher buff) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` (texto) + cifras `COMMUNITY_REPORTED` [S45] |
| Bug VR-expiración | `COMMUNITY_REPORTED` [S44/S45] (H-023) |
| Nightstalker: Stylish/Vanishing/On the Prowl/Snare Bomb/Gambler's/Moebius (textos y ranuras de aspecto) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Aspectos → slots de fragmento (2/2/1/?) | `THEORETICALLY_VALIDATED` (estructura oficial + S54) |
| Echoes (textos + costes de stat) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Mods (perks, ranuras, costes) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` + S42/S43 |
| Artefacto Implement of Curiosity (Semi-Auto Striker/Argent Quiver) | `COMMUNITY_REPORTED` [S53] (H-025) |
| VR→pierce Barrier (H-030) | `OUTDATED` — retirado oficialmente en 9.7.0 [S01/S55/S56] (VALIDATION-003); sin protocolo de prueba (mecánica retirada) |
| suppress→Overload stun (H-031) | `VERIFIED_FROM_OFFICIAL_DATA` [S01 — mapa de verbos] (VALIDATION-003); test de control opcional en juego |
| Bushido 2p Iaido | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` + H-002 (semántica "freshly drawn") |
| Refurbished A499 Barrier | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Cobertura Lightweight→Overload / High-Impact→Unstoppable | `VERIFIED_FROM_OFFICIAL_DATA` (notas 9.7.0) |
| Rendimiento real del ciclo | **PENDIENTE DE PRUEBA EN JUEGO** |

## 14. Hipótesis vinculadas (estado tras BUILD-003)

- **H-022** `HYPOTHESIS/COMMUNITY_REPORTED` — mitigada por diseño (§1); protocolo de prueba activo.
- **H-023** `COMMUNITY_REPORTED` — mitigación en la rotación (salir disparando). VALIDATION-003: protocolo A/B/C (10 reps por condición) documentado en audit §V-3, sin ejecutar (sin acceso al cliente).
- **H-025** `COMMUNITY_REPORTED` (multi-fuente S53) —mods de arco del artefacto vigentes; números/known-issues por verificar.
- **H-030** `OUTDATED` (VALIDATION-003): Bungie retiró el stun/pierce de Barrier por VR en 9.7.0 [S01/S55/S56] → Barrier = swap A499. **H-031** `VERIFIED_FROM_OFFICIAL_DATA` (VALIDATION-003): mapa oficial de verbos Overload ← Slow/Jolt/Suppress [S01]. **H-032**: mecánica con texto verbatim [S58] + bug oficial de recarga [S57]; número de daño sin confirmar.
- H-024/H-026/H-027/H-028/H-029 sin cambios (líneas B2/Stasis no desarrolladas).

## 15. Historial de revisiones

- **v3 (GUIDE-003, 2026-12-26):** corrección de fuente de Commemoration (Deep Stone Crypt, no Vow of the Disciple) + refinamientos de adquisición de Monarque/Gyrfalcon/Bushido para la guía interactiva `guides/B003_SOMBRA_EN_VENENO_GUIDE.html`.
- **v2 (VALIDATION-003, 2026-12-26):** corrección de la cobertura de campeones — VR no aturde ni atraviesa Barrier desde 9.7.0 (S01/S55/S56 — oficial); Barrier = swap obligatoria a A499; +10% de VR vs Campeones documentado. H-030 → OUTDATED; H-031 → VERIFIED_FROM_OFFICIAL_DATA; H-032 refinada (verbatim S58 + bug oficial S57). Protocolo A/B/C de Gyrfalcon documentado sin ejecutar (sin acceso al cliente). B002 intacta.
- **v1 (BUILD-003, 2026-12-26):** configuración inicial completa (aspectos Stylish+Vanishing; 4 Echoes core; granada Vortex; melee Snare Bomb; super Moebius Quiver; mods legales por pieza ≤10 energía; Bushido 2p Iaido; artefacto Implement of Curiosity). Estrategia de mitigación para H-022/H-023. Pendiente: pruebas en juego del usuario.

## 16. Fuentes

[MANIFEST bnet.66137 re-verificado 2026-12-26: textos verbatim de Le Monarque (stats incl. draw 600), Nightstalker (sockets: 4 aspectos, 16 Echoes, slots), Moebius/Deadfall, granadas, melees, dodge, mods (perks/costes/ranuras)] · [S42 FullBoosts mods guide nov-2026] · [S43 TWID 10-jul-2025] · [S44 r/destiny2 "Best PvE Le Monarque build?" 2026-07-21] · [S45 light.gg Gyrfalcon act. 2026-09-27] · [S47 Destiny2Hub Monarque 2026-10-01] · [S53 NUEVA — artefactos MoT multi-fuente: NeonLightsMedia (2026-12-23), Gamerant (2026-06-19), d2eg.xyz Endgame Index, thepsychdr (9.7.0.3, known-issues)] · [S54 NUEVA — Reddit r/DestinyTheGame fragment-slots por aspecto (2022-03, estructura vigente)] · [S55 NUEVA VALIDATION-003 — Bungie Dev Insights "Abilities & Armor Preview" (4-jun-2026): VR/Radiant ya no aturden Barrier, +10% daño vs Campeones, arquetipos gobiernan los stuns de arma] · [S56 — foros Bungie (24-jun-2026) + Reddit: retirada intencional, sin reversiones] · [S57 — Bungie Help Known Issues (7-jul-2026): bug de recarga de Argent Quiver; reset de perks de artefacto en 9.7.0.2] · [S58 — light.gg Argent Quiver: texto verbatim (1 Armor Charge → 3 tiros o hasta guardar; stackable)] · [S59 — LFCarry (8-dic-2026): loop Gyrfalcon descrito sin distinguir expiración/ruptura → H-023 sigue abierta]. Detalle: `sources/SOURCES.md`.
