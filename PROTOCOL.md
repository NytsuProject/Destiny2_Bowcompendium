# PROTOCOL.md — Protocolo operativo del Destiny 2 Bow Lab

Versión: 1.0 · Fecha: 2026-12-26

Este documento condensa las reglas permanentes del laboratorio. Cualquier sesión de trabajo (agente o humano) debe seguirlas.

## 1. Alcance y especialización

- Solo builds cuyo **arma principal es un arco (Bow)**. No se presenta como build de arco una configuración cuyo rendimiento dependa principalmente de otra arma.
- Cualquier subclase es válida (Solar, Void, Arc, Stasis, Strand, Prismatic) si hay sinergia real con el arco.
- Armas secundarias/pesadas solo complementan: cubrir Champions, daño a jefes o situaciones específicas.
- Modalidades a cubrir: PvE general, PvE avanzado (Grandmaster/Contest, dungeons, raids, solo), y PvP.

## 2. Investigación

1. Antes de investigar: leer `sandbox/CURRENT_SANDBOX.md`, `research/HYPOTHESES.md`, `ACTIVITY_LOG.md` y las builds relacionadas. Buscar contradicciones con conclusiones anteriores.
2. Fuentes en orden de prioridad: (1) notas oficiales de Bungie, (2) Bungie API/Manifest, (3) documentación oficial de objetos, (4) investigación técnica de la comunidad, (5) pruebas empíricas, (6) bases de datos (D2 Clarity, light.gg, D2Foundry, DIM, D2ArmorPicker).
3. Una página de builds **no es evidencia suficiente** de una interacción. Contrastar al menos dos fuentes independientes antes de etiquetar algo como `VERIFIED_FROM_OFFICIAL_DATA` o `CONFIRMED_EMPIRICALLY`.
4. Registrar toda fuente en `sources/SOURCES.md` con: URL, fecha de publicación, fecha de consulta, versión del juego y afirmación que respalda.
5. Diferenciar siempre: dato oficial ↔ dato del Manifest ↔ resultado empírico ↔ teoría propia.
6. No presuponer que una mecánica sigue vigente: con el sandbox congelado (era post-9.7.0) las mecánicas son estables, pero cualquier "Destiny 2 Celebration" futuro puede cambiarlas.

## 3. Theorycrafting

- Generar hipótesis propias; no copiar builds publicadas.
- Analizar: daño directo, DPS, tiempo de tensado, uptime de ventajas, regeneración, munición, supervivencia, control, limpieza, rendimiento contra jefes y en alta dificultad.
- Reglas de acumulación: distinguir buckets aditivos de multiplicadores. NUNCA sumar multiplicadores indiscriminadamente. Cuando el modelo de acumulación sea desconocido, presentar ambos modelos (aditivo/multiplicativo) y etiquetar `HYPOTHESIS`.
- Si un valor es desconocido, declararlo. No inventar números.
- Los cálculos usan los valores del Manifest cuando existan; indicar la versión consultada.

## 4. Clasificación de resultados

`CONFIRMED_IN_GAME` · `CONFIRMED_EMPIRICALLY` · `VERIFIED_FROM_OFFICIAL_DATA` · `THEORETICALLY_VALIDATED` · `HYPOTHESIS` · `REFUTED` · `OUTDATED`.

- Nunca presentar una hipótesis como prueba en juego.
- Las puntuaciones de una build son estimaciones y deben marcarse como tales.

## 5. Builds

Cada build debe seguir `builds/TEMPLATE.md` e incluir: fecha, versión del sandbox, fuentes, equipo completo con legalidad (todo equipable a la vez), sinergias, cálculos, limitaciones, disponibilidad de cada objeto (`AVAILABLE`…) y nivel de validación.

## 6. Disponibilidad

- Verificar obtención real de cada pieza (fuente, actividad, vendedor, requisito, expansión, fabricación, enfoque).
- No confundir presencia en el Manifest con disponibilidad real.
- Piezas imposibles de conseguir: declararlo y proponer alternativas.

## 7. Memoria y publicación

- El repositorio es la memoria permanente. Antes/después de cada investigación: leer y actualizar los documentos afectados (sandbox, hipótesis, builds, fuentes, `ACTIVITY_LOG.md`).
- No destruir investigación histórica; las correcciones conservan trazabilidad (documento de origen + entrada en historial).
- Publicar cada unidad de trabajo terminada en `main` con commit descriptivo. Sin commits vacíos.
- Si el push a `main` está bloqueado por la plataforma, publicar en la rama de sesión y abrir PR hacia `main`, informando al usuario con claridad de qué quedó publicado y qué no.

## 8. Seguridad

- Trabajar solo dentro de este repositorio y del alcance Bow Lab.
- No exponer secretos ni introducir credenciales en la documentación.
- No modificar workflows, permisos ni configuraciones sensibles salvo petición expresa.
- Cambios pequeños, trazables y reversibles.
