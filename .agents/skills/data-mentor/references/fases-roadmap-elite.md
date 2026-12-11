# Fases Detalladas del Roadmap Élite (2026) — Alejandro Polo

> **Reestructuración Estratégica Superior respecto al roadmap antiguo:**
> 1. **SQL pasa ANTES de Power BI (Fase 2 antes de Fase 3):** Un analista que aprende Power BI sin dominar antes llaves primarias, foráneas, `JOINs` y granularidad en SQL termina memorizando DAX a ciegas y construyendo modelos rotos.
> 2. **Bloque 1 (Fases 0 a 4, Semanas 1–20) = "Operación Escape de Uber":** Diseñado milimétricamente para que al mes 5 tenga **Excel Táctico + SQL de Élite + Power BI/DAX (nivel PL-300) + Estadística de Negocio + 4 Proyectos Brutales** y pueda conseguir su primer empleo como **Data Analyst / BI Analyst**.
> 3. **Stack Moderno 2026 en Ingeniería de Datos (Fases 5 a 10):** Se eliminan tecnologías obsoletas o secundarias mal ubicadas (como depender de Azure Synapse clásico sin mencionar **Microsoft Fabric / DP-700**) y se incorporan **DuckDB, Polars, Pydantic, pytest, dbt contracts, Apache Iceberg / Delta Lake, CDC con Debezium, FinOps, GitHub Actions CI/CD y pgvector / Agentes de Datos**.
> 4. **Los 5 Cimientos Ocultos de Ingeniería de Sistemas (Peajes Obligatorios Pre-Herramienta):** Prohibido abrir la herramienta sin antes dominar su fundamento puro en papel y conectarlo con UNIMINUTO:
>    - **Antes de SQL (Inicio Fase 2):** Modelado Relacional y Normalización (`1FN → 2NF → 3FN`).
>    - **Antes de Power BI (Inicio Fase 3):** Modelado Dimensional de Kimball (Esquema Estrella, Granularidad, Hechos vs Dimensiones).
>    - **Antes de Python (Inicio Fase 5):** Lógica de Programación pura (algoritmos, tablas de verdad, pseudocódigo y pruebas de escritorio).
>    - **Antes de Cloud/Docker (Inicio Fases 6 y 8):** Terminal Linux/Bash y Redes Básicas (IP, puertos, DNS, HTTP/SSH, subredes).
>    - **Antes de IA (Inicio Fase 10):** Estadística, Probabilidad y Vectores/Álgebra Lineal aplicada a Embeddings.

---

## BLOQUE 1: VELOCIDAD DE ESCAPE — DATA ANALYST DE ÉLITE (Semanas 1–20)

### FASE 0 — El Garaje, Cimientos Mentales y Entorno Pro (Semanas 1–2)
- **Objetivo:** Entender cómo piensa una base de datos en papel antes de picar código, dejar la máquina configurada como ingeniero profesional y reclamar todos los beneficios gratuitos de estudiante UNIMINUTO.
- **Temas Nucleares:**
  - Reclamar **GitHub Student Developer Pack** y verificación académica en **Microsoft Learn** con correo `.edu.co`.
  - Terminal moderna (PowerShell / Bash básico: `cd`, `ls`, `mkdir`, rutas relativas vs absolutas, variables de entorno `.env` y por qué jamás subir contraseñas).
  - **Git & GitHub real:** `init`, `status`, `add`, `commit` (Conventional Commits: `feat:`, `fix:`, `docs:`), `branch`, `merge`, `.gitignore`, SSH/HTTPS.
  - **Cimientos en Papel (Cero Código):** Qué es un dato, tipos primitivos, qué significa `NULL` (ausencia de valor ≠ cero ≠ texto vacío), **Granularidad (Grain)** (*"¿Qué representa exactamente 1 fila de esta tabla?"*).
  - **Modelado Relacional (OLTP: 1NF, 2NF, 3NF)** vs **Modelado Dimensional (OLAP: Esquema Estrella — Hechos y Dimensiones)**.
  - Instalación limpia: VS Code (en inglés), PostgreSQL 16/17 + DBeaver, DuckDB CLI, Python 3.12 + `uv`, Power BI Desktop.
