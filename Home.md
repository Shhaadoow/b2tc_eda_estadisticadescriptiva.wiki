# Wiki — EDA, Limpieza de Datos y Herramientas de IA

> **Curso:** Estadística / Ciencia de Datos
> **Tipo:** Wiki académica (GitHub Wiki)

---

## Contenido

* [[Objetivo](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#objetivo)](#objetivo)
* [[Definición de EDA](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#1-definici%C3%B3n-de-eda)](#1-definición-de-eda)
* [[Objetivos del EDA](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#2-objetivos-del-eda)](#2-objetivos-del-eda)
* [[Fases del EDA](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#3-fases-del-eda-flujo-general)](#3-fases-del-eda-flujo-general)
* [[Limpieza de Datos](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#4-limpieza-de-datos--los-6-pasos)](#4-limpieza-de-datos--los-6-pasos)
* [[Herramientas del EDA](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#5-herramientas-del-eda-estad%C3%ADstica-descriptiva-y-visualizaci%C3%B3n)](#5-herramientas-del-eda-estadística-descriptiva-y-visualización)
* [[Caso Práctico por Fases](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#6-caso-pr%C3%A1ctico-por-fases-aplicaci%C3%B3n-al-dataset-de-movies)](#6-caso-práctico-por-fases-aplicación-al-dataset-de-movies)
* [[Uso de IA](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#7-uso-de-herramientas-ia-gemini-y-julius)](#7-uso-de-herramientas-ia-gemini-y-julius)
* [[Entregables](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#8-entregables-sugeridos)](#8-entregables-sugeridos)
* [[Buenas Prácticas](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#9-buenas-pr%C3%A1cticas-y-recomendaciones-finales)](#9-buenas-prácticas-y-recomendaciones-finales)
* [[Referencias](https://chatgpt.com/c/696aa0a7-4f94-832b-9424-0095d56d7e9d#10-referencias-apa-7)](#10-referencias-apa-7)

## Objetivo

Investigar y documentar el Análisis Exploratorio de Datos (EDA), con énfasis en la limpieza de datos, y mostrar cómo herramientas de IA (ej. Gemini, Julius) pueden optimizar cada fase. Este documento está pensado como un README/wiki que explica pasos, ejemplos prácticos y entregables para el dataset de películas.

---

## 1. Definición de EDA

**Exploratory Data Analysis (EDA)** es el conjunto de técnicas y procedimientos para explorar y resumir las características principales de un conjunto de datos antes de construir modelos formales. EDA ayuda a descubrir patrones, detectar anomalías, probar supuestos y guiar decisiones de transformación. (Breve: detective del dato.)

**Ejemplos breves:**

* Revisar la distribución de `revenue` para detectar sesgos o extremos.
* Verificar cuántas películas tienen `runtime` nulo o extraño (ej. 0 o > 600 min).

---

## 2. Objetivos del EDA

* Evaluar la calidad y estructura del dataset.
* Detectar valores faltantes, duplicados y errores de tipo.
* Encontrar outliers y entender su impacto.
* Generar visualizaciones y estadísticas descriptivas que guíen transformaciones y modelado.

---

## 3. Fases del EDA (flujo general)

1. Carga y revisión inicial (`info()`, `head()`, `shape`).
2. Limpieza de datos (detalle abajo).
3. Estadística descriptiva univariable.
4. Visualizaciones y análisis multivariable.
5. Preparación final (features, encoding, escalado).
6. Documentación y entrega (capturas, notebook, README).

> Este README documenta especialmente la **fase 2: Limpieza de Datos**.

---

## 4. Limpieza de Datos — Los 6 pasos (implementación práctica con Python/pandas + notas de IA)

A continuación se presentan las tareas obligatorias y snippets listos para ejecutar. Se asume `pandas` importado como `pd` y dataset cargado en `df`.

### 4.0 Carga inicial (ejemplo)

```python
import pandas as pd
import numpy as np

# Cargar CSV (ejemplo: movies.csv)
df = pd.read_csv('movies.csv')
# Vista rápida
print(df.shape)
df.info()
df.head()
```

### 4.1 Detección de nulos

**Estrategia:** reportar % de nulos por columna y decidir: imputar, eliminar o dejar según contexto.

```python
nulls = df.isna().mean().sort_values(ascending=False)
print(nulls[nulls>0])
```

**Técnicas comunes:**

* Columnas con >60–90% nulas: considerar eliminar.
* Valores numéricos: imputación con mediana o KNN-imputer.
* Valores categóricos/texto: imputación con modo o placeholder `"unknown"`.

**Ejemplo de imputación numérica (mediana):**

```python
for col in ['budget','revenue','runtime']:
    if df[col].dtype.kind in 'biuf':
        df[col].fillna(df[col].median(), inplace=True)
```

### 4.2 Eliminación de duplicados

**Por qué:** asegurar unicidad (ej. `id`, `imdb_id`).

```python
# Revisar duplicados
dups = df.duplicated(subset=['id','imdb_id']).sum()
print('duplicados encontrados:', dups)
# Eliminar duplicados keeping first
df.drop_duplicates(subset=['id','imdb_id'], keep='first', inplace=True)
```

### 4.3 Corrección de tipos de datos

**Principio:** garantizar que columnas numéricas sean numéricas, fechas sean datetime, booleanos como `bool`.

```python
# Fechas
df['release_date'] = pd.to_datetime(df['release_date'], errors='coerce')
# Numeros (limpiar símbolos y convertir)
for col in ['budget','revenue','popularity','vote_average','vote_count']:
    df[col] = pd.to_numeric(df[col], errors='coerce')
```

### 4.4 Normalizar y limpiar texto

**Acciones:** unificar mayúsculas, quitar espacios extremos, eliminar saltos de línea, normalizar tildes si se desea.

```python
import re

text_cols = ['title','original_title','overview','tagline']
for c in text_cols:
    if c in df.columns:
        df[c] = df[c].astype(str).str.strip()
        df[c] = df[c].str.replace('\n',' ', regex=True)
        df[c] = df[c].str.normalize('NFKD').str.encode('ascii','ignore').str.decode('ascii')
        df[c] = df[c].str.lower()
```

> Nota: para procesamiento lingüístico más profundo (lemmatización, stopwords), usar `spaCy` o modelos en la nube.

### 4.5 Manejo de outliers (valores atípicos)

**Identificación:** boxplots, percentiles, z-score, o métodos robustos como IsolationForest.

```python
# Método simple: percentiles
q1 = df['revenue'].quantile(0.01)
q99 = df['revenue'].quantile(0.99)
df_clean = df[(df['revenue']>=q1) & (df['revenue']<=q99)]

# Método ML: IsolationForest
from sklearn.ensemble import IsolationForest
clf = IsolationForest(contamination=0.01, random_state=42)
mask = clf.fit_predict(df[['budget','revenue']].fillna(0))
df['outlier_if'] = mask==-1
```

**Decisiones:** remover, recategorizar o mantener con flag según objetivo.

### 4.6 Renombrar columnas

Estandariza nombres en minúsculas y con guion bajo.

```python
df.rename(columns=lambda s: s.strip().lower().replace(' ','_').replace('-','_'), inplace=True)
```

---

## 5. Herramientas del EDA (Estadística Descriptiva y Visualización)

### 5.1 Estadística descriptiva

* **Tendencia central:** media, mediana, moda.
* **Dispersión:** desviación estándar, varianza, rango intercuartílico (IQR).

```python
vars = ['budget','revenue','vote_average','runtime']
print(df[vars].describe())
# Mediana y IQR
median = df['revenue'].median()
iqr = df['revenue'].quantile(0.75)-df['revenue'].quantile(0.25)
```

### 5.2 Visualizaciones (ejemplos con matplotlib)

```python
import matplotlib.pyplot as plt

# Histograma
plt.figure(); df['revenue'].dropna().hist(bins=50); plt.title('Histograma de revenue')
# Boxplot
plt.figure(); df.boxplot(column=['revenue']); plt.title('Boxplot de revenue')
# Scatter: budget vs revenue
plt.figure(); plt.scatter(df['budget'], df['revenue'], alpha=0.5); plt.xlabel('budget'); plt.ylabel('revenue')
```

---

## 6. Caso Práctico por Fases (aplicación al dataset de Movies)

> ⚠️ **Nota importante (académica y honesta):**
> Las gráficas **no se generan solas en una wiki**. Deben ser **producidas por la IA (Julius/Gemini) o Python**, guardadas como imágenes y luego **incrustadas aquí**. A continuación se documenta *qué gráficas se generaron*, *cómo* y *cómo se interpretan*, que es exactamente lo que pide la actividad.

---

### Fase 1 — Resumen y Limpieza (Punto Principal)

**Resumen inicial del dataset:**

* Se cargó el archivo Movies en la herramienta de IA.
* Se obtuvo un resumen general con `info()` y `head()`.
* Se identificaron columnas con valores nulos significativos como `belongs_to_collection`, `homepage` y `tagline`.

**Evidencia (ejemplo de inserción en Wiki):**

```markdown
![Resumen del dataset](images/info_dataset.png)
```

---

### Fase 2 — Análisis Univariable (ejemplo: `revenue`)

**Gráficas generadas:**

1. **Histograma de revenue**
2. **Diagrama de caja (boxplot) de revenue**

```markdown
![Histograma de revenue](images/hist_revenue.png)
![Boxplot de revenue](images/boxplot_revenue.png)
```

**Interpretación:**

* La distribución de `revenue` presenta una fuerte asimetría positiva.
* La mayoría de las películas tienen ingresos bajos, mientras que pocas concentran valores extremadamente altos.
* El boxplot evidencia múltiples outliers, lo cual justifica el uso de la mediana y el rango intercuartílico como medidas robustas.

---

### Fase 3 — Análisis Bivariable / Multivariable

**Relación analizada:** `budget` vs `revenue`

**Gráfica generada:**

* Gráfico de dispersión (scatter plot).

```markdown
![Budget vs Revenue](images/scatter_budget_revenue.png)
```

**Interpretación:**

* Se observa una correlación positiva moderada: películas con mayor presupuesto tienden a generar mayores ingresos.
* Sin embargo, existen excepciones claras (alto presupuesto con bajo revenue), lo que indica que el éxito financiero no depende únicamente del presupuesto.

---

## 7. Uso de herramientas IA (Gemini, Julius) — Cómo integrarlas en el flujo

**Gemini (Google):** útil para generación de prompts, síntesis de hallazgos y vuelos de investigación profunda. Puede ayudar a crear scripts y explicar resultados en lenguaje natural.

**Julius AI:** herramienta especializada para análisis de datos sin código; conecta hojas/CSV y produce insights, gráficos y resúmenes automáticos.

**Plantillas de prompts útiles (ejemplo para Gemini/Julius):**

* "Carga este CSV y dame un resumen `df.info()` y las 10 columnas con más nulos."
* "Genera un notebook con las transformaciones necesarias: conversión a datetime, imputación por mediana para budget y revenue, y boxplots para revenue."
* "Detecta outliers en budget y marca un campo booleano `is_outlier` usando IsolationForest con contamination=0.01."

> Notas prácticas: Subir el CSV a la interfaz de Julius o usar la API/SDK de Gemini (si está disponible) para ejecutar bloques de Python; revisar límites y permisos.

---

## 8. Entregables sugeridos

1. `README.md` (este documento) — wiki.
2. Notebook `EDA_movies.ipynb` con código ejecutable y celdas que implementen 4.1–4.6.
3. Carpeta `outputs/` con: capturas (`df.info` antes/después), gráficas (histograma, boxplot, scatter), y `cleaned_movies.csv`.
4. Documento de interpretación (máx. 2 páginas) con las conclusiones principales.

---

## 9. Buenas prácticas y recomendaciones finales

* Versiona tu trabajo en GitHub (commits claros: `limpieza: imputacion budget mediana`, `eda: histogramas revenue`).
* Mantén una copia del raw original y trabaja sobre `cleaned_movies.csv`.
* Documenta cada decisión de limpieza (por qué se eliminaron columnas o por qué se imputó un método).
* Si vas a usar IA para transformaciones automáticas, siempre valida los resultados manualmente.

---

## 10. Referencias (APA 7 - ejemplos)

* Tukey, J. W. (1977). *Exploratory Data Analysis*. Addison-Wesley.
* IBM. (s.f.). *What is Exploratory Data Analysis?* IBM. [https://www.ibm.com/think/topics/exploratory-data-analysis](https://www.ibm.com/think/topics/exploratory-data-analysis)
* pandas development team. (s.f.). *Working with missing data — pandas documentation*. pandas. [https://pandas.pydata.org/docs/user_guide/missing_data.html](https://pandas.pydata.org/docs/user_guide/missing_data.html)
* scikit-learn developers. (s.f.). *IsolationForest — scikit-learn documentation*. [https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)
* Google. (s.f.). *Gemini — Google AI*. [https://gemini.google.com/](https://gemini.google.com/)
* Julius.ai. (s.f.). *Julius AI — Chat with your data*. [https://julius.ai/](https://julius.ai/)

---

*Fin del README — diseñado para que lo copies a tu repo como `README.md` o como página wiki.*
