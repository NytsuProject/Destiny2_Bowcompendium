# VALIDATION-001 — Informe de validación profunda de B002 "Flama Causal"

**Fecha:** 2026-12-26 · **Alcance:** `builds/B002_TICUU_SOLAR_WARLOCK.md` (v1) · **Método:** Manifest `bnet.66137` (re-descargado y verificado) + investigación web multi-fuente + re-auditoría del ciclo, mods, stats y cobertura.
**Postura adoptada:** intentar refutar la build propia. Sin pruebas en juego; todo lo no verificable queda etiquetado.

---

## 1. Veredicto sobre la calidad real de B002

**La build MERECE seguir como configuración principal versátil, PERO v1 contenía una dependencia de diseño incorrecta.**

- **Lo que sobrevive a la auditoría:** la identidad (arco como arma protagonista de un ciclo activo con marcado/detonación, movilidad aérea, curación continua, regeneración de habilidades) y ~80% del equipamiento.
- **Lo que NO sobrevive:** la afirmación central de v1 de que las detonaciones de Ticuu's aplican scorch (H-015). La investigación **no encontró ninguna evidencia vigente** de que Sacred Flame aplique scorch, y encontró evidencia indirecta en contra (§2). El ciclo v2 se re-basa para NO depender de H-015.
- **Corrección estructural (importante):** en v1 el bucle `arco → scorch → Dawn Chorus → melee → radiant → arco` se apoyaba en H-015. La versión v2 separa claramente **dos economías**: (a) economía del ARCO = kills → Empyrean/Tempering (extensión de buffs, salud, AE, sprites) + daño/control via marcas/detonaciones; (b) economía SOLAR de habilidades = scorch oficial desde melee/granada/mortero → Searing (melee+sprite) y Dawn Chorus (energía de melee). Ambas economías se refuerzan mutuamente, pero no se confunden.

## 2. H-015 (scorch de las detonaciones de Sacred Flame) — resultado

**Estado: HYPOTHESIS (probabilidad baja / probablemente FALSA). Sin confirmación; evidencia en contra encontrada.**

- **A favor (débil):** builds históricas de la era Solar 3.0 con Ticuu's + Embers; un build de builders.gg de la era MoT (ago-2026) empareja Ticuu's con Ember of Ashes/Searing/Char [S40]. Pero esos builds combinan Ticuu's con fuentes EXTERNAS de scorch (Khepri's Horn, Consecration, Caliban's Hand) — el arco aporta marcas y bajas, no scorch.
- **En contra:**
  1. Ninguna fuente vigente (Bungie, Manifest, light.gg, Destinypedia 2026-10-28, D2Foundry) describe las detonaciones como aplicadoras de scorch. Los textos oficiales hablan de "explode upon death / explosion" — sin la palabra scorch.
  2. El único texto que afirma "Sacred flame applies 3 scorch stacks" es un **post de PROPOSICIÓN de rework** en r/destiny2 (2022) que pide a Bungie que integre Ticuu's con Solar 3.0 [S41] — no es mecánica vigente. Detectado y descartado como evidencia.
  3. La razón de existir de esa propuesta era precisamente que Ticuu's NO aplicaba scorch.
  4. Destinypedia (actualizada 2026-10-28) describe el loop como marcas→explosiones→bajas, sin scorch.
- **Diseño de prueba en juego (protocolo, §10.1):** marcar un enemigo con hip-fire → detonar con ADS → observar si el health bar muestra el debuff de scorch (llama en el ícono de estado) y si Ember of Searing otorga energía de melee por la kill de la detonación.

**Qué cambia si H-015 es falsa (escenario probable):** el arco deja de ser fuente de scorch; el bucle de scorch lo sostienen Hellion (mortero del dive/rift), granadas (Solar/Firebolt/Fusion — scorch oficial en textos) y melee (Celestial Fire/Incinerator Snap — scorch oficial). El arco sigue siendo el motor de **daño, control, cobertura Overload, kills→extensión de buffs (Empyrean) y salud/AE/sprites (Tempering si se elige)**. La build pierde algo de coherencia temática ("todo sale del arco") pero NO su funcionalidad. Dawn Chorus sigue aportando (boost de daño de scorch + ignition de Daybreak + energía de melee por daño de scorch de habilidades).

