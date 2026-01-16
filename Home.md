1. Definición del Análisis Exploratorio de Datos (EDA)

El Análisis Exploratorio de Datos (EDA) es una filosofía y un conjunto de técnicas utilizadas para analizar conjuntos de datos y resumir sus características principales, generalmente mediante métodos visuales. Fue popularizado por el estadístico John Tukey, quien comparaba el EDA con el trabajo de un detective: antes de condenar (modelar o predecir), primero se deben reunir y comprender las pruebas (los datos).

Importancia

El EDA es crucial porque permite a los analistas comprender la naturaleza de los datos antes de aplicar algoritmos complejos. Ayuda a evitar el problema conocido como “Garbage In, Garbage Out”, donde datos sucios o mal interpretados generan resultados erróneos en modelos estadísticos o de Inteligencia Artificial.

Ejemplo práctico

Imaginemos una cadena de supermercados que desea predecir ventas futuras.
Sin EDA, se usarían los datos crudos directamente. Al aplicar EDA, se detecta que en abril de 2020 las ventas cayeron a cero. Sin este análisis previo, el modelo asumiría que abril es siempre un mes malo, cuando en realidad se trató de un evento atípico causado por la pandemia. El EDA permite identificar esta anomalía antes de que afecte el modelo predictivo.

2. Objetivos del EDA

Al realizar un EDA se persiguen los siguientes objetivos fundamentales:

Descubrir la estructura subyacente: comprender cuántas variables existen, su tipo (numéricas, categóricas) y sus posibles relaciones.

Identificar variables importantes y anomalías: detectar factores influyentes y valores atípicos que puedan indicar errores o fenómenos relevantes.

Probar hipótesis iniciales: validar suposiciones del negocio o del problema (por ejemplo: “¿las tiendas grandes venden más?”).

Seleccionar el modelo adecuado: la distribución y comportamiento de los datos orienta la elección del modelo (regresión, árboles, redes neuronales, etc.).

3. Fases del EDA — Enfoque en Limpieza de Datos

Aunque el EDA incluye recopilación, comprensión y visualización, la Limpieza de Datos (Data Cleaning) es la etapa más crítica y demandante, representando entre el 60% y 80% del tiempo total del análisis.

A continuación, se describen los principales procesos utilizados, siguiendo buenas prácticas aplicadas por librerías como Pandas y herramientas de IA.

A. Detección y manejo de valores faltantes (Missing Values)

Los valores nulos pueden provocar errores en cálculos y modelos.

Detección

Escaneo del dataset para identificar valores NaN o null.

Estrategias

Eliminación: cuando el porcentaje de valores faltantes es bajo (<5%) y aleatorio.

Imputación:

Media: para datos numéricos con distribución normal.

Mediana: más robusta ante valores extremos.

Moda: para variables categóricas.

Ejemplo:
Si en una base de clientes falta la edad de algunos registros, se puede imputar con la mediana para conservar información útil sobre sus compras.

B. Eliminación de duplicados

La unicidad de los registros es esencial para evitar sesgos.

Ejemplo:
Si una transacción se registra dos veces por error, los ingresos aparecerán inflados artificialmente.

Acción:

Identificar filas duplicadas y conservar solo una ocurrencia.

C. Corrección de tipos de datos (Casting)

Los sistemas requieren tipos de datos explícitos para operar correctamente.

Problemas comunes

Números importados como texto ("1,000").

Fechas almacenadas como cadenas ("2023-01-01").

Solución

Convertir fechas a tipo datetime.

Convertir texto numérico a int o float.

D. Normalización y limpieza de texto

Permite agrupar correctamente datos categóricos.

Acciones

Unificación: convertir texto a minúsculas.

Eliminación de espacios: remover espacios al inicio o final.

Limpieza avanzada: uso de expresiones regulares para eliminar caracteres especiales.

E. Manejo de valores atípicos (Outliers)

Son valores que se alejan significativamente del resto.

Identificación

Método IQR: valores fuera de 1.5 × IQR.

Diagramas de caja (Boxplots).

Decisión

Errores (ej. edad = 200): eliminar o corregir.

Valores reales extremos (ej. ingresos muy altos): conservar y tratar con técnicas como transformaciones logarítmicas.

F. Renombrado de columnas

Facilita la lectura y la programación.

Estandarización

Uso de snake_case.

Nombres claros y descriptivos.

Ejemplo:
Vtas_Tot_2023 ($) → ventas_totales_2023

4. Herramientas del EDA: Estadística Descriptiva y Visualización

Una vez limpios los datos, se utilizan estadísticas y gráficos para interpretarlos.

Estadística Descriptiva
1. Medidas de tendencia central

Media (μ): promedio aritmético (sensible a outliers).

Mediana: valor central, robusto.

Moda: valor más frecuente.

2. Medidas de dispersión

Desviación estándar (σ): variabilidad respecto a la media.

Varianza (σ²): cuadrado de la desviación estándar.

Rango intercuartílico (IQR): dispersión del 50% central de los datos.

𝐼
𝑄
𝑅
=
𝑄
3
−
𝑄
1
IQR=Q3−Q1