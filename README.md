# Destiny 2 Bow Lab — Bowcompendium

Base de conocimiento permanente del **Destiny 2 Bow Lab**: investigación, theorycrafting y optimización de builds cuyo arma principal sea un **arco (Bow)** en Destiny 2.

> Idioma de trabajo: español (terminología del juego en inglés). Última actualización: 2026-12-26.

## Qué es este repositorio

No es una colección de builds de Internet. Es un cuaderno de laboratorio: cada afirmación se clasifica por su nivel de verificación, cada build indica sus fuentes, sus cálculos y sus limitaciones, y las conclusiones invalidadas se marcan como obsoletas conservando su historial.

## Mapa del repositorio

| Ruta | Contenido |
| --- | --- |
| `PROTOCOL.md` | Protocolo operativo del laboratorio (reglas de investigación, validación y publicación). |
| `sandbox/CURRENT_SANDBOX.md` | Documento central del estado del sandbox (versión, parches, mecánicas vigentes). |
| `sandbox/history/` | Historial de cambios (nunca se sobrescribe información histórica). |
| `weapons/EXOTIC_BOWS.md` | Catálogo de arcos exóticos. |
| `weapons/LEGENDARY_BOWS.md` | Catálogo de arcos legendarios relevantes. |
| `research/` | Mecánicas analizadas, cálculos e hipótesis. |
| `research/HYPOTHESES.md` | Registro de hipótesis con estado y plan de verificación. |
| `builds/` | Builds documentadas (`BUILD_INDEX.md`) y plantilla estándar. |
| `sources/SOURCES.md` | Registro central de fuentes (URL, fechas, afirmación respaldada). |
| `ACTIVITY_LOG.md` | Registro de actividad de cada sesión de investigación. |

## Estado del sandbox (resumen rápido)

- **Versión comprobada**: Update 9.7.0.6 (20-oct-2026) + hotfix de mantenimiento 19-nov-2026.
- **9.7.0 "Monument of Triumph" (9-jun-2026) es la última actualización mayor de Destiny 2.** El sandbox de balance está congelado: no hay más parches de balance planificados. Las builds desarrolladas aquí son estables por diseño.
- Cambios clave para arcos en 9.7.0: +20% daño vs combatientes base, +40% vs élites (adicionales al bucket primario), Anti-Champion 2.0 intrínseco por arquetipo, Adagio sube a +30% en arcos, todos los exóticos tienen catalizador.
- Los eventos estacionales (Dawning, Festival of the Lost, Guardian Games, Solstice) fueron retirados. Sin nuevos artefactos estacionales: los 7 artefactos históricos están disponibles a la vez.

Detalle completo: [`sandbox/CURRENT_SANDBOX.md`](sandbox/CURRENT_SANDBOX.md).

## Convenciones de verificación

Toda afirmación relevante se etiqueta con uno de estos niveles:

| Etiqueta | Significado |
| --- | --- |
| `CONFIRMED_IN_GAME` | Verificado dentro del juego por el laboratorio. |
| `CONFIRMED_EMPIRICALLY` | Reportado por pruebas empíricas de jugadores especializados (cita). |
| `VERIFIED_FROM_OFFICIAL_DATA` | Confirmado contra notas oficiales de Bungie o datos del Manifest/API. |
| `THEORETICALLY_VALIDATED` | Validado por cálculo teórico sobre datos verificados (marcar supuestos). |
| `HYPOTHESIS` | Hipótesis sin verificar; no usar como hecho. |
| `REFUTED` | Refutado; se conserva para trazabilidad. |
| `OUTDATED` | Era correcto; dejó de aplicar por un parche o cambio de sistema. |

Los estados de obtención se etiquetan: `AVAILABLE`, `AVAILABLE_WITH_REQUIREMENTS`, `LIMITED_AVAILABILITY`, `UNAVAILABLE`, `UNKNOWN`.

## Cómo colaborar / cómo opera el agente

Ver [`PROTOCOL.md`](PROTOCOL.md). Resumen: investigar → documentar → verificar → publicar. El repositorio es la memoria; cada sesión debe leerlo antes de investigar y actualizarlo después.
