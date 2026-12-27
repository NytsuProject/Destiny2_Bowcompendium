# BUILD-003 — Informe de auditoría independiente de B003 "Sombra en Veneno"

**Fecha:** 2026-12-26 · **Objeto auditado:** `builds/B003_SOMBRA_EN_VENENO.md` v1 · **Método:** verificación directa contra Manifest `bnet.66137` (re-verificado vía endpoint oficial) + scripts de comprobación de ranuras/costes/energía + integridad de documentos.
**Postura:** auditar como si la build fuera de otro investigador: verificar cada afirmación de legalidad, cada dirección de sinergia y cada fuente. Nada probado en juego.

---

## 1. Resumen del veredicto de auditoría

**B003 v1 ES LEGAL Y COHERENTE según los datos verificados.** Todas las ranuras de mods, costes vigentes, energía por pieza, aspectos/fragmentos, exótico único, set 2p y slots de armas se confirmaron contra el Manifest. El build NO depende de ninguna hipótesis sin verificar: H-022 (veneno→Stylish) y H-030 (VR→pierce Barrier) quedan como mejoras potenciales documentadas con alternativas de fallback.

## 2. Verificaciones ejecutadas (con resultados reales)

### 2.1 Ranuras y costes de los 18 mods (script contra `DestinyInventoryItemDefinition`)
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
- Refurbished A499: sniper **kinetic** con Disruption→Barrier intrínseco (verificado en VALIDATION-001; re-confirmado por documento) ✓.
- Commemoration: MG Void heavy slot ✓ (recepción de VR como arma Void = lectura directa del texto "Your Void weapons gain Volatile Rounds" ✓ — aplicable a cualquier arma Void equipada).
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
