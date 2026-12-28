# 🟠 Misión 0.3 (Reto Oro — Caso Empresa): El Dashboard Lento de `Copiloto` (De `3NF` a Esquema Estrella de Kimball)

> **Nivel:** 🟠 Oro (+100 XP) · **Tiempo estimado:** 25–35 min · **Prerrequisito:** Superar el check previo de Métricas (`Fact`) vs Dimensiones (`Dim`) en el chat.
> **Regla de Oro de Fase 0:** Todo escrito con tus propias manos en VS Code (0% IA) y entregado mediante **flujo completo de rama en Git + `merge` + `git push` a GitHub**.

---

## 📩 Correo Urgente de tu Socio de Operaciones en `Copiloto`

> **De:** Socio Operativo (`ops@copiloto.co`)
> **Asunto:** ¡Alejo, el tablero de ofertas OCR en Barranquilla y Santa Marta se queda colgado!
>
> *"Alejo, tenemos un problema serio. En la base de datos de producción de la app (`PostgreSQL OLTP`) ya acumulamos **12 millones de ofertas leídas por OCR** en la calle. Nuestro modelo `3NF` actual tiene todo súper separado en **7 tablas encadenadas** para no repetir datos:*
>
> 1. `ofertas_ocr` (`id_oferta`, `fecha_hora`, `id_conductor`, `id_plataforma`, `id_barrio_origen`, `tarifa_cop`, `distancia_recogida_metros`, `distancia_viaje_metros`, `tiempo_estimado_segundos`, `semaforo_decision`, `fue_aceptada`)
> 2. `conductores` (`id_conductor`, `nombre`, `correo`, `id_vehiculo`)
> 3. `vehiculos` (`id_vehiculo`, `placa`, `id_modelo`, `tipo_combustible`)
> 4. `modelos_vehiculo` (`id_modelo`, `nombre_modelo`, `id_marca`)
> 5. `marcas_vehiculo` (`id_marca`, `nombre_marca`)
> 6. `barrios` (`id_barrio`, `nombre_barrio`, `zona_caliente`, `id_ciudad`)
> 7. `ciudades` (`id_ciudad`, `nombre_ciudad`, `departamento`)
> *(Además de `plataformas` con `id_plataforma`, `nombre_plataforma`, `comision_porcentaje`).*
>
> *Hoy quise armar un tablero analítico para responder rápido:*
> - *¿Cuánto dinero total ofrecieron y cuántos metros/segundos promedio tienen las ofertas por **Ciudad y Barrio**, por **Marca de Carro**, por **Plataforma** (InDrive vs Uber), por **Hora del día / Día de la semana** y según el **Semáforo de Copiloto** (VERDE / AMARILLO / ROJO)?*
> - *¡Cuidado! A veces el OCR falla leyendo `distancia_recogida_metros` y llega vacío.*
>
> *Cada vez que filtro en el dashboard sobre las 7 tablas encadenadas, tarda 45 segundos. **Necesito que me diseñes aquí abajo el Esquema Estrella (`Star Schema` de Kimball) para nuestra bodega analítica (`DuckDB / Power BI`), sin perder precisión financiera ni caer en trampas con datos vacíos.**"*

---

## 🛠️ Tu Entrega de Arquitecto (Escribe debajo de cada punto)

### 1. La Tabla Central de Hechos (`fact_ofertas_ocr`)


### 2. Las Tablas de Dimensiones (`dim_...`) — Aplastando la Telaraña `3NF`
*(Pista de Arquitecto: En vez de obligar a dar 3 saltos `conductor -> vehiculo -> modelo -> marca` o `barrio -> ciudad`, aplasta las jerarquías descriptivas en Dimensiones limpias a **1 solo salto** de la `Fact`. Incluye también una dimensión de tiempo/calendario).*

Escribe cada tabla **`dim_...`** con:
- **Nombre de la tabla y su `Grain`:**
- **Sus columnas con Tipo de Dato físico y su `[PK]`:**

