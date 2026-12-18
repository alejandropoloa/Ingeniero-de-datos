# 📊 Tablero Oficial de Progreso — Alejandro Polo

> **Este archivo es la memoria viva de tu mentor.** Se lee al iniciar cada sesión y se actualiza automáticamente tras cada reto calificable, laboratorio, proyecto o examen de fase.

---

## 🪪 Estado Actual del Piloto

- **Estudiante:** Alejandro Polo (**Barranquilla / Santa Marta, Colombia** — recién mudado a Barranquilla con internet listo, en vacaciones de UNIMINUTO)
- **Ritmo Real Declarado:** `1 a 2 horas diarias` (~10–14 h/sem base + picos cuando el tema lo atrapa; trabaja 6–8 h en **InDrive + Uber**).
- **Activo Secreto Brutal (`Copiloto` en `C:\Users\Alejandro\Downloads\Proyectos` — Solo Lectura):** Alejandro es creador de **`app.copiloto`** (App Android con telemetría de ofertas Room SQLite v4 + OCR + backend SaaS en **Supabase PostgreSQL** y pagos **MercadoPago**). Aunque los agentes escribieron ese código antes, aquí Alejandro aprenderá desde **0.0 absoluto** a construir con sus propias manos toda la analítica, BI y Data Engineering real de **su propio SaaS + telemetría de calle** (100% respetando Ley 1581 Habeas Data y sin tocar el repo original).
- **Rango Actual:** 🛞 `Novato al Volante (Rango D)`
- **XP Acumulada:** `75 XP` *(Próximo rango a los 500 XP: 🧭 Explorador de Datos)*
- **Promedio General (GPA del Mentor):** `9.1 / 10.0`
- **Fase Activa:** `Fase 0 — El Garaje, Cimientos Mentales y Entorno Pro (~25 horas reales)`
- **Regla de Hierro Activa:** 🔒 **Bloqueo Total de Nivel** — Prohibido avanzar si falla o duda (`≥ 8.5/10` real sin pistas + Speed-Coding `5-3-1` en herramientas de código / Speed-Debugging `5-3-1` en arquitectura).
- **Entorno PC Auditado (100% Operativo):** 16 GB RAM · Git `2.54.0` (repo limpio en `main`, bomba `.git` en `C:\Users\Alejandro` eliminada) · VS Code `1.148` (Modo Espartano 0% IA) · PostgreSQL `18.4` (`localhost:5432`) + DBeaver · DuckDB `2.0.1` · Python `3.13.3` + `uv 0.13.14` · Excel + Power BI Desktop `2.160` (`es-CO`) ✅
- **Meta Táctica #1 (~Mes 5–6 / Fin Fase 3):** Postulaciones activas a **Data Analyst / BI Analyst** (con LinkedIn, Inglés hablado semanal y proyectos reales) → **Salir de plataformas**
- **Meta Final (Mes 12–14):** **Data & AI Engineer Top 1%** (al graduarse / con experiencia real)

---

## 🛣️ Semáforo de Fases y Exámenes Jefe (Requiere ≥ 8.0/10)

| Salida | Fase | Estado | Retos (B/P/O) | Nota Jefe | Proyecto Asociado |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **0** | El Garaje, Cimientos en Papel y Entorno Pro | 🟡 En curso | 2 / 4 | — / 10 | **P01:** Arquitectura Super-App (`3NF` → `Kimball`) |
| **1** | Excel Avanzado Speedrunner y Power Query ETL | 🔒 Pendiente | 0 / 4 | — / 10 | **P02:** Simulador Financiero & Unit Economics Flota |
| **2** | SQL de Élite y Pensamiento en Conjuntos | 🔒 Pendiente | 0 / 5 | — / 10 | **P03:** Auditoría Forense Anticorrupción (`SECOP II`) |
| **3** | Power BI, DAX Profesional y Storytelling | 🔒 Pendiente | 0 / 4 | — / 10 | **P04:** Torre de Control BPO & Última Milla (RLS) |
| **4** | Estadística sin Humo, A/B Testing y Salto Laboral | 🔒 Pendiente | 0 / 4 | — / 10 | **P05:** Laboratorio Fintech A/B Test, Churn y Riesgo |
| **5** | Python Moderno (Core, Pandas, Polars, DuckDB, APIs) | 🔒 Pendiente | 0 / 5 | — / 10 | **P06:** SDK Python Multi-API (`Pydantic` + `Polars`) |
| **6** | Arquitectura Medallion, Docker, dbt y Airflow | 🔒 Pendiente | 0 / 5 | — / 10 | **P07:** DWH "Pulso Urbano Medellín" (Airflow + dbt) |
| **7** | Big Data, Parquet, PySpark y Lakehouse (Databricks) | 🔒 Pendiente | 0 / 4 | — / 10 | **P08:** Lakehouse +30M Viajes (Spark + Delta/Iceberg) |
| **8** | Cloud (AWS + MS Fabric), Terraform, CI/CD y FinOps | 🔒 Pendiente | 0 / 4 | — / 10 | **P09:** Plataforma Serverless Terraform + FinOps |
| **9** | Streaming (Kafka/CDC), Calidad y Gobernanza | 🔒 Pendiente | 0 / 4 | — / 10 | **P10:** Antifraude <2s (CDC) + **P11:** Data Contracts/PII |
| **10** | Ingeniería de Datos para IA (RAG, Text-to-SQL, MCP) | 🔒 Pendiente | 0 / 4 | — / 10 | **P12:** Copiloto Ejecutivo & MCP Server (Capstone) |

