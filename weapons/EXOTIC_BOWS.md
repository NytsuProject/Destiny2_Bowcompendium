# Catálogo de arcos EXÓTICOS — Destiny 2 (era 9.7.0)

**v2 — AUDIT-001 (2026-12-26).** Reescrito con datos del Manifest oficial (`weapons/manifest/bows_extract.json`, versión `bnet.66137`) y notas oficiales 9.7.0 leídas directamente. Los cambios respecto a v1 están en `audit/AUDIT-001_REPORT.md`.

---

## Trinity Ghoul — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` (stats/sockets) 
- **Elemento/Ammo/Arquetipo:** Arc · Primary · intrínseco **Split Electron** ("Fires an arrow that splits when released.")
- **Stats oficiales:** **Draw 700 ms** · Impacto 80 · Precisión 80 · Manejo 53 · Recarga 50 · Estabilidad 50 · AA 80. *(v1 heredaba suposiciones históricas de Lightweight — corregido.)*
- **Perk:** **Lightning Rod** — texto oficial: *"Precision kills grant the next shot chain-lightning capabilities."* El texto NO menciona kills de daño Arc ni granadas.
- **Catalizador:** existe (hash 3457865914). El texto oficial del Manifest del catalizador es genérico; la afirmación "cualquier kill con daño Arc dispara Lightning Rod" es `COMMUNITY_REPORTED` (histórica, aún no re-verificada en el juego). La nota oficial 9.7.0 solo incluye un fix: *"Fixed an issue where kills with Lightning Rod chains were not granting ammo progress"* → sin rework del catalizador en 9.7.0.
- **Stun de Champion:** Lightweight Frame → **Overload** por la regla oficial de arquetipos 9.7.0 (ningún texto intrínseco declara stun propio).
- **Fuente:** "Exotic engrams; extremely rare world drops." + Monument to Lost Lights (`AVAILABLE`).
- **Nota B001:** con draw 700 ms, el DPS de disparo de Trinity es menor de lo asumido en v1; su rol es cadena, no DPS.

## Le Monarque — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`
- **Void · Primary · Precision Frame** — **Draw 600 ms** · Imp 68 · Acc 73 · Manejo 54 · Recarga 40 · Est 46.
- **Intrínseco:** **Poison Arrows** — texto oficial: *"Fires poison arrows on perfect draw. **Strong against [Disruption] Overload Champions.**"*
- **⚠️ CORRECCIÓN AUDIT-001:** Le Monarque aturde **OVERLOAD** por texto oficial de su propio intrínseco, NO Barrier por ser Precision Frame. El sistema de asignaciones individuales de exóticos prevalece. (v1 lo etiquetaba Barrier por arquetipo — corregido.)
- **Fuente:** "Exotic Archive at the Tower" → Kiosk `AVAILABLE`.
- **Catalizador:** existe (hash 466834938); texto de su perk pendiente de extracción.

## Wish-Ender — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`
- **Kinetic · Primary · Precision Frame** — Draw 667 · Imp 76 · Acc 74 · Manejo 54.
- **Intrínsecos:** **Queen's Wrath** — texto oficial: *"While aiming down sights with a fully drawn Bow, combatants behind walls are highlighted and arrows pierce shields. **Strong against [Shield-Piercing] Barrier Champions.**"* · **Broadhead** (flecha adicional penetrante; texto pendiente de extracción).
- **Stun:** **Barrier** — confirmado por texto oficial del arma (v1 correcto).
- **Fuente:** quest dentro de Last Wish → `AVAILABLE_WITH_REQUIREMENTS`.
- **Catalizador:** existe (hash 3457865915).