## 3. Sinergias CONFIRMADAS (VERIFIED_FROM_OFFICIAL_DATA salvo indicación)

| Sinergia | Evidencia |
| --- | --- |
| Ticuu's hip-fire marca hasta 3 objetivos; detonación con ADS; cadena entre marcados; explosión al morir de marcado | Textos oficiales del Manifest (plug correcto 3239299468: "Hipfiring this weapon fires multiple tracking projectiles…") |
| Catalizador Causality Quiver: perfect-draw de detonación ↑daño de flechas; golpear no-marcado refresca marcas | SandboxPerkDefinition (texto oficial) |
| Overload stun por arquetipo Lightweight | Notas oficiales 9.7.0 (leídas) |
| Unstoppable vía Ignition (verbos) | Notas oficiales 9.7.0 |
| Dawn Chorus "Rites of Ember": scorch ↑daño, Daybreak enciende al impacto, daño de scorch/ignition → energía de melee | Manifest (intrínseco) |
| Hellion: habilidad de clase → mortero con scorch; escala con stat Grenade | Manifest |
| Heat Rises: disparar/melee/granada en glide; consumir granada → curación; **consumir Healing Grenade con Heat Rises aplica restoration a aliados** (Touch of Flame) | Manifest (Heat Rises + Touch of Flame) |
| Phoenix Dive: descenso + restaura salud; con Daybreak: explosión + Super | Manifest |
| Ember of Empyrean: bajas de arma Solar (el arco) extienden restoration/radiant | Manifest |
| Ember of Searing: bajas de scorched → melee + Firesprite | Manifest |
| Ember of Mercy: Firesprite → restoration | Manifest |
| Ember of Torches: powered melee → radiant (a ti y aliados) | Manifest |
| Melee Solar Warlock = **Celestial Fire / Incinerator Snap — AMBOS aplican scorch oficialmente** | Manifest (textos de las habilidades) |
| Granadas Solar/Firebolt/Fusion aplican scorch oficialmente ("scorches/scorching/slightly scorches") | Manifest |
| Ember of Tempering: bajas de arma Solar → salud apilable ×3 + AE + Firesprite | Manifest |
| Ember of Char: ignitions propagan scorch (+10 Grenade) | Manifest |
| Set Bushido 4p + casco exótico: legal (4 piezas sin casco: brazos/pecho/piernas/class item — Bushido Bond/Cloak/Mark existen por clase) | Manifest (setItems) + regla Armor 3.0 |
| Mods existentes con costes exactos (Harmonic Siphon 1, Solar Siphon 1/3, Firepower 1/3, Impact Induction 1/2, Momentum Transfer 1/2, Solar Weapon Surge 1/3, Recuperation 1, Orbs of Restoration 1/2, Stacks on Stacks 1/4, Solar Resistance 1/2, Sniper DR 1/3, Melee DR 1/3) | Manifest (plug.energyCost + itemTypeDisplayName) |
| Secundaria **Refurbished A499** (sniper cinético Renegades): intrínseco "Disruption [Shield-Piercing] — Strong against Barrier Champions" | Manifest |
| Sidearm **Mykel's Reverence** (cinético): arquetipo "Adaptive Burst" (candidato Barrier alternativa) | Manifest (intrínseco; cobertura Barrier pendiente de confirmación oficial del arquetipo sidearm) |

## 4. Sinergias REFUTADAS o insuficientemente demostradas

| Afirmación de v1 | Resultado de la auditoría |
| --- | --- |
| "Las detonaciones aplican scorch → el arco alimenta Searing/Dawn Chorus directamente" | **INSUFICIENTE (probablemente falso)** — ver §2. v2 re-basa el ciclo. |
| "Sacred Flame (texto del Manifest) = Heavy/Light attacks" | **RESUELTO: era un plug homónimo de otra arma.** El plug de Ticuu's es el de hip-fire (hash 3239299468). Discrepancia de AUDIT-001 cerrada. |
| "Dawn Chorus alimenta melee DESDE EL ARCO" | **Solo si H-015 es verdadera.** Sin H-015, Dawn Chorus se alimenta del scorch de habilidades. |
| "Impact Induction/Firepower/etc. funcionan como se describe" | **COMMUNITY_REPORTED** — el Manifest confirma existencia/slot/coste pero las descripciones de efecto están vacías en el dump; efectos de S38 [comunidad]. |
| "Draw de Ticuu's = 567 ms (Manifest) vs 612 ms (Destinypedia)" | **RESUELTO: 567 ms vigente** (Manifest `bnet.66137` + light.gg act. 2026-07-14); 612 = dato histórico de la wiki. |

