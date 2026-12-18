# ⛽ Plan Maestro: Modo Cero-Tokens y FinOps Personal de IA — Alejandro Polo

> **Problema real de ingeniero/fundador:** Construir **Copiloto** consume cuota de modelos pesados, y si tu estudio depende 100% de chatear en vivo, quedarte en `0 tokens` frena tu carrera.
> **Solución de arquitectura:** Separar tu entrenamiento en **Modo Online (Auditoría de Alta Densidad)** y **Modo Offline 0-Tokens (Gimnasio Local + Autocorrectores Gratuitos)**. De hecho, practicar sin IA activa te vuelve **el doble de sólido** para entrevistas técnicas reales.

---

## 🛡️ 1. Cómo Gastar 70% Menos Tokens Antes de Quedarte en Cero (FinOps de Cuota)

1. **No uses un motor de Fórmula 1 para ir a la esquina (Selector de Modelo):**
   - Modelos con razonamiento alto (ej. **Gemini 4 Carbon (High)** o **Neon**) consumen mucha más cuota por cada turno.
   - **Regla práctica:** Reserva los modelos `High` para cirugía compleja de **Copiloto** o para **Exámenes Jefe**. Para sesiones diarias de estudio, dudas cortas o calificar ejercicios Bronce/Plata, cambia el selector a **Gemini 4 Hydrogen** (o nivel de pensamiento `Low`/`Medium`).
2. **Usa `/compact` en conversaciones largas:**
   - Cada vez que envías un*"hola"* en un chat de 50 mensajes, el modelo vuelve a leer los 50 mensajes anteriores. Cuando notes larga la sesión, ejecuta `/compact` o abre sesión limpia: mi memoria real vive en `00-Centro-de-Mando/PROGRESO.md`, así que **jamás pierdo tu contexto**.
3. **Regla "Piensa en Local (0 tokens), Audita en Lote (1 turno)":**
   - Escribir, probar y equivocarte durante 30 minutos dentro de **VS Code, DBeaver, DuckDB, PowerShell o Excel** gasta **0 tokens**. Agrupa tus respuestas o soluciones en archivos `.md` / `.sql` y envíame **1 solo mensaje** (`"califícame Misión X"`) en vez de 12 mensajes cortos.
4. **Comando de Emergencia cuando te quede <10% de batería (`"paquete offline"`):**
   - Si ves que se te están acabando los tokens trabajando en `Copiloto`, entra aquí y escribe solo: **`"profe, déjame paquete offline"`**. En **1 único turno** te dejaré 3 laboratorios nuevos en tu disco duro para varios días.

---

## 🏋️‍♂️ 2. Qué Hacer Cuando Ya Estás en `0 Tokens` Exactos (Por Fase)

Tu PC ya tiene motores empresariales instalados localmente (`PostgreSQL 18`, `DBeaver`, `DuckDB`, `Git`, `VS Code 0% IA`, `Python + uv`, `Excel`, `Power BI`). Cuando estés en `0 tokens`, sigue esta tabla:

### 🟢 Si estás en **Fase 0** (Tu fase actual)
1. **Reserva Local en tu Disco (Carpeta `01-Laboratorios-Practicas/Fase-00-Cimientos/`):**
   - Resuelve `Mision-01-Hoja-En-Blanco.md` y la misión de emergencia `Mision-02-Reserva-Offline-Git-y-3NF.md` en VS Code.
2. **Juego Oficial del Roadmap (+35 XP con Autocorrector Propio, 0 Tokens):**
   - Entra a **Learn Git Branching**: https://learngitbranching.js.org/?locale=es_ES
   - Completa la pestaña *Principal*: **"Introducción a Commits de Git"** (niveles 1 al 4: `commit`, `branch`, `merge`, `rebase`). La misma página valida si lo hiciste bien o mal con animaciones visuales. Toma captura o anota en un `.md` qué comando te costó más.
3. **Práctica Real de Git + Terminal en tu PC (0 Tokens):**
   - Abre PowerShell en tu carpeta `Ingeniero de Datos`, practica `pwd`, `ls`, `git status`, `git log --oneline`, `git diff`, y guarda tus apuntes con commits semánticos reales (`docs: apuntes offline ...`).
4. **Primeros Principios en Video Gratis (Cuando estés cansado post-Uber/InDrive):**
   - Mira en YouTube **`CS50 en Español Clase 0`** y escribe en un archivo `apuntes-cs50.md` 5 cosas que entendiste bajo el capó ( Técnica de la Hoja en Blanco ).

### 📊 Si estás en **Fase 1** (Excel Avanzado & Power Query)
- **KeyCombiner** (https://keycombiner.com/) → 15 min entrenando atajos de Excel y VS Code sin ratón.
- **Excel Practice Online** (https://excel-practice-online.com/) → Ejercicios con autocorrector gratuito en navegador.
- Casos gratuitos del **Mundial de Excel (FMWC)**: https://fmworldcup.com/free-resources/

### 🗄️ Si estás en **Fase 2** (SQL de Élite)
- **SQLBolt** (https://sqlbolt.com/) y **PostgreSQL Exercises** (https://pgexercises.com/) → Tienen motor SQL y calificador automático 100% gratis sin IA.
- **SQL Murder Mystery** (https://mystery.knightlab.com/) y **DataLemur** (https://datalemur.com/) → Preguntas reales de entrevistas de Uber, Spotify y Amazon con juez automático.

---

## 🔄 3. Protocolo de Re-Conexión (Cuando Regresen tus Tokens)

Todo lo que estudies en **Modo 0-Tokens** déjalo guardado en archivos dentro de `01-Laboratorios-Practicas/` y hazle **`git add` + `git commit`** tú mismo.

Apenas vuelvas a tener tokens, escríbeme **una sola línea**:
> **`"Profe, volví de Modo 0-Tokens, audita mis avances"`**

Yo revisaré tu `git log` y tus archivos de un solo golpe, te haré las **2 Preguntas de Oro Senior**, calificaré de 1 a 10 y subiré toda tu XP acumulada directo a `PROGRESO.md` y `RoadMap/RoadMap.html`. **¡Cero días perdidos jamás!**
