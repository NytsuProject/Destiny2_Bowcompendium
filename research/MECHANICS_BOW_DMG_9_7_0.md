# Mecánica: daño de arcos en el sandbox 9.7.0 — análisis del laboratorio

**Fecha:** 2026-12-26 · **Sandbox:** 9.7.0.6 · **Autores:** Destiny 2 Bow Lab

## 1. Datos oficiales verificados (notas textuales de Bungie) [S01]

| Bucket | vs base (minor) | vs élite (major) | vs jefe/champion |
| --- | --- | --- | --- |
| Legendary Primary | +30% | (non-blaster) +15% | — |
| Exotic Primary | 30%→**40%** | (non-blaster) +15% | — |
| **Bows (general, adicional)** | **+20%** | **+40%** | — |
| Crossbows | (bucket propio) | (bucket propio) | **+10%** |
| Special | — | +20% (con exclusiones) | — |

- Radiant ya no aturde Barrera; ahora **aumenta el daño de arma vs Champions** (por encima de su +20% base de daño de arma). [S01][S24]
- Stat Weapons a 200: **+15% daño de arma Primary/Special** (y +10% Heavy), +100% bricks dobles. [S20]

## 2. Pregunta central del laboratorio (H-001): ¿cómo se acumulan los buckets?

Las notas dicen "additional 20%" — palabra que sugiere multiplicación independiente, pero Bungie históricamente ha usado buckets aditivos internos por categoría. **No hay confirmación oficial del modelo.** Se presentan los dos modelos y su impacto:

### Modelo A — multiplicativo (buckets independientes)
Arco legendario vs menor: 1.30 × 1.20 = **1.56×**
Arco legendario vs mayor: 1.15 × 1.40 = **1.61×**
Arco exótico vs menor: 1.40 × 1.20 = **1.68×**
Arco exótico vs mayor: 1.40 × 1.40 = **1.96×**

### Modelo B — aditivo (mismo bucket)
Arco legendario vs menor: 1.30 + 0.20 = **1.50×**
Arco legendario vs mayor: 1.15 + 0.40 = **1.55×**
Arco exótico vs menor: 1.40 + 0.20 = **1.60×**
Arco exótico vs mayor: 1.40 + 0.40 = **1.80×**

### Con stat Weapons 200 (+15% Primary/Special, asumido multiplicativo independiente)
| Escenario | Modelo A | Modelo B |
| --- | --- | --- |
| Exótico vs menor | 1.93× | 1.84× |
| Exótico vs mayor | 2.25× | 2.07× |
| Legendario vs menor | 1.79× | 1.73× |

### Radiant (+20% daño de arma; bonus vs Champions adicional sin cuantificar oficialmente)
Radiant en arco exótico vs menor ≈ 2.32× (A) / 2.21× (B) — **estimación; el componente "vs Champions" de Radiant no está cuantificado en las fuentes consultadas.**

> **Estado: HYPOTHESIS (H-001).** Plan de verificación: comparar números de daño en juego contra valores del Manifest con/m sin buff (método estándar de la comunidad de damage-testing), o encontrar análisis publicado de la era 9.7.0 con capturas. Hasta entonces, todas las puntuaciones de builds usan un rango [B, A] y se marcan como estimaciones.

## 3. Implicaciones de diseño (interpretación del laboratorio)

1. **El buff de arcos es un buff de "add-clear + élites", no de jefes**: los multiplicadores tocan base/élites, y el +10% de Crossbows es el único bonus vs jefe/champion de la familia. Un arco primario nunca será la mejor fuente de DPS de jefe; el diseño correcto es **arco para el 90% del encuentro + especial/pesado para el momento de DPS** (o Heavy bows para roles híbridos).
2. **Los arcos exóticos escalan mejor que los legendarios contra mayores** (40% propio vs 15% non-blaster) — Trinity/Le Monarque/Wish-Ender ganan valor relativo contra élites.
3. **El stat Weapons a 200 es casi obligatorio en builds de arco** (+15% global de arma). El diseño de armadura (arquetipos con Weapons alto + tuning a 200) es una prioridad de optimización. [S20]
4. **Adagio a +30%** revaloriza arcos legendarios con Adagio (p. ej., rolls de Pinnacle Ops); el coste de draw time debe cuantificarse contra el DPS de ciclo.
5. **Bushido 4p (Pinnacle Ops)** reduce daño entrante por kills con arco — primera set bonus históricamente diseñada alrededor de arcos. Combinable con 2p Iaido no (mismo set), pero Iaido ya viene con el 4p. [S20][S23]

## 4. Tiempo de tensado y DPS (estructura de cálculo)

Para cualquier build se calculará:
- `draw_effective = draw_base − modificadores (Archer's Tempo, masterwork de draw, Oathkeeper…)`. Valores base por arquetipo: Lightweight ~576 ms, Precision ~684 ms — **históricos; extraer del Manifest la cifra actual de cada arco.**
- DPS bruto de disparo = daño_full_draw / (draw_effective + recovery del disparo).
- DPS con Adagio/Tempo: ciclos por kill; uptime estimado por densidad de combate.
- Munición: primary infinita; heavy bows dependen de bricks (Weapons 200 = +100% bricks dobles → His Disponibilidad de ammo mejora de forma relevante).

Limitación declarada: los valores de daño por flecha por arquetipo (impact scale) no están aún extraídos del Manifest; los cálculos de DPS absolutos esperan a esa extracción. Los comparativos relativos (qué build bate a qué build) sí son posibles con los multiplicadores conocidos.

## 5. Cobertura de Champions con arcos (resumen operativo)

| Champion | Respuesta de arco | Complemento |
| --- | --- | --- |
| Overload | Lightweight bow (Trinity, Ticuu, Verglas) o verbo Jolt/Slow/Suppress | — |
| Barrier | Precision bow (Le Monarque, Wish-Ender, Wish-Keeper) — Wish-Ender rompe escudo completo | — |
| Unstoppable | Heavy bow (Leviathan's, Heirloom) o verbos Shatter/Blind/Ignition/Suspend | weapons con verbo |

Un solo arco no cubre los tres; la cobertura completa requiere arma secundaria o verbos de subclase. Diseño de builds: elegir el Champion dominante del contenido objetivo.