## Leviathan's Breath — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`
- **Void · Heavy · intrínseco Big-Game Hunter** — **Draw 1328 ms** · Imp 60 · Acc 64 (los valores de manejo/recarga/estabilidad aparecen como 0 en investment stats; los mostrados en juego escalan vía StatGroup — no citar los ceros).
- **Intrínseco de trait:** **Leviathan's Sigh** — texto oficial: *"When fully drawn, the bolt creates a large concussive blast that **knocks combatants back and makes them volatile**."*
- **⚠️ CORRECCIÓN:** el efecto declarado hoy es **Volatile**, no Weaken (v1 citaba Weaken de fuentes antiguas — `OUTDATED`).
- **Stun de Champion:** NINGÚN texto oficial vigente declara stun (el "Strong against Unstoppable" de fuentes secundarias no aparece en el Manifest). Hipótesis H-003b: ¿aturde por regla de arquetipo heavy? `HYPOTHESIS`.
- **Fuente:** "Exotic Archive at the Tower" `AVAILABLE`. Catalizador existe (hash 2362217257).

## Ticuu's Divination — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` + tooltip vigente [S31]
- **Solar · Primary · Lightweight (Draw 567 ms)** · Imp 68 · Acc 32 · Manejo 66 · Ammo Generation 65 [S31].
- **Intrínsecos — tooltip vigente (light.gg act. 2026-07-14 + Destinypedia [S31/MANIFEST-2b], texto coincidente en dos fuentes):** **Sacred Flame** (*"Hipfiring this weapon fires multiple tracking projectiles. Targets marked by these projectiles explode upon death, or when struck by another Sacred Flame's explosion."*) · **Causality Arrows** (*"Arrows fired while aiming down sights cause Sacred Flames to instantly detonate. Precision hits with perfectly drawn arrows increase the power of this detonation."*).
- **⚠️ Discrepancia documentada:** el SandboxPerk "Sacred Flame" del dump del Manifest contiene la cadena *"Heavy attacks mark targets; light attacks detonate them"* — no coincide con el tooltip vigente reportado por light.gg/Destinypedia. Interpretación provisional: existe más de un plug con ese nombre (variante interna/deprecada) y la extracción tomó el primero. La cadena vigente (hip-fire) está corroborada por dos fuentes independientes; resolver contra el Manifest en la próxima pasada (buscar TODOS los plugs "Sacred Flame"). Tracked como deuda.
- **Catalizador:** *Causality Quiver* (texto del Manifest — coincide con tooltip): "Perfectly drawn arrows that detonate Sacred Flames increase arrow damage. Striking targets unaffected by Sacred Flame instead refreshes Causality Arrows' duration." Quest histórica "Points Piercing Forever" (Banshee-44 [S33]) — disponibilidad actual H-017.
- **Stun de Champion:** Overload (Lightweight) — regla oficial de arquetipos [S01]; light.gg lo lista como Stagger/Unstoppable.
- **Números vigentes [S31]:** hasta 3 marcas; 10 s PvE / 5 s PvP; explosión al morir de marcado: 295 PvE (137 PvP) en 5,5 m (−50% en borde); PVE 4.6 / PVP 3.5.
- **Aplicación de scorch por las detonaciones:** `HYPOTHESIS` (H-015).
- **Es la base de B002** ("Flama Causal", `builds/B002_TICUU_SOLAR_WARLOCK.md`).

## Verglas Curve — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`
- **Stasis · Primary · Lightweight (Draw 567)** · Imp 68 · Acc 38 · Manejo 67.
- **Intrínsecos:** **Hail Barrage** (*"Fires Stasis arrows."*) · **Hail Storm** (*"Direct hits with Stasis arrows freeze combatants and slow opposing Guardians. Stasis arrows that impact the environment create Stasis crystals."*).
- **Stun:** Overload por arquetipo + cobertura Unstoppable vía Shatter (regla oficial 9.7.0).
- **Fuente:** Kiosk `AVAILABLE`. Catalizador existe (hash 2689511581).

## Hierarchy of Needs — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` 
- **Solar · Primary · Draw 800 ms** · Imp 92 · Acc 80 · Est 77 · Manejo 33.
- **Intrínsecos:** **Guidance Ring** (*"Charges and deploys a guidance system."*) · **Apollonic Tangent** — texto oficial: *"Arrows fired through a Guidance Ring release seeking projectiles, which **scorch targets** and do more damage based on distance traveled. Precision hits help guide these seekers toward their targets."*
- **9.7.0 (oficial):** seekers aplican +15 (+5) scorch; catalizador añade hip-fire accuracy y tracking de seekers guiado por daño de precisión.
- **Fuente:** "Spire of the Watcher" Dungeon → `AVAILABLE_WITH_REQUIREMENTS`. Catalizador existe (hash 122307549).

