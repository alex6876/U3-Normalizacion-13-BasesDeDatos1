# Normalización de Bases de Datos 13

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de alquiler de vehículos, sucursales, clientes, contratos y siniestros, recorriendo desde la forma no normalizada o inicial (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN).

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_codigo_sucursal`, `Sucursal_datos / ubicacion`, `id_Patente`, `Vehiculo_datos / km`, `id_DNI_pasaporte`, `Cliente_datos / licencia`, `id_Contrato`, `Contrato_fechas`, `id_Siniestro`, `Siniestro_datos / seguro`



### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `id_codigo_sucursal`, `Sucursal_nombre`, `ciudad`, `id_Patente`, `marca`, `modelo`, `kilometraje`, `id_DNI_pasaporte`, `Cliente_nombre`, `licencia_conducir`, `id_Contrato`, `fecha_hora_retiro`, `fecha_hora_devolucion_prevista`, `id_Siniestro`, `fecha_siniestro`, `costo_estimado`, `compania_aseguradora`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Sucursales 2FN

* **PK (Clave Primaria):** `id_codigo_sucursal`
* **Atributos:**
* `nombre`
* `dirección`
* `ciudad`
* `codigo_postal`





### 2. Vehiculos 2FN

* **PK (Clave Primaria):** `id_Patente`
* **Atributos:**
* `numero_chasis`
* `marca`
* `modelo`
* `categoria`
* `kilometraje`





### 3. Clientes 2FN

* **PK (Clave Primaria):** `id_DNI_pasaporte`
* **Atributos:**
* `nombre`
* `licencia_conducir`
* `fecha_vencimiento_licencia`
* `teléfono`
* `tarjeta_crédito`





### 4. Contratos_Alquiler 2FN

* **PK (Clave Primaria):** `id_Contrato`
* **FK (Claves Foráneas):**
* `id_DNI_pasaporte` (asociado a Clientes)
* `id_Patente` (asociado a Vehiculos)
* `id_codigo_sucursal_retiro` (asociado a Sucursales)
* `id_codigo_sucursal_devolucion` (asociado a Sucursales)


* **Atributos:**
* `fecha_hora_retiro`
* `fecha_hora_devolucion_prevista`
* `fecha_hora_devolucion_real`





### 5. Siniestros 2FN

* **PK (Clave Primaria):** `id_Siniestro`
* **FK (Claves Foráneas):** `id_Contrato` (asociado a Contratos_Alquiler)
* **Atributos:**
* `fecha`
* `descripción`
* `costo_estimado`
* `compania_aseguradora`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Sucursales_3FN

* **PK (Clave Primaria):** `id_codigo_sucursal`
* **Atributos:**
* `nombre`
* `dirección`
* `ciudad`
* `codigo_postal`





### 2. Vehiculos_3FN

* **PK (Clave Primaria):** `id_Patente`
* **Atributos:**
* `numero_chasis`
* `marca`
* `modelo`
* `categoria`
* `kilometraje`





### 3. Clientes_3FN

* **PK (Clave Primaria):** `id_DNI_pasaporte`
* **Atributos:**
* `nombre`
* `licencia_conducir`
* `fecha_vencimiento_licencia`
* `teléfono`
* `tarjeta_crédito`





### 4. Contratos_Alquiler_3FN

* **PK (Clave Primaria):** `id_Contrato`
* **FK (Claves Foráneas):**
* `id_DNI_pasaporte` (asociado a Clientes)
* `id_Patente` (asociado a Vehiculos)
* `id_codigo_sucursal_retiro` (asociado a Sucursales)
* `id_codigo_sucursal_devolucion` (asociado a Sucursales)


* **Atributos:**
* `fecha_hora_retiro`
* `fecha_hora_devolucion_prevista`
* `fecha_hora_devolucion_real`





### 5. Siniestros_3FN

* **PK (Clave Primaria):** `id_Siniestro`
* **FK (Claves Foráneas):** `id_Contrato` (asociado a Contratos_Alquiler)
* **Atributos:**
* `fecha`
* `descripción`
* `costo_estimado`
* `compania_aseguradora`





---

## Relaciones Principales

* **Clientes, Vehiculos y Sucursales (`Contratos_Alquiler`):** Cada contrato de alquiler vincula al cliente (`id_DNI_pasaporte`) y al vehículo (`id_Patente`), registrando las sucursales de retiro y devolución (`id_codigo_sucursal_retiro` e `id_codigo_sucursal_devolucion`) junto con las fechas y horas correspondientes.


* **Contratos_Alquiler y Siniestros:** Los siniestros ocurridos durante el alquiler se asocian al contrato respectivo mediante `id_Contrato`, detallando fecha, descripción, costo estimado y compañía aseguradora.





![Uploading Normalizacion 13.drawio.png…]()



