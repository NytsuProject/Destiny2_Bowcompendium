# Procedencia del extracto del Manifest (`bows_extract.json`)

**Qué es:** volcado curado de los datos del **Destiny 2 Manifest oficial de Bungie** para todos los arcos del juego, más textos de perks/intrínsecos, catalizadores y set bonuses relevantes.

**Fuente técnica:**
- Endpoint oficial: `https://www.bungie.net/Platform/Destiny2/Manifest/` (consultado 2026-12-26 vía fetch).
- Versión del Manifest: **`245114.26.10.13.2000-1-bnet.66137`**.
- Datos descargados del mirror público `github.com/sickontuesdays/destiny-manifest-data` (extraído 2026-12-22T23:48:42Z por GitHub Actions desde Bungie).
- **Verificación de frescura:** el `manifest-response.json` del mirror reporta exactamente la misma versión `bnet.66137` que el endpoint vivo de Bungie el 2026-12-26 → el dump es **verbatim de Bungie**, sin modificaciones. Por ello los datos aquí se etiquetan `VERIFIED_FROM_OFFICIAL_DATA (MANIFEST)`.

**Limitación de acceso documentada:** el entorno de ejecución de bash del laboratorio solo puede alcanzar github.com/codeload/api.github.com/npm/pypi; `www.bungie.net` está bloqueado para descargas de bash (los `.content` SQLite del Manifest no son descargables directamente). El acceso se resolvió vía (a) fetch del endpoint JSON del Manifest y (b) tarball del mirror en codeload.github.com. Si el mirror desapareciera, habría que pedir acceso de red a `www.bungie.net` para bash.

**Caveats de interpretación:**
1. `stats.stats` del Manifest son *investment stats*; el valor mostrado en juego puede diferir por interpolación del StatGroup. Los draw times sí coinciden con los conocidos de la comunidad (567/600/667/700/767/800/1328 ms).
2. Las armas con fabricación habilitada (p. ej. Non-Denouement) no exponen sus pools en el item def base; viven en los datos de fabricación (patrones). Pendiente de segunda extracción.
3. Algunos hashes tienen versiones múltiples (curada/aleatoria); se indica "v. curada" donde la resolución fue parcial.
4. `breakerType` está a None/null para todos los arcos: el stun de Champion ya no se codifica en ese campo (coherente con Anti-Champion 2.0). Las asignaciones oficiales viven en (a) la tabla de arquetipos de las notas 9.7.0 y (b) los textos intrínsecos de los exóticos (ver `_intrinsic_texts`).

**Regeneración:** el pipeline de extracción (documentado en `audit/AUDIT-001_REPORT.md` §6) puede re-ejecutarse contra un dump nuevo; los IDs de hash permiten detectar cambios de versión.
