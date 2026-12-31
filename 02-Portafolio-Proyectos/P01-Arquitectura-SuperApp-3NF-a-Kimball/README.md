# 🚗 Proyecto P01: Arquitectura de Datos End-to-End para Super-App CaribeGo (`OLTP 3NF` → `Kimball Star Schema`)

> **Autor:** Alejandro Polo · **Ubicación:** Barranquilla, Colombia  
> **Enfoque:** Modelado Relacional Transaccional (`3NF`), Integridad Financiera, Cumplimiento Ley 1581 (Habeas Data) y Modelado Dimensional Analítico (`Kimball OLAP`).

---

## 🎯 1. Problema de Negocio y Costo del Dolor

**CaribeGo** es una Super-App de movilidad urbana y entregas de última milla en Barranquilla que combina **Viajes en Carro** y **Domicilios de Comercios Aliados**, permitiendo **pagos mixtos** (Billetera Digital + Tarjeta + Efectivo) y campañas promocionales con cupones.

Antes de esta arquitectura, el negocio enfrentaba **4 riesgos críticos de pérdida financiera y legal**:
1. **Explosión Contable (*Fan-Out*) en Reportes Ejecutivos:** Unir directamente una orden de **\$40.000 COP** con sus `3 productos` y `2 medios de pago` multiplicaba la orden en **`6 filas` (`3 × 2`)**, inflando artificialmente los ingresos reportados al CFO a **\$240.000 COP**.
2. **Fuga de Margen en Promociones:** Los cupones descontaban dinero sin registrar quién asumía el subsidio (`CaribeGo` vs `Comercio Aliado`) ni limitar redenciones repetidas por usuario.
3. **Corrupción de Centavos y Conciliación Bancaria:** El uso de tipos decimales inexactos (`FLOAT`) y textos compuestos en pagos mixtos impedía cuadrar caja contra pasarelas bancarias.
4. **Riesgo Tributario (DIAN) vs Privacidad (Ley 1581 Habeas Data):** Ejecutar `DELETE` físico cuando un usuario o comercio se retiraba destruía facturas históricas o dejaba órdenes huérfanas.

---

## 🏗️ 2. Arquitectura de la Solución

```mermaid
flowchart LR
    A["App en Vivo CaribeGo (Viajes + Domicilios)"] --> B["Modelo OLTP 3NF (7 Tablas en PostgreSQL)"]
    B --> C["Transformación ETL (Pre-agregación Anti Fan-Out + Filas Centinela 0)"]
    C --> D["Modelo OLAP Kimball (fact_ordenes + 6 Dimensiones)"]
    D --> E["Consumo BI & Finanzas (DuckDB / Power BI)"]
```

---

## 🛠️ 3. Decisiones Técnicas Clave (*Trade-offs* de Ingeniería)

| Decisión de Arquitectura | Qué se implementó | Por qué se descartó la alternativa ingenua |
| :--- | :--- | :--- |
| **Dinero en Enteros Puros (`int64`)** | Todos los montos (`_cop`) se almacenan en enteros de 64 bits | `FLOAT` introduce errores de redondeo binario inaceptables en auditoría financiera |
| **Pagos Mixtos Atómicos (`1NF`)** | Tabla hija `pagos_orden` (`1:N`) en `OLTP` y columnas pre-sumadas por canal en `fact_ordenes` | Guardar `"Billetera: 20k, Efectivo: 10k"` en una celda rompe `1NF` e impide conciliar medios de pago |
| **Trazabilidad de Subsidios (`fondeado_por`)** | Atributo obligatorio (`'CARIBEGO'`, `'COMERCIO'`, `'MIXTO'`) en `cupones` y `dim_cupon` | Sin atribución de fondeo, Marketing quema margen operativo sin control del CFO |
| **Blindaje Contable + Ley 1581** | `ON DELETE RESTRICT` + *Soft Delete* (`activo = false`) + anonimización de PII | `ON DELETE CASCADE` o `DELETE` físico borra historia contable exigida por la DIAN |
| **Grano Sagrado Anti *Fan-Out*** | `fact_ordenes` fija `1 fila = 1 orden` pre-agregando `items_orden` y `pagos_orden` | Un `JOIN` crudo `ordenes × items × pagos` multiplica el ingreso bruto por `N × M` filas |
| **Filas Centinela (`id = 0`) Anti-`NULL`** | Llave `0` (`'NO APLICA (VIAJE)'`, `'NO APLICA CODIGO'`) en dimensiones opcionales | Dejar `NULL` en llaves foráneas de la estrella genera filtros *"(En blanco)"* en Power BI |

---

## 📊 4. Preguntas Ejecutivas que Resuelve el Modelo

- **Conciliación Exacta de Caja:** Cuadre fila a fila donde `bruto_cop - desc_cop = pago_billetera_cop + pago_tarjeta_cop + pago_efectivo_cop` sin duplicación por *Fan-Out*.
- **ROI y Quema de Cupones (*Burn Rate*):** Cuántos millones reales (`SUM(desc_cop)` en `fact_ordenes`, ej. `500 usos × \$10.000 = \$5.000.000 COP`) subsidió CaribeGo frente a los comercios aliados por barrio de Barranquilla.
- **Salud Operativa por Vertical y Franja Horaria:** Tasa de conversión vs cancelación en `'BUSCANDO'` (identificada limpiamente con `id_conductor = 0`) separando `'VIAJE'` y `'DOMICILIO'`.

---

## 📂 5. Estructura del Repositorio del Proyecto

- [`docs/01-modelo-oltp-3nf.md`](./docs/01-modelo-oltp-3nf.md): Especificación completa de las **7 tablas relacionales (`3NF`)**, llaves primarias/foráneas, semántica de `NULL`, reglas `ON DELETE RESTRICT` y estrategia Habeas Data.
- [`docs/02-modelo-analitico-kimball.md`](./docs/02-modelo-analitico-kimball.md): Transformación dimensional al **Esquema Estrella de Kimball** (`fact_ordenes` + `6 dimensiones`), diagrama entidad-relación, filas centinela `id = 0` y defensa comparativa `OLTP` vs `OLAP`.
