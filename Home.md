1) Definición del Análisis Exploratorio de Datos (EDA)

El Análisis Exploratorio de Datos (EDA) es un enfoque para entender un dataset antes de modelar o concluir, resumiendo sus características principales con estadística descriptiva y visualizaciones. La idea (muy Tukey) es “mirar primero”, descubrir patrones, errores, rarezas y preguntas que los datos sugieren, antes de casarte con un modelo.

Importancia:

Evita decisiones ciegas: un modelo puede “aprender” basura si tus datos están sucios.

Detecta inconsistencias: valores imposibles, fechas mal parseadas, texto con ruido.

Encuentra señales: distribuciones sesgadas, outliers, relaciones entre variables.

Ejemplos breves del propósito:

Si budget tiene muchos 0 (que en cine suele significar “dato faltante”), el EDA te lo revela antes de calcular promedios falsos.

Si release_date está como texto, EDA te obliga a convertirlo a fecha para poder analizar tendencias por año.

2) Objetivos del EDA

Comprender la estructura: tamaño del dataset, columnas, tipos de datos, valores únicos.

Evaluar calidad: nulos, vacíos, duplicados, inconsistencias, outliers.

Resumir el comportamiento: tendencias centrales y dispersión (qué es “normal” y qué no).

Explorar hipótesis: relaciones (ej. budget vs revenue) y posibles variables predictoras.

Preparar datos para análisis/modelado: dejar el dataset “usable”, con reglas claras.

3) Fases del EDA (flujo general) — foco en Limpieza de Datos
Flujo general típico del EDA

Carga y vista general (head, info, diccionario de datos)

Limpieza de datos (Data Cleaning) ✅ (fase crítica)

Análisis univariable (una variable a la vez)

Análisis bivariable/multivariable (relaciones)

Conclusiones + dataset final listo

3.1 Limpieza de Datos: procesos clave (documentados paso a paso)

Nota práctica: nulo no siempre es NaN. En datasets reales, muchas “ausencias” vienen como "" (vacío), "N/A", "null" o 0 en columnas numéricas.

(1) Detectar y manejar valores faltantes

Qué haces: identificar faltantes reales (NaN) y “faltantes disfrazados” (vacíos o 0 con significado de desconocido).

Estrategias:

Eliminar (cuando faltan pocos y no afectas sesgo).

Imputar:

numéricos: media/mediana

categóricos/texto: moda / “Unknown”

temporales: imputación por grupo (ej. por año/idioma)

En ML, un estándar es SimpleImputer (mean/median/most_frequent/constant).
En pandas, se trabaja típicamente con dropna() y fillna().

Ejemplo práctico:

budget = 0 en películas suele significar “no registrado”, no “costó 0”. Entonces puedes convertir 0 → NaN y decidir imputar o excluir según el análisis.

(2) Eliminar duplicados

Qué haces: detectas filas repetidas y/o IDs repetidos.

Por qué importa: duplicados inflan conteos y pueden distorsionar promedios, correlaciones y rankings.

Herramientas comunes (pandas):

duplicated() para marcar duplicados

drop_duplicates() para eliminarlos

(3) Corregir tipos de datos

Qué haces: asegurar que:

fechas sean datetime

números sean numéricos

booleanos sean booleanos

Ejemplo: release_date debe parsearse con to_datetime().

(4) Normalizar y limpiar texto

Qué haces (reglas típicas):

strip() para espacios extra

normalizar mayúsculas/minúsculas (depende del caso)

eliminar dobles espacios

unificar valores tipo “N/A”, “none”, vacío → NaN

Esto evita que "Action" y " action " cuenten como categorías distintas (el enemigo silencioso del análisis).

(5) Manejo de valores atípicos (outliers)

Qué haces: identificas valores extremos y decides tratamiento:

Conservar (si son reales y relevantes)

Cap/Winsorize (cortar extremos para modelado)

Excluir (si son errores o contaminan)

Método muy usado: regla del IQR (caja y bigotes): outliers más allá de Q1 - 1.5*IQR o Q3 + 1.5*IQR.

