# B001 — Trinity Ghoul · Arc Hunter · Add-clear PvE

- **v2 — AUDIT-001 (2026-12-26).** Re-auditada desde cero. Cambios de v1 marcados inline. **Veredicto: SE MANTIENE como candidata** con las revisiones aplicadas; el motor de granada cambia de diseño (jolt-driven).
- **Versión del sandbox:** 9.7.0.6 · Manifest `bnet.66137`
- **Modalidad:** PvE — limpieza de grupos (strikes, ops, dungeons de dificultad media)
- **Clase/Subclase:** Hunter / Arc
- **Identidad:** el arco es el arma de limpieza: Lightning Rod encadena kills; la build alimenta el loop de granada vía **jolt** (texto oficial actual de Lucky Raspberry).

## Re-auditoría de componentes (AUDIT-001)

| Componente | Veredicto | Corrección aplicada |
| --- | --- | --- |
| Trinity Ghoul (Energy) | ✔ mantenido | Stats oficiales: **Draw 700 ms, Imp 80, Acc 80** (v1 asumía draw tipo Lightweight). Base perk oficial: *"Precision kills grant the next shot chain-lightning capabilities."* Catalizador existe (hash 3457865914) pero su comportamiento actual ("cualquier kill Arc") = `COMMUNITY_REPORTED` (H-014) |
| Lucky Raspberry (manos) | ✔ mantenido — **función reescrita** | Texto oficial vigente: *"Arcbolt Grenades have increased chaining capabilities and **jolt targets hit. Damaging combatants with jolt or applying jolt to targets grants additional Arcbolt Grenade energy**"* → el motor ya NO es "final blows recargan la granada" (v1 usaba el texto antiguo = `OUTDATED`); el loop es **jolt-aplicado/dañado → energía** |
| Sniper kinetic (cobertura Barrier) | ✔ mantenido | Regla oficial: Disruption Sniper → Barrier. Perk pool concreto del roll: pendiente (sin roll específico validado) |
| Heavy LFR Precision | ✔ mantenido | Buff 9.7.0 oficial (+10% vs jefes/Champions; reserves +30%) |
| Set Bushido | ✔ mantenido — textos oficiales | 2p **Iaido**: *"Final blows with freshly drawn or reloaded weapons heal you"* · 4p **Unfaltering Focus**: *"Bow, Shotgun, or Sword final blows temporarily reduce incoming damage. Damaging targets with those weapons extends the effect."* (Manifest, sandboxPerkHash 1964062929/1964062928). Piezas confirmadas en Manifest (Bushido Helm/Cowl/Gloves/etc. por clase) |
| Subclase Arc Hunter | ⚠️ parcial | Aspectos/fragmentos de v1 sin re-verificación 2026 (deuda). La granada **Arcbolt** es correcta y crítica para el loop (texto de Lucky Raspberry) |
| Distribución de stats | ⚠️ corregida | **Weapons 0–100 = daño vs minor/major; 101–200 = vs boss/Guardian** (H-006, COMMUNITY_REPORTED). Para esta build (add-clear) el tramo relevante es 0–100; **NO asumir +15% universal** (error de v1) |

### Legalidad
- Exótico único (Lucky Raspberry) ✔ · Bushido 4 piezas + 1 exótico ✔ · sin conflictos conocidos. Energía de mods por pieza (T4+ = 11): asignación exacta pendiente de pasada de mods.

## Rotación de combate (v2 — motor jolt)

1. **Apertura:** Arcbolt Grenade al grupo → encadena y aplica **jolt** → el jolt dañado/aplicado devuelve **energía de granada** (texto oficial de Lucky Raspberry).
2. **Cadena del arco:** kills de precisión con Trinity activan **Lightning Rod** (base perk oficial) → la siguiente flecha encadena rayos → más kills de precisión.
3. **Bucle:** granada (jolt → energía) ⇄ flechas encadenadas (control + kills). Sin catalizador verificado, la granada es el motor de energía; con catalizador (H-014), cualquier kill Arc mantiene la cadena.
4. **Overload Champion:** Trinity (Lightweight) aturde al golpear (regla oficial) + el jolt del Arcbolt añade anti-Overload por verbo.
5. **Barrier Champion:** swap al sniper Disruption (oficial). Ventanas expuestas compensadas con Unfaltering Focus (reducción de daño por kills con arco) e Iaido (heal por kills con draw fresco).
6. **Unstoppable:** **NO cubierto** (limitación declarada en v1, confirmada en v2).
7. **Jefe:** LFR Precision; entre fases, volver al loop.

