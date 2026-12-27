# B002 — "Flama Causal" · Warlock Solar · Ticuu's Divination (Mark & Detonate)

- **v3 — VALIDATION-002 (2026-12-26).** Corrección de mecánicas aplicada tras revisión independiente (informe: `audit/VALIDATION-002_B002_REPORT.md`): aspectos coherentes (solo 2), direcciones de mods corregidas, Stacks on Stacks en su ranura correcta, economía de Orbs real, costes vigentes. Cambios v2→v3 en §12. **No probada en juego**; etiquetas por componente.
- **Sandbox:** 9.7.0.6 · **Manifest:** `bnet.66137` (re-verificado vía endpoint oficial en esta sesión)
- **Modalidad:** PvE versátil (prioridad), aplicable a PvP con ajustes menores
- **Filosofía (inalterada):** movilidad aérea, el arco como arma protagonista, curación continua por tres vías, regeneración de habilidades por canales reales y verificados.

---

## 1. Concepto (v3 — coherencia mecánica total)

**Warlock Solar (Dawnblade) + Ticuu's Divination + Dawn Chorus + Bushido 4p.**

- **Aspectos equipados: Hellion + Heat Rises.** Touch of Flame es el tercer aspecto de la subclase y **NO se equipa** → ningún beneficio de Touch of Flame se contabiliza en esta configuración (ver variante B en §9).
- **Economía del ARCO (oficial):** hip-fire de Ticuu's marca ≤3 objetivos → flecha ADS detona → cadenas → **bajas del arco** extienden restoration/radiant (Ember of Empyrean), generan **Orbs (Harmonic Siphon — bajas rápidas con arma Solar)** y matan objetivos **scorched** alimentando Ember of Searing (melee+sprite). El arco aturde **Overload** por arquetipo. Con Heat Rises activo, **las bajas en el aire devuelven energía de melee** (texto oficial) — el disparo aéreo del arco alimenta el melee.
- **Economía SOLAR de habilidades (oficial):** scorch desde **Celestial Fire (melee)** y el **mortero de Hellion** (activado por habilidad de clase = Phoenix Dive), más Daybreak+Dawn Chorus (ignitions) → Ember of Searing (melee + Firesprite) → Ember of Mercy (sprite→restoration) → Dawn Chorus (scorch/ignitions→energía de melee) → Ember of Torches (melee→radiant, a ti y aliados) → +daño de arma → más bajas de arco.
- **Regeneración por mods (oficial, direcciones verificadas):** Celestial Fire daña → **granada** (Impact Induction) y **habilidad de clase** (Focusing Strike); Celestial Fire mata → **Orbs** (Heavy Handed); **dive** → granada+melee+todo (Bomber/Outreach/Distribution); Orbs → energía de habilidad (Orbs of Restoration) y daño del arco (Solar Weapon Surge + Armor Charge).

⚠️ **H-015 (las detonaciones aplican scorch) sigue SIN VERIFICAR y con evidencia en contra** (VALIDATION-001 §2). v3 no depende de ella.

## 2. Por qué fue elegida (comparación de candidatas — sin cambios)

Se compararon 5 configuraciones con enfoques mecánicos distintos (v1, BUILD-001): A. Warlock Solar Ticuu's+Dawn Chorus ✔ · B. Titan Strand Wish-Keeper+Oathkeeper · C. Hunter Void Le Monarque · D. Hunter Arc Trinity+Lucky Raspberry · E. Void híbrida arco legendario+Buried Bloodline. La ganadora sigue siendo A por: (1) kit del arco más completo (marca/detona/cadena/stun Overload), (2) bucle de supervivencia que las bajas del arco cierran (Empyrean oficial), (3) adquisición fácil, (4) base reutilizable en PvP. VALIDATION-002 corrige la mecánica interna; no cambia la comparación de candidatas. **Nota de corrección (EXPLORATION-001, 2026-12-26):** la candidata B contenía un error de clase — según el Manifest `bnet.66137` (4 hashes coherentes), **Oathkeeper es de HUNTER**, no de Titan; el emparejamiento Wish-Keeper+Oathkeeper legal es Hunter Strand, y para Wish-Keeper en Titan la vía es Abeyant Leap. Documentado en `research/GROUNDED_BOW_BUILDS_EXPLORATION.md` §2.

