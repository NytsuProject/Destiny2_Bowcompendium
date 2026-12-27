# H-023 — Hoja de resultados en juego (Gyrfalcon × expiración de invisibilidad)

**Estado: PENDIENTE — sin datos todavía.** Hoja de toma de datos del protocolo `audit/BUILD-003_AUDIT_REPORT.md` §V-3 (VALIDATION-003). Rellenar IN GAME con observación directa — no se aceptan valores estimados ni deducidos de guías. Devolver esta hoja cumplimentada para procesar las etiquetas y actualizar B003/HYPOTHESES en una v3.

**Configuración obligatoria (= B003 v2):** Hunter Void Nightstalker · Gyrfalcon's Hauberk · Le Monarque · Stylish Executioner + Vanishing Step · Echo of Undermining / Starvation / Harvest / Obscurity · Gambler's Dodge.
**Echo of Persistence: NO equipado** (si se prueba con él, hacerlo como condición separada y marcarlo — B003 no lo lleva).
**Artefacto:** sin perks que otorguen Volatile. Sin Collective Obligation en el inventario. Mismo lugar para las 3 condiciones.

**Versión del juego:** ________ (leer en pantalla de inicio; esperado 9.7.0.6)

---

## CONDICIÓN A — Expiración natural

- Volatile Rounds aparece: __/10
- Efecto confirmado sobre enemigos: __/10
- Duración observada del icono (si aparece): ________
- Observaciones: ________

## CONDICIÓN B — Ruptura con A499 (cinética)

- Volatile Rounds aparece: __/10
- Siguiente disparo de Monarque recibe Volatile: __/10
- Observaciones (¿qué disparo recibió el buff?): ________

## CONDICIÓN C — Ruptura con Le Monarque

- Volatile Rounds aparece: __/10
- Primer disparo recibe Volatile: __/10
- Segundo disparo recibe Volatile: __/10
- Tercer disparo recibe Volatile: __/10
- Observaciones: ________

## Evidencia

- Capturas: ________
- Vídeo: ________
- Errores o repeticiones descartadas (con motivo): ________

---

## Lectura de resultados (criterios pre-registrados, §V-3 — se aplican al recibir datos reales)

| Patrón observado | Interpretación | Acción documental |
| --- | --- | --- |
| A = 0/10 y B/C ≥ 9/10 | Bug vigente: la expiración natural NO da VR | Rotación B003 (salir disparando) es necesaria → H-023 `CONFIRMED_EMPIRICALLY` (con evidencia del usuario) |
| A ≥ 9/10 | Bug corregido en algún punto ≤ 9.7.0.6 | Rotación simplificada → H-023 `REFUTED` (ya no reproduce) → B003 v3 §7 |
| Solo C funciona, B no | Comportamiento parcial/otro mecanismo | Registrar; NO generalizar a armas/configuraciones no probadas |
| Fallo solo con Persistence equipado | No afecta a B003 (no lo lleva) | Documentar explícitamente |
| Icono aparece pero el efecto no | Discrepancia HUD/efecto | Priorizar el efecto real sobre el icono (regla §V-3) |

Cualquier otro patrón: pegar los datos crudos e interpretarlos en la siguiente sesión sin forzar etiquetas.