## Wish-Keeper — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`
- **Strand · Primary · Precision Frame (Draw 667)** · Imp 76 · Acc 74.
- **Intrínseco:** **Snareweaver** — texto oficial: *"Precision hits and final blows build energy towards a Snareweaver arrow that can be fired from the hip. On impact, Snareweaver arrows create a pattern of traps that suspend nearby targets."*
- **Variantes oficiales ("Refits") en socket propio:** Enduring Snare Refit · Multi-Threaded Snare Refit · Vorpal Weapon Refit · Hatchling Refit.
- **Catalizador: NO EXISTE** (sin item de catalizador en el Manifest; el arma se personaliza con Refits).
- **Fuente:** quest Season of the Wish → `AVAILABLE_WITH_REQUIREMENTS`.

## Heirloom — `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)` + notas oficiales 9.7.0
- **Solar · Heavy · intrínseco Bolt Thrower · RPM 20 · SIN Draw Time** (usa mecánica de carga/heat — estadísticas oficiales: **Impacto 44, Manejo 35, Recarga 37, Velocidad 33, Zoom 18, AA 27, AE 5, Cargador 90, Ammo Generation 45**).
- **⚠️ CORRECCIONES vs v1:** (a) Destinypedia decía Manejo 90 — el Manifest oficial dice **35**; (b) el perk ADS-charge se llama hoy **Bullwhacker** (*"Aim down sights for a period of time to overcharge the next bolt fired. Increases damage and area of effect for each charge level."*) — "Big Game Hunter" no existe ya como texto; (c) **en el Manifest es un "Combat Bow"** (categoría Bows, hash de trait `item.weapon.bow`) — NO hay categoría "Crossbow" en el Manifest; el bucket "+10% Crossbows vs jefes" de las notas no es aplicable por tipo de arma (H-011 → refutada como regla de tipo; los buffs de Heirloom son específicos del arma).
- **Perks oficiales:** Bolt Thrower (*"High power explosive bolts."*) · Ultralight Rail · Light Heatsink · Bullwhacker · Short-Action Stock (*"Greatly increases handling speed"*).
- **9.7.0 (texto oficial de notas):** +20% charge rate · +20% daño de charged shots en PvE · −7% heat extra de charged shots · **+20% daño vs miniboss y Champion · +10% vs boss** · **catalizador añade Incandescent**.
- **Catalizador:** item oficial `Heirloom Catalyst` (1040380121) + `Heirloom Catalyst Attunement` (585035624). El scorch de direct hits con charged shots proviene de fuentes secundarias (`COMMUNITY_REPORTED`), el Incandescent de notas oficiales.
- **Fuente:** dungeon Equilibrium (requiere Renegades) → `AVAILABLE_WITH_REQUIREMENTS`.
- **Stun de Champion:** el texto actual de Bolt Thrower NO declara anti-Champion (el "Strong against Unstoppable" de dic-2025 ya no está en el texto oficial vigente). `HYPOTHESIS` (H-003).

---

## Tabla resumen de stuns de Champion para arcos exóticos

| Arco | Stun oficial | Evidencia |
| --- | --- | --- |
| Trinity Ghoul | Overload | regla oficial de arquetipo Lightweight [S01] |
| Le Monarque | **Overload** | texto oficial del intrínseco (Manifest) |
| Wish-Ender | Barrier | texto oficial del intrínseco (Manifest) |
| Wish-Keeper | Barrier (arquetipo) + Unstoppable vía Suspend | arquetipo + verbo oficial [S24] |
| Ticuu's / Verglas | Overload | arquetipo Lightweight [S01] |
| Leviathan's Breath | UNKNOWN | texto actual no declara stun (H-003b) |
| Heirloom | UNKNOWN | texto actual no declara stun (H-003) |
| Hierarchy of Needs | Barrier (arquetipo Precision) | arquetipo [S01] |
