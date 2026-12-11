# 🛠️ Guía Detallada de Instalación Desde Cero (Windows) — Paso a Paso

> **Regla Anti-Saturación TDAH:** **NO instales Docker, Spark ni Airflow hoy.** Instalar cosas pesadas que usarás en el mes 7 solo pone lento tu computador y te abruma. Hoy instalamos **únicamente el Kit de Despegue (Fases 0 a 5)**, limpio, ligero y configurado como un profesional.

---

## PASO 0: Reclama tu Mina de Oro Gratuita con tu Correo UNIMINUTO (`.edu.co`)

Antes de descargar programas, tu correo institucional de UNIMINUTO vale **más de $1,000 USD en herramientas y descuentos oficiales**:

1. **GitHub Student Developer Pack (100% GRATIS):**
   - Entra a: https://education.github.com/pack
   - Inicia sesión con tu cuenta de GitHub (si no tienes o quieres pulirla, usa un username serio como `alejandropolo-data` o `apolo-dev`, nunca apodos de juegos).
   - Agrega tu correo `@uniminuto.edu.co` en Settings → Emails y sube foto de tu carné/horario actual de UNIMINUTO.
   - **Qué te regala que SÍ vamos a usar:**
     - **DataCamp (3 meses gratis)** al conectar tu GitHub Student Pack (guárdalo para cuando entremos a Fase 2 SQL / Fase 5 Python, ¡no lo actives hoy si aún no vas a exprimir esos 90 días!).
     - **Microsoft Azure for Students ($100 USD de crédito sin pedir tarjeta de crédito).**
     - **JetBrains DataGrip Pro gratis** mientras seas estudiante.
     - **Dominio web gratis** (Namecheap `.me`) para tu portafolio.

2. **Descuento Académico en Certificaciones Microsoft (30% a 45% OFF):**
   - Entra a: https://learn.microsoft.com/
   - Crea tu perfil con tu correo **personal** (`@gmail.com` / `@outlook.com` — para que tus certificaciones sean tuyas toda la vida aunque te gradúes), pero entra a **Settings → Perfil → Rol: Student** y verifica tu estado académico con tu correo `@uniminuto.edu.co`.

---

## PASO 1: Instalación Rápida por Terminal (`winget`) o Instalador Directo

En Windows 10/11 tienes una herramienta oficial llamada `winget` que descarga e instala todo limpio sin caer en páginas falsas llenas de publicidad.

### Cómo abrir PowerShell:
Presiona la tecla `Windows`, escribe **PowerShell** y abre **Windows PowerShell** (o Terminal).

---

