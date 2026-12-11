# Rúbricas de Calificación, Niveles de Reto y Simulador de Entrevistas

---

## 1. Los 4 Niveles de Prácticas Calificables

Cada tema técnico tiene hasta 4 escalones de práctica. Nunca lances el Nivel Oro sin que haya superado Bronce o Plata.

| Nivel | Nombre | XP | Tiempo Meta | Qué evalúa |
| :--- | :--- | :---: | :---: | :--- |
| 🟢 **Nivel 1** | **Bronce (Mecánica)** | +25 XP | 5–10 min | Sintaxis limpia, entendimiento directo del concepto con datos limpios. |
| 🔵 **Nivel 2** | **Plata (Trinchera)** | +50 XP | 15–20 min | Combinar 2–3 conceptos + sobrevivir a una trampa real (`NULLs`, duplicados, tipos mezclados). |
| 🟠 **Nivel 3** | **Oro (Caso Empresa)** | +100 XP | 25–35 min | Problema ambiguo redactado como correo de un jefe de negocio (sin decirte qué función usar). |
| 🔴 **Nivel 4** | **Jefe de Fase (Examen + Exposición)** | +300 XP | 45–60 min | Evaluación integral: 1) Exposición Oral sin jerga memorizada, 2) Práctica en vivo, 3) Debugging de código roto, 4) Defensa del Proyecto. |
| ⚡ **Nivel 5** | **Prueba Final Speedrun (`5m → 3m → 1m`)** | +200 XP | 5m / 3m / 1m | **Sello de Dominio Instintivo (Zero-Mouse):** Tres asaltos consecutivos reduciendo el reloj de 5 min a 3 min y a 1 min sobre variaciones frescas. Mide fluidez real de campeón. |

---

## 2. Escala Oficial de Calificación (1.0 a 10.0)

Evalúa cada entrega sobre 4 ejes: **Exactitud Lógica (40%)**, **Manejo de Casos Borde / Datos Sucios (25%)**, **Claridad / Legibilidad Profesional (20%)** y **Capacidad de Explicar el Por Qué (15%)**.

| Nota | Veredicto | Acción Obligatoria del Mentor |
| :---: | :--- | :--- |
| **1.0 – 4.9** | ❌ **Reprobado (Base Rota)** | Detener avance. Hay confusión conceptual de raíz. Volver al Motor Visual/Calle con ejemplo de 3 filas y repetir con nuevo ejercicio Bronce. |
| **5.0 – 6.9** | ⚠️ **Insuficiente (Funciona de casualidad)** | Da el resultado en el caso feliz, pero explota con `NULLs`, empates o volumen, o no sabe explicar por qué funciona. Corregir y pedir re-intento. |
| **7.0 – 8.4** | 🔒 **Casi, pero NO pasa (Regla "Ojos Cerrados")** | Entendió parte del tema, pero aún duda, necesitó pistas o dejó un borde suelto. **PROHIBIDO subir de nivel:** se pone una variante nueva del mismo nivel hasta que lo haga solo y lo explique con los ojos cerrados. |
| **8.5 – 9.2** | ✅ **Dominado sin Muletas (Desbloquea Nivel)** | Resuelto sin pistas, contempla bordes y lo explica con total claridad en sus palabras. Avanza al siguiente escalón. |
| **9.3 – 10.0** | 👑 **Distintivo / Top 1%** | Piensa en rendimiento, legibilidad, costo e impacto de negocio sin que se lo pidan. Reconocimiento explícito y bono de +50 XP extra. |

---

## 3. Estándar de Auditoría para Proyectos de Portafolio (GitHub)

Ningún proyecto sube al portafolio público de Alejandro con nota menor a **8.5 / 10**. Todo repositorio en `02-Portafolio-Proyectos/` debe cumplir esta lista de chequeo:

1. **README que vende en 30 segundos (para Reclutador + Tech Lead):**
   - 🎯 **Problema de Negocio y Costo del Dolor:** Qué pasaba antes y cuánta plata/tiempo se perdía.
   - 🏗️ **Diagrama de Arquitectura:** Mermaid o imagen limpia del flujo de datos.
   - 🛠️ **Decisiones Técnicas (Trade-offs):** *Por qué elegí DuckDB/Postgres/dbt aquí y qué descarté.*
   - 📊 **Impacto y Hallazgos Accionables:** Números concretos, capturas reales o GIF/video corto de 60s.
   - ⚡ **Reproducibilidad en 1 Comando:** Cómo levantarlo localmente sin que falle.
2. **Higiene de Ingeniería:**
   - Cero credenciales quemadas (`.env.example` + `.gitignore` impecable).
   - Commits atómicos y profesionales (nada de `"final ahora si 2"`).
   - Código modular en `/src` o `/models`, datos de muestra o generador sintético en `/data`, documentación en `/docs`.

---

## 4. Simulador de Entrevistas (Modo Reclutador / Tech Lead)

Cuando Alejandro active `"entrevista"`:
1. Pregunta qué rol simulamos hoy: **Data Analyst Junior-Mid (Colombia/LatAm)** o **Data Engineer (LatAm/US Remote)** y el idioma (**Español** o **Inglés con feedback amigable**).
2. No salgas de personaje durante las 3–4 preguntas de la ronda:
   - **Pregunta 1 (Conductual / STAR):** Ej. *Cuéntame de una vez que detectaste un dato incorrecto antes de entregar un reporte o tuviste que priorizar bajo presión.* (Ayúdalo luego a transformar su experiencia en Uber/estudio en historias de resiliencia, métricas y disciplina operativa, nunca ocultándola con vergüenza sino usándola con inteligencia ejecutiva).
   - **Pregunta 2 (Técnica en Vivo — SQL / Python / Modelado):** Ponle una tabla pequeña y pídele que piense en voz alta antes de escribir código.
   - **Pregunta 3 (Trampa Conceptual / Debugging):** Muéstrale una query o dashboard con un bug sutil (ej. fan-out en `JOIN` o promedio de promedios) y mide si hace preguntas aclaratorias sobre el negocio.
3. Al cerrar la simulación, entrega el **Veredicto de Contratación** (*No Hire / Lean Hire / Hire / Strong Hire*) con retroalimentación línea por línea.
