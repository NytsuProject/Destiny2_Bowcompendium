# B002 — "Flama Causal" · Warlock Solar · Ticuu's Divination (Mark & Detonate)

- **v2 — VALIDATION-001 (2026-12-26).** Validación profunda aplicada (informe: `audit/VALIDATION-001_B002_REPORT.md`). Cambios v1→v2 al final del documento. **No probada en juego**; etiquetas por componente.
- **Sandbox:** 9.7.0.6 · **Manifest:** `bnet.66137` (re-verificado en esta sesión)
- **Modalidad:** PvE versátil (prioridad), aplicable a PvP con ajustes menores
- **Filosofía:** movilidad aérea, el arco como arma protagonista (marca, detona, mata), curación continua por tres vías, regeneración de habilidades por cuatro vías — con el ciclo **re-basado para no depender de hipótesis sin verificar**.

---

## 1. Concepto (v2 — corregido)

**Warlock Solar (Dawnblade) + Ticuu's Divination + Dawn Chorus + Bushido 4p.**

El build opera con **dos economías que se refuerzan** (corrección central de la validación):

- **Economía del ARCO (oficial):** hip-fire de Ticuu's marca ≤3 objetivos → flecha ADS detona las marcas → cadenas entre marcados → **bajas del arco** extienden restoration/radiant (Ember of Empyrean), generan Orbs (Harmonic Siphon) y (variante Tempering) salud/AE/sprites. El arco también aturde **Overload** por arquetipo.
- **Economía SOLAR de habilidades (oficial):** el scorch llega de **Celestial Fire (melee, scorch oficial), granadas (Solar/Firebolt/Fusion — scorch oficial), el mortero de Hellion (dive/rift — scorch oficial) y Daybreak+Dawn Chorus (ignitions)** → Ember of Searing (melee + sprite) y Dawn Chorus (energía de melee por daño de scorch) → Ember of Torches (radiant) → +daño de arma → más bajas de arco.

⚠️ **H-015 (las detonaciones aplican scorch) sigue SIN VERIFICAR y con evidencia en contra** (informe §2). v1 la asumía; v2 no depende de ella. Si una prueba futura la confirma, el arco pasa a alimentar directamente Searing/Dawn Chorus y la build gana coherencia; si es falsa, todo lo anterior sigue funcionando tal cual.

## 2. Por qué fue elegida (comparación de candidatas — sin cambios)

Se compararon 5 configuraciones con enfoques mecánicos distintos (v1, BUILD-001): A. Warlock Solar Ticuu's+Dawn Chorus ✔ · B. Titan Strand Wish-Keeper+Oathkeeper · C. Hunter Void Le Monarque · D. Hunter Arc Trinity+Lucky Raspberry · E. Void híbrida arco legendario+Buried Bloodline. La ganadora sigue siendo A por: (1) kit del arco más completo (marca/detona/cadena/stun Overload), (2) bucle de supervivencia que las bajas del arco cierran (Empyrean oficial), (3) adquisición fácil, (4) base reutilizable en PvP. La validación confirmó que ninguna de las descartadas supera a A en versatilidad, aunque B (Wish-Keeper) sigue siendo el mejor runner-up para otro estilo.

## 3. Equipamiento completo (v2)