## 3. Equipamiento completo (v3)

| Slot | Ítem | Configuración | Fuente/estado |
| --- | --- | --- | --- |
| Energía (principal) | **Ticuu's Divination** (Exótico, Solar, Lightweight, **draw 567 ms** — Manifest) | Sacred Flame + Causality Arrows; **catalizador Causality Quiver** (texto oficial; obtención H-017 sin verificar) | Kiosk "Exotic Archive" → `AVAILABLE_WITH_REQUIREMENTS` [S32] |
| Cinética (secundaria) | **Refurbished A499** (sniper cinético, Renegades) — intrínseco oficial **"Disruption [Shield-Piercing] — Strong against Barrier Champions"** | Cobertura Barrier + daño preciso | Renegades → `AVAILABLE_WITH_REQUIREMENTS` |
| Pesada | **Cataclysmic** (LFR Precision, Void) — craftable; rolls: Focused Fury (25% oficial) / Bait and Switch (comunidad) | DPS de jefe | Vow of the Disciple (Witch Queen) → `AVAILABLE_WITH_REQUIREMENTS` |
| Exótico (casco) | **Dawn Chorus** — Rites of Ember (oficial): "Your Daybreak projectiles ignite targets on impact. Your Scorch deals additional damage, and builds to more powerful Ignitions. Dealing damage with Scorch or Ignitions grants melee energy." | Motor de melee por daño de scorch + ignitions de Daybreak | Exótico de mundo/focusing → `AVAILABLE` |
| 4 piezas | **Bushido** (brazos+pecho+piernas+class item) → **4p** | 2p Iaido (cura por bajas con draw fresco) + 4p Unfaltering Focus (−daño entrante por bajas de arco, extensible) | Pinnacle Ops [S38/S20 — comunidad] → `AVAILABLE_WITH_REQUIREMENTS` |
| Arquetipos armadura | Grenade/Melee/Class altos | Ghost mods orientan (1-in-2 [S38b]); T4/T5 recomendadas (11 energía) | Farming → `AVAILABLE` |

### Subclase (Solar — Dawnblade) — v3 con textos oficiales

| Componente | Elección | Texto oficial (Manifest) |
| --- | --- | --- |
| Super | **Daybreak** | "Weave Solar Light into blades…" + Dawn Chorus: proyectiles **encienden** al impacto |
| Aspecto 1 | **Hellion** | "Activate your class ability to summon a [Solar] Solar mortar that lobs flaming projectiles at distant targets. Targets damaged by the mortar are scorched. Hellion damage is scaled by the enhanced benefit of the Grenade stat." |
| Aspecto 2 | **Heat Rises** | "You can fire weapons, melee, and throw grenades while gliding. [Grenade]: Hold to consume your grenade, gaining Heat Rises and releasing a burst of healing energy that cures nearby allies. The strength of the burst is increased when a Healing Grenade is consumed. Final blows while airborne increase the duration of Heat Rises and grant melee energy." |
| ~~Aspecto NO equipado~~ | ~~Touch of Flame~~ | **Fuera de la config principal** (3er aspecto). Texto completo y su variante B: §9 |
| Fragmento 1 | **Ember of Empyrean** (−10 Health) | "Solar weapon or ability final blows extend the duration of restoration and radiant effects applied to you." |
| Fragmento 2 | **Ember of Searing** (+10 Class) | "Defeating scorched targets grants melee energy and creates a Firesprite." — funciona con TODO scorch (mortero/melee/granada), no requiere ignitions |
| Fragmento 3 | **Ember of Mercy** (+10 Health) | "When you revive an ally… Picking up a Firesprite grants restoration." |
| Fragmento 4 | **Ember of Torches** (−10 Grenade) | "Powered melee attacks against combatants make you and nearby allies radiant." |
| Granada | **Healing Grenade** (efectos BASE, sin ToF) | "A grenade that cures allies on impact and creates an Orb of benevolent Solar Light, granting restoration to allies when picked up." — **sin daño**: no puede matar ni generar bajas de granada. Con Heat Rises: consumirla suelta la ráfaga de curación (mejorada) y da vuelo |
| Melee | **Celestial Fire** | "Send out a spiral of three explosive Solar energy blasts, scorching targets with each hit." — a distancia; alimenta Induction/Strike/Heavy Handed. Alternativa: Incinerator Snap ("fan of burning sparks that explode and scorch targets") |
| Clase | **Phoenix Dive** | "Activate while midair to quickly descend and restore your health. While Daybreak is active, descend causes explosive damage and returns Super energy." — activa Hellion (H-016) + Bomber/Outreach/Distribution |
| Salto | Glide + Heat Rises | Oficial |

