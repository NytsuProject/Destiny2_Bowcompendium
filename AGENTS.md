# AGENTS.md — Punto de entrada obligatorio del Destiny 2 Bow Lab

**Creado por AUDIT-001 (2026-12-26).** Este archivo es el documento de entrada del repositorio para cualquier agente o colaborador. Remite a `PROTOCOL.md` y NO duplica sus reglas: ante cualquier conflicto, prevalece `PROTOCOL.md`.

## Instrucción permanente (resumen normativo)

1. **Alcance:** solo builds cuyo arma principal es un arco (Bow) de Destiny 2. Cualquier subclase con sinergia real. El arco es el protagonista.
2. **Antes de investigar:** leer `sandbox/CURRENT_SANDBOX.md`, `research/HYPOTHESES.md`, `sources/SOURCES.md`, `ACTIVITY_LOG.md` y las builds relacionadas. No contradecir conclusiones sin evidencia y trazabilidad.
3. **Niveles de evidencia:** `CONFIRMED_IN_GAME` > `CONFIRMED_EMPIRICALLY` (solo con pruebas reproducibles identificables) > `VERIFIED_FROM_OFFICIAL_DATA` (solo notas oficiales leídas directamente o Manifest verificado) > `THEORETICALLY_VALIDATED` > `COMMUNITY_REPORTED` > `HYPOTHESIS`. `REFUTED` y `OUTDATED` se conservan con trazabilidad. **Una guía comercial o build publicada nunca eleva el nivel de evidencia.**
4. **Manifest:** usar `weapons/manifest/bows_extract.json` como base; verificar la versión del Manifest en cada sesión (endpoint `https://www.bungie.net/Platform/Destiny2/Manifest/`) y regenerar el extracto si cambia. Procedencia y pipeline: `weapons/manifest/PROVENANCE.md`.
5. **No inventar datos:** lo desconocido se declara `UNKNOWN` con su causa. No sumar multiplicadores sin modelo de acumulación verificado.
6. **Builds:** seguir `builds/TEMPLATE.md`. Declarar legalidad, limitaciones, disponibilidad (`AVAILABLE`…) y nivel de validación. Puntuaciones = estimaciones.
7. **Memoria:** tras cada unidad de trabajo, actualizar los documentos afectados + `ACTIVITY_LOG.md`. No destruir historia.
8. **Publicación:** commit descriptivo y push de cada unidad terminada según `PROTOCOL.md` §7. Si la plataforma de la sesión no permite publicar en `main`, documentar el bloqueo y la capacidad necesaria; no sustituir el flujo por acciones no autorizadas.
9. **Seguridad:** no exponer secretos; no modificar workflows/permisos; cambios pequeños, trazables, reversibles.

## Nota de arquitectura (AUDIT-001 §7)

El entorno de ejecución de este agente (Arena Agent Mode) no documenta la carga automática de archivos de instrucciones del repositorio: las instrucciones de sesión llegan por el sistema de la plataforma y por los mensajes del usuario. `AGENTS.md` existe como **documento de entrada normativo del repositorio** (convención AGENTS.md estándar) para cualquier agente/humano que entre al repo; si un entorno lo auto-carga, estas reglas son las primeras leídas. La fuente de verdad operativa sigue siendo `PROTOCOL.md`.
