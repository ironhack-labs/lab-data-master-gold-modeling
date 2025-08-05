![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Lab Completo | Capa Gold y Visualización con Power BI

<!-- (Módulo 2) -->

## 🎯 Objetivo

Aprender a construir una vista Gold en Snowflake a partir de una tabla Silver, conectarla a Power BI y crear un dashboard orientado al análisis de negocio. También comprenderás las diferencias estructurales y funcionales entre Silver y Gold.

## Requisitos

* Haz un ***fork*** de este repositorio.
* Clona este repositorio.

## Entrega

- Haz Commit y Push
- Crea un Pull Request (PR)
- Copia el enlace a tu PR (con tu solución) y pégalo en el campo de entrega del portal del estudiante – solo así se considerará entregado el lab

## 📘 Prerrequisitos

Debes haber completado el Lab anterior con la tabla Silver:  
`DEV_SILVER_DB.S_SUPPLY_CHAIN.ORDERS_CLEAN`

## 🥇 Parte 1: Crear una vista Gold agregada

Creamos una vista con métricas por cliente para facilitar la exploración en Power BI.

```sql
CREATE OR REPLACE VIEW DEV_GOLD_DB.G_SALES.SALES_SUMMARY AS
SELECT
  ID_CUSTOMER,
  COUNT(DISTINCT ID_ORDER) AS QTY_ORDERS,
  SUM(QTY_ORDERED) AS QTY_TOTAL_UNITS,
  SUM(AMT_TOTAL) AS AMT_TOTAL_SALES,
  MIN(DTE_ORDER) AS DTE_FIRST_ORDER,
  MAX(DTE_ORDER) AS DTE_LAST_ORDER
FROM DEV_SILVER_DB.S_SUPPLY_CHAIN.ORDERS_CLEAN
WHERE ID_CUSTOMER IS NOT NULL
GROUP BY ID_CUSTOMER;
````

🧠 **Preguntas:**

* ¿Qué tipo de estructura tiene esta vista: normalizada o desnormalizada?
* ¿Por qué es mejor una vista Gold que consultar directamente la tabla Silver?

## 🧩 Parte 2: Comparativa Silver vs. Gold

Completa este cuadro comparativo en `lab-notes.md`:

| Característica   | Silver                         | Gold                            |
| ---------------- | ------------------------------ | ------------------------------- |
| Público objetivo | Técnicos / ingenieros de datos | Analistas / usuarios de negocio |
| Estructura       | Normalizada                    | Agregada / desnormalizada       |
| Casos de uso     | Limpieza, validación, modelado | Dashboards, métricas, KPIs      |
| Tabla de ejemplo | `ORDERS_CLEAN`                 | `SALES_SUMMARY`                 |
| Nivel de detalle | Fila por pedido                | Fila por cliente con métricas   |


## 📊 Parte 3: Conexión con Power BI

### 3.1 Abrir Power BI Desktop

1. Ir a **Inicio > Obtener datos > Snowflake**
2. Introducir la URL de tu cuenta:
   `mi_org-región.snowflakecomputing.com`
3. Autenticarse con tus credenciales
4. Seleccionar base de datos `DEV_GOLD_DB`, esquema `G_SALES`
5. Cargar la vista `SALES_SUMMARY`

### 3.2 Crear visualizaciones básicas

1. **Gráfico de barras horizontal**:

   * Eje X: `AMT_TOTAL_SALES`
   * Eje Y: `ID_CUSTOMER`
2. **Tarjeta** con `QTY_TOTAL_UNITS`
3. **Gráfico de líneas** con `DTE_FIRST_ORDER` vs. `DTE_LAST_ORDER` (opcional)
4. **Filtro por cantidad de pedidos**

### 3.3 Genera visualización a tu criterio
1. Lo pondremos en común en clase

🧠 **Preguntas:**

* ¿Qué ventaja te da tener una vista agregada para construir visualizaciones?
* ¿Por qué conviene separar cálculos en Snowflake en lugar de hacerlos en Power BI?


## 💬 Parte 4: Reflexión en `lab-notes.md`

Responde brevemente:

1. ¿Qué campos agregaste en la vista Gold y por qué?
2. ¿Cuál fue el criterio de agregación? ¿Podría cambiar en otro caso de uso?
3. ¿Qué desafíos encontraste al conectar Power BI con Snowflake?
4. ¿Cuándo usarías una tabla vs una vista para analítica?

## Entregables

Dentro de tu repositorio forkeado, asegúrate de incluir los siguientes archivos:

* `gold_view.sql`: Script de la vista Gold
* Captura de pantalla del dashboard de Power BI
* `lab-notes.md`: Comparativa Silver/Gold, respuestas de reflexión

## 🏁 Conclusión

En este Lab has aprendido a:

* Crear una vista Gold orientada a negocio
* Comparar las capas Silver y Gold en la arquitectura Medallion
* Conectar Power BI a Snowflake
* Crear visualizaciones efectivas desde datos estructurados

🎯 Este flujo permite entregar datos de calidad y con gobernanza al negocio, sin comprometer el modelo técnico original.