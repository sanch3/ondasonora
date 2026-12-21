# Registro de cambios de alcance o planificación

Estados: Propuesto → Aceptado / Rechazado → Aplicado → Verificado.

| ID | Cambio | Estado |
|---|---|---|
| CR-001 | Regla para sesiones de estudio sin técnico asignado | Aceptado, pendiente de aplicar |

---

## CR-001 · Regla para sesiones de estudio sin técnico asignado

- **Origen:** al planificar T12 vi que el análisis P01 v1.0 dice que una sesión de estudio queda confirmada «a falta de asignar técnico», pero no indica qué pasa si nadie la asigna.
- **Qué cambia:** se añade una regla a B.3/B.5: si 24 h antes del inicio una sesión no tiene técnico, aparece como aviso en la agenda de recepción. La reserva no se cancela automáticamente.
- **Por qué:** sin esta regla un cliente podría llegar al estudio sin técnico.
- **Efecto:** alcance +1 aviso en la agenda (T12, +2 h). No cambia otras fechas.
- **Decisión:** aceptado (es una aclaración pequeña dentro del alcance).
- **Aplicación:** P01 v1.1 en `docs/analisis/` y tarea T12 actualizada en el tablero.
- **Verificación:** comprobar que P01 v1.1 incluye la regla y, cuando exista T12, probar una sesión sin técnico a menos de 24 h.
