# BUILD-003 — Informe de auditoría independiente de B003 "Sombra en Veneno"

**Fecha:** 2026-12-26 · **Objeto auditado:** `builds/B003_SOMBRA_EN_VENENO.md` v1 · **Método:** verificación directa contra Manifest `bnet.66137` (re-verificado vía endpoint oficial) + scripts de comprobación de ranuras/costes/energía + integridad de documentos.
**Postura:** auditar como si la build fuera de otro investigador: verificar cada afirmación de legalidad, cada dirección de sinergia y cada fuente. Nada probado en juego.

---

## 1. Resumen del veredicto de auditoría

**B003 v1 ES LEGAL Y COHERENTE según los datos verificados.** Todas las ranuras de mods, costes vigentes, energía por pieza, aspectos/fragmentos, exótico único, set 2p y slots de armas se confirmaron contra el Manifest. El build NO depende de ninguna hipótesis sin verificar: H-022 (veneno→Stylish) y H-030 (VR→pierce Barrier) quedan como mejoras potenciales documentadas con alternativas de fallback.

## 2. Verificaciones ejecutadas (con resultados reales)

### 2.1 Ranuras y costes de los 19 mods (script contra `DestinyInventoryItemDefinition`)
Primera ejecución del script **FALLÓ por error del auditor** (usó hashes de coste legado y comparó 'class' contra 'class_item'). Re-ejecución con hashes vigentes → **VERIFICACIÓN GLOBAL: OK**:

- Casco: Harmonic Siphon 1 (`v2_head`) · Ashes to Assets 3 (`v2_head`) · +10 Class 3 (`v2_general`)
- Brazos: Focusing Strike 2 · Impact Induction 2 · Firepower 3 (`v2_arms`) · +10 Grenade 3 (general)
- Pecho: Harmonic Resistance 1 · Sniper DR 3 · Concussive Dampener 3 (`v2_chest`) · +10 Class 3 (general)
- Piernas: Void Weapon Surge 3 · Orbs of Restoration 2 · **Stacks on Stacks 4 (`v2_legs` — corrección de VALIDATION-002 respetada)** · +5 Class 1 (general)
- Class item: Reaper 3 · Distribution 3 · Powerful Attraction 2 (`v2_class_item`) · +5 Grenade 1 (general)
- **Energía por pieza calculada: casco 7 · brazos 10 · pecho 10 · piernas 10 · class item 9 → todo ≤10 → legal en T1–T3 (10) y T4/T5 (11).** Coincide con el documento.

### 2.2 Subclase (script contra el item Nightstalker 2453351420)
- Aspectos disponibles en el plugset `949441155`: **Trapper's Ambush · Vanishing Step · Stylish Executioner · On the Prowl** (4 aspectos, 2 equipables). Los 2 elegidos existen ✓.
- Fragmentos: plugset `225543744` = 16 Echoes; los 4 usados (Undermining, Starvation, Harvest, Obscurity) **presentes en el plugset Void** ✓ (agnósticos de clase ✓).
- Ranuras de fragmento: Stylish y Vanishing otorgan 2 c/u; Trapper's 1 (S54 — comunidad; estructura de aspectos oficial). Total equipable elegido = 4 ✓ documentado.
- Costes de stat de los 4 Echoes verificados en `investmentStats`: Undermining −10 Grenade · Starvation −10 Class · Harvest 0 · Obscurity +10 Class (el documento los contabiliza correctamente en §6).

### 2.3 Armas y slots
- Le Monarque: Void primary **energy slot** ✓; draw 600 ms / Impact 68 / Estabilidad 46 verificados en stats del item; intrínseco Overload verbatim ✓.
- Refurbished A499: la ficha actual de Light.gg/Manifest-backed lo clasifica como **Legendary / ImagePower / Sniper Rifle**, con Disruption [Shield-Piercing] [S70]. Ocupa **Power / ranura pesada**, no Kinetic.
- Commemoration: MG Void **Power / ranura pesada**. Por tanto A499 y Commemoration son alternativas y no pueden equiparse simultáneamente.
- Bushido brazos+piernas con pecho exótico → solo 2p posible → el build recomienda 2p Iaido ✓ (legal; la restricción está documentada, no oculta).

### 2.4 Integridad de documentos
- **B002 intacta:** `git diff origin/main -- builds/B002_TICUU_SOLAR_WARLOCK.md` = vacío ✓ (no tocada por BUILD-003).
- B001 no tocada ✓. `builds/TEMPLATE.md` no tocada ✓.
- BUILD_INDEX: fila B003 añadida + roadmap #3 marcado COMPLETADA (verificado en la revisión final pre-commit).
- Sin archivos temporales ni stash.

