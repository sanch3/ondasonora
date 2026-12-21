# Registro de cambios de alcance o planificación

Estados: Propuesto → Aceptado / Rechazado → Aplicado → Verificado.

| ID | Cambio | Estado |
|---|---|---|
| CR-001 | Regla para sesiones de estudio sin técnico asignado | Aplicado en la memoria v0.3.0; verificar en T12 |
| CR-002 | Clientes según la arquitectura común (Android y cliente gráfico) | Aplicado en la memoria; pendiente renombrar carpetas |
| CR-003 | Nueva tarea T17 para la memoria inicial | Aplicado |

---

## CR-001 · Regla para sesiones de estudio sin técnico asignado

- **Origen:** al planificar T12 vi que el análisis P01 v1.0 dice que una sesión de estudio queda confirmada «a falta de asignar técnico», pero no indica qué pasa si nadie la asigna.
- **Qué cambia:** se añade una regla a B.3/B.5: si 24 h antes del inicio una sesión no tiene técnico, aparece como aviso en la agenda de recepción. La reserva no se cancela automáticamente.
- **Por qué:** sin esta regla un cliente podría llegar al estudio sin técnico.
- **Efecto:** alcance +1 aviso en la agenda (T12, +2 h). No cambia otras fechas.
- **Decisión:** aceptado (es una aclaración pequeña dentro del alcance).
- **Aplicación:** memoria v0.3.0 (apartado 3.2 y excepción E9) y T12 con 10 h en el tablero.
- **Verificación:** comprobar que P01 v1.1 incluye la regla y, cuando exista T12, probar una sesión sin técnico a menos de 24 h.

---

## CR-002 · Clientes según la arquitectura común

- **Origen:** la guía de la memoria fija una arquitectura con backend, API, cliente gráfico y cliente Android.
- **Qué cambia:** la «app cliente» pasa a ser el **cliente Android** (clientes) y la «zona de gestión web» pasa a ser el **cliente gráfico** (recepción y técnicos). Carpetas: `cliente-app/` → `cliente-android/` y `gestion-web/` → `cliente-grafico/`.
- **Por qué:** alinear el proyecto con los módulos técnicos sin cambiar las funciones del análisis.
- **Efecto:** cambian nombres de T03, T04, T13 y T14; no cambian horas ni fechas.
- **Decisión:** aceptado.
- **Aplicación:** memoria v0.3.0 (apartados 4 y 5); renombrar carpetas pendiente.
- **Verificación:** las carpetas del repositorio y el tablero usan los nombres nuevos.

## CR-003 · Tarea para la memoria inicial

- **Origen:** la memoria inicial (P03) no tenía tarea propia; T16 incluía toda la memoria y dependía de T15.
- **Qué cambia:** nueva tarea **T17 · Memoria inicial (P03)**, 10 h, dic. 2026. T16 pasa a «Memoria final y defensa».
- **Efecto:** total previsto 168 h (156 + 2 por CR-001 + 10 por T17).
- **Decisión:** aceptado.
- **Aplicación:** tablero, `tareas.csv` y memoria v0.3.0 (apartado 7).
- **Verificación:** T17 en el tablero y en la tabla 7.1.