(6) Renombrar columnas

Qué haces: estandarizas para que el análisis sea más cómodo:

snake_case

nombres cortos y consistentes

sin espacios ni caracteres raros

Esto reduce errores tontos (“typos”) y mejora legibilidad (sí, tu yo de mañana te lo agradece).

4) Herramientas del EDA: Estadística Descriptiva y Visualización
4.1 Estadística descriptiva en EDA

Sirve para resumir “cómo es” una variable:

Tendencia central:

Media (sensible a outliers)

Mediana (robusta, útil con sesgo)

Moda (categorías/texto)

Dispersión:

Desviación estándar y varianza

IQR (Q3–Q1) y percentiles

rangos (mín–máx)

En pandas, describe() resume count/mean/std/percentiles, etc.

4.2 Visualizaciones típicas

Histograma: forma de distribución (sesgo, colas)

Boxplot: mediana, cuartiles y outliers (IQR)

Scatter plot: relación entre dos variables

Matriz de correlación: relaciones globales (numéricas)

5) Caso práctico con IA (Ejecución por fases) — Dataset Movies
Sobre “evidencia de IA” (Julius/Gemini)

Yo no tengo acceso directo a tu Google Drive ni puedo ejecutar Julius/Gemini desde aquí como plataforma externa. Lo que sí hice fue:

Ejecutar el EDA real con Python/pandas sobre el CSV que subiste

Dejarte prompts listos (para Julius/Gemini) que replican exactamente los pasos

Entregarte outputs y archivos generados (CSV limpio + gráficos)

Así cumples el requisito de “uso de IA” (con prompts) y además tienes resultados verificables.

Fase 1: Resumen y Limpieza (Vista General) ✅ (PUNTO PRINCIPAL)
5.1 Carga y resumen general

Resultado real del dataset cargado:

Separador: ;

Tamaño original: 99 filas x 28 columnas

Tipos: 19 object, 5 int, 2 bool, 2 float

Prompt sugerido (Julius/Gemini):

“Carga el CSV y muéstrame shape, head(5), info() y describe() para numéricas. Indica columnas con valores faltantes (incluye vacíos).”

5.2 Limpieza obligatoria: los 6 pasos
(1) Detección de nulos (incluyendo vacíos)

En este dataset, muchos “faltantes” venían como strings vacíos, no como NaN.

Vacíos detectados (antes de convertir):

belongs_to_collection: 93 vacíos

homepage: 84 vacíos

tagline: 54 vacíos

overview: 2 vacíos

Además, traté como faltantes algunos 0 que suelen ser “desconocido” en cine (ej. budget, revenue, vote_count, vote_average).

Después de limpieza (resumen de nulos principales):

belongs_to_collection: 93 (93.9%)

budget: 85 (85.9%)

revenue: 84 (84.8%)

homepage: 84 (84.8%)

tagline: 54 (54.5%)

vote_average: 10 (10.1%)

vote_count: 10 (10.1%)

runtime: 4 (4.0%)

overview: 2 (2.0%)

Prompt (Julius/Gemini):

“Detecta faltantes considerando NaN y strings vacíos. Reporta conteo y porcentaje por columna. Para budget/revenue/runtime/vote_count, evalúa si 0 significa ‘faltante’.”

(2) Eliminación de duplicados

Se detectó 1 película duplicada (mismo id y misma fila):

id = 102051 aparece dos veces.

Tratamiento aplicado: eliminar duplicado conservando la primera ocurrencia.

Resultado: dataset quedó en 98 filas.

Prompt (Julius/Gemini):

“Busca duplicados por fila completa y por id. Elimina duplicados manteniendo el primero. Muestra ejemplos.”

(3) Corrección de tipos de datos

release_date fue parseada correctamente a fecha (sin fallos de parseo en este archivo).

Se aseguró que numéricas sean numéricas y booleanos sean booleanos.

Prompt (Julius/Gemini):