### 2.5 Direcciones de sinergias (revisadas una a una)
| Sinergia | Dirección | Fuente | Veredicto |
| --- | --- | --- | --- |
| Stylish Executioner | baja de weaken/suppress/volatile → invis | Manifest (texto) | ✓ oficial |
| Vanishing Step | dodge → invis (incondicional) | Manifest | ✓ oficial — elimina dependencia de H-022 |
| Gyrfalcon | salir de invis → VR (armas Void) | Manifest + S45 | ✓ (cifras 9s/3s COMMUNITY) |
| H-023 bug | invis expirada naturalmente NO da VR | S44/S45 COMMUNITY | mitigación diseñada (salir disparando) ✓ |
| Echo of Undermining | granadas Void → weaken | Manifest | ✓ oficial — alimentador primario de Stylish |
| Echo of Harvest | bajas de debilitados → Orb + Void Breach | Manifest | ✓ oficial — cierra orb economy + Devour |
| Echo of Starvation | Breach/Orb → Devour | Manifest | ✓ oficial |
| Gyrfalcon finisher | +35% (6 s) + overshield de reserva desplegado por habilidad de clase | Manifest (texto) + S45 (cifras) | ✓ texto oficial / cifras COMMUNITY |
| Moebius Quiver | weaken+suppress+volatile+orbs + **buff de daño de arcos** | Manifest | ✓ oficial — el Super potencia al ARCO |
| Firepower | bajas de granada → Orbs | Manifest | ✓ VÓLIDO aquí (Vortex mata) — contraste con B002 (Healing Grenade) correcto |
| Ashes to Assets | bajas de granada → Super energy | Manifest | ✓ válido aquí |
| Impact Induction / Focusing Strike | melee→granada / melee→clase | Manifest | ✓ direcciones correctas (lección VALIDATION-002 aplicada) |
| Stacks on Stacks / Surge / Restoration | piernas; orb→cargas / +daño Void / energía | Manifest | ✓ |
| Semi-Auto Striker / Argent Quiver | precisión de arco→cargas / recarga de arco gasta carga→3 tiros buffed | S53 COMMUNITY | ✓ etiquetado COMMUNITY + known-issue documentado |
| H-030 (VR→pierce Barrier) | VR de armas Void atraviesa y aturde Barrier | S44/S50 COMMUNITY | NO contabilizado como garantía; fallback A499 verificado ✓ |
| H-031 (suppress→Overload stun) | suppress aturde Overload | S44 dump COMMUNITY | NO contabilizado; Overload cubierto por intrínseco de Monarque ✓ |

## 3. Errores detectados y su tratamiento

1. **Error del script del auditor (1ª pasada):** hashes de coste legado + comparación de categoría errónea → corregido en la 2ª pasada; el build documentado era correcto (los costes vigentes ya estaban bien). Se registra por trazabilidad (regla AUDIT-001: no esconder errores).
2. **Ningún error mecánico detectado en B003 v1** tras la re-verificación (a diferencia de VALIDATION-001/002 en B002).

## 4. Riesgos residuales (declarados)

- Todo lo marcado `COMMUNITY_REPORTED` (cifras de Gyrfalcon, artefacto, H-022/H-023/H-030/H-031, catalizador) puede cambiar con hotfixes (sandbox estable pero no congelado — regla del laboratorio).
- El número exacto de ranuras de fragmento y su desbloqueo en juego = verificar (S54 + estructura del Manifest).
- Energía del casco exótico post-9.7.0.1 = UNKNOWN exacto (el presupuesto de 7 cabe en cualquier caso documentado).

## 5. Conclusión de auditoría

**APTO PARA PUBLICACIÓN** como `THEORETICALLY_VALIDATED (estructura completa, legalidad verificada por Manifest)` con etiquetas `COMMUNITY_REPORTED` donde corresponde y protocolos de prueba definidos. El nivel de rigor de legalidad es el más alto alcanzable sin pruebas en juego.

## 6. Protocolos de prueba en juego (para el usuario)