## 5. Estado final de hipótesis

| ID | Estado | Nota |
| --- | --- | --- |
| **H-015** | **HYPOTHESIS (evidencia en contra; probablemente falsa)** | Sin ninguna fuente vigente que la sostenga; la única afirmación de scorch es una propuesta de rework de 2022. El protocolo de prueba queda definido (§10.1). B002 v2 NO depende de ella. |
| **H-016** | **THEORETICALLY_VALIDATED (texto oficial)** — mantiene incertidumbre operativa | Hellion dice "activate your class ability"; Phoenix Dive ES la habilidad de clase del Warlock. Prueba en juego pendiente (§10.2). |
| **H-017** | **UNKNOWN/HYPOTHESIS** | Sin nuevas evidencias sobre la disponibilidad de la quest del catalizador. Verificar en Banshee-44 en juego. |
| **H-008** | THEORETICALLY_VALIDATED (estructura, revisada) | El motor mark/detonate es oficial; la parte "ignition Solar" queda limitada a fuentes oficiales de scorch (habilidades). |
| **H-018 (nueva)** | HYPOTHESIS | Efecto base de recoger un Firesprite SIN Ember of Mercy (¿energía de Super? ¿nada?) — afecta al swap Mercy↔Tempering. |
| **H-019 (nueva)** | HYPOTHESIS | Cobertura Barrier del arquetipo sidearm "Adaptive Burst" (Mykel's Reverence) — la tabla oficial 9.7.0 lista "Adaptive Burst → Barrier" para LFR; extender a sidearms sin confirmar. |

## 6. Auditoría de fragmentos (A/B) — decisión

Núcleo v2 (sin cambios de composición, CON corrección de justificación): **Empyrean + Searing + Mercy + Torches**.
- Searing NO necesita H-015: se alimenta de bajas scorched por melee/granada/mortero (oficial).
- Empyrean y el arco: bajas del arco extienden restoration/radiant (oficial) — esta sí es una sinergia directa arco↔build verificada.
- Torches: melee→radiant (oficial); el melee se alimenta de Dawn Chorus (scorch de habilidades) y de Searing.

**Alternativas evaluadas (texto oficial, una a una):**
| Fragmento | Vs qué | Veredicto |
| --- | --- | --- |
| **Tempering** (bajas arma Solar → salud ×3 + AE + Firesprite) | vs Mercy | **Variante PvP/aérea recomendada**: AE para el juego aéreo y salud por bajas del arco; pierde sprite→restoration (H-018 afecta). En PvE de supervivencia, Mercy gana. |
| **Char** (ignition→scorch, +10 Grenade) | vs Searing | Variante "dive/Hellion/Daybreak-heavy": potencia las cadenas de Dawn Chorus; Searing es más fiable en el core. |
| **Singeing** (scorch → habilidad de clase) | vs Torches | Variante de movilidad (dive más frecuente); sacrifica radiant. |
| **Benevolence** (aplicar restoration/cure/radiant a aliados → regen) | vs Searing | Variante cooperativa: Torches radiantea aliados → procs constantes en fireteam. |
| Blistering / Wonder | — | Descartados del core: dependen de ignitions y sin H-015 el arco no genera ignitions; Wonder con dive/Daybreak es situacional. |
| Resolve / Beams / Solace | — | Resolve inútil con Healing Grenade (no mata); Beams (Super tracking) y Solace (duración) inferiores a los core. |

## 7. Auditoría de granada y melee (A/B)

- **Granada:** Healing Grenade se MANTIENE como core (cura + orbe de restoration + **Touch of Flame oficial: consumirla con Heat Rises aplica restoration a aliados** — sinergia exacta con el estilo aéreo). Variantes documentadas: Solar Grenade (Touch of Flame: lava) para builds de Searing/Bayuda; Fusion (Touch of Flame: doble explosión) para daño direccional; Firebolt (scorch leve multi) para seeding de Searing.
- **Melee:** nombres oficiales resueltos: **Celestial Fire** (3 explosiones espirales que scorchan — ranged, multi-target) vs **Incinerator Snap** (abanico que scorch — melee-close). **v2 recomienda Celestial Fire** (scorch a distancia alimenta Searing/Dawn Chorus sin exponerse; encaja con el juego aéreo). Snap = variante agresiva close-range.

## 8. Exóticos de casco A/B (alternativas a Dawn Chorus)

| Exótico | Intrínseco (fuente) | Veredicto |
| --- | --- | --- |
| **Dawn Chorus** (core) | Rites of Ember (Manifest) | Mantiene el core: única pieza que convierte el daño de scorch (de habilidades) en energía de melee → radiant → daño de arco. |
| **Speaker's Sight** | "The Lost Voice: Healing grenades spawn a Restorative Turret. Healing allies occasionally spawns an Orb of Power." (Manifest) | **Variante de supervivencia/soporte recomendada**: torreta auto-heal sin condiciones + orbes; pierde el motor de melee de Dawn Chorus (radiant/cae a melee stat). Elección honesta para GM-solo si el usuario prefiere comodidad máxima sobre economía de daño. |
| Sunbracers | Helium Spirals (Manifest) | Loop distinto (melee kill → granadas infinitas): requiere bajas de melee; con Ticuu's el melee es económico pero no el protagonista. Descartada como core. |
| Wings of Sacred Dawn | texto no resuelto del Manifest; COMMUNITY_REPORTED [S36]: AE/DR en ADS aéreo | Variante PvP-aérea temática; sin texto oficial verificado. |
| Ophidian Aspect | COMMUNITY_REPORTED (manejo/recarga/melee speed) | Alternativa genérica de confort de manejo; sin motor de build. |

## 9. Mods — configuración completa y legal (v2)

Costes verificados en el Manifest (plug.energyCost); efectos etiquetados COMMUNITY_REPORTED [S38/S40] donde el dump no trae texto. Los mods clásicos de arco siguen deprecados (Manifest).

| Pieza | Mod | Coste | Efecto (fuente) |
| --- | --- | --- | --- |
| Casco | **Harmonic Siphon** | 1 | Bajas rápidas con arma del elemento del Super (Solar ✓ = Ticuu's) → Orbs [S38] |
| Casco (2º socket) | mod de stat/general según pieza | — | Mejora según drop (`UNKNOWN` exacto por pieza) |
| Brazos | **Firepower** (minor) | 1 | Bajas de granada → Orb [S38] |
| Brazos | **Impact Induction** (major) | 2 | Daño de granada → energía de melee [S38] — alimenta Dawn Chorus/Torches |
| Pecho | **Solar Resistance** (minor) | 1 | −daño Solar [S38] |
| Pecho | **Sniper Damage Resistance** (minor) | 1 | −daño de snipers [S38] (GM); alternativas: Melee DR (1/3) |
| Piernas | **Solar Weapon Surge** (minor) | 1 | Orb → Armor Charge → +daño de armas Solar (el arco) [S40] |
| Piernas | **Orbs of Restoration** (minor) | 1 | Orb → energía de habilidades [COMMUNITY_REPORTED] |
| Class item | **Stacks on Stacks** | 1 | Orb → +1 Armor Charge [S40] — legalidad de slot pendiente de confirmación en juego |

Energía máxima usada por pieza ≤ 4 → legal en cualquier pieza T4+ (11). Efecto global: cada ciclo de bajas del arco produce Orbs (Siphon) → +daño de arco (Surge) + +1 charge (Stacks) + energía de habilidades (Restoration). **Loop de Orbs 100% bow-driven.**

## 10. Protocolos de prueba en juego (para el usuario)

1. **H-015 (scorch de detonaciones):** Torre/EDZ → marcar un Vandal con hip-fire → detonar con ADS full draw → ¿aparece el icono de scorch (debuff) en el objetivo? → si lo matas, ¿Ember of Searing da energía de melee? (comparar con melee sin scorch). Repetir 10×.
2. **H-016 (dive→Hellion):** activar Phoenix Dive en aire con enemigos a media distancia → ¿aparece el mortero de Hellion? (comparar con rift si existe opción).
3. **H-017 (catalizador):** Banshee-44 → ¿existe "Points Piercing Forever"? Si no: comprobar catálogo de misiones exóticas/rotación.
4. **Bushido Iaido:** con el set 4p equipado y el arco, matar tras full draw → ¿cura? Matar tras kill previa sin re-draw completo → ¿no cura? (define "freshly drawn").
5. **Cobertura Barrier de Mykel's Reverence:** golpear un Barrier Champion con el sidearm → ¿atura?
6. **Stats Weapons:** con pieza T5, tuning a Weapons 100 vs 0 → comparar número de daño del arco vs un menor/major (responde H-006 parcialmente).

## 11. Cobertura de Champions (v2 definitiva)

| Champion | Cobertura | Fuente |
| --- | --- | --- |
| Overload | Ticuu's (Lightweight → stun al golpear) | Oficial |
| Unstoppable | Ignition del kit (Daybreak/Dawn Chorus; mortero si se llega a ignition con Ashes/Char... mortalmente: ignitions oficiales están en Super/Daybreak y detonaciones de explosivos) + **granada fusion/solar no aturden por sí**; recomendación: melee/grenade con verbos no aplica — usar detonaciones de Daybreak o swap. En la práctica: cobertura débil sin Super | Oficial (verbo) + limitación declarada |
| Barrier | **Refurbished A499** (sniper cinético, Disruption → Barrier, intrínseco oficial) | Oficial (Manifest) |

Nota honesta: v1 sobreafirmaba la cobertura Unstoppable ("con UNA arma"); sin H-015 las detonaciones no son ignitions → el stun Unstoppable depende de Daybreak/ignitions externas. La cobertura práctica de Champions de B002 = Overload (arco) + Barrier (swap a A499) + Unstoppable (Super o detonaciones de explosivo pesado). Esto queda documentado como limitación.

## 12. Estadísticas (v2)

| Stat | Objetivo | Justificación |
| --- | --- | --- |
| Grenade | **100** | Escala oficialmente Hellion (texto oficial) + Touch of Flame + granadas scorch |
| Class | **90–100** | Dive (curación+mortero) es el botón central de movilidad/seguridad |
| Melee | **80–100** | Celestial Fire (scorch) + Torches (radiant); Dawn Chorus/Searing lo devuelven |
| Weapons | **60–80** | +daño del arco vs minor/major (H-006 sin resolver: tramos por confirmar) — no maxear hasta verificar |
| Health | **40–50** | Cubierto por restoration/granada/dive/Tempering (si variante) |
| Super | **30–40** | Daybreak situacional |

Justificación de no maxear Weapons: H-006 (reparto 0–100/101–200) sin confirmar; 60–80 captura la mayoría del beneficio asumido del primer tramo sin hipotecar el tuning.

## 13. Cambios aplicados a B002 (v2)

1. Ciclo re-basado sin H-015 (dos economías separadas: arco→Empyrean/Tempering; habilidades→Searing/DawnChorus).
2. Melee definido: Celestial Fire (oficial, scorch).
3. Secundaria definida: Refurbished A499 (Barrier oficial).
4. Mods: tabla completa con nombres/costes/slots (Manifest) — sustituye las recomendaciones genéricas de v1.
5. Fragmentos: core mantenido con justificación corregida + 4 swaps documentados (Tempering PvP/aéreo, Char dive-heavy, Singeing movilidad, Benevolence coop).
6. Exótico A/B: Speaker's Sight documentado como variante de supervivencia (texto oficial).
7. Sourcing: Sacred Flame homónimo resuelto; draw 567 vs 612 resuelto; Draw discrepancies documentadas.
8. Cobertura de Champions corregida (limitación Unstoppable declarada).
9. Protocolos de prueba en juego añadidos.
10. Puntuaciones re-ajustadas (ver B002 v2).

## 14. Conclusión

B002 **v2** es una build versátil real: arco protagonista con loop de Orbs bow-driven, curación por tres vías independientes, regeneración de habilidades por cuatro vías, cobertura Overload+Barrier, y variantes documentadas por contenido. Sus puntos débiles (Unstoppable débil sin Super, DPS de jefe dependiente del heavy, DPS absoluto sin cuantificar) están declarados. Requiere la batería de pruebas §10 para subir su validación; H-015 queda abierta pero la build ya no depende de ella.