**A/B de fragmentos evaluados (texto oficial + coste de stat, decisión en informe §2/§6):** Tempering (PvP/aérea: salud ×3 + AE + sprites por bajas de arma Solar, **−10 Class**), Char (dive/ignition-heavy: ignitions propagan scorch, **+10 Grenade**), Singeing (scorch→habilidad de clase, sin stat), Benevolence (cooperativa: buffs a aliados→regen, **−10 Grenade**). El core se mantiene: Empyrean+Searing+Mercy+Torches — el −10 Grenade de Torches se compensa con mods de stat (§4). Blistering/Wonder/Eruption/Char dependen de ignitions (H-021 sin verificar para el mortero).

### Mods (v3 — completa, legal, verificada pieza a pieza)

Costes **vigentes** (plugs actuales del Manifest, corroborados por S42/S43; los plugs de coste bajo son datos legados). Efectos = texto oficial del perk del plug. Ranuras = whitelists del Manifest (`v2_head/arms/chest/legs/class_item/general`). Legality detail: informe VALIDATION-002 §4.

| Pieza | Socket | Mod | Coste | Efecto (oficial) |
| --- | --- | --- | --- | --- |
| Casco (Dawn Chorus) | head 1/3 | **Harmonic Siphon** | 1 | "Rapid Solar weapon final blows create an Orb of Power" (harmonic = Solar ✓) |
| Casco | general | **+10 Grenade** | 3 | +10 Grenade |
| Brazos (Bushido) | arms 1/3 | **Impact Induction** | 2 | "Causing damage with a powered melee attack reduces your grenade cooldown" (melee→granada) |
| Brazos | arms 2/3 | **Focusing Strike** | 2 | "Grants class ability energy when you cause damage with a powered melee attack" (melee→dive) |
| Brazos | arms 3/3 | **Heavy Handed** | 3 | "Your powered melee final blows create Orbs of Power" |
| Brazos | general | **+10 Grenade** | 3 | +10 Grenade |
| Pecho (Bushido) | chest 1/3 | **Solar Resistance** | 2 | "Reduces incoming Solar damage from combatants" |
| Pecho | chest 2/3 | **Sniper Damage Resistance** | 3 | "Reduces incoming damage from combatants that are at long range" (swap: Concussive Dampener 3 / Melee DR 3) |
| Pecho | general | **+10 Class** | 3 | +10 Class |
| Piernas (Bushido) | legs 1/3 | **Solar Weapon Surge** | 3 | "Your Solar weapons gain a small bonus to damage while you have any Armor Charge. Your Armor Charge now decays over time." |
| Piernas | legs 2/3 | **Orbs of Restoration** | 2 | "Picking up an Orb of Power grants a small amount of energy to your ability with the least energy" |
| Piernas | legs 3/3 | **Stacks on Stacks** | 4 | "Picking up an Orb of Power grants you 1 additional stack of Armor Charge" — **ranura corregida: PIERNAS** |
| Piernas | general | **+5 Grenade** | 1 | +5 Grenade |
| Class item (Bushido) | class 1/3 | **Bomber** | 1 | "Reduces grenade cooldown when using your class ability" |
| Class item | class 2/3 | **Outreach** | 1 | "Reduces melee cooldown when using your class ability" |
| Class item | class 3/3 | **Distribution** | 3 | "Reduces all ability cooldowns when using your class ability near targets" |
| Class item | general | **+10 Class** | 3 | +10 Class |