1. **H-022 (veneno→Stylish):** Torre/EDZ — matar con los ticks de veneno de Monarque con Stylish equipado → ¿invisibilidad? Repetir 10×. Si SÍ: el loop se auto-suficiente aún más; si NO: sin impacto en el ciclo (Undermining cubre).
2. **H-023 (bug Gyrfalcon):** con Vanishing Step, dejar expirar la invis sin atacar → ¿VR activo? vs salir disparando → ¿VR? (10 repeticiones).
3. **H-030 (VR→Barrier):** con VR activo, disparar a un Barrier Champion → ¿atraviesa el escudo y aturde? (comparar con A499).
4. **H-031 (suppress→Overload):** Suppressor/tether a un Overload Champion → ¿stun?
5. **Argent Quiver:** con ≥1 Armor Charge, recargar el arco → ¿3 tiros con daño elevado? ¿recarga acelerada (bug)? Medir % aproximado de daño vs sin cargas.
6. **Ranuras de fragmento:** comprobar en el menú de subclase cuántas ranuras quedan activas con Stylish+Vanishing (¿4?).
7. **Iaido:** matar tras full draw → ¿cura? (H-002 semántica).
8. **Ciclo completo:** strike heroico — registrar uptime de VR (~%), Devour (~%), bajas por fuente (arco vs granada vs humo) para validar el protagonismo del arco (objetivo de diseño: arco ≥60% de las bajas).

---

# ANEXO VALIDATION-003 (2026-12-26) — Revisión H-030, protocolo H-023, refinado H-032

## V-1. Alcance y método

Revisión dirigida por el usuario: (1) actualizar H-030 contra notas oficiales vigentes; (2) preparar/pruebas de H-023 (Gyrfalcon × expiración de invisibilidad); (3) priorizar H-032 (Argent Quiver). Método: fuente primaria oficial localizada vía búsqueda con texto completo; sin acceso al cliente de Destiny 2 en este entorno (contenedor Linux sin el juego) — **no se simuló ninguna ejecución en juego**.

## V-2. H-030 — Revisión oficial → `OUTDATED`

**Fuente primaria [S55]:** Bungie, *Dev Insights — Abilities & Armor Preview* (2026-06-04, tercer Dev Insights pre-MoT), sección Void → Volatile Rounds:
> "Now increases weapon damage versus Champions by 10%."
> "Weapon damage with volatile rounds no longer stuns Barrier Champions."
> "Note: Weapon archetypes now govern weapon-based Champion stuns. See last week's Dev Insights article for more information."

**Contraste con el texto antiguo:** la cita comunitaria usada en B003 v1 ("Volatile Rounds from your Void weapons pierce the shields of Barrier Champions and stun them") corresponde a la era **Update 7.0.0.1** (Lightfall, 2023), cuando Gyrfalcon/Buff de VR sí aturdían y atravesaban Barrier. El cambio **sustituye ese comportamiento** y se implementó en **9.7.0 "Monument of Triumph" (9-jun-2026)** — es decir, ANTES de nuestro baseline 9.7.0.6. [S01] (patch notes leídos directamente el 2026-12-26 y registrados en sandbox §3: "Radiant y Volatile Rounds ya no aturden Barrera; ahora aumentan el daño vs Champions") ya lo documentaba.

**Vigencia / reversiones:** búsqueda de cambios posteriores — **sin reversión** hasta 9.7.0.6: (a) foro oficial de Bungie (24-jun-2026 [S56]) confirma que la retirada del pierce por keywords (Radiant/Destabilizing/Volatile) es "intended behaviour" tras 9.7.0; (b) Known Issues de Bungie Help (últ. act. 7-jul-2026 [S57]) no lista ninguna reversión; (c) guías de dic-2026 [S59] siguen describiendo VR solo como buff de daño. El cambio incluye el caso Solar (Radiant) y Strand (Unraveling), coherentemente.

**Veredicto:** H-030 → **OUTDATED** (el comportamiento existió históricamente y fue retirado oficialmente; no es "REFUTED" porque nunca fue falso — fue verdad y dejó de serlo). **B003 v1 §8 era inconsistente con el sandbox §3 propio** (usó el dump comunitario sin contrastar con el documento de sandbox) — error detectado y corregido en B003 v2; se registra por trazabilidad.

**No se diseñó batería de pruebas** para una mecánica retirada oficialmente (instrucción del usuario). Prueba de control opcional si hay cliente: un Barrier Champion con VR activo no debe recibir stun ni pierce — solo confirmación visual del +10%.

## V-3. H-023 — Protocolo A/B/C listo para ejecutar (SIN ejecutar: sin acceso al cliente)

**Estado de la evidencia:** COMMUNITY_REPORTED; sin fix ni desmentido oficial; guías post-9.7.0.6 (8-dic-2026 [S59]) describen "salir de invis → VR" SIN distinguir expiración natural vs ruptura manual. El protocolo original (§6.2) se sustituye por este, más preciso.

