# Análisis de resultados de admisión UNAM 2018–2026

¿El examen de admisión a licenciatura de 2026, aplicado por primera vez en línea, produjo resultados distintos a los de años anteriores? Este proyecto analiza **1.48 millones de resultados individuales** y las estadísticas de **1,958 combinaciones carrera–plantel–concurso** para responderlo con evidencia estadística.

## Contexto
Hasta 2025 el examen se aplicaba de forma presencial. En 2026 se aplicó en línea y los resultados publicados mostraron más puntajes altos, aumentos en los aciertos mínimos de ingreso y muchos aspirantes cerca del puntaje máximo (120). El objetivo es determinar si esas diferencias son variación normal entre concursos o un cambio significativo en la distribución.

## Hallazgos principales
- **Global:** la mediana pasó de 53 aciertos (2018–2025) a 71 en 2026. Las distribuciones difieren significativamente (KS: D = 0.285, p < 0.001), con un efecto mediano (δ de Cliff = 0.337).
- **Contra la variación habitual:** el cambio 2025→2026 (|δ| = 0.343) es 2.6 veces el mayor cambio interanual de 2018–2025 (|δ| = 0.133).
- **Por área:** aumento significativo en las cuatro áreas (Holm); el mayor efecto está en el Área 3 (δ = 0.366) y el menor en el Área 4 (δ = 0.223).
- **Por carrera:** 88.6 % de las 149 carreras–plantel analizadas muestran un aumento significativo (FDR 5 %) y ninguna una disminución significativa.
- **Puntaje mínimo:** la mediana del cambio 2025→2026 fue de +10 aciertos, frente a entre −1 y +1 en los periodos de 2021 a 2025.

![Distribución acumulada de aciertos: 2018–2025 vs 2026](img/distribucion_acumulada.png)

![Tamaño del cambio de cada año respecto al anterior](img/cambio_interanual.png)

## Datos
Resultados oficiales publicados por la DGAE-UNAM (2018–2026), extraídos mediante web scraping.

| Archivo | Contenido |
|---|---|
| `datos/estadisticas_alumnos_UNAM.parquet` | Resultado individual por aspirante (año, concurso, área, carrera, plantel, aciertos, seleccionado). |
| `datos/estadisticas_carreras_UNAM.parquet` | Estadísticas por carrera–plantel (oferta, aspirantes, presentaron examen, aciertos mínimos, seleccionados). |
| `datos/catalogos/` | Catálogos para unificar nombres de carreras y planteles. |
| `datos/*_corregido.parquet` | Bases limpias generadas por el notebook 1. |

## Metodología
1. **[Preparación y validación](1_Preparacion_y_validacion_de_datos.ipynb):** tipos de datos, unificación de catálogos, validación cruzada entre ambas bases (aspirantes, presentaron examen, seleccionados) y exclusión de registros sin puntaje válido.
2. **[Análisis exploratorio](2_Analisis_exploratorio_de_los_resultados.ipynb):** distribuciones por año y área, puntajes perfectos, comparación por carrera (2026 vs histórico) y cambio anual del puntaje mínimo.
3. **[Pruebas estadísticas](3_Pruebas_estadisticas.ipynb):** Kolmogorov–Smirnov, Mann–Whitney U, δ de Cliff y g de Hedges; comparaciones interanuales; correcciones de Holm y Benjamini–Hochberg; Kruskal–Wallis entre áreas y Wilcoxon de rangos con signo para los puntajes mínimos.

Se usan pruebas no paramétricas porque los aciertos son discretos y asimétricos. Con muestras tan grandes casi cualquier diferencia es significativa, por eso las conclusiones se basan en el **tamaño del efecto**.

## Limitaciones
- Estudio observacional: muestra que 2026 es distinto, no la causa.
- No hay identificador persistente entre años; un aspirante puede aparecer en varios años.
- Solo se incluyen aspirantes con puntaje válido.

## Cómo reproducir
Cada notebook se abre y ejecuta en Google Colab (*Entorno de ejecución → Ejecutar todo*); los datos se leen directamente de la carpeta `datos/` del repositorio.

| Notebook | Colab |
|---|---|
| 1. Preparación y validación de datos | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Isaac-Daniel-17/Analisis_resultados_UNAM_2018-2026/blob/main/1_Preparacion_y_validacion_de_datos.ipynb) |
| 2. Análisis exploratorio | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Isaac-Daniel-17/Analisis_resultados_UNAM_2018-2026/blob/main/2_Analisis_exploratorio_de_los_resultados.ipynb) |
| 3. Pruebas estadísticas | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Isaac-Daniel-17/Analisis_resultados_UNAM_2018-2026/blob/main/3_Pruebas_estadisticas.ipynb) |

```
pandas · numpy · scipy · matplotlib · seaborn · pyarrow · openpyxl
```

## Autor
Isaac Daniel Pérez · Matemáticas Aplicadas, Facultad de Ciencias, UNAM