### 1️⃣ Git (Tu máquina del tiempo para código)
- **Qué hace:** Guarda el historial de cada cambio en tus proyectos y los sube a GitHub.
- **Instalar pegando esto en PowerShell:**
  ```powershell
  winget install --id Git.Git -e --source winget
  ```
  *(Alternativa manual: https://git-scm.com/download/win → Next a todo los valores por defecto).*
- **Cómo verificar (cierra y vuelve a abrir PowerShell):**
  ```powershell
  git --version
  ```
- **Configuración inicial obligatoria (pon tu nombre y correo de GitHub):**
  ```powershell
  git config --global user.name "Alejandro Polo"
  git config --global user.email "TU_CORREO@ejemplo.com"
  git config --global init.defaultBranch main
  ```

---

### 2️⃣ Visual Studio Code (Tu taller central) + Regla Anti-Muleta IA
- **Instalar:**
  ```powershell
  winget install --id Microsoft.VisualStudioCode -e --source winget
  ```
- **Extensiones exactas que debes instalar (y ninguna basura más por ahora):**
  Abre VS Code, presiona `Ctrl + Shift + X` y busca:
  1. `Python` (de Microsoft)
  2. `Ruff` (de Astral Software — mantiene tu código Python impecable)
  3. `SQLTools` (opcional ligero, aunque usaremos DBeaver para SQL serio)
  4. `Markdown All in One` (para escribir READMEs de portafolio hermosos)
  5. `Rainbow CSV` (colorea columnas de archivos CSV para que no te marees leyéndolos — **bendición total para TDAH**)
- **🚨 REGLA DE ORO PARA APRENDER DE VERDAD:**
  Si tienes GitHub Copilot o autocompletado IA en VS Code, **apaga las sugerencias automáticas fantasma (`Inline Suggestions`)** mientras estás en `01-Laboratorios-Practicas/`. Si la IA escribe tus `JOINs` por ti, en la entrevista técnica en blanco te vas a congelar.

---

### 3️⃣ PostgreSQL 17 + DBeaver Community (Tu motor SQL empresarial + Visor)
- **Por qué los dos:** PostgreSQL es el motor (el cerebro invisible que guarda y procesa datos, el favorito del mundo ingenieril). **DBeaver** es el tablero visual bonito desde donde escribes SQL, ves las tablas y dibujas diagramas Entidad-Relación automáticos.
- **Instalar PostgreSQL:**
  ```powershell
  winget install --id PostgreSQL.PostgreSQL.17 -e --source winget
  ```
  *(O descárgalo de https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).*
  - ⚠️ **OJO AL INSTALAR:** Te pedirá crear una contraseña para el usuario `postgres`. Pon algo simple para tu PC local (ej. `postgres123` o `admin123`) y **anótala**, el puerto déjalo en `5432`.
- **Instalar DBeaver Community (Gratis):**
  ```powershell
  winget install --id dbeaver.dbeaver -e --source winget
  ```
  *(Web oficial: https://dbeaver.io/download/).*
  - **Pro-tip de Inglés Técnico:** En DBeaver ve a *Window → Preferences → User Interface → Language* y ponlo en **English**.

---

### 4️⃣ DuckDB (Tu arma secreta moderna — Analítica instantánea sin servidor)
- **Qué es:** Es el motor SQL analítico más famoso de la ingeniería de datos moderna. Permite hacer consultas SQL sobre archivos CSV, Excel y Parquet gigantes en milisegundos sin configurar nada. Mencionar DuckDB en una entrevista de Analista te pone inmediatamente por encima del 95% de candidatos.
- **Instalar:**
  ```powershell
  winget install --id DuckDB.cli -e --source winget
  ```

---

### 5️⃣ Python 3.12 + `uv` (El gestor ultrarrápido moderno)
- **Instalar Python 3.12:**
  ```powershell
  winget install --id Python.Python.3.12 -e --source winget
  ```
  *(Si usas instalador web de https://www.python.org/downloads/, marca SIEMPRE la casilla **"Add python.exe to PATH"** abajo antes de darle Install).*
- **Instalar `uv` (reemplazo moderno de `pip`/`venv`, 50x más rápido):**
  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```

---

### 6️⃣ Power BI Desktop (Gratis en Windows)
- **Cómo instalar mejor:** Abre la **Microsoft Store** de tu Windows, busca **Power BI Desktop** y dale **Obtener / Instalar**.
- **Por qué desde la Microsoft Store y no por instalador `.exe`:** Porque desde la Store se actualiza solo cada mes sin que tengas que descargar 600 MB manualmente, y no te cobra un peso (Power BI Desktop es 100% gratuito; nunca aceptes la prueba paga de Power BI Pro hasta la semana 15 cuando vayamos a publicar tu portafolio final).

---

### 7️⃣ Excel / LibreOffice / Google Sheets (Para Fase 1)
-Con tu correo `@uniminuto.edu.co`, revisa en https://portal.office.com si tu universidad incluye **Microsoft 365 Apps (Excel de escritorio con BUSCARX / XLOOKUP y Power Query)** gratis para estudiantes (casi todas las sedes UNIMINUTO lo tienen activo).

---

## ⏳ Qué instalarás MÁS ADELANTE (No hoy)
- **Semana 29 (Fase 6):** WSL2 (Ubuntu en Windows) + Docker Desktop (requiere al menos 16 GB de RAM idealmente, o te enseñaré cómo correrlo optimizado con límite de 4 GB en `.wslconfig` para que no ahogue tu PC).
- **Semana 36 (Fase 7):** Cuenta gratuita en **Databricks Free Edition / Serverless** (corre en la nube, no consume tu PC).
