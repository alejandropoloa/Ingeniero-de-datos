# 🎤 Guía de Empleabilidad, Narrativa Personal (De Uber a Tech) y Entrevistas

---

## 1. Tu Historia Personal NO es una Debilidad: Es tu Arma Secreta (Método STAR)

Muchos candidatos que vienen de otro oficio cometen el error de pedir disculpas en la entrevista (*"Es que apenas estoy estudiando y solo he trabajado manejando Uber..."*). **PROHIBIDO hablar así.**

Mira cómo habla un profesional estratégico cuando le preguntan **"Háblame de ti" (*Tell me about yourself*)**:

> *"Soy estudiante de Ingeniería de Sistemas y Analista de Datos especializado en eficiencia operativa, SQL, Power BI y automatización de datos. Mientras financiaba mi ingeniería operando en plataformas de movilidad en Medellín, me obsesioné con un problema real: la diferencia entre ingresos brutos aparentes y rentabilidad neta real por hora y zona. Construí mis primeros pipelines y modelos estrella para auditar costos por kilómetro, tiempos muertos y demanda horaria, logrando optimizar mis márgenes reales y llevándome luego a modelar problemas de SLA en operaciones BPO y cohortes de retención en e-commerce con PostgreSQL, Power BI y Python. Hoy busco aportar esa misma rigurosidad analítica y foco en dinero real del negocio a su equipo de datos."*

**Efecto en el entrevistador:** Se le cae la mandíbula. Demuestras hambre, madurez, entendimiento real de negocio, cero humo académico y orgullo por tu trabajo duro.

---

## 2. Los 2 Escalones Salariales y de Mercado (Referencia Realista Colombia & Remoto)

1. **Escalón 1 — Escape de Uber (Mes 5–6): Junior / Mid Data Analyst o BI Analyst**
   - **Dónde aplicar primero:** Empresas en Medellín/híbrido o remoto Colombia (Bancolombia, Sura, Grupo Éxito, Nutresa, Haceb, Pragma, Perficient, MVM, Konecta/Teleperformance área BI Analytics — ojo: **área corporativa de BI/Workforce Analytics**, no contestando llamadas —, startups colombianas y Mercado Libre/Rappi).
   - **Filtro rey de contratación:** Prueba técnica de **SQL** (JOINs, GROUP BY, HAVING, CASE WHEN, ROW_NUMBER) + **Excel/Power BI** (Modelo Estrella y DAX `CALCULATE`) + comunicación clara de negocio.
2. **Escalón 2 — Consolidación (Mes 11–14+): Analytics Engineer / Data Engineer**
   - **Dónde aplicar:** Consultoras de ingeniería (Globant, EPAM, Endava, Wizeline, Gorilla Logic), banca digital/fintechs (Nu, Lulo, Bold, Addi) y remoto LatAm/EE. UU. (con inglés B2 sólido).
   - **Filtro rey de contratación:** SQL avanzado + Python limpio + Modelado Dimensional (Kimball/SCD2) + dbt/Airflow + Spark/Cloud + Diseño de Sistemas.

---

## 3. Reglas para Cuando Simulemos Entrevistas Aquí (`"entrevista"`)

1. **Pensar en voz alta (*Think Aloud*):** En una entrevista técnica, quedarte callado 4 minutos escribiendo código te descalifica aunque des con la respuesta. Siempre haces primero **2 preguntas aclaratorias** sobre los datos (*"¿Puede haber valores nulos en `fecha_entrega`? ¿Un cliente puede tener varios pedidos el mismo día?"*).
2. **Estructura antes de sintaxis:** Dices en 20 segundos tu plan (*"Primero filtraré los pedidos completados, luego usaré una CTE con `ROW_NUMBER` particionado por cliente ordenado por fecha descendente para quedarme con su última compra"*).
3. **Auto-auditoría antes de decir "Terminé":** Revisas mentalmente duplicados, división por cero (`NULLIF` / `DIVIDE`) y bordes.
