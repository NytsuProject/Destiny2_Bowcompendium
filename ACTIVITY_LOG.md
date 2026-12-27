# Registro de actividad — Destiny 2 Bow Lab

## Sesión 1 — 2026-12-26 · Acta de fundación y línea base del sandbox

**Trabajo realizado:**
1. Levantamiento completo del estado del sandbox con investigación web multi-fuente + verificación directa de las notas oficiales de Bungie 9.7.0 (página bungie.net leída directamente).
2. Descubrimiento clave de misión: Destiny 2 entró en modo legado — 9.7.0 (9-jun-2026) fue la última actualización mayor; el sandbox de balance está congelado. Las builds del lab son estables por diseño.
3. Fundada la estructura del repositorio: protocolo, sandbox central, historial, catálogos de arcos (exóticos/legendarios), mecánicas, hipótesis, plantilla de builds, fuentes y registro de actividad.
4. Documentados 9 arcos exóticos (incl. el nuevo **Heirloom** de Renegades, tipo Crossbow/"Bolt Thrower") y el mapa de arcos legendarios con estados de verificación explícitos.
5. Creada la primera build del laboratorio: **B001 Trinity Ghoul Arc Hunter add-clear** (THEORETICALLY_VALIDATED parcial, limitaciones declaradas).
6. Registrado el hallazgo mecánico central: **Adagio sube a +30% en arcos** y el buff de arcos 9.7.0 (+20% base/+40% élite); modelo de acumulación registrado como H-001 con ambos modelos (aditivo/multiplicativo).

**Hipótesis abiertas:** H-001 a H-012 (`research/HYPOTHESES.md`).

**Deudas de verificación prioritarias:** ver `sandbox/CURRENT_SANDBOX.md` §7 (catalizadores de arcos exóticos, chunks restantes de notas 9.7.0, detalles de arcos legendarios nuevos, Manifest/API para stats).

**Próximos pasos planificados:**
- Extraer stats y pools de perks de todos los arcos vía Manifest/API (levanta los catálogos a VERIFIED_FROM_OFFICIAL_DATA).
- Pasada de verificación de catalizadores de los 9 arcos exóticos.
- Pasada de subclases 2026 (aspectos/fragmentos vigentes por subclase) para habilitar builds completas.
- Builds en cola (ver `builds/BUILD_INDEX.md`): solo-endgame con Wish-Ender, GM con cobertura total de Champions, poison Void con Le Monarque/A Good Shout, Solar ignitions con Ticuu's, Strand suspend con Wish-Keeper, Stasis con Verglas, heavy bows vs jefes, PvP.

**Publicación:** commit en la rama de sesión + PR hacia `main` (limitación de plataforma de la sesión actual: el push directo a main no está permitido por el entorno; el PR queda como puente de un clic).

## Sesión 2 — 2026-12-26 · AUDIT-001 (auditoría técnica independiente)

**Alcance:** auditoría completa de la información existente (sin builds nuevas).

**Trabajo realizado:**
1. Verificación DIRECTA de notas oficiales 9.7.0 (chunks 0/6/7/8 de bungie.net): perks (Adagio 30% arcos, Focused Fury 25%, Full Court/LI 35%, Reservoir Burst, Collective Action, Cascade Point 2-crits para arcos, Gun and Run draw speed), exóticos (Heirloom buffs + catalizador Incandescent, Trinity fix, HoN scorch seekers).
2. **Acceso real al Destiny 2 Manifest** (endpoint oficial, versión 245114.26.10.13.2000-1-bnet.66137) + dump verbatim del mismo hash vía mirror GitHub verificado → extracción de 49 arcos con stats/pools/textos oficiales (`weapons/manifest/bows_extract.json`).
3. Hallazgos mayores: Le Monarque = **Overload** (texto oficial); Wish-Ender = **Barrier** (texto oficial); Leviathan's Sigh = volatile (no Weaken); Trinity draw 700 ms; Heirloom Manejo 35 (no 90) y "Bullwhacker" (no Big Game Hunter); Heirloom = Combat Bow (no Crossbow) → H-011 refutada; Lucky Raspberry rework (**jolt-driven**); Oathkeeper rework (daño por hold + AE); Bushido Iaido/Unfaltering Focus textos oficiales; Wish-Keeper sin catalizador (Refits); breakerType null (Anti-Champion 2.0).
4. Re-etiquetado de evidencia: CONFIRMED_EMPIRICALLY por fuentes comerciales → COMMUNITY_REPORTED; taxonomía de fiabilidad en SOURCES v2.
5. B001 re-auditada (v2) — veredicto: mantener como candidata; cálculo del stat Weapons corregido por categorías.
6. AGENTS.md creado como punto de entrada (remite a PROTOCOL.md; nota honesta sobre carga automática).