| Slot | Ítem | Configuración | Fuente/estado |
| --- | --- | --- | --- |
| Energía (principal) | **Ticuu's Divination** (Exótico, Solar, Lightweight, **draw 567 ms** — Manifest; el "612 ms" de Destinypedia es histórico) | Sacred Flame + Causality Arrows; **catalizador Causality Quiver** (texto oficial; obtención H-017 sin verificar) | Kiosk "Exotic Archive" → `AVAILABLE_WITH_REQUIREMENTS` [S32] |
| Cinética (secundaria) | **Refurbished A499** (sniper cinético, Renegades) — intrínseco oficial **"Disruption [Shield-Piercing] — Strong against Barrier Champions"** | Cobertura Barrier + daño preciso | Renegades → `AVAILABLE_WITH_REQUIREMENTS` |
| Pesada | **Cataclysmic** (LFR Precision, Void) — craftable; rolls: Focused Fury (25% oficial) / Bait and Switch (comunidad) | DPS de jefe | Vow of the Disciple (Witch Queen) → `AVAILABLE_WITH_REQUIREMENTS` |
| Exótico (casco) | **Dawn Chorus** — Rites of Ember (oficial) | Motor de melee por daño de scorch + Daybreak ignites | Exótico de mundo/focusing → `AVAILABLE` |
| 4 piezas | **Bushido** (brazos+pecho+piernas+class item) → **4p** | 2p Iaido (cura por bajas con draw fresco) + 4p Unfaltering Focus (−daño entrante por bajas de arco, extensible) | Pinnacle Ops [S38/S20 — comunidad] → `AVAILABLE_WITH_REQUIREMENTS` |
| Arquetipos armadura | Grenade/Melee/Class altos | Ghost mods orientan (1-in-2 [S38b]) | Farming → `AVAILABLE` |

### Subclase (Solar — Dawnblade)

| Componente | Elección | Texto oficial (Manifest) |
| --- | --- | --- |
| Super | **Daybreak** | "Weave Solar Light into blades…" + Dawn Chorus: proyectiles **encienden** al impacto |
| Aspecto 1 | **Hellion** | Habilidad de clase → mortero con **scorch**; escala con stat **Grenade** |
| Aspecto 2 | **Heat Rises** | Disparar/melee/granada en glide; consumir granada → ráfaga de curación |
| Fragmento 1 | **Ember of Empyrean** | Bajas de arma/ability Solar extienden restoration y radiant |
| Fragmento 2 | **Ember of Searing** | Bajas de scorched → melee + Firesprite |
| Fragmento 3 | **Ember of Mercy** | Firesprite → restoration |
| Fragmento 4 | **Ember of Torches** | Powered melee → radiant (ti+aliados) |
| Granada | **Healing Grenade** | Cura + orbe de restoration; **Touch of Flame: consumirla con Heat Rises aplica restoration a aliados** (oficial) |
| Melee | **Celestial Fire** (v2: definido) | "3 explosiones espirales, **scorching targets with each hit**" (oficial) — a distancia. Alternativa: Incinerator Snap (abanico scorch, close-range) |
| Clase | **Phoenix Dive** | Descenso + restaura salud; con Daybreak: explosión + Super; activa Hellion (H-016) |
| Salto | Glide + Heat Rises | Oficial |

**A/B de fragmentos evaluados (texto oficial, decisión en informe §6):** Tempering (variante PvP/aérea: salud ×3 + AE + sprites por bajas del arco), Char (dive/Daybreak-heavy, +10 Grenade), Singeing (movilidad/dive), Benevolence (cooperativo). El core se mantiene: Empyrean+Searing+Mercy+Torches — ahora justificado SIN H-015.

### Mods (v2 — completa, costes del Manifest; efectos COMMUNITY_REPORTED [S38/S40])

| Pieza | Mod | Coste | Efecto |
| --- | --- | --- | --- |
| Casco | Harmonic Siphon | 1 | Bajas rápidas con arma Solar → Orbs |
| Brazos | Firepower (minor) | 1 | Bajas de granada → Orb |
| Brazos | Impact Induction (major) | 2 | Daño de granada → energía de melee |
| Pecho | Solar Resistance (minor) | 1 | −daño Solar |
| Pecho | Sniper Damage Resistance (minor) | 1 | −daño de sniper (swap por contenido: Melee DR) |
| Piernas | Solar Weapon Surge (minor) | 1 | Orb → Armor Charge → +daño de arma Solar (arco) |
| Piernas | Orbs of Restoration (minor) | 1 | Orb → energía de habilidades |
| Class item | Stacks on Stacks | 1 | Orb → +1 Armor Charge (legalidad de slot en class item: verificar) |

