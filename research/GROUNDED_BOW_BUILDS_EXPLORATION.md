# EXPLORATION-001 — Builds de arco con combate terrestre: exploración y finalistas

**Fecha:** 2026-12-26 · **Sandbox:** 9.7.0.6 · **Manifest:** `bnet.66137` (re-verificado vía endpoint oficial; mirror re-descargado) · **Autor:** Destiny 2 Bow Lab
**Motivación:** el usuario no está convencido del estilo aéreo de B002 "Flama Causal" (que se conserva en el repo). Este documento investiga estilos **terrestres, dinámicos y ágiles** con el arco como arma principal. **No desarrolla B003**; termina en 3 finalistas para que el usuario elija.
**Postura:** comparar las tres clases sin estereotipos; verificar TODO contra el Manifest de hoy; no reutilizar conclusiones antiguas; etiquetar todo; nada probado en juego.

---

## 1. Filosofía del encargo y exclusiones

**Prioridades:** movilidad terrestre · esquivas y reposicionamiento · combate dinámico · habilidades frecuentes · sinergias arco-armadura-armas · explosiones/cadenas/veneno/control/debilitamiento · supervivencia en contacto · ritmo satisfactorio · **arco protagonista**.

**Excluidos como núcleo (del encargo):** Heat Rises · Icarus Dash como mecánica central · disparar planeando · dependencia de bajas aéreas · maximizar Airborne Effectiveness · estilos suspendidos en el aire. Los saltos y movimientos convencionales están permitidos; el combate vive en el suelo.

## 2. Verificación de entorno y hallazgos de datos (2026-12-26)