“Convierte release_date a tipo fecha. Verifica y corrige tipos de budget, revenue, runtime, vote_count, vote_average.”

(4) Limpieza de texto

Se aplicó:

trim de espacios

conversión de vacíos a NaN

normalización básica (sin cambiar semántica)

Prompt (Julius/Gemini):

“En columnas de texto (title, original_title, tagline, overview, status), elimina espacios extra, unifica vacíos a NA y reporta cambios.”

(5) Detección de outliers (IQR)

Se calculó outliers con regla IQR (solo sobre valores positivos en columnas donde 0 es “faltante”).

Reporte de outliers detectados (cantidad):

budget: 3

revenue: 3

runtime: 10

popularity: 14

vote_count: 11

vote_average: 4

Decisión recomendada (documentación):

Para EDA descriptivo: conservar outliers (son parte de la historia).

Para modelado: considerar cap/winsorize o transformación log (budget, revenue, vote_count) para reducir cola larga.

Prompt (Julius/Gemini):

“Detecta outliers usando IQR (Q1-1.5IQR y Q3+1.5IQR) en budget, revenue, runtime, popularity, vote_count, vote_average. Reporta límites y número de outliers.”

(6) Renombrado de columnas

El dataset ya viene con nombres tipo snake_case. En limpieza “por estándar”, podrías renombrar por comodidad:

vote_average → vote_avg

vote_count → vote_n

(Esto es opcional “si es necesario”.)

Prompt (Julius/Gemini):

“Revisa nombres de columnas y propone estandarización (snake_case, cortos, consistentes). Aplica renombrado si aporta.”

Entregables generados (por mí, para tu wiki)

CSV limpio: movies_cleaned.csv

Gráficos:

Histograma runtime: runtime_hist.png

Boxplot runtime: runtime_box.png

Scatter budget vs revenue: budget_vs_revenue.png

Matriz de correlación: corr_matrix.png

Fase 2: Análisis univariable (Caso de estudio) — runtime

Elegí runtime porque es numérica, interpretable y muestra cola/outliers.

Resumen (runtime, ya limpio):

n = 94

mediana ≈ 99 min

Q1 ≈ 85.5, Q3 ≈ 111.5

límites IQR: 46.5 a 150.5

outliers: 10 (ej. 166, 179, 180, 235, 360)

Interpretación:
La mayoría de películas se concentra cerca de 90–110 minutos (zona “tradicional” del cine comercial), pero hay una cola larga de películas muy largas que aparecen como outliers. En EDA, esto no es “error” automáticamente: puede ser cine extendido, versiones especiales o registros particulares.

(Soporte visual en runtime_hist.png y runtime_box.png.)

Fase 3: Análisis bivariable — budget vs revenue

Se analizaron películas con ambos datos presentes.

Registros con budget y revenue no nulos: 9

Correlación (Pearson) estimada: ~0.96 (muy alta, pero ojo: muestra pequeña)

Interpretación:
Hay una relación positiva fuerte: a mayor presupuesto, mayor ingreso. Pero como el n es pequeño y en cine hay “mega-excepciones”, esto se usa como exploración, no como ley física. El scatter (budget_vs_revenue.png) lo muestra claro.

Referencias (APA 7)

Hoaglin, D. C. (2003). John W. Tukey and data analysis. Statistical Science, 18(3). Project Euclid.

Matplotlib. (2025). matplotlib.pyplot.boxplot. Matplotlib documentation.

NIST/SEMATECH. (n.d.). What are outliers in the data? e-Handbook of Statistical Methods. National Institute of Standards and Technology.

pandas. (2025). pandas.DataFrame.describe. pandas documentation.

pandas. (2025). Working with missing data. pandas documentation.

pandas. (2025). pandas.DataFrame.drop_duplicates. pandas documentation.

pandas. (2025). pandas.to_datetime. pandas documentation.

scikit-learn. (2025). SimpleImputer. scikit-learn documentation.

Tukey, J. W. (1977). Exploratory Data Analysis. Addison-Wesley. (Referencia histórica del enfoque EDA; ver resumen general).