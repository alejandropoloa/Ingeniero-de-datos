# 🔵 Misión 0.2 (Plata — Reserva Offline 0-Tokens): Cirugía `3NF` de Copiloto + Flujo Git Real

> **¿Cuándo hacer esta misión?** Hazla **DESPUÉS** de terminar `Mision-01-Hoja-En-Blanco.md` (o úsala como tu **reserva de emergencia** cualquier día que te quedes con `0 tokens` y quieras seguir avanzando XP por tu cuenta).
> **Recompensa en juego:** Hasta **+50 XP (Plata)** + **+35 XP** si adjuntas tus notas del juego *Learn Git Branching*.

---

## Parte A — El Desastre de la "Sábana SaaS" en `Copiloto` (Papel / Markdown, Cero Código SQL aún)

Imagina que un programador novato intenta guardar toda la operación de **Copiloto** en Barranquilla y Santa Marta dentro de **UNA SOLA TABLA** llamada `sabana_copiloto`:

| `id_fila` | `correo_conductor` | `ciudad_conductor` | `placa_vehiculo` | `consumo_km_galon` | `plan_nombre` | `precio_plan_pesos` | `mes_cobro` | `estado_pago` |
| :---: | :--- | :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| `1` | `alejo@copiloto.co` | `Barranquilla` | `BAQ-777` | `42` | `Pro Mensual` | `29900` | `2026-11` | `APROBADO` |
| `2` | `alejo@copiloto.co` | `B/quilla` | `BAQ-777` | `42` | `Pro Mensual` | `29900` | `2026-12` | `APROBADO` |
| `3` | `diego@copiloto.co` | `Santa Marta` | `SMR-555` | `38` | `Pro Mensual` | `34900` | `2026-12` | `PENDIENTE` |

### ✍️ Responde aquí mismo debajo de cada pregunta (con tus palabras, cero copia de internet):

1. **Definición de `Grain`:** En esa tabla `sabana_copiloto` tal como está hoy, ¿qué representa exactamente **1 fila**?
2. **Las 3 Anomalías Reales de Negocio:**
   - **Anomalía A (Inconsistencia / Actualización):** Mira las filas `1` y `2` (`Barranquilla` vs `B/quilla`) y mira `precio_plan_pesos` en la fila `3` (`29900` vs `34900` para el mismo `Pro Mensual`). ¿Qué pasa cuando pidas un reporte de *"Ingresos por Ciudad"* o cambies el precio del plan `Pro Mensual`?
   - **Anomalía B (Inserción):** Imagina que lanzas un plan nuevo llamado `Plan Flota Élite` que cuesta \$79.900, pero **todavía ningún conductor lo ha comprado**. En esa sábana única donde cada fila es un cobro, ¿puedes registrar ese plan nuevo sin inventar un conductor falso lleno de `NULL`? ¿Por qué?
   - **Anomalía C (Borrado):** Si `diego@copiloto.co` fue el único conductor de `Santa Marta` y alguien borra la fila `3` porque el pago falló, ¿qué otra información valiosa de tu negocio acabas de perder sin querer?
3. **Tu Diseño Relacional Limpio (`3NF` en Cajitas):**
   - Parte esa sábana en **4 tablas independientes** (`conductores`, `vehiculos`, `planes`, `pagos_suscripcion`).
   - Para **cada una de las 4 tablas**, escribe:
     - Nombre de la tabla y su **`Grain`** (*"1 fila = ..."*).
     - Sus columnas (indicando entre paréntesis el **Tipo de Dato físico**: `int64`, `float`, `text`, `boolean`, `date`).
     - Cuál columna es su **`Primary Key (PK)`** y cuáles son **`Foreign Keys (FK)`** (y a qué tabla apuntan).

---

## Parte B — Entrenamiento Local de Terminal y Git (100% Sin Mouse, 0 Tokens)

1. Entra a https://learngitbranching.js.org/?locale=es_ES y supera los ** primeros 4 niveles** (*Introducción a Commits de Git*: `git commit`, `git branch`, `git checkout`, `git merge`).
2. Escribe aquí abajo en 3 líneas con tus palabras: **¿Qué es realmente una rama (`branch`) en Git bajo el capó y para qué sirve trabajar en una rama antes de tocar `main`?**
3. Abre **PowerShell** en la carpeta `Ingeniero de Datos` y ejecuta tú mismo a mano:
   - `git status`
   - `git diff` (para leer con tus propios ojos qué líneas cambiaste)
   - `git add 01-Laboratorios-Practicas/Fase-00-Cimientos/Mision-02-Reserva-Offline-Git-y-3NF.md`
   - `git commit -m "feat(fase-0): resolver mision 0.2 diseno 3NF copiloto y ramas git"`

*(Cuando regresen tus tokens, solo escribe en el chat: `"Profe, califícame la Misión 0.2"`).*


Respuestas

- Tabla `conductores` (Grain: 1 fila = 1 conductor único):
  - `id_conductor` (int64) [PK], `correo_conductor` (text), `ciudad_conductor` (text)
- Tabla `vehiculos` (Grain: 1 fila = 1 vehiculo unico):
  - `placa_vehiculo` (text) [PK], `id_conductor` (int64) [FK -> apunta a tabla conductores], `consumo_km_galon` (int64)
- Tabla `planes` (Grain: 1 fila = 1 plan del catálogo):
  - `id_plan` (int64) [PK], `plan_nombre` (text), `precio_plan_pesos` (int64)
- Tabla `pagos_suscripcion` (Grain: 1 fila = 1 cobro mensual a un conductor):
  - `id_pago` (int64) [PK], `id_conductor` (int64) [FK -> apunta a conductores], `id_plan` (int64) [FK -> apunta a planes], `mes_cobro` (text), `estado_pago` (text)

