# Sinergias: Ticuu's Divination × Solar Warlock — motor "Marca y Detona" (B002)

**Fecha:** 2026-12-26 · **Sandbox:** 9.7.0.6 · **Manifest:** `bnet.66137`
**Objetivo:** documentar con niveles de evidencia el ciclo de sinergias de B002 (`builds/B002_TICUU_SOLAR_WARLOCK.md`).

## 1. Textos oficiales verificados (Manifest, esta sesión)

- **Sacred Flame (Ticuu's):** "Hipfiring this weapon fires multiple tracking projectiles. Targets marked by these projectiles explode upon death, or when struck by another Sacred Flame's explosion."
- **Causality Arrows (Ticuu's):** "Arrows fired while aiming down sights cause Sacred Flames to instantly detonate. Precision hits with perfectly drawn arrows increase the power of this detonation."
- **Causality Quiver (catalizador):** "Perfectly drawn arrows that detonate Sacred Flames increase arrow damage. Striking targets unaffected by Sacred Flame instead refreshes Causality Arrows' duration."
- **Rites of Ember (Dawn Chorus):** "Your Daybreak projectiles ignite targets on impact. Your Scorch deals additional damage, and builds to more powerful Ignitions. Dealing damage with Scorch or Ignitions grants melee energy."
- **Hellion:** mortero de la habilidad de clase; scorch; escala con stat Grenade.
- **Heat Rises:** disparar/melee/granada planeando; consumir granada = ráfaga de curación.
- **Phoenix Dive:** descenso con restauración de salud; con Daybreak: explosión + energía de Super.
- **Ember of Empyrean:** "Solar weapon or ability final blows extend the duration of restoration and radiant effects applied to you." → las bajas del arco (Solar) extienden curación/radiant.
- **Ember of Searing:** bajas de scorched → melee + Firesprite. **Ember of Mercy:** Firesprite → restoration. **Ember of Torches:** melee → radiant. **Ember of Combustion:** bajas de Super Solar → ignition + Firesprite.
- **Healing Grenade:** cura + orbe de restauración. **Daybreak:** "Weave Solar Light into blades…"

## 2. El ciclo (grafo de sinergias)

```
 hip-fire (marca ≤3) ──► ADS perfect-draw (detona) ──► cadena entre marcados
        ▲                                              │
        │                                    scorch/ignition (H-015 p/ Sacred Flame)
        │                                              ▼
   Heat Rises ◄── granada ──► Impact Induction ──► melee ◄── Dawn Chorus (energía)
   (aéreo)                       │                    │
                                 │             Ember of Torches → RADIANT
                                 │                    │
 Phoenix Dive ──► Hellion (mortero scorch) ──► bajas scorched ──► Ember of Searing
 (cura+mortero)                                        │           (melee + Firesprite)
                                                       ▼                │
                                    bajas del ARCO → Empyrean      Firesprite →
                                    (extiende resto/radiant) ◄─── Ember of Mercy
                                                                    (restoration)
```

## 3. Cobertura de Campeones (oficial)

- **Overload:** Ticuu's es Lightweight → stun por arquetipo (notas 9.7.0). Además verbo Jolt? (no aplica — Arc). Slow? no.
- **Unstoppable:** verbo **Ignition** (oficial: "Unstoppable ← Shatter/Blind/Ignition/Suspend") — las ignitions del kit (Daybreak/Dawn Chorus/mortero; y Sacred Flame si H-015 se confirma) aturden.
- **Barrier:** no cubierto por el arco → swap a especial con arquetipo Precision/Adaptive o Disruption (oficial).

## 4. Números disponibles (COMMUNITY_REPORTED [S31], light.gg act. 2026-07-14)

- Marcaje: hasta 3 objetivos; duración 10 s PvE / 5 s PvP.
- Explosión por muerte de marcado: 295 PvE (137 PvP) en radio 5,5 m; −50% en el borde.
- light.gg PVE 4.6 / PVP 3.5. Stats: draw 567 ms (coincide con Manifest), Imp 68, Acc 32, Ammo Generation 65.

## 5. Hipótesis abiertas vinculadas

- **H-015:** las detonaciones de Sacred Flame aplican scorch (activa Searing/Empyrean/Dawn Chorus desde el ARCO). Base comunitaria: builds históricas de ignitions con Ticuu's + Ember of Ashing. Plan: test en juego (marcar → detonar → observar aplicación de scorch y procs de Searing).
- **H-016:** Phoenix Dive dispara el mortero de Hellion (texto de Hellion: "activate your class ability" — semánticamente oficial; test de confirmación).
- **H-017:** la quest del catalizador de Ticuu's ("Points Piercing Forever", Banshee-44) sigue disponible en 9.7.0.6. `UNKNOWN`.
- **H-006:** stat Weapons 0–100 = daño vs minor/major (afecta al objetivo Weapons 80–100 de B002).
- **Radiant ≈ +20% daño de arma:** `COMMUNITY_REPORTED` (no oficial cuantificado).

## 6. Riesgos de diseño detectados (autocrítica)

1. Si H-015 es falsa, el bucle de scorch nativo del arco se debilita (quedan mortero+Super como fuentes de scorch oficiales).
2. El daño bruto del arco vs jefes sigue siendo el punto débil estructural (LFR obligada).
3. La dependencia de Firesprites en zona puede fallar en encuentros de targetarlo todo a distancia.
4. Verificación en juego pendiente de TODO el ciclo (el lab no ha jugado esta build).