**Entregable:** `audit/AUDIT-001_REPORT.md` (10 secciones).

**Publicación:** ver abajo (estado de publicación exacto).

### Estado de publicación (AUDIT-001)

- **Commit de auditoría:** `de09f46` — push verificado a `origin/arena/8d4edfe5-destiny2-bowcompendium` (`35ac426..de09f46`, confirmado en la salida de git y en origin).
- **`main` NO ha sido actualizado directamente en esta sesión.** El entorno Arena vincula esta sesión a la rama de trabajo y su normativa de plataforma prohíbe a este agente hacer push a ramas distintas de la de sesión (incluida `main`), así como cambiar de rama.
- **Bloqueo documentado (según instrucción AUDIT-001 §9):** para publicar directamente en `main` el entorno necesita la capacidad de `git push origin main` desde la rama de sesión (o una sesión vinculada a `main`). El agente NO abrirá PRs nuevos como sustituto ni los fusionará sin autorización explícita.
- **Puente existente:** el PR #1 (`arena/8d4edfe5-destiny2-bowcompendium` → `main`, creado en la Sesión 1) queda **actualizado automáticamente** con el commit `de09f46`; fusionarlo equivale a publicar toda la auditoría en `main` con un clic del propietario del repositorio.

### Corrección de publicación (2026-12-26, tras AUDIT-001)

- **Hallazgo:** el PR #1 fue fusionado a `main` (mergeCommit `78d9d75`, mergedAt 2026-12-26T21:32:26Z) ANTES de que se empujaran los commits de la auditoría; solo contiene `35ac426` (fundación). `de09f46` (AUDIT-001) y `7e03d8f` (registro) quedaron en la rama de sesión fuera de `main`. PR #1 cerrado (MERGED).
- **Acción:** a petición expresa del usuario de fusionar, se crea un PR nuevo desde la rama de sesión hacia `main` con los commits de auditoría pendientes y se fusiona. Entrada registrada ANTES del merge para que quede incluida en la publicación.

## Sesión 3 — 2026-12-26 · BUILD-001 (build versátil principal de arco)

