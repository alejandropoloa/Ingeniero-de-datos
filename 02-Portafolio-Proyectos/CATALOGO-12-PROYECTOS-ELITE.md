# 🏆 Arsenal de 12 Proyectos No-Genéricos de Alto Impacto — Alejandro Polo

> **Por qué pasamos de 7 a 12 y eliminamos hasta el último rastro genérico:**
> Un proyecto destaca de verdad cuando cumple **3 leyes que el 99% de candidatos no cumple**:
> 1. **Datos vivos, masivos o incómodos del mundo real** (contratación pública real de Colombia `SECOP II`, +30 millones de viajes en Parquet, APIs del Banco de la República/clima, transacciones en tiempo real), jamás CSVs limpios de tutorial.
> 2. **Dolor financiero directo** (fraude, sobrecostos, fugas de SLA, costos de nube desbordados, morosidad fintech, kilómetros muertos).
> 3. **Evidencia verificable de ingeniería** (`EXPLAIN ANALYZE`, capturas de Spark UI, tests automáticos, Terraform, URL desplegada o video demo de 2–3 minutos).
>
> **Estrategia de Escaparate en GitHub:** Construirás los **12 proyectos** (1 por cada escalón de madurez), pero en la portada de tu GitHub (*Pinned Repositories*) destacarás siempre tus **4 a 6 tanques de guerra más pesados** según la vacante a la que apliques (Analista vs Data Engineer). Ninguno se publica con nota menor a **8.5 / 10**.

---

## 🥉 BLOQUE 1: IMPACTO ANALISTA DE ÉLITE — SALIR DE UBER (Proyectos 01 al 05)

### `P01` — Arquitectura de Datos de una Super-App Multi-Servicio (De OLTP `3NF` a Data Warehouse `Kimball`) *(Fase 0)*
- **Por qué no es genérico:** Casi ningún candidato Junior sabe diseñar bases de datos desde cero. Modelarás una Super-App estilo Rappi/Uber (viajes, domicilios, billetera digital, cupones y comercios) primero para soportar transacciones sin corrupción (`3NF` con DDL real) y luego su transformación a **Esquema Estrella** para analítica, documentando granularidad y decisiones de diseño.

### `P02` — Simulador Financiero & Unit Economics de Flota en el Valle de Aburrá *(Fase 1 — Excel Avanzado Speedrunner)*
- **Por qué no es genérico:** Cero "reporte de ventas de tienda ficticia". Es un modelo financiero real con `LET`, `LAMBDA`, `XLOOKUP` bidimensional, matrices de sensibilidad financiera (*What-If Analysis*), Power Query `M` y Power Pivot que desnuda qué horarios y zonas dan ganancia neta real por hora tras descontar depreciación por km, combustible, mantenimiento preventivo/correctivo y tiempos muertos.

### `P03` — Auditoría Forense SQL de Sobrecostos y Fraccionamiento en Contratación Pública (`SECOP II` Colombia) *(Fase 2 — SQL Élite)*
- **🔥 Proyecto Viralizable en LinkedIn:** Usando datos abiertos reales de **`SECOP II` (`datos.gov.co`)** en PostgreSQL y DuckDB, construirás un motor forense en SQL puro que detecta banderas rojas reales de corrupción/ineficiencia: **fraccionamiento de contratos** (mismo proveedor con múltiples contratos directos seguidos usando `LAG`/`LEAD` y ventanas temporales), sobrecostos extremos (`P99` por categoría), **Ley de Benford** en SQL para detectar montos manipulados y optimización con índices B-Tree probada con `EXPLAIN ANALYZE`.

### `P04` — Torre de Control Ejecutiva: Fugas de SLA en BPO & Logística de Última Milla *(Fase 3 — Power BI + DAX + RLS)*
- **Por qué enamora empresas:** Ataca los 2 sectores que más contratan analistas en Medellín y Colombia. Conectado directo a PostgreSQL con *Query Folding*, Esquema Estrella, doble rol de fechas (`USERELATIONSHIP`), Pareto 80/20 dinámico en DAX, cuantificación en dinero de cada minuto de incumplimiento SLA y **Row-Level Security (RLS)** dinámico.

### `P05` — Laboratorio Fintech: Experimentación A/B, Elasticidad de Comisiones, Churn y Riesgo *(Fase 4 — Estadística + SQL)*
- **Por qué abre puertas donde mejor pagan:** Las Fintechs (Nu, Addi, Bold, Nequi, Mercado Pago) viven de experimentos. Diseñarás y auditarás pruebas A/B sobre activación de tarjetas/billeteras, detectando Paradoja de Simpson, calculando tamaño de muestra, poder estadístico, intervalos de confianza y balanceando retención (*Churn*) contra riesgo de impago, entregando un memorando ejecutivo de decisión.