1. **Manifest re-verificado:** endpoint oficial → `245114.26.10.13.2000-1-bnet.66137` (idéntico al mirror re-descargado). Extracciones nuevas verbatim: kits completos de Void/Strand/Arc/Stasis/Solar por clase, granadas (incl. **Shatter Grenade**, nueva), melees, fragmentos Echo/Spark/Whisper/Thread, intrínsecos de ~25 exóticos de armadura, perk texts de Wish-Keeper/Verglas/Le Monarque/Trinity Ghoul, arquetipos de 20 arcos.
2. **CORRECCIÓN DE CLASE (importante):** `Oathkeeper` es de **HUNTER** (classType 1, coherente en 4 hashes del Manifest: 691578978/1098931324/3883286571/3539478895). La descripción de la candidata B en B002 §2 ("Titan Strand Wish-Keeper+Oathkeeper") contenía un error de clase ya corregido en B002 con nota. El emparejamiento Wish-Keeper+Oathkeeper legal es **Hunter Strand**; para Wish-Keeper en Titan la vía es **Abeyant Leap** (Drengr's Lash).
3. **Reworks 9.7.0 relevantes re-verificados:** Caliban's Hand ("Roast 'Em" ampliado: energía de melee por daño de scorch + ignitions reembolsan melee + overflow a carga extra — MANIFEST; Destinypedia confirma patch 9.7.0 [S46]); Graviton Forfeit (rework: regen de habilidades al ganar invis + overshield a máximos — MANIFEST); Astrocyte Verse (rework: Dark Blink + **Volatile Rounds** al usar blink — MANIFEST); Shinobu's Vow (rework Bolt Charge/Skip — lista 9.7.0); Sixth Coyote (añade "tras esquivar, tu siguiente baja de arma genera un Orb" — MANIFEST). Gyrfalcon's Hauberk NO está en la lista de tocados 9.7.0 y sus textos vigentes coinciden con light.gg (act. 2026-09-27) [S45].
4. **Stasis recibió un rework amplio en 9.7.0** (comunidad, jun-2026 [S48]): shards intrínsecos por romper cristales/congelados; Grim Harvest re-trabajado (Frost Armor por shard; prob. de shatter al matar con armas Stasis **o Kinetic** — los arcos cinéticos cuentan); **Shatter Grenade nueva** ("sticks to combatants… Hitting a frozen target shatters it instantly and deals bonus damage" — MANIFEST); Frost Armor ≈4,5% DR/stack, máx 5 (8 con Whisper of Rime) [S49 — COMMUNITY]; artefacto con mods de arco (Argent Quiver etc.) [S48 — COMMUNITY, verificar en juego].
5. **Bolt Charge** (mecánica Arc vigente) aparece ya en intrínsecos del Manifest (Juggernaut, Eternal Warrior, Dunemarchers); semántica completa por builders.gg [S50 — COMMUNITY]: stacks por daño sostenido de armas; a máximos, daño de habilidad genera un rayo Arc potente; recibir un stack da energía de melee.
6. **Arquetipos de arcos candidatos (MANIFEST):** Precision — Le Monarque, Wish-Ender, Point of the Stag, Wolftone Draw, King Orfeo, Raconteur, Pre Astyanax IV, Strident Whistle, Under Your Skin, Hushed Whisper, Vengeful Whisper, **Hush** (Precision Frame en datos vigentes); Lightweight — Trinity Ghoul (exótico), Arsenic Bite-4b, Tripwire Canary, Tyranny of Heaven, The Vow, Lunulata-4b, The Spiteful Fang. Rangos canónicos de draw: Lightweight 567, Precision 600–667 ms (AUDIT-001; exóticos con datos propios).

## 3. Candidatas evaluadas (7 conceptos)

### A. Hunter Void — "Cazador Sombrío": Le Monarque × Gyrfalcon's Hauberk
**Kit (Manifest):** Vanishing Step (esquiva→invisibilidad) · Stylish Executioner (matar un objetivo **weakened/suppressed/volatile** → invisibilidad + truesight; siguiente melee invisible aplica weaken) · Snare Bomb (bomba de humo que **debilita** + DoT + invisibiliza aliados) · Gambler's Dodge (devuelve melee, escalado con stat Melee).
**Arco:** Le Monarque (Precision, draw ~600) — perfect draw → flecha de veneno; precision hits con veneno aturden y **esparcen veneno**; intrínseco **Overload**; catalizador Unrelenting (curación por bajas rápidas +20 recarga/estabilidad) [S47].
**Exótico:** Gyrfalcon's Hauberk "See Me, Feel Me": **al salir de invisibilidad, armas Void obtienen Volatile Rounds**; finisher invisible → +35% daño de armas (6 s) + overshield de reserva [S45 — COMMUNITY con cifras; texto oficial en MANIFEST]. Bug conocido: dejar expirar la invis no otorga VR — hay que salir disparando [S44/S45 — COMMUNITY].
**Loop:** esquiva→invis→(salir disparando) VR → veneno+volatile explota todo → kill → Stylish → invis de nuevo (ICD ~2 s [S44]). Granada Vortex + Echo of Undermining (weaken) alimentan Stylish; Echo of Instability (granada kills→VR); Echo of Starvation (orbs/breaches→Devour); Echo of Persistence; Echo of Harvest (weakened kills→Orb+Breach).
**Identidad del arco: ALTA** — el veneno de Monarque ES el debuff perpetuo que alimenta invis/volatile; la comunidad lo considera "uno de los mejores usos de Gyrfalcon" [S44]. Alternativas de exótico evaluadas: Graviton Forfeit (invis más larga + regen — perfil defensivo), Khepri's Sting (matar weakened→humo+melee), Omnioculus (soporte) [S44].

### B. Strand — "Tejedor de Trampas": Wish-Keeper (3 sabores de clase)
**Arco (Manifest + S48/S49):** Snareweaver (precision/kills cargan flecha hip-fire que crea trampas que **suspenden**) · Silkbound Slayer (+daño vs suspendidos; suspender/golpear suspendido → draw acelerado). Números vigentes [S48 light.gg/Mobalytics — COMMUNITY]: draw 667; +50% daño vs suspendidos (+100% bodyshot); 0,7× draw scalar al suspender/dañar suspendido; 6 cargas máx; trampa = 6 cables, 15 s, suspende 6 s (8 con Thread of Continuity), 2 suspendidos por cable, 6 máx. Refits: Enduring/Multi-Threaded/Vorpal/Hatchling (niveles 4/7/10) [S49]. **Suspend aturde Unstoppable** (verbo oficial) y el arco es Precision → **Barrier** por arquetipo (cobertura 3/3 con el arco).
**Sabores de clase (verificados contra Manifest):**
- **B1 — Titan Strand + Abeyant Leap (recomendado):** Drengr's Lash (barricada→onda terrestre que **suspende**; bajas de suspendidos→energía de clase) mejorada + Woven Mail al suspender [MANIFEST]; Into the Fray (Tangle/Super→Woven Mail; regen de melee) + Dismantling Wave; Frenzied Blade (sever; dash melee). Combate: barricada-látigo→suspende→Wish-Keeper dispara a suspendidos con +50%→trampas→más suspensión. Terrestre al 100% (barricada como movimiento/ofensiva). Woven Mail ≈45% DR [S50 — COMMUNITY]. Wishful Ignorance (extra Frenzied Blade) como exótico alternativo.
- **B2 — Hunter Strand + Oathkeeper:** Oathkeeper (MANIFEST, HUNTER): perfect draw indefinido + daño escalado por duración del hold → disparos apuntados con daño creciente a suspendidos/majors; esquiva + Threaded Specter (dodge→dcoy que explota en Threadlings) + Ensnaring Slam (dive→suspende AoE + Woven Mail). Perfil más esquivador.
- **B3 — Warlock Strand + Mindspun Invocation:** consumir Shackle Grenade → **Weaver's Trance: tus bajas crean detonaciones que suspenden** [MANIFEST] + The Wanderer (Tangles suspenden) + Weaver's Call (rift→Threadlings). Disparar el arco SIENDO la fuente de suspensión continua.
**Fragmentos comunes:** Thread of Mind/Wisdom (suspendidos→clase/orb), Warding (orb→Woven Mail), Continuity, Isolation (precision rápidos→sever), Generation, Propagation.

### C. Hunter Solar — "Cuerda y Cuchillo": arco Solar × Caliban's Hand
**Exótico (MANIFEST + S46):** Roast 'Em actualizado en 9.7.0: Proximity Knife scorch/ignition; **tu scorch daña→energía de melee; ignition kills→melee completo + overflow a carga extra**; comunidad (jun-2026): funciona con CUALQUIER melee (exótico universal de melee) [S46 — COMMUNITY]. Proximity Knife: ~60 scorch, ignition en kill, regen de melee x5 mientras el cuchillo espera [S46 — COMMUNITY].
**Kit:** Gunpowder Gamble ("Defeat targets to charge up an improvised Solar explosive… can be shot in mid-air to cause an ignition" — **las bajas del ARCO cargan la GPG** y el ARCO la puede detonar al vuelo — MANIFEST); Knock 'Em Down (radiant→knife kills reembolsan melee); Embers core Solar (Searing/Torches/Empyrean/Eruption/Wonder).
**Arco:** Solar legendary — Tyranny of Heaven (Lightweight), Strident Whistle (Precision), Pre Astyanax IV; o **Hierarchy of Needs** (exótico Solar cuyos seekers aplican scorch 9.7.0 — el propio arco scorcha).
**Riesgo de identidad:** el motor de ignitions es el cuchillo → **el arco corre el riesgo de ser secundario**. La versión bow-first usa: bajas del arco→GPG→ignition→(Caliban refund)→arco; y HoN como fuente de scorch del arco. **Nota (aún así): sin estructura que BLANQUE el protagonismo del arco, esta línea solo vale como experimento.**

### D. Hunter Arc — "Conducto": jolt, Bolt Charge y esquivas
**Arco:** Trinity Ghoul (Lightweight ~700) con catalizador **Forked Lightning: Lightning Rod se activa con CUALQUIER baja con daño Arc** [S51/S52 — COMMUNITY vigente]; alternativas Precision: Point of the Stag (Iron Banner rotativo [S52]), Wolftone Draw, King Orfeo, Non-Denouement (Voltshot — elemento por verificar en juego; extracto 'None').
**Kit (MANIFEST):** Flow State (jolted kill→amplified; amplified→dodge rápido+resiliente+reload) · Combination Blow (stacks ×3; kills→energía de clase+salud escalada con stat Class) · Tempest Strike (slide melee→jolt; jolted kills→Bolt Charge) · Gambler's Dodge. Fragments: Spark of Ions (jolted kills→Ionic Trace→Bolt Charge), Discharge (arc weapon kills→traces), Shock (granadas jolt), Amplitude (rapid kills amplified→Orb), Frequency, Resistance.
**Keyword Jolted (oficial, verbos 9.7.0):** Overload ← Jolt; cadena eléctrica a cercanos.
**Exóticos evaluados:** Sealed Ahamkara Grasps ("**freshly drawn weapons deal additional damage** + Nightmare Fuel recarga armas guardadas" — sinergia DIRECTA con arco, MANIFEST) · Liar's Handshake (counterpunch cura) · Sixth Coyote (2 esquivas + orb post-dodge) · Frostees · Mask of Bakris (shift + bonus daño Stasis/Arc, MANIFEST; bug conocido con Trinity [S52]) · Gifted Conviction (Tempest Strike→explosivos que jolt; DR al jolt [S50 — COMMUNITY], pero menciona Ascension aérea como el otro disparador).
**Identidad del arco: MEDIA** — Trinity ES el arma (rod permanente), pero su daño es "corriente libre"; el melee/esquivas aportan la economía. Peligro: convertirse en build de melee con arco de fondo si se elige Combination Blow como eje.

### E. Hunter Stasis — "Muerte Lenta": Verglas Curve × congelación y shatter
**Arco (MANIFEST):** Hail Barrage (bajas→flechas de Stasis; siguiente hip-fire dispara TODAS en volley) · Hail Storm (impactos directos **congelan** combatientes; impactos en superficie crean cristales). Slow por flecha ≈100 PvE [S49 — COMMUNITY]. Catalizador existe (texto UNKNOWN — mismo problema que H-014).
**Kit (MANIFEST + S48):** Winter's Shroud (esquiva→slow en área + slow→regen de clase) · Touch of Winter (Duskfield más grande + cristal al impacto; Coldsnap duplica seekers; **Shatter Grenade mejorada**) · Grim Harvest re-trabajado 9.7.0 (shards; Frost Armor por shard; **prob. de shatter al matar con armas Stasis o Kinetic** — el arco cinético/stasis cuenta; daño recibido con Frost Armor→energía de clase) [S48 — COMMUNITY con textos oficiales por confirmar en juego]. Withering Blade (shuriken slow, múltiples cargas). **Shatter Grenade** (MANIFEST): se pega al objetivo; **a objetivo congelado lo rompe instantáneamente con daño bonus**.
**Fragments:** Whisper of Rending (**armas de primary hacen +daño a cristales y congelados — el ARCO**), Fissures (burst de shatter más grande), Shards (shatter→granada), Hedrons (+stats al congelar), Refraction (slowed/frozen kills→clase), Conduction (shards te rastrean), Rime (+Frost Armor), Bonds (frozen kills→Orb).
**Exóticos:** **Mask of Fealty** (MANIFEST: Withering Blade crea cristal + reembolso de melee; shatter con blade→abanico de blades) o **Renewal Grasps** (MANIFEST: Duskfield "much larger radius; allies inside gain Frost Armor; **targets inside deal reduced damage**") · Frostees (por verificar).
**Loop (terrestre):** volley de Hail Barrage congela grupo→Shatter Grenade/shuriken rompe→shatter en cadena→shards→granada/armor→repetir. Esquiva = slow AoE + regen. DR alto (Frost Armor + Renewal).

### F. Warlock Void — "Ojo del Abismo": Le Monarque × Child of the Old Gods
Rift terrestre→Void Soul que **drena y debilita** (suppress en combatientes — MANIFEST); Monarque aporta el veneno; granada Vortex + Echo of Undermining; Chaos Accelerant (Vortex overcharged); Contraverse Hold (granada cargada→energía+weaken). Sin esquiva real (rift/shadestep-less): movimiento terrestre inferior al Hunter; regeneración alta. **Perfil: arco protagonista alto, movilidad MEDIA-BAJA, menos "ágil" que A.**

### G. Warlock Stasis — "Torreta de Hielo": Verglas Curve × Bleak Watcher
Bleak Watcher (granada→torreta slow — MANIFEST) + Glacial Harvest (shards→Frost Armor; **shatter con armas Stasis o Kinetic** — MANIFEST) + Penumbral Blast (freeze). Rift-based, muy estático: **menos dinámico** que E; la torreta trabaja mientras el arco congela. Perfil sólido pero contradice "ágil".

## 4. Puntuación (estimaciones teóricas, pesos del encargo)

Pesos: Diversión 25% · Movilidad terrestre 20% · Protagonismo del arco 20% · Sinergias 15% · Supervivencia 10% · Versatilidad PvE 10%.

| Candidata | Div | Mov | Arco | Sin | Sup | Ver | **Ponderado** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **A. Void Hunter Monarque+Gyrfalcon** | 9.5 | 8.5 | 9.5 | 9 | 8.5 | 7.5 | **8.96** |
| **E. Stasis Hunter Verglas** | 9 | 8.5 | 8.5 | 8.5 | 9 | 7.5 | **8.63** |
| **B1. Titan Strand WK+Abeyant** | 8.5 | 8 | 9 | 8.5 | 8.5 | 8.5 | **8.50** |
| **B2. Hunter Strand WK+Oathkeeper** | 8 | 8.5 | 9 | 8 | 8 | 8 | **8.28** |
| **D. Arc Hunter Trinity/Conducto** | 8.5 | 9 | 7.5 | 8 | 7.5 | 7.5 | **8.08** |
| **C. Solar Hunter Caliban+arco** | 8.5 | 8.5 | 6.5 | 8.5 | 7.5 | 7.5 | **7.83** |
| **F. Warlock Void Monarque+CoG** | 7.5 | 7 | 8.5 | 8 | 8 | 7.5 | **7.68** |
| **G. Warlock Stasis Verglas+Bleak** | 7.5 | 6.5 | 8 | 8 | 8.5 | 7.5 | **7.55** |

**Criterios secundarios (resumen):**
- **Complejidad:** A media (loop invisible-2s-ICD), E baja-media (volley→romper), B1 media (barricada+trampas), D media-alta (gestionar amplificado/stacks), C alta (créditos de ignition/scorch).
- **Tiempo de inactividad:** A/E/B1 bajos (dodge/dive/barricada son gratuitos); C bajo (melee regen x5); D medio (Trinity ICD); F/G medios-altos (rift cooldown).
- **Dependencia de bajas:** todas las líneas tienen loops de kill; E y B1 también puntúan sin kills (trampas/Duskfield controlan; A pierde invis sin kills — Ventaja B1/E).
- **Élites:** A (35%+veneno+volatile) y B (WK +50%/+100% vs suspendidos + Oathkeeper hold) mejoran; E depende de romper congelados (majors tardan en congelarse — limitación).
- **Jefes:** todas modestas con primary; B1/TP con heavy estándar; A usa buff de finisher puntual; C tiene GPG/ignitions de burst.
- **Contenido avanzado:** B (control+suspensión+3/3 champions con arco) > A (Overload por intrínseco+Barrier por swap) > E (Overload por Withering Blade? UNKNOWN; Barrier swap).
- **Adquisición:** A (kiosk Monarque — requiere Forsaken legacy [S47]; Gyrfalcon = engramas/Rahool focusing), E (Verglas = quest exótica temporada antigua/engramas — verificar; Mask of Fealty/Renewal = pool), B1 (WK = Starcrossed rotativa + Lightfall [S49]; Abeyant = Lightfall pool), D (Trinity = RNG/Xur [S51]), C (Caliban = Lost Sectors/Rahool).

## 5. FINALISTAS (3)

### Finalista 1 — Hunter Void · "Sombra en Veneno"
- **Arco:** Le Monarque (kiosk, requiere Forsaken legacy). **Exótico:** Gyrfalcon's Hauberk.
- **Subclase:** Vanishing Step + Stylish Executioner; Gambler's Dodge; Snare Bomb; Vortex Grenade; Echo of Undermining/Instability/Starvation/Persistence (flex: Harvest/Cessation/Obscurity).
- **Cómo se juega:** esquiva→invis→sal disparando (VR)→perfect draw de veneno→explosiones de volatile+veneno en cadena→kill→invis otra vez. El finisher invisible (+35%) se reserva para majors. El reposicionamiento ES la mecánica: entras, venenas, desapareces, reapareces detrás.
- **Fortalezas:** loop casi infinito sin cooldowns rígidos; veneno = DoT que sigue matando mientras reutilizas; invis = aggro-escape real; 35% de daño puntual; Overload intrínseco.
- **Debilidades:** bug VR-expiración [S44]; estilo "fantasma" puede sentirse pasivo en juegos muy fáciles; requiere gestionar el ICD de Stylish; Barrier/Unstoppable por swap/heavy.
- **Diversión:** el ataque es el arco; el veneno hace el trabajo sucio; cada reaparición es una decisión de posicionamiento. **Diferencia con B002:** nada de vuelo ni buffs de estado que mantener con el arco en el aire; el ciclo vive en el suelo y en las esquivas; el arco aplica DEBUFFS que la build convierte en economía.
- **Prueba de identidad:** arco = fuente principal ✓ · dinámico desde el suelo ✓ · razones para moverse (entrar-salir de invis) ✓ · habilidades frecuentes (dodge/melee/granada) ✓ · variedad ✓ · sin rotación rígida ✓ · amplio PvE ✓.

### Finalista 2 — Hunter Stasis · "Muerte Lenta"
- **Arco:** Verglas Curve (quest exótica/engramas — verificar fuente vigente). **Exótico:** Mask of Fealty (o Renewal Grasps para perfil defensivo).
- **Subclase:** Winter's Shroud + Touch of Winter + Grim Harvest (rework 9.7.0); Gambler's Dodge; Withering Blade; **Shatter Grenade**; Whispers: Rending/Fissures/Shards/Hedrons/Conduction (flex: Refraction/Rime/Bonds).
- **Cómo se juega:** builds flechas de stasis con bajas del arco → volley hip-fire congela un grupo o planta cristales → Shatter Grenade/shuriken rompe todo → shatters en cadena → shards devuelven granada/melee/clase → Frost Armor te protege mientras reposicionas. La esquina ralentiza lo que te rodea.
- **Fortalezas:** explosiones masivas y satisfactorias; DR alto (Frost Armor 4,5%/stack + Renewal); control de aggro (slow); re-arma el volley con bajas del arco (el arco es el generador de munición de congelación); Whisper of Rending es +daño DIRECTO del arco.
- **Debilidades:** vs majors la congelación tarda (USA volley completo + shatter grenade con bonus); coverage de champions por confirmar (Overload via Withering Blade? UNKNOWN — swap); el rework 9.7.0 de Grim Harvest está documentado por comunidad (S48) — **verificar textos en juego**; catalizador Verglas UNKNOWN.
- **Diversión:** congelar un pack y romperlo con una granada es el "popcorn moment" del sandbox; esquiva = slow AoE da utilidad constante. **Diferencia con B002:** explosiones instantáneas en cadena vs DoT/marcas; DR pasivo vs curaciones activas; control absoluto del campo vs movilidad aérea.
- **Prueba de identidad:** arco = motor de congelación y daño ✓ · suelo ✓ · reposicionarse (shards/aggro/Frost Armor) ✓ · habilidades frecuentes (dodge/shuriken/granada) ✓ · variedad (freeze/shatter/crystals) ✓ · rotación flexible ✓ · PvE amplio (débil en fases de jefe puro — declarado) ✓.

### Finalista 3 — Titan Strand · "Telar de Guerra"
- **Arco:** Wish-Keeper (Starcrossed rotativa; Lightfall; craftable + 4 Refits [S49]). **Exótico:** Abeyant Leap.
- **Subclase:** Into the Fray + Drengr's Lash (+Dismantling Wave opcional); Frenzied Blade; Shackle Grenade (o Threadling); Threads: Mind/Wisdom/Warding/Continuity/Isolation.
- **Cómo se juega:** barricada-látigo (Drengr's Lash) que recorre el SUELO suspendiendo → Wish-Keeper dispara a los suspendidos (+50%/+100% body, draw acelerado) → flecha Snareweaver planta trampas que siguen suspendiendo → Woven Mail (≈45% DR) mientras todo está suspendido → bajas→energía de clase→barricada de nuevo. El movimiento es TERRESTRE por diseño (la barridaca es tu "esquiva ofensiva").
- **Fortalezas:** cobertura de Champions 3/3 SIN swap (Precision→Barrier por arquetipo; Suspend→Unstoppable por verbo; Overload por granada/melee Arc/Void según artifact — verificar); el arco es el protagonista absoluto del daño; control de campo top; supervivencia pasiva alta; la build más "arquero ancla" del juego.
- **Debilidades:** menos "esquivador" que los Hunters (barricada = commitment); suspensión nerfeada vs jefes; demanda Lightfall + grind de Refits; sabor B2 (Hunter+Oathkeeper) y B3 (Warlock+Mindspun Invocation: Weaver's Trance) documentados como alternativas — **el usuario elige clase dentro de esta línea**.
- **Diversión:** plantar trampas donde van a entrar los enemigos y ver la cadena de suspensión + flechas potenciadas es un bucle de "ajedrez agresivo". **Diferencia con B002:** control vs movilidad; el arco APLICA control (trampas/suspend) en vez de depender de buffs que expiran; dos economías (arco→control→más arco) sin habilidades aéreas.
- **Prueba de identidad:** arco = fuente de control y daño principal ✓ · suelo ✓ · reposicionarse (colocar trampas/barricadas) ✓ · habilidades frecuentes ✓ · variedad ✓ · rotación flexible (cada encuentro = dónde planto la trampa) ✓ · PvE amplio ✓.

## 6. Comparación de finalistas

| Eje | F1 Sombra en Veneno | F2 Muerte Lenta | F3 Telar de Guerra |
| --- | --- | --- | --- |
| Clase | Hunter Void | Hunter Stasis | Titan Strand |
| Sensación | fantasma agresivo (entra-mata-desaparece) | alquimista de hielo (congela-rompe) | arquero ancla (controla y castiga) |
| Arco como motor | veneno+volatile = debuff perpetuo | munición de congelación + Rending | trampas + +50/100% vs suspendidos |
| Movilidad | esquivas constantes | esquivas + slow AoE | barricada-látigo (terrestre) |
| Supervivencia | Devour+invis+overshields | Frost Armor+Renewal (DR pasivo) | Woven Mail (≈45% DR) |
| Élites | 35% finisher + veneno | volley+Shatter Grenade bonus | +50/100% suspendido; hold (B2) |
| Campeones | Overload ✓ (Monarque); resto swap | por verificar (swap probable) | 3/3 sin swap (mejor del juego) |
| Cooldowns rígidos | ninguno (dodge loop) | ninguno (kills recargan) | barricada/mortero de trampas |
| Complejidad | media | baja-media | media |
| Riesgo principal | bug VR + estilo pasivo en fácil | majors + rework Grim por confirmar | menos ágil; Lightfall+grind |

## 7. RECOMENDACIÓN

**F1 (Hunter Void — Le Monarque + Gyrfalcon's Hauberk)** como primera recomendación: es la que mejor cumple TODOS los criterios a la vez (arco protagonista máximo, loop de esquivas terrestre, sin rotación rígida, regeneración constante, adquisición razonable) y es mecánicamente distinta de B002. **F3 (Titan Strand — Wish-Keeper + Abeyant Leap)** es la recomendación si el usuario prefiere CONTROL + protagonismo máximo del arco + cobertura total de Champions (y da variedad de clase). **F2 (Hunter Stasis — Verglas Curve)** es la más explosiva y satisfactoria "popcorn", con la advertencia de que su rework 9.7.0 necesita verificación en juego primero.

No se desarrolla ninguna build completa hasta la decisión del usuario (BUILD_INDEX sin cambios).

## 8. Hipótesis nuevas derivadas (registro)

| ID | Hipótesis | Estado | Plan |
| --- | --- | --- | --- |
| H-022 | El veneno de Le Monarque cuenta como "weaken" para Stylish Executioner (proc de invisibilidad) | COMMUNITY_REPORTED [S44]/HYPOTHESIS | Test: matar con veneno de Monarque con Stylish equipado → ¿invis? |
| H-023 | El bug de Gyrfalcon (invis expirada naturalmente NO otorga Volatile Rounds) sigue vigente en 9.7.0.6 | COMMUNITY_REPORTED [S44/S45] | Test: dejar expirar vs salir disparando → ¿VR? |
| H-024 | El bonus de daño de Oathkeeper por hold se aplica a Wish-Keeper apuntado y se apila con el +50% vs suspendidos | HYPOTHESIS | Test con B2: hold 1 s vs 3 s sobre suspendido |
| H-025 | Los mods de artefacto que potencian arcos (Argent Quiver etc.) están disponibles en el artefacto vigente y aplican a arcos primary | COMMUNITY_REPORTED [S48] | Verificar en juego el artefacto actual |
| H-026 | El rework de Grim Harvest 9.7.0 (shards intrínsecos; shatter por armas Stasis/Kinetic; daño→dodge energy) es vigente tal como describe S48 | COMMUNITY_REPORTED (textos de la comunidad sobre el parche final) | Verificar tooltips en juego; cruzar con Manifest (Grim Harvest texto extraído = rework ✓ ya confirmado en MANIFEST) |
| H-027 | Withering Blade aturde Overload (slow→stun por arquetipo de melee?) o requiere otra fuente | UNKNOWN | Test vs Overload Champion |
| H-028 | El catalizador de Verglas Curve es obtenible y su efecto ("…") funciona como históricamente se describe | HYPOTHESIS/UNKNOWN | Tooltip en juego + Triumphs |
| H-029 | Non-Denouement es arco ARC con Voltshot (extracto del Manifest no resuelve elemento) | HYPOTHESIS (S52 comunidad) | Re-extracción del elemento vía API o en juego |

## 9. Fuentes (nuevas)

- **MANIFEST-4:** Manifest `bnet.66137` (endpoint re-verificado 2026-12-26): kits de subclase (Void/Strand/Arc/Stasis/Solar × 3 clases), Shatter Grenade, melees/granadas, fragmentos Echo/Spark/Whisper/Thread, intrínsecos de Gyrfalcon/Graviton/Sixth Coyote/Oathkeeper/Caliban/Sealed Ahamkara/Mask of Fealty/Renewal/Abeyant/Mindspun/Drengr's Lash/Bleak Watcher/Glacial Harvest/Child of the Old Gods/Astrocyte, perk texts de Le Monarque/Wish-Keeper/Verglas/Trinity, arquetipos de 20 arcos, clases de exóticos (Oathkeeper = HUNTER).
- **S44:** Reddit r/destiny2 — "Best PvE Le Monarque build?" (2026-07-21): Monarque+Gyrfalcon loop vigente; "Le Monarque may be one of THE best use cases for Gyrfalcon's"; veneno+vólatil+weaken en cadena. FORO_COMUNITARIO.
- **S45:** light.gg — Gyrfalcon's Hauberk (act. 2026-09-27): VR 9s PvE/3s PvP; finisher 35%/6 s; overshield reserva (500% class regen; 40 HP/10 s). BD_COMUNITARIA.
- **S46:** Destinypedia — Caliban's Hand (act. 2026-11-17): "perk effect was updated in patch 9.7.0" (scorch ticks→melee energy; ignition kills refund + overflow) + Reddit r/DestinyTheGame (2026-06-17) "Caliban's Hand Is Actually a Universal Melee Exotic". WIKI (transcripción) + FORO.
- **S47:** Destiny2Hub — "Le Monarque 2026 Guide" (2026-10-01): catalizador Unrelenting (curación por bajas rápidas +20 recarga/estabilidad); kiosk Monument (requiere contenido legacy/Forsaken). GUIA_COMERCIAL.
- **S48:** Reddit r/DestinyTheGame — "Stasis Hunters are the secret winners of the final update" (2026-06-12): rework Stasis 9.7.0 (shards intrínsecos, Grim Harvest rework, shatter grenade, mods de artefacto de arco). FORO_COMUNITARIO (múltiples claims → VERIFICAR en juego).
- **S49:** TheGamer — "Stasis Keywords, Aspects, Fragments Explained" (act. 2024-06): Frost Armor 4,5%/stack máx 5 (8 con Rime); slow stacks por fuente (Verglas 100/arrow); Renewal 50% menos daño de enemigos dentro del Duskfield. GUIA_COMUNITARIA.
- **S50:** builders.gg builds Arc/Strand actuales (2025-2026): textos de Bolt Charge, Gifted Conviction, Shinobu's Vow rework, Woven Mail ≈45% DR. BD_COMUNITARIA.
- **S51:** Blueberries.gg — Trinity Ghoul + catalizador (act. 2026-07-31): Forked Lightning = Lightning Rod por cualquier baja Arc; 400 kills; fuentes del arma (RNG/Xur). GUIA_COMERCIAL.
- **S52:** Reddit r/destiny2builds — "Bowbowbow" (2026-06-30): estado de arcos legendarios por elemento (Non-Denouement/Voltshot, Point of the Stag/IB), mods de artefacto de arco. FORO_COMUNITARIO.
- Previas: S01 (notas 9.7.0), S20/S23 (sets), S37 (slots de aspectos), MANIFEST-2b/3.

## 10. Pendientes de verificación en juego (protocolos breves)

1. H-022/H-023 (Monarque-Stylish y bug Gyrfalcon) — Torre/EDZ, 10 repeticiones.
2. H-026/H-027/H-028 (tooltips de Grim Harvest rework, stun de Withering Blade, catalizador Verglas).
3. H-025 (artefacto: mods de arco vigentes) + H-029 (elemento de Non-Denouement).
4. Cobertura de Champions de cada finalista (Overload/Barrier/Unstoppable por fuente real).
5. Números en juego de Frost Armor/Woven Mail/VR para sustituir los COMMUNITY_REPORTED.

**Fin del informe. Sin pruebas en juego: todo lo teórico está etiquetado. La siguiente acción depende de la elección del usuario entre F1/F2/F3.**
