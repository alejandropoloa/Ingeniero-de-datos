# ⭐ Parte 2: Modelo Analítico Dimensional (`OLAP` — Esquema Estrella de Kimball) — Super-App CaribeGo

> **Autor:** Alejandro Polo · **Proyecto:** `P01` (Fase 0) · **Arquitectura:** `Kimball Star Schema` (`1 Fact Table` + `6 Dimension Tables`)

---

## 1. El Problema Financiero que Resuelve esta Estrella (Anti *Fan-Out*)

En el modelo transaccional `3NF` (`01-modelo-oltp-3nf.md`), una orden (`ordenes`) tiene **dos relaciones hijas independientes `1:N`**:
- `items_orden` (ej. un domicilio con **3 productos**).
- `pagos_orden` (ej. un pago mixto con **2 medios de pago**: Billetera + Efectivo).

### ¿Qué ocurriría si cruzamos `3NF` directo en Power BI sin modelado Kimball?
Si la Orden `#500` vale **\$40.000 COP** brutos y un analista une directamente `ordenes` + `items_orden` (`3 filas`) + `pagos_orden` (`2 filas`), el producto cartesiano parcial genera **`3 × 2 = 6 filas`** para la misma orden. Al ejecutar `SUM(valor_bruto_cop)`, el tablero reportaría **\$240.000 COP** (inventando **\$200.000 COP fantasma**).

### Solución de Arquitectura Aplicada
1. **Grano Sagrado Inquebrantable (`Grain`):** En `fact_ordenes`, **`1 fila = 1 orden única en CaribeGo`**.
2. **Pre-agregación al Grano de la Orden:** Los conteos de productos (`cant_items`) y el desglose de cobros por canal (`pago_billetera_cop`, `pago_tarjeta_cop`, `pago_efectivo_cop`) se consolidan previamente a nivel de `id_orden` antes de poblar `fact_ordenes`.
3. **Eliminación Total de `NULL` en Llaves Foráneas (Filas Centinela `id = 0`):**
   - En un `'VIAJE'` en carro no existe restaurante (`id_comercio` era `NULL` en `3NF`). En el Esquema Estrella apunta a **`id_comercio = 0` (`'NO APLICA (VIAJE)'`)**.
   - Cuando el pedido no usa promoción (`id_cupon` era `NULL` en `3NF`), apunta a **`id_cupon = 0` (`codigo_cupon = 'NO APLICA CODIGO'`, `fondeado_por = 'N/A'`)**.
   - Si una orden se cancela antes de asignar conductor (`id_conductor` era `NULL`), apunta a **`id_conductor = 0` (`'SIN CONDUCTOR ASIGNADO'`)**.
   - **Resultado:** Todas las llaves en `fact_ordenes` son **`NOT NULL`**, evitando categorías *"(En blanco)"* en Power BI y garantizando integridad al 100%.

---

## 2. Diagrama del Esquema Estrella (`1 Fact` + `6 Dimensions`)

```mermaid
erDiagram
    dim_tiempo ||--o{ fact_ordenes : "id_tiempo"
    dim_usuario ||--o{ fact_ordenes : "id_usuario"
    dim_comercio ||--o{ fact_ordenes : "id_comercio"
    dim_conductor ||--o{ fact_ordenes : "id_conductor"
    dim_cupon ||--o{ fact_ordenes : "id_cupon"
    dim_estado_orden ||--o{ fact_ordenes : "id_estado_orden"

    fact_ordenes {
        int64 id_orden PK
        int64 id_tiempo FK
        int64 id_usuario FK
        int64 id_comercio FK
        int64 id_conductor FK
        int64 id_cupon FK
        int64 id_estado_orden FK
        int64 cant_items
        int64 bruto_cop
        int64 desc_cop
        int64 pago_billetera_cop
        int64 pago_tarjeta_cop
        int64 pago_efectivo_cop
    }

    dim_tiempo {
        int64 id_tiempo PK
        date fecha
        int64 anio
        int64 mes
        text nombre_dia
        int64 hora
        text franja_horaria
    }

    dim_usuario {
        int64 id_usuario PK
        text nombre_usuario
        boolean activo_actual
    }

    dim_comercio {
        int64 id_comercio PK
        text nombre_comercio
        text zona_barrio
        boolean activo_actual
    }

    dim_conductor {
        int64 id_conductor PK
        text nombre_conductor
        text placa_vehiculo
        boolean verificado
    }

    dim_cupon {
        int64 id_cupon PK
        text codigo_cupon
        text fondeado_por
    }

    dim_estado_orden {
        int64 id_estado_orden PK
        text tipo_servicio
        text estado_orden
    }
```

---

## 3. Especificación de la Tabla de Hechos Central: `fact_ordenes`

- **Grain:** `1 fila = 1 orden única registrada en CaribeGo (Viaje o Domicilio)`.
- **Regla Matemática `Fact` vs `Dim`:** Si el cupón `'QUILLA10'` (`10.000 COP`) se redime en **500 órdenes**, en `dim_cupon` existe **1 sola fila** descriptiva, mientras que `SUM(desc_cop)` en `fact_ordenes` suma las **500 ocurrencias reales (`\$5.000.000 COP`)**. Jamás se suman importes monetarios desde una dimensión.

