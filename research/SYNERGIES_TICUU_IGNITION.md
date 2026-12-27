# Sinergias: Ticuu's Divination × Solar Warlock — motor "Marca y Detona" (B002)

**v2 — VALIDATION-001 (2026-12-26).** Versión corregida del documento v1 (BUILD-001). El cambio central: **el ciclo ya NO asume H-015** (scorch de las detonaciones), que quedó como hipótesis con evidencia en contra. `builds/B002_TICUU_SOLAR_WARLOCK.md` es la referencia operativa.

## 1. Textos oficiales verificados (Manifest `bnet.66137`)

- **Sacred Flame (plug de Ticuu's, hash 3239299468):** "Hipfiring this weapon fires multiple tracking projectiles. Targets marked by these projectiles explode upon death, or when struck by another Sacred Flame's explosion."
  - ⚠️ Existe un plug HOMÓNIMO (hash 3034060702: "Powered heavy attacks mark nearby targets… Light attack detonates") de otra arma — resuelto y cerrado (era la discrepancia de AUDIT-001).
- **Causality Arrows:** "Arrows fired while aiming down sights cause Sacred Flames to instantly detonate. Precision hits with perfectly drawn arrows increase the power of this detonation."
- **Causality Quiver (catalizador):** "Perfectly drawn arrows that detonate Sacred Flames increase arrow damage. Striking targets unaffected by Sacred Flame instead refreshes Causality Arrows' duration."
- **Rites of Ember (Dawn Chorus):** "Your Daybreak projectiles ignite targets on impact. Your Scorch deals additional damage, and builds to more powerful Ignitions. Dealing damage with Scorch or Ignitions grants melee energy."
- **Hellion:** mortero de la habilidad de clase con scorch; escala con stat Grenade.
- **Heat Rises:** disparar/melee/granada en glide; consumir granada → curación.
- **Phoenix Dive:** descenso + restaurar salud; con Daybreak: explosión + Super.
- **Melees Solar Warlock (oficial):** Celestial Fire ("…scorching targets with each hit") · Incinerator Snap ("…explode and scorch targets").
- **Granadas (oficial):** Solar ("continuously damages and scorches") · Fusion ("moderately scorching") · Firebolt ("slightly scorches") · Healing (cura + orbe de restoration).
- **Embers core:** Empyrean (bajas arma Solar → extienden restoration/radiant) · Searing (bajas scorched → melee + Firesprite) · Mercy (sprite → restoration) · Torches (melee → radiant).
- **Embers alternativos:** Tempering (bajas arma Solar → salud ×3 + AE + Firesprite) · Char (ignitions → scorch) · Singeing (scorch → habilidad de clase) · Benevolence (aplicar buffs a aliados → regen) · Solace/Blistering/Wonder/Combustion/Resolve/Beams (textos completos en el informe de validación).

## 2. El ciclo v2 (grafo corregido — dos economías)

```
        ECONOMÍA DEL ARCO (oficial)                     ECONOMÍA SOLAR DE HABILIDADES (oficial)
 ┌──────────────────────────────────────────┐    ┌──────────────────────────────────────────────┐
 │ hip-fire marca ≤3 ─► ADS detona ─► cadena │    │ Celestial Fire ──scorch──┐                   │
 │        ▲                        │        │    │ granada (Solar/Fusion/…)─┤                   │
 │        │              bajas del ARCO      │    │ mortero Hellion (dive) ──┤                   │
 │  Heat Rises (glide)   ├─► Empyrean: extiende resto/radiant  │ Daybreak+D.Chorus ──ignition┘
 │                       ├─► Harmonic Siphon → Orbs            ▼                    │
 │  stun Overload (arquetipo)  ├─► (variante) Tempering:    Searing: melee+sprite      │
 └─────────────────────────────┘        salud+AE+sprites    Mercy: sprite→restoration    │
              ▲                                            Dawn Chorus: scorch→melee ────┤
              └────────────────── radiant (Torches) ◄──── melee ◄─────────────────────────┘
```

- **Sinergia directa arco↔build verificada:** bajas del arco → Empyrean (extiende los buffs que la economía Solar produce) y → Orbs (Siphon→Surge/Stacks/Restoration).
- **Sinergia NO demostrada:** detonaciones → scorch (H-015, probablemente falsa — ver informe). El scorch proviene de habilidades (oficial).

## 3. Cobertura de Campeones (v2)

- **Overload:** Ticuu's (Lightweight → stun al golpear). Oficial.
- **Barrier:** swap a **Refurbished A499** (sniper cinético Renegades — intrínseco oficial "Disruption [Shield-Piercing]"). Alternativa: sidearm "Adaptive Burst" (Mykel's Reverence — H-019 sin confirmar).
- **Unstoppable:** verbo Ignition (oficial) — en B002 las ignitions están en Daybreak (Dawn Chorus) y detonaciones externas; cobertura débil sin Super. Limitación declarada.

## 4. Hipótesis vinculadas (estado)

- **H-015:** HYPOTHESIS, evidencia en contra (la única afirmación de scorch es una propuesta de rework de 2022 [S41]).
- **H-016:** THEORETICALLY_VALIDATED (texto). Test §10.2 del informe.
- **H-017:** UNKNOWN (quest del catalizador).
- **H-018 (nueva):** efecto base de Firesprite sin Mercy.
- **H-019 (nueva):** Barrier de sidearms "Adaptive Burst".

## 5. Riesgos (autocrítica v2)

1. La identidad "todo sale del arco" se debilita si H-015 se confirma falsa — la build funciona igual pero el arco no siembra scorch.
2. Unstoppable sin Super = cobertura de campeones incompleta (3/3 solo con swaps).
3. Todos los números de daño siguen siendo COMMUNITY_REPORTED; DPS absoluto sin cuantificar.
4. Nada probado en juego por el lab — protocolos definidos en `audit/VALIDATION-001_B002_REPORT.md` §10.