**Configuración exacta (idéntica a B003):** Hunter Void Nightstalker · Gyrfalcon's Hauberk · Le Monarque · Vanishing Step · Stylish Executioner · Echo of Undermining · Echo of Starvation · Echo of Harvest · Echo of Obscurity. **NO equipar Echo of Persistence** (B003 no lo lleva). Gambler's Dodge como habilidad de clase. Artefacto sin perks que otorguen Volatile. Escenario: sector perdido/star legendario con enemigos débiles resistentes (o la Torre/EDZ para icono) — mismo lugar para las 3 condiciones.

**CONDICIÓN A — Expiración natural (10 repeticiones):**
1. Activar invisibilidad con Gambler's Dodge (sin Stylish reciente que la cause: esperar >2 s desde la última baja).
2. NO disparar ni accionar nada que rompa la invisibilidad (sin finisher, sin interacción).
3. Esperar la expiración natural completa del icono de invisibilidad (anotar duración observada).
4. Tras expirar, mirar el HUD: ¿aparece el icono de Volatile Rounds?
5. Disparar UNA flecha de Le Monarque (draw no perfecto primero) a un enemigo sin debuff.
6. Comprobar si el enemigo muestra el efecto Volatile (texto flotante/estado debuff).
7. Registrar: icono SÍ/NO · duración del icono si aparece · efecto real sobre el enemigo SÍ/NO.

**CONDICIÓN B — Ruptura manual con arma cinética (10 repeticiones):**
1. Activar invisibilidad con el dodge.
2. Disparar Refurbished A499 (cinética) para romper la invisibilidad.
3. Mirar el HUD: ¿aparece Volatile Rounds?
4. Disparar INMEDIATAMENTE con Le Monarque.
5. Comprobar el efecto Volatile sobre el enemigo.
6. Registrar: icono · efecto real · nota sobre qué disparo (A499 o el siguiente de Monarque) recibió el buff.

**CONDICIÓN C — Ruptura manual con el propio arco (10 repeticiones):**
1. Activar invisibilidad con el dodge.
2. Disparar Le Monarque para romper la invisibilidad.
3. Registrar POR SEPARADO el primer disparo y los siguientes (2.º y 3.º).
4. Comprobar cuáles de esos disparos muestran Volatile sobre el enemigo (¿queda el primero fuera del beneficio?).
5. Registrar: icono · efecto por disparo (1.º / 2.º / 3.º).

**CONTROLES (las 3 condiciones):** misma configuración y mismo lugar; sin otras fuentes de VR (sin granada Suppressor, sin Super, sin Collective Obligation en el inventario); esperar >5 s entre repeticiones para que expire cualquier efecto previo (VR 9 s); registrar SIEMPRE (a) presencia/duración del icono Y (b) el efecto real sobre el enemigo — el icono no es evidencia suficiente por sí solo; registrar errores, inconsistencias y repeticiones fallidas (p. ej., Stylish ejecutándose por accidente); capturar vídeo/capturas y anotar la versión exacta del juego (pantalla de inicio).

**Criterios de interpretación (pre-registrados):**
- Si A NO activa VR y B/C sí → bug confirmado vigente; la rotación B003 (salir disparando) es necesaria → H-023 CONFIRMADO (por el usuario, etiqueta CONFIRMED_EMPIRICALLY con su material).
- Si A SÍ activa VR → el bug fue corregido en algún punto ≤9.7.0.6; la rotación se simplifica (expiración natural también vale) → H-023 REFUTADO (fue reportado, ya no reproduce).
- Si solo C activa VR y B no → el buff llegaría tras el primer disparo de cualquier arma pero Monarque lo "consume"… registrar y no generalizar: configuración no probada ≠ resultado.
- Si el efecto difiere entre B (cinética) y C (arco) → documentar la diferencia; NO extrapolar a otras armas.
- **Regla de alcance (usuario):** no generalizar a configuraciones no probadas. Si el comportamiento erróneo solo se reproduce con Echo of Persistence equipado, documentar explícitamente que NO afecta a B003 (que no lo lleva).
- Sin resultados no se modifica el estado de H-023 (sigue COMMUNITY_REPORTED).

## V-4. H-032 — Argent Quiver (hallazgos VALIDATION-003)

