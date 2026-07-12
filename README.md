# Análisis de Preferencias de Acompañamientos en Pizza Hut

## Enlace de Demostración

Actualmente el proyecto se encuentra en etapa inicial.  
El enlace de demostración se agregará cuando se finalicen las visualizaciones o dashboard del análisis.

---

## Índice

- [Comprensión del Negocio](#comprensión-del-negocio)
- [Comprensión de los Datos](#comprensión-de-los-datos)
- [Capturas de Pantalla de Visualizaciones/Resultados](#capturas-de-pantalla-de-visualizacionesresultados)
- [Tecnologías](#tecnologías)
- [Configuración](#configuración)
- [Enfoque](#enfoque)
- [Estado](#estado)
- [Créditos](#créditos)

---

## Comprensión del Negocio

Este proyecto tiene como objetivo analizar cuáles acompañamientos son preferidos por los clientes de Pizza Hut durante un período determinado.

La pregunta principal del análisis es:

**¿Cuáles fueron los acompañamientos preferidos por los clientes de Pizza Hut durante el período analizado?**

Responder esta pregunta puede ayudar a comprender mejor el comportamiento de compra de los clientes y apoyar la toma de decisiones en áreas como ventas, inventario, mercadeo y planificación de productos.

Algunos beneficios potenciales del análisis son:

- Identificar los acompañamientos más vendidos.
- Conocer qué productos generan mayor demanda.
- Apoyar decisiones de inventario.
- Identificar productos con baja rotación.
- Evaluar oportunidades para promociones o combos.
- Analizar diferencias de consumo por restaurante, canal o período.

Este proyecto corresponde principalmente a un **análisis descriptivo**, ya que busca explicar qué ocurrió en el pasado utilizando datos históricos de ventas.

También podría complementarse con un **análisis diagnóstico** si se desea investigar por qué ciertos acompañamientos se vendieron más que otros.

---

## Comprensión de los Datos

Para responder la pregunta del análisis, se requieren datos relacionados con ventas de productos clasificados como acompañamientos.

Los elementos de datos necesarios podrían incluir:

- Fecha de venta.
- Número de orden o factura.
- Restaurante o sucursal.
- Código del producto.
- Nombre del producto.
- Categoría del producto.
- Cantidad vendida.
- Precio unitario.
- Total vendido.
- Canal de venta.
- Tipo de pedido.
- Promoción aplicada, si corresponde.
- Indicador de si el producto fue vendido individualmente o dentro de un combo.

Algunos ejemplos de acompañamientos que podrían analizarse son:

- Breadsticks.
- Boneless.
- Alitas.
- Papas.
- Dips.
- Entradas.
- Otros productos complementarios del menú.

Las posibles fuentes de datos pueden ser:

- Sistema POS.
- Reportes de ventas.
- Archivos Excel exportados.
- Base de datos interna.
- Reportes de productos vendidos.
- Reportes de agregadores o canales digitales, si aplica.

Para proteger la información sensible de la empresa, este proyecto puede trabajarse con datos anonimizados, datos simulados o una muestra sin información confidencial.

---

## Capturas de Pantalla de Visualizaciones/Resultados

En esta sección se incluirán capturas de pantalla de los resultados obtenidos durante el análisis.

Algunas visualizaciones esperadas son:

- Ranking de acompañamientos más vendidos.
- Participación porcentual por producto.
- Ventas por restaurante.
- Ventas por canal.
- Ventas por día de la semana.
- Comparación entre cantidad vendida e ingresos generados.

Ejemplo de resultado esperado:

| Acompañamiento | Cantidad Vendida | Total Vendido | Participación |
|---|---:|---:|---:|
| Breadsticks | 1,250 | ₡0 | 35% |
| Boneless | 950 | ₡0 | 27% |
| Papas | 700 | ₡0 | 20% |
| Alitas | 400 | ₡0 | 11% |
| Otros | 250 | ₡0 | 7% |

> Nota: Los valores anteriores son solo ejemplos y no representan datos reales.

---

## Tecnologías

Las herramientas que podrían utilizarse para este proyecto son:

- Microsoft Excel.
- SQL Server.
- Power BI.
- Python.
- Pandas.
- Matplotlib.
- GitHub.

La selección final de herramientas dependerá de los datos disponibles y de los requerimientos del curso.

---

## Configuración

Para ejecutar o revisar este proyecto, se pueden seguir los siguientes pasos:

1. Descargar o clonar este repositorio.
2. Revisar el archivo de datos utilizado para el análisis.
3. Abrir el archivo de análisis en la herramienta correspondiente.
4. Ejecutar las consultas, transformaciones o visualizaciones.
5. Revisar los resultados obtenidos.

Ejemplo de estructura del repositorio:

```text
analisis-acompanamientos-pizza-hut/
│
├── README.md
├── data/
│   └── datos_ejemplo.csv
│
├── notebooks/
│   └── analisis_acompanamientos.ipynb
│
├── reports/
│   └── resultados.pdf
│
└── images/
    └── visualizacion_ranking.png
