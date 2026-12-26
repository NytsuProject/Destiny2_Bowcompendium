# Registro de actividad — Destiny 2 Bow Lab

## Sesión 1 — 2026-12-26 · Acta de fundación y línea base del sandbox

**Trabajo realizado:**
1. Levantamiento completo del estado del sandbox con investigación web multi-fuente + verificación directa de las notas oficiales de Bungie 9.7.0 (página bungie.net leída directamente).
2. Descubrimiento clave de misión: Destiny 2 entró en modo legado — 9.7.0 (9-jun-2026) fue la última actualización mayor; el sandbox de balance está congelado. Las builds del lab son estables por diseño.
3. Fundada la estructura del repositorio: protocolo, sandbox central, historial, catálogos de arcos (exóticos/legendarios), mecánicas, hipótesis, plantilla de builds, fuentes y registro de actividad.
4. Documentados 9 arcos exóticos (incl. el nuevo **Heirloom** de Renegades, tipo Crossbow/"Bolt Thrower") y el mapa de arcos legendarios con estados de verificación explícitos.
5. Creada la primera build del laboratorio: **B001 Trinity Ghoul Arc Hunter add-clear** (THEORETICALLY_VALIDATED parcial, limitaciones declaradas).
6. Registrado el hallazgo mecánico central: **Adagio sube a +30% en arcos** y el buff de arcos 9.7.0 (+20% base/+40% élite); modelo de acumulación registrado como H-001 con ambos modelos (aditivo/multiplicativo).

**Hipótesis abiertas:** H-001 a H-012 (`research/HYPOTHESES.md`).

**Deudas de verificación prioritarias:** ver `sandbox/CURRENT_SANDBOX.md` §7 (catalizadores de arcos exóticos, chunks restantes de notas 9.7.0, detalles de arcos legendarios nuevos, Manifest/API para stats).

**Próximos pasos planificados:**
- Extraer stats y pools de perks de todos los arcos vía Manifest/API (levanta los catálogos a VERIFIED_FROM_OFFICIAL_DATA).
- Pasada de verificación de catalizadores de los 9 arcos exóticos.
- Pasada de subclases 2026 (aspectos/fragmentos vigentes por subclase) para habilitar builds completas.
- Builds en cola (ver `builds/BUILD_INDEX.md`): solo-endgame con Wish-Ender, GM con cobertura total de Champions, poison Void con Le Monarque/A Good Shout, Solar ignitions con Ticuu's, Strand suspend con Wish-Keeper, Stasis con Verglas, heavy bows vs jefes, PvP.

**Publicación:** commit en la rama de sesión + PR hacia `main` (limitación de plataforma de la sesión actual: el push directo a main no está permitido por el entorno; el PR queda como puente de un clic).