- **Texto verbatim [S58 light.gg, item 2659604386, MODIFIED 6/22/2026]:** "Reloading a Bow consumes one stack of Armor Charge, granting increased damage and reload speed for your next 3 shots or until you stow your Bow." → Consumo: **1 Armor Charge por recarga**; ventana: **3 disparos o hasta guardar el arco**; "DOES stack with similar mods".
- **Bug oficial [S57 Bungie Help, Known Issues MoT, sección act. 7-jul-2026]:** "The Argent Quiver artifact perk is not giving bows bonus reload speed." → la parte de RECARGA no funciona; la parte de DAÑO no está listada como rota.
- **Nota operativa [S57]:** tras 9.7.0.2 "all artifacts had their selected perks reset" — al montar B003, re-seleccionar los perks del artefacto.
- **El número ~35% de daño (d2eg [S53]) NO está confirmado y no se contabiliza** en B003. Permanece UNKNOWN con causa (sin medición de cliente).
- **Protocolo de medición (para el usuario, §6.5 se sustituye por este):** (1) sector legendario, sin otros buffs de daño (sin Surge activo, sin finisher buff, sin Devour-buff); (2) medir el daño de N=10 tiros de Monarque a un mismo major SIN Armor Charge; (3) recargar con ≥1 Armor Charge y medir N=10 tiros dentro de la ventana de 3; (4) registrar si el bonus es stackable (¿varias recargas consecutivas suben el daño?) y si el 3.er tiro conserva el buff; (5) comprobar si la recarga mejora (bug corregido tras 7-jul-2026); (6) anotar versión del juego y capturas.

## V-5. H-031 — Promoción a VERIFIED_FROM_OFFICIAL_DATA

El mapa de verbos del patch 9.7.0 ya leído directamente por el lab (S01, reflejado en sandbox §3: "Overload ← Slow/Jolt/Suppress") cubre la afirmación "suppress aturde Overload" con evidencia OFICIAL, elevándola del dump comunitario [S44] original. La nota de S55 (arquetipos gobiernan los stuns de ARMA) es compatible: los verbos de subclase (Slow/Jolt/Suppress) siguen aturdiendo por su mapa propio. Confirmación visual en juego opcional (§6.4 sigue válido como control).

## V-6. Verificaciones de integridad (VALIDATION-003)

- **B002 intacta:** `git diff origin/main -- builds/B002_TICUU_SOLAR_WARLOCK.md` = vacío (re-ejecutado tras las ediciones) ✓. B001/TEMPLATE sin cambios ✓.
- **Sandbox vigente:** 9.7.0.6 (20-oct-2026) re-confirmado documentalmente: Known Issues de Bungie Help seccionada MoT con última act. 7-jul-2026; guías de nov/dic-2026 citan 9.7.0.6 como sandbox vigente; no hay parche posterior en ninguna fuente consultada.
- **Manifest:** re-verificación del endpoint https://www.bungie.net/Platform/Destiny2/Manifest/ **BLOQUEADA en esta sesión** (egress allowlist del entorno no alcanzó bungie.net) → la última versión verificada sigue siendo `bnet.66137` (2026-12-26); deuda registrada con causa. No se necesitaron datos nuevos del Manifest para esta validación (el cambio de H-030 es de notas oficiales, no del Manifest).
- Las 9 ediciones de B003 v2 aplicadas con diff revisado; tablas markdown validadas.


## 7. Addendum GUIDE-004 — legalidad de slots y adquisición (2026-12-27)

- **Corrección material de la composición:** Refurbished A499 (item hash 3661051060) figura como Legendary / ImagePower / Sniper Rifle y su intrínseco es Disruption [Shield-Piercing] [S70]. La etiqueta previa de A499 como sniper cinético/secundario era incorrecta. A499 ocupa Power/Heavy, igual que Commemoration; ambas no pueden equiparse en el mismo loadout.
- **Loadout legal:** Le Monarque (Energy) + una cinética flexible + una sola Power: A499 para Anti-Barrier o Commemoration para Void add-clear. El núcleo Hunter Void + Le Monarque + Gyrfalcon + Bushido 2p no cambia.
- **Adquisición re-auditada:** Forsaken Ciphers desde Forsaken Pack en Monument [S67]; Rahool Novel focusing sin antiguo reputation track/Rank 16 [S68]; Lawless Frontier y Pikers en Tharsis [S69/S70]; Commemoration de Taniks/Deep Stone Crypt y patrón 5/5 [S71]; Bushido vía Zavala [S72]; Light subclass vía Ikora y unlock de mods vía Guardian Ranks [S73]. Costes comunitarios se deben contrastar con la interfaz del vendedor.
- Esta corrección no valida la build en juego. H-023 y H-032 siguen pendientes de pruebas en cliente.