**Nota de mods:** Bow Targeting/Dexterity/Reserves, Recuperation clásico, Bomber e Insulation están **deprecados** (Manifest). Efectos de los mods modernos: los costes/slots son del Manifest; los efectos de S38/S40 son COMMUNITY_REPORTED (descripciones vacías en el dump).

## 4. Estadísticas objetivo (v2)

| Stat | Objetivo | Justificación |
| --- | --- | --- |
| **Grenade** | **100** | Escala Hellion oficialmente + Touch of Flame + granadas scorch (Searing) |
| **Class** | 90–100 | Dive = botón de curación/movilidad/Hellion |
| **Melee** | 80–100 | Celestial Fire (scorch) + Torches; Dawn Chorus/Searing lo devuelven |
| **Weapons** | 60–80 | +daño del arco (H-006 sin resolver — no maxear hasta verificar) |
| **Health** | 40–50 | Cubierto por restoration/granada/dive |
| **Super** | 30–40 | Daybreak situacional |

Tuning socket T5 (−5/+5) para cerrar objetivos. Rendimientos decrecientes sin cuantificar (declarado).

## 5. Funcionamiento — sinergias (v2, con fuentes)

**Motor del arco (oficial):** marca ≤3 (hip-fire) → detonación ADS (perfect-draw ↑daño) → cadenas entre marcados y explosión al morir de marcado → **bajas del arco**: Empyrean (extiende restoration/radiant) + Orbs (Siphon) + stun Overload (arquetipo). Con catalizador: refresco de marcas y ↑daño temporal (H-017 para obtención).

**Economía Solar (oficial):** Celestial Fire/granada/mortero siembran scorch → Searing (melee+sprite) → sprite→restoration (Mercy) → Dawn Chorus (daño de scorch→melee) → Torches (melee→radiant) → +daño de arma → más bajas → Empyrean extiende todo.

**Curación por tres vías independientes:** (1) Healing Grenade (+Touch of Flame), (2) restoration de sprites (Mercy), (3) Phoenix Dive. Cuarta vía si variante Tempering (salud por bajas).

**Economía de Orbs (bow-driven):** bajas de arco → Siphon → Orbs → Surge (+daño arco) + Stacks (+charge) + Restoration (energía). Ver informe §9.

**Puntos de fallo del ciclo (calculados):** sin enemigos cercanos para sprites → restoration cae a granada/dive; sin scorch (todo muerto de un tiro) → Searing/Dawn Chorus se apagan (el arco sigue por Empyrean); Firesprites fuera de alcance → Mercy nula (mejora: recogerlos en glide); dive en cooldown → mortero no disponible (granada sustituye).

## 6. Rotación de combate (v2)

1. **Inicio:** acércate planeando marcando con hip-fire (3 objetivos por disparo).
2. **Primera sinergia:** detonación perfect-draw → cadena → Celestial Fire siembra más scorch → Searing dispara.
3. **Mantenimiento:** recoge sprites en glide (Mercy); melee cuando esté (Torches→radiant); granada curativa al equipo o consumida en aire (Heat Rises+Touch of Flame→restoration aliados); dive sobre grupos (curación+mortero).
4. **Recuperación:** granada daña→melee (Impact Induction); scorch daña→melee (Dawn Chorus); bajas de arco→Orbs→Surge+Restoration; bajas de arco→Empyrean (extiende).
5. **Si pierdes el ciclo:** dive (cura+mortero) reinicia; granada como red de seguridad; marcas siguen funcionando sin buffs (el arco no depende de nada).
6. **Resistentes:** detonación perfect-draw + Celestial Fire + granada; el DoT de scorch trabaja mientras reposicionas.
7. **Jefe:** marcas para adds y control; Cataclysmic para DPS; Daybreak en fases con adds (ignitions→Dawn Chorus→melee).
8. **Campeones:** Overload → arco (aturde al golpear). Barrier → swap a Refurbished A499. Unstoppable → Daybreak/ignitions (limitación declarada).

