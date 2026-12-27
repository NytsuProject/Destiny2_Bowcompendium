# Sinergias: Ticuu's Divination × Solar Warlock — motor "Marca y Detona" (B002)

**v3 — VALIDATION-002 (2026-12-26).** Corrección mecánica sobre v2: configuración de aspectos coherente (Hellion + Heat Rises; Touch of Flame excluido y documentado como variante B), direcciones de regeneración de mods corregidas, Stacks on Stacks en piernas, economía de Orbs real. `builds/B002_TICUU_SOLAR_WARLOCK.md` (v3) es la referencia operativa; detalle completo en `audit/VALIDATION-002_B002_REPORT.md`.

## 1. Textos oficiales verificados (Manifest `bnet.66137`, verbatim)

- **Sacred Flame (plug de Ticuu's, hash 3239299468):** "Hipfiring this weapon fires multiple tracking projectiles. Targets marked by these projectiles explode upon death, or when struck by another Sacred Flame's explosion."
- **Causality Arrows:** "Arrows fired while aiming down sights cause Sacred Flames to instantly detonate. Precision hits with perfectly drawn arrows increase the power of this detonation."
- **Causality Quiver (catalizador):** "Perfectly drawn arrows that detonate Sacred Flames increase arrow damage. Striking targets unaffected by Sacred Flame instead refreshes Causality Arrows' duration."
- **Rites of Ember (Dawn Chorus):** "Your Daybreak projectiles ignite targets on impact. Your Scorch deals additional damage, and builds to more powerful Ignitions. Dealing damage with Scorch or Ignitions grants melee energy."
- **Hellion (1821367741):** "Activate your class ability to summon a [Solar] Solar mortar that lobs flaming projectiles at distant targets. Targets damaged by the mortar are scorched. Hellion damage is scaled by the enhanced benefit of the Grenade stat."
- **Heat Rises (3439133383):** "You can fire weapons, melee, and throw grenades while gliding. [Grenade]: Hold to consume your grenade, gaining Heat Rises and releasing a burst of healing energy that cures nearby allies. The strength of the burst is increased when a Healing Grenade is consumed. **Final blows while airborne increase the duration of Heat Rises and grant melee energy.**"
- **Touch of Flame (1325324426) — NO equipado (3er aspecto):** "Healing Grenade: Improves the strength of cure and restoration effects applied. Consuming a Healing Grenade with Heat Rises also applies restoration to nearby allies. Solar Grenade: … blobs of lava… Firebolt: … Fusion: Explodes twice." → solo activo en la variante B.
- **Healing Grenade (base):** "A grenade that cures allies on impact and creates an Orb of benevolent Solar Light, granting restoration to allies when picked up." — **sin daño: no puede generar bajas de granada** (clave para los mods).
- **Celestial Fire:** "Send out a spiral of three explosive Solar energy blasts, scorching targets with each hit." · **Incinerator Snap:** "…explode and scorch targets."
- **Phoenix Dive:** "Activate while midair to quickly descend and restore your health. While Daybreak is active, descend causes explosive damage and returns Super energy."
- **Embers core:** Empyrean (bajas arma/ability Solar → extienden restoration/radiant; −10 Health) · Searing ("Defeating scorched targets grants melee energy and creates a Firesprite"; +10 Class) · Mercy (sprite→restoration; +10 Health) · Torches (powered melee→radiant a ti y aliados; **−10 Grenade**).
- **Mods (perks oficiales, costes vigentes):** Impact Induction (melee→granada, 2) · Focusing Strike (melee→habilidad de clase, 2) · Heavy Handed (bajas de powered melee→Orbs, 3) · Harmonic Siphon ("Rapid Solar weapon final blows create an Orb of Power", 1) · Solar Weapon Surge (+daño de armas Solar con Armor Charge; decay, 3, piernas) · Orbs of Restoration (orb→energía a la habilidad más baja, 2, piernas) · **Stacks on Stacks (orb→+1 stack adicional, 4, PIERNAS)** · Bomber/Outreach (habilidad de clase→granada/melee, 1 c/u, class item) · Distribution (habilidad de clase cerca→todo, 3, class item).

## 2. El ciclo v3 (grafo corregido — dos economías + mods)

```
     ECONOMÍA DEL ARCO (oficial)                  ECONOMÍA SOLAR DE HABILIDADES (oficial)
┌────────────────────────────────────────┐   ┌─────────────────────────────────────────────┐
│ hip-fire marca ≤3 ─► ADS detona ─► cadena  │ dive ─► mortero Hellion ─scorch─┐             │
│        ▲                        │         │ Celestial Fire ─scorch─┤        │             │
│        │              bajas del ARCO       │ Daybreak+D.Chorus ─ignition┘    │             │
│  vuelo (HR)         ├─► Empyrean: extiende resto/radiant  ▼                               │
│  bajas AÉREAS ─►    ├─► Harmonic Siphon → Orbs (primaria)  Searing: melee+Firesprite       │
│   └─► melee (HR)    ├─► (scorched) Searing: melee+sprite   Mercy: sprite→restoration        │
│  stun Overload      └─► (variante) Tempering: salud+AE     Dawn Chorus: scorch→melee ───────┤
└────────────────────────────────────────┘                                                   │
     MODS (oficial): Celestial Fire daña ─► granada (Induction) + dive (Focusing Strike)     │
                     Celestial Fire mata ─► Orbs (Heavy Handed, secundaria)                  │
                     dive ─► granada (Bomber) + melee (Outreach) + todo (Distribution)       │
                     Orbs ─► Surge (daño del ARCO) + Stacks (+cargas) + Restoration (energía)┤
              radiant (Torches) ◄──── melee ◄────────────────────────────────────────────────┘
```

- **Sinergia directa arco↔build verificada:** bajas del arco → Empyrean + Orbs (Siphon) + (sobre targets scorched por habilidades) Searing; **bajas aéreas del arco → energía de melee (Heat Rises, oficial)**.
- **Sinergia NO demostrada:** detonaciones → scorch (H-015, probablemente falsa). El scorch proviene de habilidades (oficial).

## 3. Economía de Orbs (v3 — corregida)

- **Primaria — Harmonic Siphon:** bajas rápidas con arma **Solar** (Ticuu's). El sniper cinético (A499) y el LFR Void NO generan orbs para esta build.
- **Secundaria — Heavy Handed:** bajas de powered melee (Celestial Fire).
- **Variantes:** Wonder (ignitions), Speaker's Sight (curar aliados), Power Preservation (Super).
- **NO es Orb of Power:** el "Orb of benevolent Solar Light" de Healing Grenade (da restoration; no alimenta Stacks/Surge/Restoration).
- **Mods muertos con Healing Grenade:** Firepower (bajas de granada), Momentum Transfer (daño de granada), Bolstering Detonation (daño de granada), Ashes to Assets (bajas de granada).

## 4. Cobertura de Campeones (v3 — sin cambios vs v2)

- **Overload:** Ticuu's (Lightweight → stun al golpear). Oficial.
- **Barrier:** swap a **Refurbished A499** (intrínseco oficial "Disruption [Shield-Piercing]"). Alternativa: sidearm "Adaptive Burst" (H-019 sin confirmar).
- **Unstoppable:** verbo Ignition (oficial) — en B002 las ignitions están en Daybreak (Dawn Chorus) y, por verificar (H-021), en el mortero. Cobertura débil sin Super. Limitación declarada.

## 5. Hipótesis vinculadas (estado)

- **H-015:** HYPOTHESIS, evidencia en contra (propuesta de rework 2022 [S41] descartada como evidencia).
- **H-016:** THEORETICALLY_VALIDATED (texto). Test pendiente.
- **H-017:** UNKNOWN (quest del catalizador).
- **H-018:** HYPOTHESIS (efecto base del Firesprite; nota: sprites son "elemental pickup" para Elemental Charge — oficial).
- **H-019:** HYPOTHESIS (Barrier de sidearms "Adaptive Burst").
- **H-020 (nueva v3):** HYPOTHESIS — Celestial Fire (3 proyectiles) ¿activa Induction/Strike por cada impacto o una vez por cast?
- **H-021 (nueva v3):** HYPOTHESIS — ¿el mortero de Hellion acumula scorch hasta generar ignitions (sin Daybreak)?

## 6. Riesgos (autocrítica v3)

1. Sin Touch of Flame en el core, la granada no aporta daño ni ignitions — su papel es curación + consumo para vuelo (oficial).
2. Unstoppable sin Super = cobertura de campeones incompleta (3/3 solo con swaps).
3. Magnitudes de mods (%, stacking, decay, tope de Armor Charge) UNKNOWN; números de daño COMMUNITY_REPORTED.
4. Nada probado en juego por el lab — protocolos en `audit/VALIDATION-002_B002_REPORT.md` §8.