---

## 🧠 Radar Pedagógico del Mentor

### ✅ Conceptos Dominados (Nota ≥ 8.0 y superó Test de la Hoja en Blanco)
- **Arquitectura Física del Entorno de Datos (`9.1/10`):** Disco SSD vs RAM; Servidor/Motor (`PostgreSQL 18` en `localhost:5432`) vs Cliente (`DBeaver`); Almacenamiento por Filas (`OLTP`) vs por Columnas (`OLAP` en `DuckDB` y motor columnar de `Power BI`); límite físico de hoja Excel (`1,048,576` filas); aislamiento de librerías Python con `uv`; y las 3 zonas físicas de Git (`Working Directory` → `Staging Area / git add` → `.git / git commit` + protección de secretos `.env` con `.gitignore`).
- **Átomo del Dato y Primer Modelo Relacional (`9.0/10` — `Mision-01` Aprobada):** Distinción limpia entre `Encabezado`, `Tipo de Dato` (`int64` vs `float`) y `Valor`; peligro binario del `float` con dinero (`fareMinor` entero); `0` vs `""` vs `NULL` (contagio con `+`); definición de `Grain` y separación de entidades conectadas mediante columnas `Primary Key (PK)` y `Foreign Key (FK)` (validado sin pistas en casos Pizzería + Veterinaria).

### ⚠️ Puntos Débiles / En Refuerzo
- **Precisión de llave natural vs atributo (`placa_carro` vs `modelo`):** Recordar que en `viajes` la `FK` debe apuntar al vehículo único (`id_vehiculo` o `placa_carro`), no al modelo (`Mazda 2`), porque varios carros distintos pueden compartir el mismo modelo, y nunca olvidar conservar la `PK` propia (`id_viaje`) de la tabla hija.
- **Siguiente Cimiento en Papel:** Formalizar las 3 reglas de **Normalización (`1NF → 2NF → 3NF`)** vs **Esquema Estrella (`Hechos` vs `Dimensiones`)**.

### 📌 Checkpoint de Pausa Activa (Retomar Exactamente Aquí)
- **Estado actual (2026-12-17):** `Mision-01-Hoja-En-Blanco.md` aprobada con **9.0/10 (+25 XP → 75 XP)**. Paso inmediato: guardar la entrega con `git status` → `git diff` → `git add` → `git commit` real a mano + responder las 2 Preguntas Senior y pasar a Normalización (`1NF → 3NF`) vs Esquema Estrella.

### 🚨 Bitácora de Errores Prohibidos Repetir
- **Lección previa detectada (Etapa Claude):** Git fue visto de forma superficial y en vacío (`git-practica` quedó vacía), causando olvido total por falta de práctica continua. **Regla activa desde el 5-dic:** Todo tema se ve hasta las tripas (bajo el capó) + Git se usará en **cada entrega** de todas las fases + preguntas sorpresa periódicas de repaso espaciado.

### 🔥 Historial de Sesiones y Calificaciones
| Fecha | Fase / Tema | Modo Usado | Reto / Nivel | Nota | XP Ganada | Observación del Mentor |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| Inicio | Configuración Ecosistema Élite | Setup Maestro | — | — | +0 XP | Ecosistema creado desde cero. Listo para Diagnóstico y Misión 0.1. |
| 2026-12-10 | Fase 0 — Sesión 1: Entorno Pro Completo y Primeros Principios (7 herramientas) | Turbo + Socrático + Zero-Mouse | Nivel Plata (Setup + Defensa Física) | **9.1 / 10** | **+50 XP** | Eliminó bomba `.git` en carpeta de usuario, blindó VS Code 0% IA a mano, probó Postgres 18 + DBeaver, instaló DuckDB 2.0.1 y `uv` 0.13.14, superó 3 bloqueos de nivel (Cliente/Servidor, Fila/Columna OLTP vs OLAP, `.gitignore`/techo Excel) y ejecutó su primer commit real (`f825944`). |
| 2026-12-11 / 17 | Fase 0 — Sesión 2: Tipos Físicos, `NULL`, `Grain`, `PK`/`FK` y Reto Bronce `Mision-01` | Turbo + Calle + FinOps 0-Tokens | Nivel Bronce (`Mision-01` + Pizzería + Veterinaria) | **9.0 / 10** | **+25 XP** | Superó bloqueo de separación de entidades desde primeros principios y autocorrigió en 38s la `FK` (`Id_perros`). Se creó `PLAN-MODO-CERO-TOKENS.md` + `Mision-02` offline. |