## 7. Evaluación por contenido (estimaciones v2, justificadas)

- **Strikes/mundo/oleadas:** sobresaliente — cadenas + sprites + dive.
- **Mayores:** muy buena (detonación + scorch de habilidades + radiant).
- **GM/alta dificultad:** sólida con variantes (Speaker's Sight para supervivencia, resistencias modulables); sin prueba en juego — Umbral de daño vs élites GM no cuantificado.
- **Dungeons/raids:** add-clear y supervivencia fuertes; DPS de jefe depende del heavy.
- **Solo:** autonomía alta (3 vías de curación; todas funcionan sin fireteam).
- **Coop:** radiant a aliados (Torches), restoration (granada/sprites), Orbs; variante Benevolence amplifica el rol de soporte.
- **PvP:** aplicable (marca 5s, castiga peeks, Tempering para AE); variante recomendada: Tempering por Mercy, Solace por Searing [S36 — comunidad].

## 8. Adquisición (ruta ordenada)

1. **Ticuu's Divination** — Kiosk (1 Exotic Cipher + 100k Glimmer + 200 Datalattice + 1 Ascendant Shard [S32 — comunidad]). Sin expansión.
2. **Catalizador** — quest histórica "Points Piercing Forever" (Banshee-44) [S33 — histórico]; **H-017 sin verificar**. Funciona sin él (pierde refresco de marcas y buff).
3. **Dawn Chorus** — exótico de mundo/focusing Rahool [S35 — comunidad].
4. **Refurbished A499** — Renegades (actividades/world pool del ciclo; verificar pool exacto en juego) → requiere Renegades.
5. **Bushido 4p** — Pinnacle Ops [S38/S20 — comunidad] (grind).
6. **Cataclysmic** — Vow of the Disciple (Witch Queen) o cualquier LFR Precision del pool.
7. Solar: kit base para todos. Nada esencial es `UNAVAILABLE`.

## 9. Variantes

- **Supervivencia máxima (GM/solo):** casco → **Speaker's Sight** (oficial: "Healing grenades spawn a Restorative Turret. Healing allies occasionally spawns an Orb of Power") + Solar/Sniper Resistance + Tempering→? (mantener Mercy) — pierde el motor de melee de Dawn Chorus; gana torreta de curación.
- **PvP/aérea:** fragmentos Tempering (AE/salud por bajas) + Solace; melee Incinerator Snap; mods defensivos; draw sin cambios.
- **Daybreak/dive-heavy:** Char por Searing (ignitions propagan scorch; +10 Grenade), Blistering opcional; Super más presente.
- **Cooperativa/soporte:** Benevolence por Searing (aplicar radiant/restoration a aliados acelera habilidades).
- **DPS de jefe:** granada Fusion (Touch of Flame: doble explosión) o Solar; heavy LFR; mantener marcas para adds.

## 10. Limitaciones (v2)

1. **Unstoppable sin cobertura fiable** (ignitions dependen de Super/detonaciones externas) — v1 sobreafirmaba.
2. **DPS de jefe modesto con el arco** (por diseño del arma) — heavy obligado.
3. **Barrera requiere swap** (A499) — no cubierta por el arco.
4. **H-015 sin verificar (probablemente falsa):** el arco no alimenta directamente Searing/Dawn Chorus; el scorch viene de habilidades.
5. **Marcas ≤3 por disparo**; cadenas requieren proximidad.
6. **Draw 567 ms fijo** (mods de arco deprecados).
7. **Sin datos de daño absoluto** (295 PvE por detonación = light.gg [S31]); números de mods COMMUNITY_REPORTED.
8. **Todo el ciclo pendiente de prueba en juego** (protocolo: informe §10).

## 11. Validación por componente (v2)

| Componente | Nivel |
| --- | --- |
| Kit Ticuu's (marca/detonación/cadena/catalizador) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Dawn Chorus, Hellion, Heat Rises, Phoenix Dive, Daybreak, Touch of Flame, Healing Grenade, Celestial Fire | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| 4 Embers core + alternativas (Tempering/Char/Singeing/Benevolence/…) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Bushido 2p/4p textos y legalidad 4p+exótico | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` |
| Mods (nombres/costes/slots) | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`; efectos `COMMUNITY_REPORTED` |
| Refurbished A499 Barrier | `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` (intrínseco) |
| Cobertura Overload (arco) / Unstoppable (verbo Ignition) | `VERIFIED_FROM_OFFICIAL_DATA` (notas 9.7.0) |
| Números de daño de Ticuu's (295/5,5 m) | `COMMUNITY_REPORTED` [S31] |
| H-015 (scorch de detonaciones) | `HYPOTHESIS` (probablemente falsa — informe §2) |
| H-016 (dive→Hellion) | `THEORETICALLY_VALIDATED` (texto) |
| H-017 (quest catalizador) | `HYPOTHESIS/UNKNOWN` |
| H-018 (Firesprite base sin Mercy) | `HYPOTHESIS` |
| H-006 (stat Weapons tramos) | `HYPOTHESIS/COMMUNITY_REPORTED` |
| Rendimiento real del ciclo | **PENDIENTE DE PRUEBA EN JUEGO** |

### Puntuaciones (estimaciones; Δ vs v1 justificado en el informe)

| Dimensión | v2 | Δ | Justificación |
| --- | --- | --- | --- |
| Movilidad | 7.5 | = | dive/glide/Heat Rises; sin cambios |
| Diversión | 8.5 | −0.5 | el loop pierde la coherencia "todo sale del arco" hasta verificar H-015 |
| Daño | 7 | −0.5 | detonaciones no escalan con scorch (sin H-015) |
| Supervivencia | 8.5 | = | 3 vías de curación + Bushido |
| Limpieza | 8.5 | −0.5 | cadenas intactas; sin scorch-del-arco |
| Regeneración | 8.5 | = | 4 vías + economía de Orbs |
| Versatilidad | 8.5 | = | variantes documentadas |
| Contenido difícil | 7 | +0.5 | Speaker's Sight/resistencias/Barrier sniper ahora explícitos |

## 12. Historial de revisiones

- **v1 (BUILD-001, 2026-12-26):** propuesta inicial. Asumía H-015 (detonaciones→scorch) y recomendaciones genéricas de mods.
- **v2 (VALIDATION-001, 2026-12-26):** ciclo re-basado sin H-015 (probablemente falsa); melee definido (Celestial Fire, oficial); secundaria definida (Refurbished A499, Barrier oficial); mods completos con costes (Manifest); A/B de fragmentos y exóticos documentado; cobertura de Champions corregida; protocolos de prueba añadidos; puntuaciones re-ajustadas. Veredicto: **SE MANTIENE como principal; no se crea B003.**

## 13. Fuentes

[S01 notas 9.7.0 lectura directa] · [MANIFEST bnet.66137: textos de subclase/intrínsecos/mods/plugs — extraídos esta sesión] · [S31 light.gg Ticuu's] · [S32 ProGameTalk] · [S33 GameSpot histórico] · [S35 Onlyfarms] · [S36 r/CrucibleGuidebook] · [S37 foros Bungie.net] · [S38/S38b GamingProMax mods/sets] · [S40 builders.gg Ticuu's Titan build (era MoT) — fuente de efecto de mods Armor Charge, COMMUNITY_REPORTED] · [S41 r/destiny2 "Ticcu's Solar Integration" (2022) — PROPOSICIÓN de rework, explícitamente NO mecánica vigente; usada como evidencia en contra de H-015]. Detalle: `sources/SOURCES.md`.