**Energía por pieza:** casco 4 · brazos 10 · pecho 8 · piernas 10 · class item 8 → **legal en T1–T3 (10) y T4/T5 (11)**; todo equipable simultáneamente ✓ (whitelists + energía comprobados). Sockets libres con opciones documentadas: casco (Solar Targeting 3 PvP / Dynamo 3 / Power Preservation 3 coop — **Ashes to Assets es trampa aquí: requiere bajas de granada**), pecho (Concussive Dampener 3 / Melee DR 3 / Charged Up 3 / Emergency Reinforcement 3).

**Mods MUERTOS con esta granada/melee (no reutilizar sin cambiar la granada):** Firepower (3) y Bolstering Detonation (2) y Momentum Transfer (2) — requieren granada que dañe/mate; Ashes to Assets (3) — requiere bajas de granada. Magnitudes exactas de efectos: UNKNOWN (informe §6).

## 4. Estadísticas objetivo (v3 — con costes de fragmentos contabilizados)

Costes de stat del core de fragmentos: Empyrean **−10 Health** · Searing **+10 Class** · Mercy **+10 Health** · Torches **−10 Grenade** → neto: Class +10, Grenade −10, Health 0. Los mods de stat compensan: Grenade +25 de mods (casco +10, brazos +10, piernas +5); Class +20 de mods + Searing +10.

| Stat | Objetivo | Canales | Justificación |
| --- | --- | --- | --- |
| **Grenade** | **100** | Arquetipo (Grenadier-type) + mods (+25) + tuning + ghost | Escala **Hellion oficialmente** ("Hellion damage is scaled by the enhanced benefit of the Grenade stat") + regen de granada; absorbe el −10 de Torches |
| **Class** | **90–100** | Arquetipo + mods (+20) + Searing (+10) | Dive = curación + movilidad + Hellion + Bomber/Outreach/Distribution |
| **Melee** | **80–100** | Arquetipo + masterwork + tuning + ghost | Celestial Fire (scorch+prox) alimenta Induction/Strike/HH; lo devuelven Searing/Dawn Chorus/HR aéreo |
| **Weapons** | **60–80** | Arquetipo + tuning + ghost | +daño del arco (H-006 sin resolver — no maxear hasta verificar) |
| **Health** | **40–50** | Resto | Cubierto por restoration/granada/dive; Empyrean −10 y Mercy +10 se anulan |
| **Super** | **30–40** | Resto | Daybreak situacional |

Tuning socket T5 (+5 al tuned stat aleatorio o +1 a los tres más bajos). Rendimientos decrecientes sin cuantificar (declarado).

## 5. Funcionamiento — sinergias (v3, con fuentes)

**Motor del arco (oficial):** marca ≤3 (hip-fire) → detonación ADS (perfect-draw ↑daño) → cadenas → **bajas del arco**: Empyrean (extiende restoration/radiant) + Orbs (Siphon) + stun Overload + (si el objetivo estaba scorched por mortero/melee) Searing (melee+sprite). Con catalizador: refresco de marcas y ↑daño temporal (H-017).

**Economía Solar (oficial):** dive→Hellion (mortero scorch, escala con Grenade) + Celestial Fire (scorch) → Searing (melee+sprite) → Mercy (restoration) → Dawn Chorus (scorch/ignitions→melee) → Torches (melee→radiant) → +daño de arma → más bajas de arco.

