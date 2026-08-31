# Análisis de la Salud del Sueño y Hábitos de Vida

Este análisis nace de una inquietud personal respecto a los hábitos de descanso. Durante el día es fácil mantenerse alejado de las distracciones, pero la noche suele convertirse en el espacio "libre" para revisar redes sociales o consumir contenido. El resultado de esta procrasti-sueño: **fatiga, somnolencia, dolores de cabeza y una dependencia constante del café para rendir en el día.**

Con el objetivo de entender mejor las causas y consecuencias de un descanso deficiente, este proyecto utiliza un conjunto de datos masivo (**100,000 registros**) para explorar cómo influyen variables clave como el **tiempo de pantalla antes de dormir, el estado de salud mental, la ocupación laboral, el estrés y la calidad del sueño**.

---

## Objetivos 

1. **Analizar patrones de descanso:** Explorar la relación entre las horas efectivas de sueño, la latencia (tiempo para conciliar el sueño) y las fases REM/sueño profundo.
2. **Impacto del estilo de vida:** Evaluar la influencia del tiempo frente a pantallas, el consumo de cafeína/alcohol y las horas trabajadas.
3. **Salud mental por ocupación:** Identificar qué profesiones presentan mayores índices de ansiedad, depresión o desequilibrios en la salud del sueño.
4. **Modelado y Agrupamiento:** Preparar la información para la aplicación de algoritmos de Machine Learning (K-Means, Árboles de Decisión y Regresión Logística).

---

## Dataset

El dataset original contiene **100,000 registros** y **32 columnas** que recopilan información demográfica, fisiológica y conductual:

- **Demografía y Trabajo:** Edad, Género, Ocupación, País, Horas de trabajo al día, Trabajo por turnos.
- **Métricas del Sueño:** Duración (hrs), Calidad (1-10), Porcentaje REM, Porcentaje Sueño Profundo, Latencia (min), Despertares nocturnos, Variación el fin de semana.
- **Hábitos y Estilo de Vida:** Minutos de pantalla antes de dormir, Cafeína (mg), Alcohol (unidades), Pasos diarios, Días de ejercicio.
- **Salud y Bienestar:** Puntuación de estrés, Estado de salud mental, Frecuencia cardíaca en reposo, Riesgo de desorden del sueño, Uso de inductores del sueño.

---

## Preprocesamiento y Limpieza de Datos

Para garantizar la calidad del análisis, se llevaron a cabo los siguientes pasos en Python:

- **Tratamiento de Duplicados e Nulos:** Se identificaron registros duplicados basándose en `person_id`, conservando la información más reciente de cada individuo y eliminando datos incoherentes.
- **Traducción y Normalización:** Se realizó la traducción integral del dataset (nombres de columnas y categorías dentro de las variables texto) del inglés al español para facilitar la interpretación del análisis local.
- **Normalización de Cifras (EVITANDO SESGOS):** Dado que algunas ocupaciones tenían más registros que otras, se calculó la frecuencia relativa (porcentaje) para comparar equitativamente la salud mental por ocupación:

$$\text{Porcentaje} = \left( \frac{\text{Ocupación con Condición Specifica}}{\text{Total de la Ocupación}} \right) \times 100$$

---

## Tecnologías y Librerías Utilizadas

El análisis fue desarrollado en **Python 3** usando **Google Colab** y las siguientes librerías:

- **Manipulación de Datos:** `pandas`, `numpy`
- **Visualización:** `matplotlib`, `seaborn`, `plotly.express`, `plotly.graph_objects`
- **Machine Learning:** `scikit-learn` (`KMeans`, `DecisionTreeClassifier`, `LogisticRegression`, métricas de evaluación)

---

## Estructura del Notebook

1. **Descripción e Historia del Proyecto:** Introducción y contexto personal.
2. **Importación de Módulos y Datos:** Carga del archivo desde Google Drive y configuración de librerías.
3. **Limpieza e Inspección:** Exploración inicial (`info()`, `describe()`), eliminación de duplicados y traducción de datos.
4. **DataFrame Final:** Organización de subconjuntos de datos (por país, condición de salud mental, etc.).
5. **Análisis Exploratorio de Datos (EDA):** Generación de gráficas de barras, distribuciones e insumos analíticos.
6. **Modelado (Próximamente / En curso):** Agrupamiento (Clustering) y clasificación del riesgo de trastornos del sueño.

---

## ¿Cómo Ejecutar este Proyecto?

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/tu-repositorio.git](https://github.com/tu-usuario/tu-repositorio.git)
