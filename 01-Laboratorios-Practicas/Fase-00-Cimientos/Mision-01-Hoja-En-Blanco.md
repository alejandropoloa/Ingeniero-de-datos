# 🟢 Misión 0.1 (Bronce — Cero Código): El Desastre de la Hoja Única en Uber

> **Tiempo estimado:** 10 minutos · **Recompensa:** Hasta +25 XP · **Herramienta:** Tu cabeza y texto simple aquí abajo (cero código todavía).

## 🗣️ El Chisme del Caso
Imagínate que tu primo monta en Bello una mini-empresa con **5 carros** haciendo carreras ejecutivas por WhatsApp. Como no sabe nada de datos, anota TODO en una sola tabla gigante de Excel así:

| id_viaje | fecha | nombre_conductor | telefono_conductor | placa_carro | modelo_carro | barrio_origen | tarifa_cobrada | propina |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| 1 | 2026-12-01 | Carlos Pérez | 3001112233 | KLM-123 | Mazda 2 | Niquía | 18000 | 2000 |
| 2 | 2026-12-01 | Carlos Pérez | 3009998877 | KLM-123 | Mazda2 | El Poblado | 32000 | *(vacío)* |
| 3 | 2026-12-01 | Luisa Gómez | 3104445566 | XYZ-987 | Renault Logan | Laureles | 25000 | 0 |

---

## 🎯 Tus 3 Preguntas de Ingeniero (Responde en el chat o debajo de cada punto sin buscar en internet)

1. **Ojo de Águila (Calidad de Datos):** Mira las filas 1 y 2 de `Carlos Pérez`. ¿Qué 2 problemas graves ves ahí que harían enloquecer un reporte a fin de mes si hubiera 50,000 filas?
2. **Intuición de `NULL` vs `0`:** En el viaje 2 la `propina` está vacía, y en el viaje 3 dice `0`. En la vida real de un viaje, ¿cuál podría ser la diferencia entre "vacío (`NULL`)" y "`0`"?
3. **Separar en Cajitas (Tu primer Modelo Relacional):** Si te prohibieran repetir el teléfono del conductor y el modelo del carro en cada viaje, ¿en cuántas tablas pequeñas partirías esa sábana gigante y cómo conectarías un viaje con su conductor?


Respuestas

1. El numero telefonico y el modelo del carro, ya que marca dos telefonos diferentes y dos modelos de carro distintos por la separacion de un espacio.
2. En la vida real, pues el 0 significa que no incluyo propina y el NULL o vacio, significa o puedes varias ocasiones, como por ejemplo el viaje no ha sido terminado, cerrado.
3. En 3 tablas repartiria, por ejemplo en la tabla conductor, agregaria El nombre y el numero, ya que pertenece especificamente al conductor, en la tabla vehiculo, agregaria la placa y el modelo y en la tabla viaje agregaria, fecha, id conductor (fk), id modelo_del_vehiculo, barrio, tarifa, propina, ya que ese si es cambiante normalmente y pertenecen a ese evento.