## Cálculos (estimaciones, rango por H-001)

- Multiplicadores de arco vs menor/mayor: **1.50×–1.68× (menor)** y **1.55×–1.96× (exótico, mayor)** — ver `research/MECHANICS_BOW_DMG_9_7_0.md` §3.
- **Corrección v1→v2:** el "+15% Weapons 200" ya NO se aplica globalmente. En esta build (menores/mayores) el factor del stat Weapons depende del tramo 0–100 (H-006) y se excluye de los números hasta verificarlo.
- DPS de disparo de Trinity: con **draw 700 ms**, ciclos ≈ 0.7 s + release; **no** es un arma de DPS rápido — su valor está en la cadena de Lightning Rod y el área.
- One-shot de menores: `COMMUNITY_REPORTED` [S09] — pendiente de cuantificar por dificultad (salud de GM no contrastada).

## Cobertura de Champions / debuffs

| Champion | Respuesta | Evidencia |
| --- | --- | --- |
| Overload | Trinity intrínseco por arquetipo + jolt (Arcbolt) | regla oficial + verbo oficial |
| Barrier | Sniper Disruption (complemento) | regla oficial |
| Unstoppable | ❌ — limitación declarada | — |
| Debuffs | jolt (control), nada de daño estructural | — |

## Limitaciones y debilidades (v2)

1. Sin cobertura Unstoppable; sin debuff de daño de equipo.
2. El motor de energía ahora depende de **jolt** (no de bajas): en salas de elites individuales el loop pierde eficiencia; el jolt tiene condiciones de cooldown por fuente que no están verificadas para Arcbolt+Raspberry.
3. Catalizador de Trinity sin re-verificación (H-014) — la build funciona sin él pero pierde su techo.
4. Subclase (aspectos/fragmentos) sin re-verificación 2026 — deuda #1 de la build.
5. Sin DPS absolutos (Manifest: daño por flecha pendiente).
6. Iaido/Unfaltering Focus validados a nivel de texto; magnitudes en juego pendientes.

## Alternativas

- **Sin Lucky Raspberry:** Shinobu's Vow (Arcbolt mejorado + 2ª granada; texto pendiente de re-verificación en Manifest) — el loop jolt-driven pierde el reciclaje de energía.
- **Más supervivencia:** Bushido 4p como base fija + exótico a elección.
- **F2P:** Trinity (Kiosk/engrams) + Arc base; sustituir Bushido por sets disponibles (Thriving Survivor etc.).

## Nivel de validación (estimaciones 0–10, no probado en juego)

| Dimensión | v2 | Δ vs v1 | Nota |
| --- | --- | --- | --- |
| Daño (add-clear) | 8.5 | −0.5 | draw 700 ms mayor de lo asumido |
| Limpieza de grupos | 9 | = | cadena Lightning Rod |
| Control | 6.5 | +0.5 | jolt ahora es parte del loop |
| Supervivencia | 6.5 | = | Bushido textos oficiales |
| Consistencia | 7.5 | −0.5 | motor jolt sin verificar cooldowns |
| Jefes | 3 | = | por diseño |
| Alta dificultad | 5.5 | −0.5 | sin cuantificar élites de GM |
| Facilidad | 7 | = | — |
| Dependencia externa | 4 | = | — |

**Veredicto AUDIT-001: MANTENER COMO CANDIDATA (v2).** No se descarta: el núcleo (Trinity + Arcbolt + Raspberry) está soportado por textos oficiales vigentes; el cambio de motor (jolt) lo hace incluso más coherente en 9.7.0. Requiere: verificación de subclase, catalizador (H-014), y test de loop en juego antes de subir su validación.

## Fuentes
[S01 chunks 6–8 leídos directamente] · [MANIFEST bnet.66137 — Lucky Raspberry plug 593361147, Adamantine Brace 1449897496, Bushido set 1083114430, SandboxPerk 1964062929/1964062928, bows_extract.json] · [S09 — COMMUNITY_REPORTED] · Hipótesis: H-001, H-004, H-006, H-014.
