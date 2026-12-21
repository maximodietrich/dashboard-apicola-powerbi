# Tablero de Gestión Apícola Comercial — Power BI

Proyecto de análisis de datos y Business Intelligence de punta a punta para una empresa apícola comercial.  
> **Nota de confidencialidad:** los datos, RENSPAs, patentes y nombres fueron anonimizados y simulados tomando como base la estructura operativa real de la actividad.

## Problema de negocio
En una explotación apícola distribuida en múltiples campos, el control diario suele quedar repartido en planillas aisladas sin cruzar tres variables críticas: **cuánto rinde cada campo**, **cuánto cuesta producir y llegar hasta ahí (flete)** y **cómo se transforma la cosecha en ventas y cobranzas reales**.

Este tablero responde tres preguntas concretas:
1. ¿Qué campos son realmente eficientes en rinde y sanidad (mortandad)?
2. ¿Cómo se distribuyen los costos operativos y qué impacto tiene el combustible en los campos más lejanos?
3. ¿Qué canal de venta deja mejor valor por kilo y cuál es el estado real de las cobranzas?

## Herramientas y proceso técnico
- **Power Query (ETL):** limpieza y normalización de datos crudos (`Raw_Sucio_PowerQuery`), corrigiendo espacios ocultos, duplicados, registros nulos, filas vacías y errores tipográficos.
- **Modelado en estrella:** separación entre tablas de dimensiones (`Dim_Campos`, `Dim_Productos`, `Dim_Vehiculos`, `Dim_Fecha` generada por DAX) y tablas de hechos (`Fact_Cosechas`, `Fact_Costos`, `Fact_Ventas`).
- **DAX:** medidas dinámicas para rinde por colmena, `% de Mortandad`, costos por categoría y combustible, `Ingreso Estimado Campo`, `Precio Promedio x KG`, `Stock` de miel, `Cantidad de Facturas` y `Saldo Vencido`.
- **Visualización:** paleta unificada, segmentadores sincronizados por `AÑO` y selector de `CATEGORIA` en la vista comercial.

## Principales cifras del período (ARS simulados)
- **Colmenas activas:** 1.000 (1.032 iniciales · 23 pérdidas · 2,3% de mortandad total)
- **Cosecha total (2 temporadas):** 69.559 kg (rinde acumulado de 69,56 kg/colmena)
- **Costos totales:** $67.192.500 (Combustible 24,15%, Envases y Tambores 23,46%, Mano de Obra 17,03%, Arrendamiento 12,16%, Alimentación 11,07%, Tratamiento Sanitario 8,2%, Mantenimiento Vehicular 3,99%)
- **Ingresos netos:** $260.694.152 · **Resultado operativo estimado:** $193.501.652
- **Ventas y stock:** 66 mil kg vendidos · 3,30 mil kg en stock de miel
- **Cobranzas:** $246 mill. cobrados · $14 mill. pendientes · $1 mill. vencidos ($14.974.024 en cartera a cobrar)

## Hallazgos clave y decisiones sugeridas
1. **Escala y distancia penalizan la rentabilidad:** los campos más chicos y alejados (`Cadmeco` con 40 colmenas y 20,0% de mortandad, y `Laluisa` con 50 colmenas) presentan el peor rinde relativo y un fuerte peso del combustible sobre el costo total. Se sugiere evaluar su continuidad, agrupar recorridos o reubicar colmenas hacia campos de mayor rendimiento.
2. **Alerta sanitaria focalizada:** `Mateo Campo` registró un 13,8% de mortandad (por encima del promedio general de 2,3%), justificando seguimiento sanitario específico.
3. **Dilema volumen vs. precio por canal:** `Exportación Granel` mueve el grueso del volumen (63 mil kg a aprox. $3,6 mil/kg), mientras que `Mayorista` (aprox. $6,7 mil/kg) y `Minorista / Directo` (aprox. $25,4 mil/kg, impulsado por menor escala y derivados) capturan mucho más valor por kilo. La transición hacia canales minoristas conviene hacerla de forma gradual por el cambio operativo y comercial que requiere.
4. **Cobranzas sanas pero con foco puntual:** cerca del 94% de la facturación ya está cobrada. Los vencimientos puntuales se concentran en `Mayorista`, mientras que el mayor saldo pendiente corresponde a una operación de `Exportación Granel` ($10.701.000).

## Limitaciones y próximos pasos
- El dataset no incluye stock inicial por SKU (solo stock global estimado de miel), por lo que un próximo paso sería incorporar inventario por producto.
- Con solo dos temporadas nominales en ARS no es válido estimar elasticidad precio-demanda; se requeriría una serie más larga y ajustada por inflación.
- Próxima mejora técnica: automatizar la ingesta de registros y alertas de facturas vencidas con **n8n**.

## Capturas del tablero
### 1. Producción y Sanidad
<img width="1918" height="1078" alt="01_produccion_y_sanidad" src="https://github.com/user-attachments/assets/1ce0785d-06e3-407d-8d83-30a7ee55df74" />



### 2. Costos y Fletes
<img width="1914" height="1073" alt="02_costos_y_fletes" src="https://github.com/user-attachments/assets/23ffe7f4-8c58-41cf-a978-7971de57e5aa" />


### 3. Ventas y Cobranzas
<img width="1915" height="1076" alt="03_ventas_y_cobranzas" src="https://github.com/user-attachments/assets/c760c221-e9d4-4e07-91c6-593cb93e9fbd" />