### 3. Defensa Senior (Las 2 Trampas de Producción)
1. **Trampa del OCR con `NULL`:** Si en una fila `distancia_recogida_metros` llegó `NULL` (el OCR no alcanzó a leerla) y `distancia_viaje_metros` es `5000`, ¿qué pasará en tu tabla de hechos si calculas `distancia_total = distancia_recogida_metros + distancia_viaje_metros` directamente con `+`? ¿Cómo evitarías ese desastre sin mentir diciendo que todas las no leídas fueron `0` en la base original?
2. **`3NF` vs `Kimball`:** Explícale a tu socio en 3 líneas (sin jerga memorizada) **por qué NO debemos borrar las 7 tablas `3NF` de la app en vivo**, sino mantener **ambos mundos** (`3NF` en la app + `Estrella` en analítica).

---

## 🌿 Entrega Profesional con Flujo Completo Git + GitHub (Zero-Mouse)
1. Crea una rama nueva para este reto: `feature/reto-oro-estrella`
2. Guarda tus respuestas en este archivo, haz `git status`, `git diff`, `git add` y `git commit` (usando Conventional Commits: `feat(fase-0): ...`).
3. Regresa a `main`, haz `git merge` de tu rama y dispara `git push` para que suba a tu GitHub real.


Respuestas

### 1. Tabla de Hechos Central
- Tabla `fact_ofertas_ocr` (Grain: 1 fila = 1 oferta de viaje individual leida por OCR):
  - `id_oferta` (int64) [PK]
  - `id_tiempo` (int64) [FK -> apunta a dim_tiempo]
  - `id_conductor` (int64) [FK -> apunta a dim_conductor]   <-- (pon aquí todas las FKs hacia tus dimensiones)
  - `id_barrio_origen` (int64) [FK -> apunta a dim_ubicacion]              <-- (pon aquí todas las mediciones numéricas de la oferta)
  - id_plataforma (int64)  [FK -> apunta a dim_plataforma]
  - id_semaforo (int64) [FK -> apunta a dim_semaforo]
  - fue_aceptada (boolean)

  - `tarifa_cop` (int64) [MÉTRICA]
  - `distancia_recogida_metros` (int64) [MÉTRICA]
  - `distancia_viaje_metros` (int64) [MÉTRICA]
  - `tiempo_estimado_segundos` (int64) [MÉTRICA]
  
 ### 2. Tablas de Dimensiones (Puntas de la Estrella a 1 salto)
- Tabla dim_tiempo (Grain: 1 fila = 1 hora específica del calendario):
id_tiempo (int64) [PK], fecha_hora (timestamp), hora_dia (int64), dia_semana (text)

- - Tabla `dim_ubicacion` (Grain: 1 fila = 1 barrio único con su ciudad y departamento):
  - `id_barrio` (int64) [PK], `nombre_barrio` (text), `zona_caliente` (boolean), `nombre_ciudad` (text), `departamento` (text)

- Tabla `dim_conductor` (Grain: 1 fila = 1 conductor unico y un vehiculo):
  - `id_conductor` (int64) [PK], `nombre` (text), `correo` (text), `placa` (text), `tipo_combustible` (text), `nombre_modelo` (text), `nombre_marca` (text).

- Tabla `dim_plataforma` (Grain: 1 fila = 1 de plataforma para  conductores y su respectiva comision):
  - `id_plataforma` (int64) [PK], `nombre_plataforma` (text), `comision_porcentaje` (NUMERIC).

- Tabla `dim_semaforo` (Grain: 1 fila = 1 estado/color del semaforo):
  - `id_semaforo` (int64) [PK], `color_semaforo` (text).

  

### 3. Defensa Senior
1. Trampa OCR con NULL: Da null, ya que NULL, contamina todo, asi que si sumo cualquier cosa con Null, el unico resultado que daria es null.

 ¿Y cómo evitas ese daño en la suma sin mentir guardando 0 fijo en la base original?

 Se sumaria, temporalmente con un 0.
2. Por qué mantener 3NF en la app y Estrella en analítica: Estrella lo utilizamos para optimizacion, leer consultar, millones de filas rapido, 3NF se utiliza mas para guardar o actualizar datos en especifico sin duplicar ni da;ar datos.