- **Examen Jefe de Fase 0:** Dibujar/explicar desde cero el modelo relacional (3NF) de una app tipo Uber y transformarlo en un Esquema Estrella para analítica, explicando llaves primarias/foráneas y ejecutando un flujo Git con ramas sin mirar apuntes.

### FASE 1 — Excel Avanzado de Élite, Modelado Financiero y Power Query ETL (Semanas 3–5)
- **Objetivo:** Dominar Excel a nivel **Avanzado Real** (estándar banca de inversión / consultoría, cero "intermedio de oficina"): operar con atajos de teclado sin ratón, funciones matriciales funcionales, escenarios financieros, Power Query con lenguaje `M` y Power Pivot.
- **Temas Nucleares (De Cero a Avanzado Total):**
  - Dominio desde cero de celdas, tipos, referencias relativas/absolutas/mixtas (`$A1`, `A$1`), Tablas estructuradas (`Ctrl+T`), auditoría de fórmulas y **atajos de teclado sin mouse**.
  - Lógica y búsqueda avanzada: `IFS`, `SUMIFS`, `COUNTIFS`, `XLOOKUP` bidimensional (filas y columnas a la vez) e `INDEX + XMATCH`.
  - **Excel Funcional y Matricial Avanzado:** `FILTER`, `UNIQUE`, `SORT`, `SEQUENCE`, `LET` (variables internas) y **`LAMBDA` / `BYROW` / `SCAN`** (crear tus propias funciones avanzadas sin macros rotas).
  - **Análisis Financiero y Simulación (*What-If Analysis*):** Buscar Objetivo (*Goal Seek*), Tablas de Sensibilidad de 2 variables y Solver básico para optimización de márgenes/turnos.
  - **Power Query Avanzado + Código `M` + Power Pivot:** Conectar múltiples fuentes, carpetas dinámicas, parámetros, funciones personalizadas en `M`, *Unpivot/Pivot*, *Merge* (todos los tipos de Join) y **Modelo de Datos en Power Pivot** (cruzar millones de filas en Excel superando el límite de 1,048,576 filas).
- **Proyecto Élite P1:** *Uber & Fleet Unit Economics Tracker* (Análisis real de rentabilidad neta por hora/zona descontando gasolina, cambio de aceite, llantas, depreciación y kilómetros muertos).

