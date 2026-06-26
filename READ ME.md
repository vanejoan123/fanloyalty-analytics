# FanLoyalty Analytics

Este proyecto de Business Intelligence y Análisis de Datos fue desarrollado para crear una herramienta de soporte a la toma de decisiones en la industria de la música en vivo en Chile. Utiliza datos reales extraídos mediante la API de Last.fm (plataforma que rastrea el consumo musical de los usuarios en servicios como Spotify, YouTube, Tidal, archivos locales del usuario y más) para medir el comportamiento real de la audiencia.

El valor principal de FanLoyalty Analytics radica en cruzar el Alcance Local —que mide la amplitud del mercado, es decir, cuántas personas distintas ubicadas en Chile escucharon al artista— con la Lealtad Global —que representa la profundidad del fanatismo y mide la frecuencia con la que la base de fans consume al artista (tasa de repetición)—. Con esto, la herramienta ayuda a determinar matemáticamente qué artistas garantizan un sold-out con tickets premium (nichos leales) y cuáles representan un riesgo de pérdida por ser éxitos virales de bajo apego, optimizando la elección de recintos y la estrategia de precios.

## Alcance y Escalabilidad (Prueba de Concepto)
Esta primera versión funciona como una Prueba de Concepto (PoC) utilizando datos exclusivamente de Last.fm. La densidad de usuarios registrados activos de esta red difiere de las plataformas masivas de streaming, lo que introduce un sesgo de selección en la población de oyentes únicos. No obstante, la arquitectura diseñada es escalable, el modelo permite integrar a través de un cross-matching, datos de múltiples plataformas de streaming para calibrar la muestra y extraer nuevos insights.


## Stack Tecnológico
* **Lenguaje:** Python (Pandas, NumPy)
* **Extracción e Integración:** Last.fm API, `requests`, `python-dotenv`
* **Base de Datos:** PostgreSQL
* **Análisis Estadístico y Visual:** SciPy, Matplotlib, Seaborn
* **Visualización de Negocio & BI:** Tableau Public
* **Entorno de Desarrollo:** Linux (Ubuntu), Conda, Jupyter Notebook

## Enlace al Dashboard interactivo
[Dashboard interactivo Tableau Public](https://shorturl.at/Uxu1E)

## Metodología y Arquitectura de Datos
1. **Extracción:** Consumo de la API de Last.fm para obtener datos de oyentes y reproducciones.
2. **Transformación:** Limpieza de datos, manejo de valores nulos y estructuración en Python.
3. **Almacenamiento:** Ingesta de datos limpios mediante pipeline nativa a una base de datos relacional en PostgreSQL.
4. **Análisis Exploratorio (EDA):** Cálculo de correlaciones, distribución estadística y creación de métricas de negocio personalizadas.
5. **Visualización:** Conexión de los datos a Tableau para construir un dashboard interactivo enfocado en la toma de decisiones.

## Insights Clave del Negocio
A través del análisis de los datos extraídos, se validaron las siguientes hipótesis operativas:

1. **La fama de un artista no equivale a lealtad de la audiencia:**
El análisis estadístico arrojó un coeficiente de Spearman de 0.32 entre la cantidad de oyentes únicos y el total de reproducciones.
Esta correlación positiva pero débil indica que un alto volumen de oyentes no se traduce automáticamente en un consumo repetitivo, lo que subraya el riesgo de basar proyecciones unicamente en rankings de popularidad, haciendo indispensable la segmentación para mitigar riesgos en la venta de entradas. 
2. **Alta retención en nichos específicos:** El analísis de medianas revela que géneros como el Rock y el K-Pop tiene un alcance local inferior al Pop (3181 y 2670 oyentes vs 3506), pero lo compensan con una lealtad superior, sus tasas de repetición akcanzan las 173744 y 158613 reproducciones por oyente, superando al Pop (95307) en un 82% y 66% respectivamente. Al contrastarlos con un género de consumo rápido como el Reguetón (10966 oyentes), la lealtad en estos grupos es hasta 15 veces nayor, demostrando ser audiencias cautivas ideales para asegurar la venta de tickets. 

3. **Matriz de Riesgo/Retorno:** Utilizando las medianas estadísticas de alcance y lealtad como ejes divisores del mercado, se clasificó a los artistas en 4 cuadrantes operativos:

    Nicho Leal: Alta repetición, bajo alcance (Estrategia: Tickets premium en recintos pequeños/medianos).

    Dominio Total: Alta repetición, alto alcance (Estrategia: Sold-out asegurado en estadios).

    Mainstream: Baja repetición, alto alcance (Riesgo de rentabilidad por abandono post-hit viral).

    Emergentes: Baja repetición, bajo alcance (Alto riesgo financiero, requiere monitoreo antes de invertir).


## Archivos Clave en este Repositorio
* `notebooks/01_extr_lastfm.ipynb`: Script de extracción de datos a través de la API de Last.fm y transformación inicial.
* `notebooks/02_EDA.ipynb`: Contiene el código en Python que demuestra el cálculo de correlación y la transformación logarítmica de los datos para la validación estadística.
* `reports/figures/`: Evidencia visual de la fase exploratoria.