**Trabajo realizado:**
1. Re-descargado y re-verificado el Manifest (`bnet.66137` — misma versión que AUDIT-001).
2. Extracción oficial de textos de subclase (aspectos/fragmentos Solar/Strand/Void + Phoenix Dive/Daybreak/Grapple/Healing Grenade), intrínsecos de exóticos de armadura candidatos (Dawn Chorus "Rites of Ember", Sunbracers, Caliban's Hand, Gyrfalcon's, Shinobu's Vow [rework Bolt Charge — dato nuevo], Star-Eater, Oathkeeper) y mods de armadura (deprecación oficial de Bow Targeting/Dexterity/Reserves).
3. Verificación web: kit vigente de Ticuu's (light.gg 2026-07-14: hip-fire 3 marcas/10s, detonación, 295 PvE, PVE 4.6), catalizador Causality Quiver, coste de kiosk [S32], Wish-Keeper aún obtenible (Starcrossed/Pinnacle Ops, Lightfall) [S34/S34b/S35], slots de fragmentos Solar (4 — foro Bungie.net [S37]), sistema de mods Armor 3.0 [S38].
4. **Discrepancia detectada y documentada:** cadena "Sacred Flame" del dump del Manifest ("Heavy attacks mark...") vs tooltip vigente (hip-fire, dos fuentes independientes) — deuda de re-extracción.
5. Comparadas 5 candidatas (Solar Warlock Ticuu's / Strand Titan Wish-Keeper / Void Hunter Le Monarque / Arc Hunter Trinity / híbrida Void+BBL) con textos oficiales → **ganadora: B002 "Flama Causal"** (Warlock Solar + Ticuu's + Dawn Chorus). Corregido en el proceso: sol invictus era Titan (evitado error de clase), Bushido 4p legal con casco exótico (4 piezas sin casco).
6. Documentación: `builds/B002_TICUU_SOLAR_WARLOCK.md` (12 secciones + puntuaciones estimadas), `research/SYNERGIES_TICUU_IGNITION.md`, HYPOTHESES (H-008 actualizado + H-015/16/17 nuevas), SOURCES (S31–S38b), BUILD_INDEX, EXOTIC_BOWS (Ticuu's con discrepancia documentada).

**Hipótesis nuevas:** H-015 (scorch de Sacred Flame — central para B002), H-016 (Phoenix Dive→Hellion, validada por texto), H-017 (quest del catalizador vigente).

**Limitaciones:** nada probado en juego; números de daño = bases de datos comunitarias; Barrera sin cobertura propia en B002; DPS de jefe depende del heavy.

**Publicación (verificada):** commit `13a76ae` push a la rama de sesión → PR #3 → **fusionado a main** (mergeCommit `0be4e18`, 2026-12-26T22:24:45Z; `git merge-base --is-ancestor` confirma `13a76ae` en `origin/main`). Nota de flujo: el entorno de esta sesión sigue sin permitir `git push origin main` directo (rama de sesión vinculada por la plataforma); el PR fusionado es el puente documentado en PROTOCOL.md §7, aplicado esta vez con fusión inmediata al estar autorizado el objetivo de publicación en main.

## Sesión 4 — 2026-12-26 · VALIDATION-001 (validación profunda de B002)

**Trabajo realizado:**
1. Manifest re-descargado y verificado (`bnet.66137`).
2. **H-015 investigada a fondo → evidencia EN CONTRA:** ninguna fuente vigente describe scorch en las detonaciones de Ticuu's; la única afirmación es una PROPOSICIÓN de rework de 2022 (r/destiny2, descartada como evidencia); builds actuales (builders.gg, era MoT) emparejan Ticuu's con scorch EXTERNO (Khepri's Horn/Consecration/Caliban's Hand). B002 re-basada para NO depender de H-015.
3. **Discrepancia Sacred Flame resuelta:** dos plugs homónimos en el Manifest; el de Ticuu's es el de hip-fire (hash 3239299468). Draw 567 vs 612 resuelto (567 vigente).
4. Extracciones nuevas: Celestial Fire/Incinerator Snap (melees con scorch OFICIAL), granadas Solar/Fusion/Firebolt (scorch OFICIAL), Touch of Flame completo (Healing+Heat Rises = restoration a aliados, oficial), Ember of Tempering/Char/Benevolence/etc. (menú completo de Embers), Speaker's Sight (torreta de curación oficial), Refurbished A499 (sniper cinético con Disruption→Barrier OFICIAL), Mykel's Reverence (sidearm Adaptive Burst), mods Armor 3.0 con costes exactos del Manifest (Siphon 1, Firepower 1/3, Impact Induction 1/2, Solar Weapon Surge 1/3, Orbs of Restoration, Stacks on Stacks, resistencias).
5. **B002 → v2:** ciclo re-basado (dos economías separadas), melee definido (Celestial Fire), secundaria definida (Refurbished A499), mods completos con costes, A/B de fragmentos (Tempering/Char/Singeing/Benevolence) y de exóticos (Speaker's Sight), cobertura de Champions corregida (limitación Unstoppable declarada), protocolos de prueba en juego (6), puntuaciones re-ajustadas.
6. Hipótesis: H-015 (probablemente falsa, con trazabilidad), H-016/H-017 actualizadas, H-018/H-019 nuevas. Informe en `audit/VALIDATION-001_B002_REPORT.md`.

**Veredicto:** B002 se mantiene como principal (v2); el concepto funciona sin depender de la hipótesis no verificada; nada probado en juego.

**Publicación:** commit + push a rama de sesión + PR con fusión inmediata (procedimiento autorizado); verificación en origin/main abajo.

## Sesión 5 — 2026-12-26 · VALIDATION-002 (corrección de mecánicas y optimización final de B002)

**Disparador:** revisión independiente de VALIDATION-001 con 3 problemas mecánicos + 1 inconsistencia de sinergias. Misión: corregir antes de las pruebas del usuario; sin B003.

**Trabajo realizado:**
1. Manifest re-verificado vía endpoint oficial (`bnet.66137`) + mirror re-descargado.
2. Extracciones nuevas (verbatim): Hellion ("class ability → mortar… scaled by the enhanced benefit of the Grenade stat"), Heat Rises (consume → ráfaga de curación; **bajas aéreas → energía de melee** — motor omitido en v2), Touch of Flame (completo; confirmado como 3er aspecto), Healing Grenade (base, sin daño), Celestial Fire/Incinerator Snap, Embers con investmentStats (**Torches −10 Grenade, Empyrean −10 Health, Searing +10 Class, Mercy +10 Health**), perks de TODOS los mods candidatos con plugCategoryIdentifier + energyCost, whitelists de sockets (1 general + 3 específicos por pieza), estructura Bushido T5.
3. **Corrección 1 (aspectos):** Hellion + Heat Rises como única config; Touch of Flame eliminado del core y documentado como variante B (soporte/supervivencia; única config donde Fusion "doble explosión" existe). Comparación A/B por ejes de la filosofía → A principal.
4. **Corrección 2 (mods de brazos):** direcciones oficiales verificadas (Induction: melee→granada; Momentum Transfer: granada→melee; Firepower: bajas de granada→orbs). Con Healing Grenade (sin daño): Firepower/Momentum Transfer/Bolstering Detonation/Ashes to Assets = mods muertos. Nuevos brazos: **Impact Induction + Focusing Strike + Heavy Handed** (todo canalizado por Celestial Fire).
5. **Corrección 3 (Stacks on Stacks):** ranura oficial = **PIERNAS** (`enhancements.v2_legs`); coste vigente 4 (plug de coste 1 = legado). Distribución completa de las 5 piezas con costes vigentes y energía: casco 4, brazos 10, pecho 8, piernas 10, class item 8 → legal en T1–T3 (10) y T4/T5 (11).
6. **Corrección 4 (economía de Orbs):** arco-primaria (Harmonic Siphon) + melee-secundaria (Heavy Handed); Firepower fuera; orbe de curación de la granada ≠ Orb of Power; variantes Wonder/Speaker's Sight/Power Preservation documentadas.
7. Descubrimientos de datos: doble registro de plugs (legados coste-1 vs vigentes corroborados con S42/S43 — TWID oficial 10-jul-2025); class item rellenado con **Bomber + Outreach + Distribution** (dive triple valor).
8. Documentación: `audit/VALIDATION-002_B002_REPORT.md`; B002 **v3** (tabla de cambios v2→v3 incluida); SYNERGIES v3; HYPOTHESES (+H-020, +H-021, nota en H-018); BUILD_INDEX; SOURCES (S42/S43/MANIFEST-3).

**Hipótesis nuevas:** H-020 (procs por hit de Celestial Fire), H-021 (ignitions del mortero sin Daybreak).

**Limitaciones:** nada probado en juego; magnitudes de mods UNKNOWN (textos sin números); energía del casco exótico tras 9.7.0.1 UNKNOWN exacto; stats dependientes de arquetipos/tuning aleatorios.

**Publicación:** commit + push a rama de sesión + PR con fusión inmediata (procedimiento autorizado); verificación en origin/main abajo.

## Sesión 6 — 2026-12-26 · EXPLORATION-001 (builds de arco con combate terrestre)

**Motivación:** el usuario no está convencido del estilo aéreo de B002 (que se conserva). Explorar estilos terrestres, dinámicos y ágiles con el arco protagonista; SIN crear B003; sin desarrollar build hasta elección del usuario.

**Trabajo realizado:**
1. Manifest re-verificado vía endpoint (`bnet.66137`) + mirror re-descargado. Extracciones verbatim: kits de subclase (Void/Strand/Arc/Stasis/Solar × 3 clases), Shatter Grenade (nueva), melees/granadas, fragmentos Echo/Spark/Whisper/Thread, intrínsecos de ~25 exóticos, perk texts de Le Monarque/Wish-Keeper/Verglas/Trinity, arquetipos de 20 arcos (nota: Hush = Precision Frame en datos vigentes).
2. **Corrección de clase:** Oathkeeper = HUNTER (Manifest, 4 hashes coherentes) → corregida la nota de la candidata B en B002 §2 (error "Titan Strand Wish-Keeper+Oathkeeper"); la vía Titan para Wish-Keeper es Abeyant Leap.
3. Reworks 9.7.0 re-verificados: Caliban's Hand (universal melee post-9.7.0), Graviton Forfeit, Astrocyte Verse (VR con blink), Shinobu's Vow, Sixth Coyote (+orb tras dodge); Gyrfalcon sin cambios (coincide con light.gg 2026-09-27).
4. Web multi-fuente (S44–S52): loop Monarque+Gyrfalcon vigente; Wish-Keeper números (667 draw, +50/100% vs suspendidos, 0,7× draw, 6 cargas, trampa 6 cables/15 s, Refits 4/7/10); Stasis 9.7.0 rework (shards intrínsecos, Grim Harvest, Shatter Grenade, mods de artefacto de arco); Bolt Charge (Arc); Trinity catalizador Forked Lightning vigente.
5. Evaluadas 8 candidatas (A Void Hunter, B Strand con 3 sabores Titan/Hunter/Warlock, C Solar Hunter, D Arc Hunter, E Stasis Hunter, F Warlock Void, G Warlock Stasis) con puntuación ponderada según pesos del usuario → 3 finalistas: **F1 Hunter Void (Monarque+Gyrfalcon) 8.96 · F2 Hunter Stasis (Verglas) 8.63 · F3 Titan Strand (Wish-Keeper+Abeyant) 8.50**.
6. Documento `research/GROUNDED_BOW_BUILDS_EXPLORATION.md` (filosofía, verificaciones, candidatas, puntuaciones, finalistas, prueba de identidad, recomendación, fuentes). Hipótesis nuevas H-022..H-029. BUILD_INDEX sin cambios (sin decisión definitiva). Sin B003.

**Limitaciones:** nada probado en juego; rework Stasis 9.7.0 y mods de artefacto documentados por comunidad (por tooltips); cobertura de Champions de F2 UNKNOWN; catalizador Verglas UNKNOWN; puntuaciones = estimaciones teóricas.

## Sesión 7 — 2026-12-26 · BUILD-003 (desarrollo, auditoría y publicación de B003 "Sombra en Veneno")

**Contexto:** el usuario seleccionó el finalista F1 de EXPLORATION-001. Mandato: desarrollar B003 completa, auditarla y publicarla; sin B004; B002 intacta.

**Incidencia de git (resuelta):** el estado local se había reseteado de nuevo entre sesiones (puntero en el commit inicial, árbol intacto). Reconciliación sin force-push: `git add -A` + diff contra tip remoto = idéntico → commit sobre `fd6444b`.

**FASE 1 — Inspección:** origin/main = 88dc231 (PR #7 fusionado); AGENTS/PROTOCOL releídos; EXPLORATION-001 e H-022..H-029 revisados; siguiente ID = B003 ✓.

**FASE 2 — Investigación (Manifest bnet.66137 re-verificado):**
- Le Monarque: draw 600 ms vigente, Impact 68, Estabilidad 46, Manejo 54, Recarga 40 (stats del item). Catalizador: socket presente, item no resuelto en dump (mismo gap que Ticuu's) → perk Unrelenting por S47 (COMMUNITY).
- Nightstalker (item 2453351420): **4 aspectos** en plugset (Trapper's Ambush, Vanishing Step, Stylish Executioner, **On the Prowl** — nuevo, texto completo extraído); 16 Echoes con costes de stat (Undermining −10 Grenade, Starvation −10 Class, Harvest 0, Obscurity +10 Class…).
- Moebius Quiver: texto oficial con **buff de daño de arcos** ("increases the damage of your Void Arrows and Bow weapons") + volatile + orbs.
- Web multi-fuente (S53): artefacto 2.0 (7 slots, tiers) — Implement of Curiosity con Semi-Auto Striker (precisión de arco→Armor Charge) y Argent Quiver (recarga consume carga→3 tiros buffed; bug de recarga en Known Issues). S54: aspectos otorgan 1-2 slots de fragmento (Stylish 2 + Vanishing 2 = 4).

**FASE 3 — Sinergias:** H-022/H-023 tratadas como hipótesis con MITIGACIÓN por diseño (Undermining/Snare/tether = weaken oficial; rotación siempre sale disparando). H-030 (VR→pierce Barrier) y H-031 (suppress→Overload stun) añadidas como COMMUNITY_REPORTED sin contabilizarlas como garantías (fallbacks verificados).

**FASE 4 — Build:** `builds/B003_SOMBRA_EN_VENENO.md` v1: Moebius Quiver + Stylish + Vanishing; Vortex/Snare Bomb/Gambler's; 4 Echoes; mods legales por pieza (casco 7, brazos 10, pecho 10, piernas 10, class 9 — verificados por script); Bushido 2p Iaido (4p imposible con pecho exótico — documentado); artefacto Implement of Curiosity; stats Class/Grenade 90-100; cobertura de campeones (Overload intrínseco, Barrier swap A499 + H-030 potencial, Unstoppable = swap pesada).

**FASE 5 — Evaluación:** 9 puntuaciones justificadas (arco 9.5, diversión 9.5, movilidad 9, supervivencia 9, control 9, élites 7.5, frecuencia 9.5, ciclo 8.5, versatilidad 8) + evaluación por contenido (strikes→GM, dungeons, raids, grupos, jefes).

**FASE 6 — Auditoría:** `audit/BUILD-003_AUDIT_REPORT.md`: script de ranuras/costes/energía (1ª pasada falló por hashes legados y bug de comparación del auditor — registrado; 2ª pasada VERIFICACIÓN GLOBAL: OK); B002 verificada intacta (git diff vs origin/main vacío); 15 direcciones de sinergia revisadas una a una; fragmentos presentes en plugset Void ✓. Veredicto: APTO PARA PUBLICACIÓN.

**Limitaciones:** nada probado en juego; cifras de Gyrfalcon/artefacto COMMUNITY_REPORTED; catalizador UNKNOWN exacto; energía del casco exótico post-9.7.0.1 UNKNOWN exacto.

**Publicación:** commit + push + PR con fusión inmediata (procedimiento autorizado); verificación en origin/main abajo.

## Sesión 8 — 2026-12-26 · VALIDATION-003 (revisión H-030 + protocolo H-023 + refinado H-032)

**Mandato del usuario:** revisar H-030 contra un cambio oficial (Dev Insights 4-jun-2026), preparar pruebas de H-023 (Gyrfalcon × expiración de invisibilidad, condiciones A/B/C con 10 repeticiones), priorizar después H-032; publicar en main; no inventar resultados ni simular ejecución.

**FASE 1 — Inspección:** git limpio (local = 4fbad4b, en origin/main vía PR #8); AGENTS/PROTOCOL releídos; B003 v1, audit §6, HYPOTHESES (H-022..H-032) y sandbox releídos. Estado sandbox re-confirmado: 9.7.0.6 vigente (Known Issues MoT última act. 7-jul-2026; guías nov/dic-2026 citan 9.7.0.6; sin parche posterior en fuentes).

**FASE 2 — H-030 → OUTDATED (oficial):** fuente primaria localizada y verificada [S55]: Bungie Dev Insights "Abilities & Armor Preview" (4-jun-2026) — verbatim: "Weapon damage with volatile rounds no longer stuns Barrier Champions" + "Now increases weapon damage versus Champions by 10%" + "Weapon archetypes now govern weapon-based Champion stuns". El comportamiento del texto comunitario era de la era 7.0.0.1 y fue implementado-su-retirada en 9.7.0 (9-jun-2026) — ANTES del baseline 9.7.0.6. Sin reversiones (foro oficial 24-jun-2026 "intended behaviour" [S56]; Known Issues sin reversión [S57]). **Hallazgo honesto:** B003 v1 §8 usó el dump comunitario sin contrastar con sandbox §3 (que ya documentaba la retirada) — inconsistencia corregida en B003 v2 y registrada. No se diseñaron pruebas para una mecánica retirada.

**FASE 3 — H-023:** SIN acceso al cliente (contenedor Linux sin Destiny 2) — **no se simuló ejecución**. Protocolo A/B/C completo documentado en audit §V-3 (config exacta de B003, sin Echo of Persistence, 10 reps por condición, controles, criterios de interpretación pre-registrados incl. regla "si solo falla con Persistence no afecta a B003"). Estado H-023: sigue COMMUNITY_REPORTED; S59 confirma que guías dic-2026 no distinguen expiración vs ruptura.

**FASE 4-5 — H-032:** texto verbatim del perk [S58 light.gg 2659604386 MODIFIED 6/22/2026]: "Reloading a Bow consumes one stack of Armor Charge... next 3 shots or until you stow your Bow" + "DOES stack with similar mods". Bug OFICIAL de recarga [S57 Known Issues]: "not giving bows bonus reload speed". Reset de perks de artefacto en 9.7.0.2 [S57]. El ~35% sigue SIN confirmar (no contabilizado). Protocolo de medición en audit §V-4. **H-031 promovida** a VERIFIED_FROM_OFFICIAL_DATA (mapa de verbos S01 leído directo).

**FASE 6 — Documentación:** B003 v2 (9 ediciones: cabecera, tabla campeones Overload/Barrier, Argent Quiver, limitación #3, tabla validación, hipótesis §14, historial v2, fuentes); HYPOTHESES (H-023/H-030/H-031/H-032 actualizadas con historia preservada); SOURCES (+S55..S59); audit (anexo VALIDATION-003 V-1..V-6); sandbox (§3 corroborado; Manifest deuda con causa).

**FASE 7 — Validaciones y publicación:** B002/B001/TEMPLATE verificadas intactas (diff vs origin/main = 0); tablas markdown validadas; Manifest endpoint bloqueado (limitación del entorno, deuda registrada). Publicación vía PR con fusión inmediata + verificación en origin/main (detalle abajo).

## Sesión 9 — 2026-12-26 · VALIDATION-003 (intake de resultados H-023)

**Evento:** el usuario devolvió la plantilla de resultados H-023 SIN datos (todos los campos en blanco, sin versión del juego ni evidencia). Según las reglas del laboratorio NO se inventaron resultados: H-023 permanece `COMMUNITY_REPORTED` y B003 permanece en v2. Acción: formalizada la hoja de toma de datos `audit/H-023_TEST_RESULTS.md` (estructura del envío del usuario + config obligatoria + criterios de lectura pre-registrados §V-3) para que el próximo envío cumplimentado se procese directamente.

## Sesión 10 — 2026-12-26 · GUIDE-003 (guía interactiva HTML + auditoría de adquisición)

**Mandato del usuario:** crear `guides/B003_SOMBRA_EN_VENENO_GUIDE.html` (aplicación web autónoma, inmersiva, responsive, con checklist/persistencia/filtros/búsqueda/ruta adaptativa/impresión) tras INVESTIGAR la adquisición real de cada pieza; auditar especialmente la fuente de Commemoration; no inventar datos; publicar en main.

**Investigación (S60–S66):** Commemoration = **Deep Stone Crypt (Beyond Light)** — Taniks/60 Spoils/5 Deepsight — NO Vow of the Disciple → **error real en B003 v1/v2 detectado y corregido (v3)**. A499 = Renegades/Lawless Frontier/compra Pikers (Rank 2; Rank 5 = T5). Bushido = Pinnacle Ops + Zavala Focused Decoding desde 9.7.0 (1 Engram + 3 Ciphers + 15k Glimmer/pieza). Gyrfalcon = engramas exóticos (Solo LS diarios por destino) + Rahool Novel Decryption — conflicto de fuentes sobre gate Rank 16 documentado como UNKNOWN-verificar. Monarque = kiosko (Forsaken Pack; monedas detalladas) + catalizador por playlists (700 kills → Unrelenting). Artefacto = inventario abajo-izq bajo Ghost; 1 activo de 7; slots T1 7/T2 5/T3 máx 2. Subclase = Ikora "Grow your Light" por Glimmer. Mods = sin bloqueo de colecciones documentado (UNKNOWN con causa).

**Build:** HTML autónomo 4 chunks (CSS atmósfera/niebla/paneles; portada con anillo de progreso; 11 secciones; diagrama de ciclo interactivo de 9 etapas; tarjetas de equipamiento; Acquisition Center con 7 guías paso a paso; Subclass/Mods/Artifact/Optimization/Combat/Champions/Route/Sources; JS nativo: estado 3-valores, localStorage, progreso global/categorías, ruta adaptativa, filtros+búsqueda, reset con confirmación, impresión, accesibilidad por teclado).

**QC ejecutado:** parseo HTML balanceado ✓ · IDs duplicados ninguno ✓ · data-goto/objetivos ✓ · 38 enlaces https de fuentes documentadas ✓ · node --check ✓ · **batería jsdom 25/25 OK** (ciclo 9 nodos, pestañas, checklist→localStorage→anillo 8%, chips de ruta, filtros, búsqueda, goto, reset, barras, compare). **2 bugs reales encontrados y corregidos:** (1) arranque no robusto del init (patrón boot único con readyState/DOMContentLoaded/timer); (2) chips de ruta recreados sin prefijo de estado. Sin screenshots reales (sin navegador en el entorno) — declarado.

**Publicación:** commit + push + PR con fusión inmediata + verificación en origin/main (abajo). Preview en vivo servido por el entorno de la sesión.

**Corrección de preview (misma sesión):** el servidor de preview servía el listado del repo en `/` (el usuario reportó "no se ve nada"); corregido con redirección a la guía + `index.html` raíz de redirección (duradero para cualquier servidor estático). Verificación: GET / → 302 ruta relativa → guía 200 text/html.


## Sesión 10 — 2026-12-27 · GUIDE-004 (guía interactiva y auditoría de adquisición)

**Mandato:** investigar las rutas reales de adquisición de B003 y crear una aplicación HTML autónoma, interactiva, responsive y usable como manual de progreso personal.

**Investigación/ajustes incorporados:** Forsaken Ciphers en Monument para Le Monarque [S67]; retirada del Rahool Reputation Track y Novel focusing sin Rank 16 [S68]; Lawless Frontier, Tharsis Outpost, Pikers, Dark Matter Ingots, Jobs y exfiltración [S69]; A499 y Piker Gear Shop Rank 2 [S70]; Commemoration de Taniks/Deep Stone Crypt, Spoils y patrón Deepsight [S71]; Bushido via Zavala [S72]; Ikora para subclases Light y Guardian Ranks para funciones como Armor Modifications [S73]; catalizador Le Monarque [S74]; artefactos y Known Issues [S75]. Los costes comunitarios se identifican como tales y deben cotejarse con la UI actual del vendedor.

**Corrección material de legalidad:** Refurbished A499 se clasifica como ImagePower/Power Sniper con Disruption [Shield-Piercing], no como Kinetic. Comparte ranura pesada con Commemoration; son alternativas mutuamente excluyentes. B003 v4 documenta dos configuraciones: A499 para Anti-Barrier o Commemoration para add-clear. El núcleo de la build no cambia.

**Artefacto local:** `/mnt/data/B003_Sombra_en_Veneno_Guia_Interactiva.html` — HTML5/CSS/JS autónomo sin dependencias CDN; incluye 10 secciones, ciclo interactivo de 9 pasos, guías de adquisición, checklist 3 estados, progreso global/categorías, búsqueda/filtros, ruta adaptativa, import/export JSON, persistencia localStorage, reinicio y print/PDF.

**Control técnico ejecutado:** `node --check` del JavaScript ✓. Prueba con Chromium/DOM: 9 nodos del ciclo; 9 etapas; cambio de checklist y progreso 0→4→8%; filtros/búsqueda; expansión de pasos; responsive móvil 390 px sin overflow; 0 errores de consola/página. No se ejecutó Destiny 2: H-023 y H-032 siguen sin prueba en cliente. La guía es una referencia de adquisición, no un certificado de gameplay.