---

## 🥈 BLOQUE 2: INGENIERÍA DE DATOS MODERNA Y CLOUD (Proyectos 06 al 09)

### `P06` — SDK Python de Ingesta Resiliente Multi-API (TRM BanRep + Clima + Movilidad) *(Fase 5 — Python Ingeniería)*
- **Por qué humilla notebooks promedio:** Cero `.ipynb` desordenados. Construirás un paquete Python instalable gestionado con `uv`, CLI propia, tipado estricto, validación de contratos con **Pydantic**, *Dead-Letter Queue* para aislar datos corruptos, reintentos exponenciales ante fallos HTTP, suite de tests en **`pytest` (>85% cobertura)** y motor analítico en **Polars + DuckDB** demostrando velocidad >15x frente a loops/Pandas clásico.

### `P07` — Data Warehouse Automatizado "Pulso Urbano Medellín" *(Fase 6 — Docker + Airflow + dbt Core)*
- **Qué demuestra:** Pipeline 100% contenerizado, idempotente y con *backfilling* que ingiere datos horarios meteorológicos y viales del Valle de Aburrá, orquestado en **Apache Airflow** y transformado en arquitectura **Medallion (`Bronze → Silver → Gold`) con `dbt Core`**, incluyendo historial **SCD Tipo 2** (`snapshots`), +25 tests automáticos y portal web de linaje publicado.

### `P08` — Lakehouse Distribuido de Alta Escala: +30 Millones de Viajes Reales en PySpark & Delta Lake / Iceberg *(Fase 7)*
- **Volumen real sin trucos:** Procesarás **más de 30 millones de registros reales** (NYC TLC Parquet) en **PySpark y Databricks**, documentando con evidencia real del **Spark UI** cómo resolviste problemas de *Shuffle* y *Data Skew*, implementando `MERGE` incremental, *Time Travel*, evolución de esquema, compactación de *Small Files* y *Liquid Clustering / Z-Ordering*.

### `P09` — Plataforma Cloud Serverless 100% en Terraform + CI/CD + Auditoría FinOps *(Fase 8 — AWS & MS Fabric)*
- **El Sello Senior:** Infraestructura de datos desplegada desde cero con **Terraform** (cero clics manuales), pipeline de **GitHub Actions CI/CD** que ejecuta linters (`ruff`/`sqlfluff`) y tests automáticamente en cada Pull Request, acompañada de un **Estudio FinOps Real** demostrando cuánto cuesta cada millón de eventos al mes y cómo optimizaste en >80% la factura de cómputo y almacenamiento.

---

## 🥇 BLOQUE 3: OLIMPO TOP 1% — TIEMPO REAL, GOBERNANZA E IA DE DATOS (Proyectos 10 al 12)

### `P10` — Motor Antifraude Financiero y Detección de GPS Spoofing en Tiempo Real (<2 Segundos) *(Fase 9 — Kafka/Redpanda + CDC)*
- **Nivel Ingeniería Bancaria / Ride-Hailing:** Captura transacciones en vivo desde PostgreSQL mediante **Change Data Capture (Debezium)** hacia **Kafka/Redpanda**, procesando ventanas temporales en streaming para detectar al vuelo tarjetas clonadas ("viajes físicamente imposibles" entre dos ciudades en 4 minutos) o anomalías de telemetría GPS, disparando bloqueo/cuarentena y alerta inmediata.

### `P11` — Sistema Inmune de Datos: Data Contracts, Observabilidad y Cumplimiento Habeas Data (PII) *(Fase 9)*
- **Lo que ningún junior sabe que existe:** Framework automatizado con **Soda / Great Expectations** que impone contratos estrictos entre sistemas fuente y el Lakehouse, detecta *Schema Drift* y caída de frescura, y aplica hashing/enmascaramiento automático de datos personales sensibles (cédulas, teléfonos, correos) cumpliendo la **Ley 1581 de Colombia y GDPR**.

### `P12` — Capstone Estrella (y Tesis UNIMINUTO): Copiloto Ejecutivo Autónomo & Servidor MCP de Datos *(Fase 10 — Data + AI)*
- **Tu Obra Maestra:** Plataforma completa desplegada en la nube que une tu Data Warehouse gobernado (`dbt` semantic marts) + base vectorial en PostgreSQL (`pgvector`) con un **Agente Analítico Híbrido y MCP Server**. Un director hace preguntas complejas de negocio en lenguaje natural; el sistema ejecuta **Text-to-SQL de solo lectura con guardrails anti-alucinación**, cruza normativas operativas vía RAG, muestra la evidencia trazable y responde en interfaz web en vivo + **Video Demo de Arquitectura de 3 minutos**.