**Regeneración por mods (oficial):** Celestial Fire daña→granada (Induction) + dive (Strike); Celestial Fire mata→Orbs (HH); dive→granada/melee/todo (Bomber/Outreach/Distribution); Orbs→energía (Restoration) + daño del arco (Surge). **Bajas aéreas del arco→melee (Heat Rises).**

**Curación por tres vías independientes:** (1) Healing Grenade: dome que cura al impacto + orbe de restoration (recogible); consumirla (HR) = ráfaga que cura aliados; (2) restoration de sprites (Mercy); (3) Phoenix Dive (restaura salud). Cuarta vía si variante Tempering (salud por bajas del arco).

**Economía de Orbs (corregida):** arco-primaria (Harmonic Siphon: bajas rápidas con arma Solar — el sniper cinético y el LFR Void NO cuentan) + melee-secundaria (Heavy Handed: Celestial Fire mata) + variantes (Wonder con ignitions; Speaker's Sight curando aliados; Power Preservation con Super). Consumo: Surge (+daño del arco con cargas) + Orbs of Restoration (energía). **El orbe de curación de Healing Grenade NO es un Orb of Power** (no alimenta Stacks/Surge/Restoration).

**Puntos de fallo del ciclo (calculados):** sin enemigos para scorch → Searing/Dawn Chorus se apagan (el arco sigue por Empyrean/Siphon); sin objetivos para el mortero (fase de jefe) → Hellion nulo (variante B o granada Fusion en config B); Firesprites fuera de alcance → Mercy nula (recogerlos en glide); dive en cooldown → mortero no disponible; Armor Charge decae (Surge requiere ≥1 carga: Siphon/HH la garantizan en combate).

## 6. Rotación de combate (v3 — direcciones corregidas)

1. **Inicio:** consume la granada en el aire (Heat Rises: vuelo + ráfaga que cura aliados) y planea marcando con hip-fire (3 objetivos por disparo).
2. **Primera sinergia:** detonación perfect-draw → cadena → **dive sobre el pack** (curación + mortero de Hellion empieza a scorchar) → Celestial Fire siembra más scorch → Searing dispara (melee+sprite).
3. **Mantenimiento:** recoge sprites en glide (Mercy); melee disponible→lanza Celestial Fire (Torches→radiant + Induction→granada + Strike→dive + HH→orbs si mata); granada curativa al equipo o consumida en aire; **bajas aéreas del arco→melee (HR)**.
4. **Recuperación:** dive→granada+melee+todo (Bomber/Outreach/Distribution); bajas de arco→Orbs→Surge (daño arco)+Restoration (energía)+Stacks (más cargas); bajas de arco→Empyrean (extiende).
5. **Si pierdes el ciclo:** dive (cura+mortero) reinicia; granada como red de seguridad; las marcas funcionan sin buffs (el arco no depende de nada).
6. **Resistentes:** detonación perfect-draw + Celestial Fire; el scorch del mortero trabaja mientras reposicionas.
7. **Jefe:** marcas para adds y control; Cataclysmic para DPS; sin adds el mortero no tiene objetivo (limitación declarada); Daybreak en fases con adds (ignitions→Dawn Chorus→melee).
8. **Campeones:** Overload → arco. Barrier → swap a Refurbished A499. Unstoppable → Daybreak/ignitions (limitación declarada).

## 7. Evaluación por contenido (estimaciones v3, justificadas)

- **Strikes/mundo/oleadas:** sobresaliente — cadenas + mortero + sprites + dive.
- **Mayores:** muy buena (detonación + scorch de habilidades + radiant).
- **GM/alta dificultad:** sólida con variantes (Speaker's Sight, resistencias modulables, concussive); sin prueba en juego — umbral de daño vs élites GM no cuantificado.
- **Dungeons/raids:** add-clear y supervivencia fuertes; DPS de jefe depende del heavy.
- **Solo:** autonomía alta (3 vías de curación independientes).
- **Coop:** radiant a aliados (Torches), ráfaga de consumo cura aliados (HR), restoration (granada/sprites), Orbs; variante Benevolence o config B amplifican el soporte.
- **PvP:** aplicable (marca 5s, castiga peeks, Tempering para AE); variante recomendada: Tempering por Mercy, Solace por Searing [S36 — comunidad].

## 8. Adquisición (ruta ordenada — sin cambios)

1. **Ticuu's Divination** — Kiosk (1 Exotic Cipher + 100k Glimmer + 200 Datalattice + 1 Ascendant Shard [S32 — comunidad]). Sin expansión.
2. **Catalizador** — quest histórica "Points Piercing Forever" (Banshee-44) [S33 — histórico]; **H-017 sin verificar**. Funciona sin él.
3. **Dawn Chorus** — exótico de mundo/focusing Rahool [S35 — comunidad].
4. **Refurbished A499** — Renegades → requiere Renegades.
5. **Bushido 4p** — Pinnacle Ops [S38/S20 — comunidad]; T4/T5 recomendado (11 energía; T5 añade tuning).
6. **Cataclysmic** — Vow of the Disciple o cualquier LFR Precision del pool.
7. Solar: kit base para todos. Nada esencial es `UNAVAILABLE`. Mods: desbloqueo por Guardian Ranks (S42).

## 9. Variantes (v3 — A/B de aspectos incluido)

- **CONFIG B — Touch of Flame + Heat Rises (variante de soporte/supervivencia, documentada):** pierde el mortero (add-clear y fuente de scorch pasiva); gana el texto oficial de ToF: "Healing Grenade: Improves the strength of cure and restoration effects applied. **Consuming a Healing Grenade with Heat Rises also applies restoration to nearby allies.**" + mejoras de granadas Solar (lava persistente), Firebolt (más objetivos) y **Fusion (doble explosión — granada de daño viable aquí sí con ToF)**. Bucle: granada→dome potenciado / consumo→restoration aliados+vuelo; scorch solo de Celestial Fire→Searing más lento. Recomendada para: soporte puro en fireteam, fases sin adds, máximo auto-sostenimiento con Speaker's Sight (doble exótico de curación no posible — el casco es uno; Speaker's Sight sustituye a Dawn Chorus y pierde el motor de melee). Fragmentos sugeridos en B: mantener core o Torches→Benevolence (cooperativo, −10 Grenade).
- **Supervivencia máxima (GM/solo):** casco → **Speaker's Sight** (oficial: "Healing grenades spawn a Restorative Turret. Healing allies occasionally spawns an Orb of Power") — gana torreta+orbes, pierde el motor de melee de Dawn Chorus; añadir Concussive Dampener/Emergency Reinforcement en pecho.
- **PvP/aérea:** fragmentos Tempering (−10 Class: compensar con mod/tuning) + Solace; melee Incinerator Snap; Solar Targeting en casco; draw sin cambios.
- **Dive/ignition-heavy:** Char por Searing (+10 Grenade; ignitions propagan scorch) + Wonder (orbs por ignitions) + Blistering (grenade energy por ignitions) — dependen de H-021 (ignitions del mortero) o de Daybreak.
- **Cooperativa/soporte:** Benevolence por Searing (−10 Grenade) o config B.
- **DPS de jefe:** granada Fusion **solo en config B** (ToF: doble explosión) o Solar; heavy LFR; mantener marcas para adds.

## 10. Limitaciones (v3)

1. **Aspectos: solo 2** — elegir Hellion+Heat Rises EXCLUYE Touch of Flame (y viceversa). Toda variante de granada con ToF implica perder el mortero.
2. **Mods muertos con Healing Grenade** (sin daño): Firepower, Momentum Transfer, Bolstering Detonation, Ashes to Assets — documentados para no reutilizarlos.
3. **Unstoppable sin cobertura fiable** (ignitions dependen de Super/mortero H-021) — v1 sobreafirmaba.
4. **DPS de jefe modesto con el arco** (por diseño del arma) — heavy obligado.
5. **Barrera requiere swap** (A499).
6. **H-015 sin verificar (probablemente falsa):** el arco no alimenta directamente Searing/Dawn Chorus; el scorch viene de habilidades. **H-016/H-020/H-021 abiertas.**
7. **Marcas ≤3 por disparo**; cadenas requieren proximidad; draw 567 ms fijo (mods de arco deprecados).
8. **Magnitudes de mods UNKNOWN** (% exactos, stacking por hit, tope de Armor Charge, decay) — textos oficiales sin números; todo el ciclo pendiente de prueba en juego (protocolo: informe §8).
9. La clasificación de **Celestial Fire como "powered melee"** para efectos de mods (Heavy Handed/Focusing Strike/Impact Induction) es consenso comunitario (los textos de mods no listan habilidades por nombre) — cubierto por el protocolo §8.6b (matar con Celestial Fire → ¿Orb?).

## 11. Validación por componente (v3)

| Componente | Nivel |
| --- | --- |
| Kit Ticuu's (marca/detonación/cadena/catalizador) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Hellion, Heat Rises, Touch of Flame (texto y exclusión), Phoenix Dive, Daybreak, Healing Grenade (base), Celestial Fire | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` (textos verbatim esta sesión) |
| Dawn Chorus "Rites of Ember" | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` (plug del socket) |
| 4 Embers core + alternativas (con costes de stat) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Mods: textos de efecto y ranuras | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` (perks de plugs + whitelists de sockets) |
| Mods: costes vigentes | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` + corroboración S42/S43 (magnitudes UNKNOWN) |
| Legalidad simultánea (ranuras+energía) | `THEORETICALLY_VALIDATED` (comprobada pieza a pieza; pendiente confirmación en juego) |
| Bushido 2p/4p textos y legalidad 4p+exótico | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Refurbished A499 Barrier | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Cobertura Overload (arco) / Unstoppable (verbo Ignition) | `VERIFIED_FROM_OFFICIAL_DATA` (notas 9.7.0) |
| Números de daño de Ticuu's (295/5,5 m) | `COMMUNITY_REPORTED` [S31] |
| H-015 (scorch de detonaciones) | `HYPOTHESIS` (probablemente falsa) |
| H-016 (dive→Hellion) | `THEORETICALLY_VALIDATED` (texto) |
| H-017 (quest catalizador) | `HYPOTHESIS/UNKNOWN` |
| H-018 (Firesprite base) | `HYPOTHESIS` (nota: sprites = elemental pickup para Elemental Charge, oficial) |
| H-019 (sidearm Adaptive Burst→Barrier) | `HYPOTHESIS` |
| H-020 (procs por hit de Celestial Fire) | `HYPOTHESIS` (nueva — informe §8.4) |
| H-021 (ignitions del mortero de Hellion) | `HYPOTHESIS` (nueva — informe §8.5) |
| Rendimiento real del ciclo | **PENDIENTE DE PRUEBA EN JUEGO** |

### Puntuaciones (estimaciones; Δ vs v2 justificado)

| Dimensión | v3 | Δ | Justificación |
| --- | --- | --- | --- |
| Movilidad | 7.5 | = | dive/glide/Heat Rises sin cambios |
| Diversión | 8.5 | = | el loop es el mismo con economía ahora real |
| Daño | 7 | = | sin cambios de kit de daño; Surge vigente |
| Supervivencia | 8.5 | = | v2 nunca tuvo realmente la restoration de ToF (era incompatibilidad); la curación real es la misma |
| Limpieza | 8.5 | = | mortero intacto |
| Regeneración | **9.0** | **+0.5** | cada canal de regen está ahora respaldado por texto oficial (en v2, 2 mods y 1 sinergia eran ficticios); dive con triple valor (Bomber/Outreach/Distribution) |
| Versatilidad | 8.5 | = | variantes B y por contenido documentadas |
| Contenido difícil | 7 | = | swaps de resistencia documentados; sin prueba en juego |

## 12. Historial de revisiones

- **v1 (BUILD-001, 2026-12-26):** propuesta inicial. Asumía H-015 y recomendaciones genéricas de mods.
- **v2 (VALIDATION-001, 2026-12-26):** ciclo re-basado sin H-015 (probablemente falsa); melee/secundaria definidos; mods completos con costes (algunos legados, detectados en v3); A/B de fragmentos y exóticos; cobertura de Champions corregida; protocolos de prueba. **Errores heredados a v3: 3 aspectos contabilizados, direcciones de mods de brazos invertidas, Stacks on Stacks en class item, "orbs 100% bow-driven" inconsistente.**
- **v3 (VALIDATION-002, 2026-12-26):** corrección de las 4 incompatibilidades + optimización. Tabla de cambios:

| Cambio v2 → v3 | Justificación | Fuente |
| --- | --- | --- |
| Aspectos: Hellion + Heat Rises (Touch of Flame excluido y documentado como variante B) | 3 aspectos para 2 ranuras; sin ToF no hay mejoras de granada ni restoration por consumo | Manifest; S37 |
| Granada Healing Grenade: solo efectos base; consumo con HR = ráfaga de curación (HR) — ya no se atribuye a ToF | Texto oficial de HR y ToF separados | Manifest (3439133383 / 1325324426) |
| Brazos: Firepower + Impact Induction (dirección errónea) → **Impact Induction + Focusing Strike + Heavy Handed** | Firepower/Momentum Transfer muertos con granada sin daño; Celestial Fire alimenta granada/dive/orbs | Manifest (perks) |
| Stacks on Stacks: class item → **piernas**; coste 1 → **4** | plugCategory `v2_legs`; plug coste 1 = legado | Manifest + S42/S43 |
| Class item: añadidos **Bomber + Outreach + Distribution** | dive→granada/melee/todo (oficial); v2 no tenía mods de class item válidos | Manifest (perks) |
| Costes de todos los mods corregidos a vigentes | Plugs legados vs vigentes (Surge 3, Restoration 2, Solar Res 2, Sniper DR 3, Siphon 1) | S42 (contrasted con notas oficiales) + S43 |
| Economía de Orbs: "100% arco" → arco-primaria + melee-secundaria (HH); orbe de curación ≠ Orb of Power | Consistencia con mods equipados | Manifest |
| Stats: costes de fragmentos contabilizados (Torches −10 Grenade…); compensación con +25 Grenade de mods | investmentStats de fragmentos | Manifest |
| Ciclo: añadido "bajas aéreas del arco→melee (HR)" y dive triple valor | Texto oficial de Heat Rises omitido en v2 | Manifest |
| Puntuación Regeneración 8.5→9.0 (estimación); resto = | Economía de regen ahora 100% respaldada | — |
| Protocolos: añadidos H-020/H-021 y test de mods | Verificación pendiente del usuario | — |

## 13. Fuentes

[S01 notas 9.7.0 lectura directa] · [MANIFEST bnet.66137: textos verbatim de subclase/intrínsecos/perks de mods/whitelists de sockets/investmentStats de fragmentos — extraídos esta sesión (VALIDATION-002)] · [S31 light.gg Ticuu's] · [S32 ProGameTalk] · [S33 GameSpot histórico] · [S35 Onlyfarms] · [S36 r/CrucibleGuidebook] · [S37 foros Bungie.net (2 aspectos)] · [S38/S38b GamingProMax mods/sets] · [S40 builders.gg] · [S41 r/destiny2 (propuesta 2022)] · [S42 FullBoosts Armor Mods Guide nov-2026 (costes vigentes, energía 10/11, sockets 1+3, contrasted con notas oficiales)] · [S43 Bungie TWID 10-jul-2025 (precios de stat mods, Font, Recuperación)]. Detalle: `sources/SOURCES.md`.