### FASE 2 — SQL de Élite y Pensamiento en Conjuntos (Semanas 6–11)
- **Objetivo:** Convertir SQL en tu lengua materna. Superar cualquier prueba técnica de Data Analyst y sentar la roca firme de Data Engineering.
- **Temas Nucleares:**
  - **El Orden Lógico de Ejecución de SQL** (por qué SQL NO lee de arriba hacia abajo: `FROM` → `JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`). Entender esto elimina el 70% de los errores de principiantes.
  - Filtros, lógica booleana (`AND`/`OR` con paréntesis), `CASE WHEN`, y **la trampa mortal de `NULL`** (`IS NULL`, `COALESCE`, `NULLIF`, por qué `WHERE col != 'X'` borra los `NULL` silenciosamente).
  - **Dominio quirúrgico de JOINs:** `INNER`, `LEFT`, `FULL OUTER`, `CROSS`, `SELF JOIN`, Anti-Join (`LEFT JOIN ... WHERE b.id IS NULL`), y **Fan-out / Explosión de filas** (cuando cruzas llaves duplicadas y duplicas el dinero de la empresa).
  - **CTEs (`WITH`) y modularidad:** Escribir queries limpias como bloques de Lego frente a subqueries espagueti; cuándo usar `EXISTS` vs `IN`.
  - **Window Functions (El filtro de entrevistas):** `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `PARTITION BY`, `LAG`, `LEAD`, `SUM() OVER` (acumulados y promedios móviles con `ROWS BETWEEN`).
  - **Rendimiento e Internals básicos:** Qué es un índice B-Tree, leer `EXPLAIN ANALYZE` en PostgreSQL, SARGability (por qué `WHERE YEAR(fecha) = 2026` mata el índice y `WHERE fecha >= '2026-01-01'` vuela).
  - **Analítica de Negocio en SQL:** Cohortes de retención, Churn, Análisis RFM, Embudos de conversión (Funnels), SLA/AHT operativo.
- **Proyecto Élite P2:** *Investigación Operativa BPO & Movilidad en PostgreSQL + DuckDB*.

### FASE 3 — Power BI, DAX Profesional y Data Storytelling (Semanas 12–16)
- **Objetivo:** Construir modelos analíticos rápidos sobre bases SQL reales, dominar el contexto de evaluación en DAX y diseñar tableros que hagan tomar decisiones en 10 segundos (Preparación directa para **Microsoft PL-300**).
- **Temas Nucleares:**
  - Conexión a PostgreSQL, Import vs DirectQuery, **Query Folding** (plegado de consultas: hacer que el servidor SQL trabaje y no tu RAM).
  - **Modelado Estrella riguroso:** Tabla Calendario (`dim_date`) profesional, cardinalidad `1:*`, dirección de filtro único (y por qué el filtro bidireccional es veneno), relaciones inactivas (`USERELATIONSHIP`).
  - **El Secreto de DAX (Sin memorizar):** **Contexto de Fila (Row Context)** vs **Contexto de Filtro (Filter Context)** y **Transición de Contexto** con `CALCULATE`.
  - Iteradores (`SUMX`, `AVERAGEX`, `RANKX`), modificadores de filtro (`ALL`, `REMOVEFILTERS`, `ALLEXCEPT`, `KEEPFILTERS`), variables `VAR / RETURN`, `DIVIDE`.
  - **Time Intelligence:** YoY, MoM, YTD, promedios móviles.
  - **UX Ejecutiva & Storytelling:** Jerarquía visual (patrón en Z/F), reglas anti-ruido (cero gráficos de torta 3D), Drillthrough, Tooltips personalizados, **Row-Level Security (RLS)** dinámico y despliegue en Power BI Service.
- **Proyecto Élite P3:** *Torre de Control Logística y Rentabilidad de Flota (Star Schema + RLS)*.

### FASE 4 — Estadística sin Humo, Experimentación (A/B Testing) y Salto Laboral Analista (Semanas 17–20)
- **Objetivo:** No ser un "hacedor de gráficos" sino un analista que distingue señal real de ruido aleatorio, y lanzar la campaña de búsqueda de empleo como **Data Analyst** para dejar Uber.
- **Temas Nucleares:**
  - Estadística descriptiva resistente a engaños: Media vs Mediana (el salario promedio cuando entra Jeff Bezos al bar), Desviación estándar, IQR, Percentiles (`P50`, `P90`, `P95`, `P99` — vitales en tiempos de entrega y latencia).
  - Probabilidad intuitiva, Teorema del Límite Central, Sesgo de Supervivencia y Paradoja de Simpson (cuando el dato global sube pero en cada ciudad baja).
  - **Inferencia y A/B Testing de negocio:** Hipótesis nula/alternativa, tamaño de muestra, poder estadístico, `p-value` vs **Significancia Práctica / Impacto en Dinero**, Intervalos de Confianza, Errores Tipo I y II, efecto novedad y contaminación de muestra.
  - Regresión lineal e interpretación honesta de correlación vs causalidad.
  - **Sprint de Empleabilidad Analista:** CV optimizado para ATS, LinkedIn estratégico, simulacros de prueba técnica SQL + caso de negocio + entrevista STAR, presentación opcional de **PL-300**.
- **Proyecto Élite P4:** *E-Commerce RFM, Retención por Cohortes y Simulador de A/B Testing*.

---

## BLOQUE 2: INGENIERÍA DE DATOS MODERNA Y CLOUD (Semanas 21–48)

### FASE 5 — Python Moderno para Ingeniería de Datos (Semanas 21–28)
- **Objetivo:** Escribir código Python limpio, modular, tipado, testeado y rápido para ingesta y transformación de datos en producción (no notebooks espagueti).
- **Temas Nucleares:**
  - Python Core sólido: estructuras (`list`, `dict`, `set`, `tuple`), complejidad básica `O(1)` vs `O(n)` (por qué buscar en un `set` es instantáneo y en una `list` gigante es lento), funciones, generadores (`yield` para procesar archivos de 20 GB sin explotar la RAM), manejo de excepciones y `logging` estructurado.
  - Entornos modernos con `uv`, tipado (`type hints`), validación de datos de entrada con **Pydantic**, y tests unitarios con **`pytest`**.
  - **Procesamiento tabular:** **Pandas** (domina lo clásico de la industria) + **Polars y DuckDB en Python** (el diferenciador moderno ultrarrápido).
  - **Ingesta de APIs REST:** `httpx`/`requests`, paginación, autenticación, manejo de Rate Limits (`429`), reintentos exponenciales (exponential backoff) e idempotencia.
  - Conexión robusta a bases de datos con `psycopg` / `SQLAlchemy`, carga masiva (`COPY` / Parquet) vs `INSERT` fila por fila.

### FASE 6 — Arquitectura Medallion, Docker, dbt y Orquestación con Airflow/Dagster (Semanas 29–35)
- **Objetivo:** Construir pipelines reproducibles, contenerizados, orquestados y testeados extremo a extremo.
- **Temas Nucleares:**
  - **Linux & Bash de trinchera:** permisos, procesos, pipes (`|`), `grep`, `curl`, cron, SSH.
  - **Docker & `docker-compose`:** imágenes ligeras, volúmenes, redes entre contenedores (levantar Postgres + Airflow + Metabase con un comando).
  - **Data Warehousing Avanzado (Kimball):** Tablas de hechos transaccionales vs snapshots periódicos vs acumulativos; **Slowly Changing Dimensions (SCD Tipo 1 y Tipo 2)** (*¿Qué pasa cuando un conductor se muda de Bello a Envigado? ¿Reescribes la historia o guardas vigencia `valid_from` / `valid_to`?*).
  - **dbt Core (Analytics Engineering):** Capas `sources` → `staging` → `intermediate` → `marts`, materializaciones (`view`, `table`, `incremental`, `ephemeral`), `snapshots` (SCD2 automático), tests genéricos y singulares, `macros` Jinja, contratos y documentación con linaje.
  - **Orquestación con Apache Airflow (y visión de Dagster):** DAGs, operadores, TaskFlow API, **Idempotencia y Backfilling**, SLAs, sensores y alertas de fallo.
- **Proyecto Élite P5:** *Pipeline End-to-End de Movilidad Urbana y Clima en Medellín (API → Docker → Airflow → Postgres/DuckDB → dbt Medallion)*.

### FASE 7 — Big Data, Internals de Parquet, PySpark y Lakehouse (Delta Lake / Iceberg & Databricks) (Semanas 36–41)
- **Objetivo:** Entender qué ocurre bajo el capó cuando los datos no caben en una sola máquina y dominar la arquitectura **Data Lakehouse** (Preparación para **Databricks Data Engineer Associate**).
- **Temas Nucleares:**
  - **Formatos de almacenamiento:** Fila (CSV, JSON, Postgres) vs Columnar (**Apache Parquet**): Row Groups, compresión Snappy/Zstd, *Column Pruning* y *Predicate Pushdown*.
  - **Arquitectura Distribuida y PySpark:** Driver vs Executors, Particiones, Evaluación Perezosa (*Lazy Evaluation*), Transformaciones Narrow vs Wide (**el temido Shuffle**), *Broadcast Joins*, *Data Skew* (sesgo de particiones) y el optimizador Catalyst / AQE.
  - **Formatos Abiertos de Tabla (El Estándar Mundial):** **Delta Lake** y **Apache Iceberg** — cómo logran transacciones ACID sobre archivos baratos en la nube, Transaction Log (`_delta_log`), *Time Travel*, *Schema Evolution*, compactación (*Small Files Problem*), *Z-Ordering / Liquid Clustering* y `VACUUM`.
  - **Databricks:** Unity Catalog, Workflows, Auto Loader, Delta Live Tables (Spark Declarative Pipelines).

### FASE 8 — Cloud Data Engineering (AWS + Microsoft Fabric), Terraform, CI/CD y FinOps (Semanas 42–48)
- **Objetivo:** Desplegar infraestructura real en la nube con código (cero "ClickOps" manual irreproducible), automatizar despliegues y controlar costos como un Senior.
- **Temas Nucleares:**
  - **Fundamentos Cloud & Seguridad:** IAM (principio de mínimo privilegio, roles vs llaves estáticas), redes básicas (VPC, Subnets públicas/privadas, Security Groups), gestión de secretos.
  - **Ruta Cloud #1 — AWS (Mercado Global / Remoto USD):** S3 (clases de almacenamiento, particionado Hive), AWS Glue, Amazon Athena, Lambda, EventBridge, Step Functions y Redshift Serverless (base para **AWS DEA-C01**).
  - **Ruta Cloud #2 — Microsoft Fabric & Azure (Mercado Corporativo Colombia/LatAm):** OneLake, Lakehouse, Data Factory Pipelines, Notebooks PySpark, Warehouse T-SQL y Direct Lake hacia Power BI (base directa para **Microsoft DP-700**).
  - **Infraestructura como Código (Terraform):** `providers`, `resources`, `variables`, `outputs`, `tfstate` remoto.
  - **El Toque Senior — CI/CD & Cloud FinOps:** GitHub Actions (linters `ruff`/`sqlfluff`, `pytest` y `dbt build --select state:modified+` en cada Pull Request) + **FinOps** (estimar y reducir facturas de almacenamiento vs cómputo, alertas de presupuesto desde el minuto 1 para no cobrar sorpresas en la tarjeta).
- **Proyecto Élite P6:** *Lakehouse Cloud de Telemetría y Mantenimiento Predictivo de Flota con Terraform + CI/CD + Reporte FinOps*.

---

## BLOQUE 3: NIVEL SENIOR — TIEMPO REAL, GOBERNANZA E IA DE DATOS (Semanas 49–60)

### FASE 9 — Streaming en Tiempo Real, CDC, Calidad y Gobernanza (Semanas 49–54)
- **Objetivo:** Dominar arquitecturas orientadas a eventos, captura de cambios en vivo y contratos de calidad que protegen la confianza del negocio.
- **Temas Nucleares:**
  - **Streaming con Kafka / Redpanda:** Brokers, Topics, Particiones, Offsets, Consumer Groups, garantías de entrega (*at-least-once* vs *exactly-once*), esquemas Avro/Protobuf.
  - **Change Data Capture (CDC) con Debezium:** Leer el log WAL de PostgreSQL en tiempo real sin tumbar la base transaccional de producción.
  - **Procesamiento Streaming:** Spark Structured Streaming (Watermarks, ventanas temporales, late-arriving data).
  - **Calidad, Contratos y Gobernanza:** **Data Contracts** entre backend y datos, **Soda / Great Expectations**, observabilidad (freshness, volume, schema drift, linaje columna a columna) y privacidad/enmascaramiento de PII (**Ley 1581 de Habeas Data en Colombia** / GDPR).

### FASE 10 — Ingeniería de Datos para IA (RAG, Text-to-SQL Seguro, MCP y Capstone Senior) (Semanas 55–60)
- **Objetivo:** Construir la infraestructura de datos que alimenta sistemas de Inteligencia Artificial confiables en empresas reales.
- **Temas Nucleares:**
  - Por qué el 85% de los proyectos de IA fracasan por **mala ingeniería de datos** (*Garbage In, Hallucination Out*).
  - **Pipelines para RAG Empresarial:** Ingesta documental, estrategias de *Chunking*, Embeddings, bases vectoriales (**PostgreSQL + `pgvector`**), búsqueda híbrida (BM25 + Vectorial) y evaluación de respuestas.
  - **Agentes Analíticos y Text-to-SQL con Guardrails:** Capa semántica limpia (marts de dbt bien documentados), generación de SQL de solo lectura, validación sintáctica y límites de costo/filas, exposición mediante **FastAPI** o **MCP Servers**.
- **Proyecto Élite P7 (Capstone Senior):** *Plataforma Autónoma de Operaciones & Copiloto Ejecutivo Data + AI* (Ingesta Streaming/Batch → Lakehouse Medallion → Calidad/Observabilidad → Capa Semántica + RAG/Text-to-SQL con Guardrails → UI ejecutiva desplegada + Video Demo de Arquitectura).
