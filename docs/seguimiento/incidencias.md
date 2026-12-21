# Registro de incidencias

Copia de las *issues* con etiqueta `incidencia`. Estados: Abierta → En curso → Resuelta (pendiente de comprobar) → Cerrada.
Prioridad: Alta (bloquea una tarea o una regla de B.3/B.5), Media, Baja.

| ID | Tipo | Problema | Estado |
|---|---|---|---|
| INC-001 | **SIMULACIÓN** | Se acepta una sesión de estudio de 13:00 a 15:00 | Cerrada (simulación) |
| INC-002 | Real | La subida desde la web no incluyó .github ni .gitignore | Cerrada |

---

## INC-001 · [SIMULACIÓN] Se acepta una sesión de estudio fuera de las sesiones fijas

> Caso inventado para probar el procedimiento. Todavía no existe código; no es un fallo real.

- **Detectada:** prueba del caso 5 de B.5 · **Tarea afectada:** T08/T09 · **Prioridad:** Alta
- **Problema:** el backend acepta una reserva del Estudio A de 13:00 a 15:00, aunque el estudio solo admite las sesiones 10–12, 12–14, 16–18, 18–20 y 20–22.
- **Pasos para reproducirlo:**
  1. Iniciar sesión como `cliente_prueba_2`.
  2. Pedir una reserva del Estudio A para el 12/02/2027 de 13:00 a 15:00.
  3. Resultado obtenido: reserva *Confirmada*. Resultado esperado: rechazo y alternativas 12–14 y 16–18.
- **Impacto:** ocupa media sesión de dos clientes distintos y rompe la regla de B.3; el técnico tendría dos sesiones solapadas.
- **Causa:** la validación solo comprobaba solapes, no que el inicio y el fin coincidieran con una sesión fija.
- **Solución:** validar en el servidor que la franja pedida es una sesión (o varias seguidas) del modelo del Estudio A.
- **Comprobación:** repetir los pasos → mensaje «El estudio funciona por sesiones fijas de 2 h» y se muestran 12–14 y 16–18; repetir el caso 1 de B.5 para confirmar que no se ha roto nada.
- **Estado:** Cerrada (simulación). Rama simulada: `fix/INC-001-sesion-estudio`.

---

## INC-002 · La subida desde la web no incluyó .github ni .gitignore

- **Tipo:** real · **Detectada:** revisión de la entrega P02 · **Tarea afectada:** T02 · **Prioridad:** Media
- **Problema:** las plantillas de incidencia, cambio y pull request y el `.gitignore` no estaban en el repositorio, aunque P02 los describía.
- **Pasos para reproducirlo:** 1) Subir la carpeta del proyecto arrastrándola a «Add file → Upload files». 2) Revisar la raíz del repositorio. Resultado: no aparecen `.github/` ni `.gitignore`. Esperado: que estén.
- **Impacto:** sin plantillas, las issues no siguen el formato acordado y la documentación no coincidía con el repositorio.
- **Causa:** la subida desde la web no incluye carpetas ni archivos cuyo nombre empieza por punto.
- **Solución:** crear los archivos con «Add file → Create new file» (commits 2ce1422, 072719f y f39308e).
- **Comprobación:** la raíz muestra `.github/` y `.gitignore`, y «New issue» ofrece las plantillas.
- **Estado:** Cerrada.
