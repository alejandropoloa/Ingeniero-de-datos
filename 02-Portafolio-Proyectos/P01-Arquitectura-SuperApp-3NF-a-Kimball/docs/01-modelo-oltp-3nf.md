# 🏗️ Parte 1: Arquitectura Transaccional OLTP (`3NF`) — Super-App CaribeGo

> **Autor:** Alejandro Polo · **Proyecto:** `P01` (Fase 0) · **Rama:** `feature/p01-superapp-arquitectura`

---

## 1. Contexto de Negocio y Decisiones Financieras con el CFO

**CaribeGo** opera en Barranquilla combinando **Viajes en Carro** y **Domicilios de Comercios Aliados**, permitiendo pagos mixtos (Billetera Digital + Tarjeta/Efectivo) y cupones promocionales.

### Reglas de Oro Definidas en Levantamiento de Requisitos
1. **Trazabilidad del Cupón (`fondeado_por`):** Todo cupón define explícitamente quién asume el costo financiero del descuento (`'CARIBEGO'`, `'COMERCIO'` o `'COMPARTIDO_50_50'`) y cuántas veces puede redimirlo un mismo cliente (`max_usos_por_usuario`), evitando fugas de margen y abusos de redención repetida.
2. **Cero `FLOAT` en Dinero:** Todos los importes monetarios se almacenan en enteros puros **`int64`** (`_cop`) para evitar errores binarios de punto flotante en conciliaciones bancarias.
3. **Prohibido el `DELETE` Físico Contable (*Soft Delete* + `RESTRICT` + Ley 1581):**
   - Todas las relaciones críticas (`ordenes.id_usuario`, `ordenes.id_conductor`, `ordenes.id_comercio`) operan bajo restricción **`ON DELETE RESTRICT`**.
   - Las bajas de clientes, conductores, comercios o cupones se gestionan mediante la columna física **`activo` (`boolean = false`)**.
   - Si un usuario solicita retiro bajo **Ley 1581 (Habeas Data)**, se anonimizan sus datos personales (`nombre`, `telefono`), conservando intacto su `id_usuario` numérico para no dejar facturas huérfanas ante auditorías financieras o la DIAN.

---

## 2. Catálogo de las 7 Tablas Relacionales (`3NF`)

### Tabla 1: `usuarios`
- **Grain:** `1 fila = 1 cliente único registrado en la Super-App`.

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_usuario` | `int64` | **`PK`** (`NOT NULL`) | Llave sustituta inmutable del cliente |
| `nombre_usuario` | `text` | `NOT NULL` | Nombre del cliente (anonimizable por Habeas Data) |
| `telefono` | `text` | `NOT NULL` | Celular de contacto |
| `saldo_billetera_cop` | `int64` | `NOT NULL` | Saldo disponible en Billetera CaribeGo (pesos enteros) |
| `activo` | `boolean` | `NOT NULL` | Interruptor de *Soft Delete* (`true` = activo, `false` = retirado) |

---

### Tabla 2: `comercios`
- **Grain:** `1 fila = 1 establecimiento aliado (restaurante, farmacia o tienda)`.
- **Blindaje `3NF`:** Usar `id_comercio` (`int64`) como llave sustituta permite que un restaurante cambie su nombre comercial (ej. de *"El Corral 84"* a *"Hamburguesas 84"*) sin romper ni alterar las órdenes históricas.

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_comercio` | `int64` | **`PK`** (`NOT NULL`) | Llave sustituta entera del comercio |
| `nombre_comercio` | `text` | `NOT NULL` | Nombre comercial visible en la app |
| `telefono_comercio` | `text` | `NOT NULL` | Contacto operativo del local |
| `zona_barrio` | `text` | `NOT NULL` | Zona operativa en Barranquilla |
| `activo` | `boolean` | `NOT NULL` | *Soft Delete* si el comercio cierra convenio |

---

### Tabla 3: `conductores`
- **Grain:** `1 fila = 1 conductor o repartidor registrado en la flota`.

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_conductor` | `int64` | **`PK`** (`NOT NULL`) | Llave sustituta entera del aliado conductor |
| `nombre_conductor` | `text` | `NOT NULL` | Nombre completo |
| `telefono` | `text` | `NOT NULL` | Celular operativo |
| `placa_vehiculo` | `text` | `NOT NULL` | Placa del carro o moto |
| `verificado` | `boolean` | `NOT NULL` | Si aprobó validación documental de antecedentes |
| `activo` | `boolean` | `NOT NULL` | *Soft Delete* (`false` si es expulsado/inactivo, sin borrar historial) |

---

### Tabla 4: `cupones`
- **Grain:** `1 fila = 1 campaña/código promocional único del catálogo`.

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_cupon` | `int64` | **`PK`** (`NOT NULL`) | Identificador interno del cupón |
| `codigo_cupon` | `text` | `UNIQUE NOT NULL` | Código que escribe el usuario (ej. `'QUILLA10'`) |
| `valor_descuento_cop` | `int64` | `NOT NULL` | Monto del descuento en pesos enteros |
| `fondeado_por` | `text` | `NOT NULL` | Quién asume el costo (`'CARIBEGO'`, `'COMERCIO'`, `'MIXTO'`) |
| `max_usos_por_usuario` | `int64` | `NOT NULL` | Límite de redenciones permitidas por cliente |
| `activo` | `boolean` | `NOT NULL` | *Soft Delete* para encender/apagar vigencia de la campaña |