| Columna | Tipo Físico | Rol / Regla | Propósito Analítico |
| :--- | :--- | :--- | :--- |
| `id_orden` | `int64` | **`PK`** (`NOT NULL`) | Identificador único de la orden (llave degenerada / primaria del hecho) |
| `id_tiempo` | `int64` | **`FK`** → `dim_tiempo` (`NOT NULL`) | Llave entera (`YYYYMMDDHH`) para análisis temporal y horas pico |
| `id_usuario` | `int64` | **`FK`** → `dim_usuario` (`NOT NULL`) | Cliente solicitante |
| `id_comercio` | `int64` | **`FK`** → `dim_comercio` (`NOT NULL`) | Comercio aliado (`0` cuando es `'VIAJE'`) |
| `id_conductor` | `int64` | **`FK`** → `dim_conductor` (`NOT NULL`) | Conductor/repartidor (`0` si se canceló antes de asignación) |
| `id_cupon` | `int64` | **`FK`** → `dim_cupon` (`NOT NULL`) | Promoción aplicada (`0` cuando no aplicó cupón) |
| `id_estado_orden` | `int64` | **`FK`** → `dim_estado_orden` (`NOT NULL`) | Combinación de vertical (`'VIAJE'` / `'DOMICILIO'`) y estado final |
| `cant_items` | `int64` | `NOT NULL` | Total de unidades de producto en la orden (`0` en `'VIAJE'`) |
| `bruto_cop` | `int64` | `NOT NULL` | Valor bruto de la orden antes de descuentos (pesos enteros) |
| `desc_cop` | `int64` | `NOT NULL` | Descuento efectivo aplicado en esa orden (`0` si `id_cupon = 0`) |
| `pago_billetera_cop` | `int64` | `NOT NULL` | Monto cobrado vía Billetera Digital CaribeGo |
| `pago_tarjeta_cop` | `int64` | `NOT NULL` | Monto cobrado vía Tarjeta Bancaria |
| `pago_efectivo_cop` | `int64` | `NOT NULL` | Monto cobrado en Efectivo en calle |

> **Ecuación de Cuadre Contable por Fila (en órdenes `'COMPLETADA'`):**
> `bruto_cop - desc_cop = pago_billetera_cop + pago_tarjeta_cop + pago_efectivo_cop`

---

## 4. Catálogo de las 6 Tablas de Dimensiones (`dim_...`)

### 4.1 `dim_cupon` *(Atribución Financiera de Promociones)*
- **Fila Centinela Obligatoria (`id_cupon = 0`):** `codigo_cupon = 'NO APLICA CODIGO'`, `fondeado_por = 'N/A'`.
- **Columnas:** `id_cupon` (`int64 PK`), `codigo_cupon` (`text`), `fondeado_por` (`text`: `'CARIBEGO'`, `'COMERCIO'`, `'MIXTO'`, `'N/A'`).

### 4.2 `dim_comercio` *(Desempeño por Aliado y Zona en Barranquilla)*
- **Fila Centinela Obligatoria (`id_comercio = 0`):** `nombre_comercio = 'NO APLICA (VIAJE)'`, `zona_barrio = 'SIN COMERCIO'`.
- **Columnas:** `id_comercio` (`int64 PK`), `nombre_comercio` (`text`), `zona_barrio` (`text`), `activo_actual` (`boolean`).

### 4.3 `dim_conductor` *(Operación de Flota)*
- **Fila Centinela Obligatoria (`id_conductor = 0`):** `nombre_conductor = 'SIN CONDUCTOR ASIGNADO'`, `placa_vehiculo = 'N/A'`, `verificado = false`.
- **Columnas:** `id_conductor` (`int64 PK`), `nombre_conductor` (`text`), `placa_vehiculo` (`text`), `verificado` (`boolean`).

### 4.4 `dim_usuario` *(Retención y Cohortes con Habeas Data)*
- **Columnas:** `id_usuario` (`int64 PK`), `nombre_usuario` (`text` — anonimizado si ejerció derecho Ley 1581 sin perder trazabilidad contable), `activo_actual` (`boolean`).

### 4.5 `dim_estado_orden` *(Dimensión Basura / Junk Dimension Limpia)*
- Consolida banderas operativas de baja cardinalidad a 1 salto.
- **Columnas:** `id_estado_orden` (`int64 PK`), `tipo_servicio` (`'VIAJE'` / `'DOMICILIO'`), `estado_orden` (`'BUSCANDO'`, `'EN_CURSO'`, `'COMPLETADA'`, `'CANCELADA'`).

### 4.6 `dim_tiempo` *(Calendario y Franjas Horarias Operativas)*
- Separa la marca `timestamp` cruda en atributos listos para agrupar sin funciones lentas en tiempo de consulta.
- **Columnas:** `id_tiempo` (`int64 PK`), `fecha` (`date`), `anio` (`int64`), `mes` (`int64`), `nombre_dia` (`text`), `hora` (`int64`), `franja_horaria` (`text`: `'HORA_PICO_MANANA'`, `'VALLE'`, `'HORA_PICO_NOCHE'`, `'MADRUGADA'`).

---

## 5. Defensa Ejecutiva: ¿Por qué necesitamos AMBOS mundos (`OLTP 3NF` + `OLAP Kimball`)?

| Criterio | `OLTP` Transaccional (`3NF` — PostgreSQL App) | `OLAP` Analítico (`Kimball` — DuckDB / Power BI) |
| :--- | :--- | :--- |
| **Objetivo principal** | Operar la app en vivo sin corromper saldos ni pedidos | Responder preguntas del CFO sobre millones de órdenes en `< 1 seg` |
| **Patrón físico en disco** | Orientado a **Filas** (escrituras/actualizaciones rápidas `INSERT`/`UPDATE`) | Orientado a **Columnas** (lecturas/agregaciones masivas `SUM`/`COUNT`) |
| **Estructura de tablas** | `7 tablas` normalizadas sin redundancia | `1 Fact Table` central rodeada de `6 Dimensiones` a 1 solo salto |
| **Manejo de ausencias** | `NULL` semántico (`id_comercio IS NULL` en viajes) | **Filas Centinela `id = 0`** (`NOT NULL` estricto en todas las `FK`) |
