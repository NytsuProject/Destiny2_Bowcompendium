# Mecánica: daño de arcos en el sandbox 9.7.0 — análisis del laboratorio

**v2 — AUDIT-001 (2026-12-26).** Correcciones aplicadas al stat Weapons (categorías separadas) y a las reglas de acumulación.

## 1. Datos oficiales verificados (notas textuales de Bungie, leídas directamente) [S01]

| Bucket | vs base (minor) | vs élite (major) | vs jefe/champion |
| --- | --- | --- | --- |
| Legendary Primary | +30% | (non-blaster) +15% | — |
| Exotic Primary | 30%→**40%** | (non-blaster) +15% | — |
| **Bows (general, adicional)** | **+20%** | **+40%** | — |
| Crossbows (tipo aparte; ningún arco del Manifest es de este tipo) | — | — | +10% |
| Heirloom (buff específico del arma 9.7.0) | — | +20% vs miniboss/Champion | +10% vs boss |
| Special | — | +20% (con exclusiones) | — |

- Radiant ya no aturde Barrera; ahora **aumenta el daño de arma vs Champions** (componente no cuantificado oficialmente). [S01][S24]

## 2. Stat Weapons (Armor 3.0) — REGLA POR CATEGORÍAS (corrección AUDIT-001)

El stat Weapons **NO es un +15% universal**. Efectos documentados [S20] (fuente de guía que reproduce la preview oficial de EoF; los valores exactos por umbral siguen `COMMUNITY_REPORTED` hasta contrastar con datos oficiales directos):

- **0–100:** recarga, manejo y **daño de arma contra menores y mayores PvE**.
- **101–200:** munición por bricks y **daño de arma contra JEFES y GUARDIANES** (+5% vs Guardians al máximo documentado).
- El valor "+15% daño de arma (Primary/Special) / +10% (Heavy)" citado en v1 corresponde a los máximos documentados de la tabla de EoF, pero su **categoría de aplicación (minor/major vs boss/Guardian) y su reparto por tramos 0–100/101–200 no están confirmados con datos oficiales directos** → todo uso en cálculos debe ir como `HYPOTHESIS` (H-006) con el modelo explícito.

**Modelo operativo del laboratorio (pendiente de verificación):**

| Tramo | Efecto asumido |
| --- | --- |
| Weapons 0→100 | bonus de daño creciente vs minor/major |
| Weapons 100→200 | bonus creciente vs boss/Guardian + bricks |

Consecuencia práctica: en contenido donde el objetivo es **limpiar menores/mayores**, el tramo 0–100 es el que importa; para DPS de jefe pesa el 101–200. Una build de arco add-clear no debería asumir el +15% global de v1.

## 3. H-001: ¿cómo se acumulan los buckets? (SIN resolver)

Las notas dicen "additional 20%" — palabra que sugiere multiplicación independiente; Bungie históricamente usa buckets aditivos internos. **Sin confirmación oficial.** Rango de trabajo:

### Modelo A — multiplicativo / Modelo B — aditivo
| Escenario | A | B |
| --- | --- | --- |
| Arco legendario vs menor (30%·20%) | 1.56× | 1.50× |
| Arco legendario vs mayor (15%·40%) | 1.61× | 1.55× |
| Arco exótico vs menor (40%·20%) | 1.68× | 1.60× |
| Arco exótico vs mayor (40%·40%) | 1.96× | 1.80× |

(El stat Weapons, si se confirma multiplicativo, añadiría su factor por categoría correspondiente — ver §2.)

> **Estado: HYPOTHESIS (H-001).** Toda puntuación de build usa el rango [B, A] y se marca como estimación.

## 4. Implicaciones de diseño

1. El buff de arcos es de **add-clear/élites**; solo Crossbows (tipo que ningún arco ocupa) y Heirloom (buff propio) tocan jefes/Champions.
2. Los exóticos escalan mejor contra mayores (40% propio vs 15%).
3. **Adagio a +30% verificado** — ahora es un perk de daño top para arcos legendarios (Anamnesis, Biting Winds, Mercury-A, Tyranny, Convened Recurve lo tienen en pools oficiales).
4. **Bushido 4p (Unfaltering Focus)** reduce daño entrante por kills con arco — texto oficial del Manifest.
5. **Iaido (2p)**: "Final blows with freshly drawn or reloaded weapons heal you" — para arcos, cada kill tras full draw debe contar como "freshly drawn" según el texto (H-002 → validación textual).

## 5. Tiempo de tensado — valores OFICIALES (Manifest `bnet.66137`)

| Arquetipo | Draw oficial |
| --- | --- |
| Lightweight | **567 ms** |
| Precision | **600 ms (Le Monarque) – 667 ms** |
| Trinity Ghoul (exótico) | **700 ms** |
| High-Impact Longbow | **767 ms (Mercury-A) – 800 ms (Convened Recurve/Hierarchy of Needs)** |
| Leviathan's Breath | **1328 ms** |
| Heirloom | sin draw (carga heat, RPM 20) |

- Modificadores conocidos: Archer's Tempo, Collective Purpose (origin: *"Bows receive faster draw time… scales with nearby allies"*), Gun and Run (mejora breve de draw speed), masterwork de draw, Oathkeeper (hold indefinido + daño por hold).
- DPS bruto de disparo = daño_full_draw / (draw_effective + recovery). La extracción de daño por flecha por arquetipo del Manifest (stat InvestmentDamage / StatGroup) sigue pendiente — DPS absolutos bloqueados; comparativos relativos posibles.

## 6. Cobertura de Champions con arcos (resumen oficial vigente)

| Champion | Respuesta de arco verificada |
| --- | --- |
| Overload | Lightweight bows (arquetipo oficial) · **Le Monarque (texto oficial de su intrínseco)** · verbo Jolt/Slow/Suppress |
| Barrier | Precision bows (arquetipo oficial) · **Wish-Ender (texto oficial: Shield-Piercing)** · verbo — |
| Unstoppable | High-Impact bows por regla oficial de arquetipo (A Good Shout, Submersion, Opaque Hourglass — High-Impact Frame confirmado en Manifest; Mercury-A y Convened Recurve son High-Impact pero **Primary**) · verbos Shatter/Blind/Ignition/Suspend · Leviathan's/Heirloom UNKNOWN (H-003) |