---

### Tabla 5: `ordenes` *(Tabla Padre Transaccional)*
- **Grain:** `1 fila = 1 solicitud de servicio ('VIAJE' o 'DOMICILIO') realizada en la plataforma`.
- **Semántica exacta de `NULL` en llaves foráneas:**
  - `id_usuario`: **`NOT NULL` siempre** (con `RESTRICT`; todo pedido tiene un solicitante legal).
  - `id_comercio`: **`NULL`** cuando `tipo_servicio = 'VIAJE'` (no interviene restaurante).
  - `id_conductor`: **`NULL`** durante los primeros segundos en estado `'BUSCANDO_CONDUCTOR'` (o si se cancela antes de asignación).
  - `id_cupon`: **`NULL`** cuando el cliente ordena sin aplicar promoción.

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_orden` | `int64` | **`PK`** (`NOT NULL`) | Identificador único de la orden o viaje |
| `id_usuario` | `int64` | **`FK`** → `usuarios` (`NOT NULL`, `RESTRICT`) | Cliente que solicitó el servicio |
| `id_conductor` | `int64` | **`FK`** → `conductores` (`NULLABLE`, `RESTRICT`) | Conductor/repartidor asignado |
| `id_comercio` | `int64` | **`FK`** → `comercios` (`NULLABLE`, `RESTRICT`) | Comercio aliado (solo en `'DOMICILIO'`) |
| `id_cupon` | `int64` | **`FK`** → `cupones` (`NULLABLE`, `RESTRICT`) | Cupón aplicado (si existe) |
| `fecha_hora_creacion` | `timestamp` | `NOT NULL` | Momento exacto de creación del pedido |
| `tipo_servicio` | `text` | `NOT NULL` | `'VIAJE'` o `'DOMICILIO'` |
| `estado_orden` | `text` | `NOT NULL` | `'BUSCANDO'`, `'EN_CURSO'`, `'COMPLETADA'`, `'CANCELADA'` |
| `valor_bruto_cop` | `int64` | `NOT NULL` | Valor total antes de descuentos |
| `descuento_cop` | `int64` | `NOT NULL` | Descuento efectivo aplicado (`0` si no hubo cupón) |

---

### Tabla 6: `items_orden` *(Tabla Hija `1:N` de `ordenes`)*
- **Grain:** `1 fila = 1 línea de producto incluida dentro de un domicilio`.
- **Por qué `id_orden` es `FK` y no `PK`:** Un mismo pedido (`101`) puede contener múltiples productos (ej. Hamburguesa + Malteada); por eso cada línea tiene su propia `id_item` (`PK`) y repite `id_orden` (`FK`).

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_item` | `int64` | **`PK`** (`NOT NULL`) | Identificador único de la línea del pedido |
| `id_orden` | `int64` | **`FK`** → `ordenes` (`NOT NULL`) | Orden padre a la que pertenece el producto |
| `nombre_producto` | `text` | `NOT NULL` | Producto solicitado |
| `cantidad` | `int64` | `NOT NULL` | Unidades solicitadas |
| `precio_item_cop` | `int64` | `NOT NULL` | Subtotal de la línea en pesos enteros |

---

### Tabla 7: `pagos_orden` *(Tabla Hija `1:N` de `ordenes` — Solución Pagos Mixtos `1NF`)*
- **Grain:** `1 fila = 1 transacción/voucher individual de cobro asociado a una orden`.
- **Blindaje `1NF`:** Elimina textos compuestos como `"Billetera: 15000, Tarjeta: 15000"`, permitiendo conciliación bancaria exacta por medio de pago.

| Columna | Tipo Físico | Rol / Regla | Propósito |
| :--- | :--- | :--- | :--- |
| `id_pago` | `int64` | **`PK`** (`NOT NULL`) | Identificador único del voucher de pago |
| `id_orden` | `int64` | **`FK`** → `ordenes` (`NOT NULL`) | Orden que se está pagando (repetible en pagos mixtos) |
| `metodo_pago` | `text` | `NOT NULL` | `'BILLETERA'`, `'TARJETA'`, `'EFECTIVO'` |
| `monto_pagado_cop` | `int64` | `NOT NULL` | Valor exacto cobrado en ese medio |
