# OndaSonora · Onda Sonora Espacios

Proyecto Intermodular de 2.º DAM (curso 2026-2027). Aplicación de reservas para una empresa **ficticia** que alquila una sala de conciertos (Sala Eco), un estudio de grabación (Estudio A) y dos salas de ensayo (Ensayo 1 y Ensayo 2).

> Estado actual: **análisis y organización**. Todavía no hay código de backend ni de clientes.

## Estructura

| Carpeta | Contenido |
|---|---|
| `docs/analisis/` | Análisis del servicio (P01) y sus versiones corregidas. |
| `docs/seguimiento/` | Plan de tareas (exportación del tablero), registro de incidencias, registro de cambios y actas de revisión. |
| `docs/entregas/` | PDF entregado en cada actividad (P01, P02…), con la versión en el nombre. |
| `docs/evidencias/` | Capturas comentadas del tablero, el historial y las incidencias. |
| `backend/` | Servidor: reglas de reserva, datos y API (fase T06 en adelante). |
| `cliente-app/` | App para clientes: disponibilidad, reservar, mis reservas (T13). |
| `gestion-web/` | Zona de gestión para recepción y técnicos (T14). |
| `.github/` | Plantillas de incidencia, cambio y pull request. |

## Cómo se trabaja

- Rama `main`: siempre estable; solo recibe cambios revisados.
- Ramas de trabajo: `tarea/T07-login-roles`, `fix/INC-002-solape-estudio`, `docs/P02-seguimiento`.
- Mensajes de commit: `tipo(zona): qué cambia (Txx | INC-xxx | CR-xxx)`.
  Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.
- Cada entrega se marca con una **etiqueta** (`v0.1.0` = P01, `v0.2.0` = P02…) y una *release* con el PDF adjunto. Ver `CHANGELOG.md`.

## Seguimiento

- Tablero: GitHub Projects «OndaSonora» (columnas Backlog, Por hacer, En curso, En revisión, Hecho).
- Incidencias: GitHub Issues con la plantilla *Incidencia*; copia en `docs/seguimiento/incidencias.md`.
- Cambios de alcance o planificación: plantilla *Solicitud de cambio*; copia en `docs/seguimiento/cambios.md`.
