# Proyecto-Validando-hipotesis-de-negocio-con-pruebas-estadisticas

Evaluación de Experimento A/B: Optimización de Landing Page

Análisis estadístico de un experimento A/B realizado sobre 40,000 usuarios únicos para determinar qué versión de la página de inicio (A vs. B) genera mayor conversión y valor económico para el negocio.

 Objetivo del Proyecto

Evaluar con evidencia estadística sólida el desempeño de dos versiones de una landing page (A: control, B: variante) y emitir una recomendación clara para stakeholders sobre qué versión implementar, además de analizar si existen efectos diferenciales por canal de adquisición (traffic_source) o historial del usuario (user_type).

 Estructura de los Datos

El dataset landing_experiment.csv cuenta con 40,000 registros completos (sin valores nulos ni duplicados), recolectados durante 28 días (2026-01-01 al 2026-01-28):

| Columna | Tipo de dato | Descripción | Ejemplo real |
| :--- | :--- | :--- | :--- |
| `user_id` | Categórica (UUID) | Identificador único del usuario | `26f3052e-8500-44ea-8fff-06de65258abb` |
| `date` | Fecha (`YYYY-MM-DD`) | Fecha en la que el usuario fue expuesto a la página | `2026-01-01` |
| `landing` | Categórica | Versión de la página mostrada al usuario | `A`, `B` |
| `region` | Categórica | Región geográfica del usuario | `Norte`, `Centro`, `Sur`, `Occidente`, `Oriente` |
| `dispositivo` | Categórica | Tipo de dispositivo utilizado por el usuario | `Mobile`, `Desktop` |
| `traffic_source` | Categórica | Canal por el que llegó el usuario | `Organic`, `Ads`, `Email`, `Referral` |
| `user_type` | Categórica | Tipo de usuario según historial previo | `Nuevo`, `Recurrente` |
| `converted` | Binaria (`0`/`1`) | Indica si el usuario realizó una conversión | `0`, `1` |
| `gasto` | Numérica (`float`) | Monto gastado por el usuario (`0` si no convirtió) | `38.08` |

 Metodología y Pruebas Estadísticas

 1.Validación y EDA: Revisión de nulos, duplicados en user_id, balance de grupos (50/50) y separación del gasto global vs. gasto condicionado a compradores (converted == 1).
 2.Gasto Promedio (A vs. B): Prueba t de Welch (equal_var=False) sobre usuarios convertidos.
 3.Tasa de Conversión (A vs. B): Prueba Z de dos proporciones.
 4.Segmentación Categórica: Pruebas de independencia Chi-cuadrado ($\chi^2$) y cálculo de V de Cramér para evaluar la fuerza de asociación en traffic_source y user_type.
 5.Visualización: Gráficos de barras agrupadas (volúmenes absolutos) y barras apiladas al 100% (proporciones relativas).

 Resultados Principales
 1. Comparación de Variantes (A vs. B)
    
| Métrica | Página A (Control) | Página B (Prueba) | Diferencia (B vs. A) | Prueba / Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| Usuarios expuestos | 19,982 | 20,018 | +36 | Experimento balanceado |
| Usuarios convertidos | 2,512 | 3,194 | +682 | Conteo absoluto |
| Tasa de conversión | 12.57% | 15.96% | +3.39 pp (~27%) | Prueba Z: $Z = -9.6774$, $p < 0.001$ |
| Gasto promedio (convertidos) | 61.09 | 68.75 | +7.66 (~12.5%) | Welch t: $t = -9.4810$, $p < 0.001$ |
| Mediana de gasto (convertidos) | 55.84 | 62.57 | +6.73 | Respalda la media sin sesgo extremo |

   Conclusión: Se rechaza $H_0$ en ambas métricas principales ($\alpha = 0.05$). La página B supera de forma estadísticamente      significativa a la A tanto en tasa de conversión como en ticket promedio.

2. Segmentación por Fuente de Tráfico (traffic_source)
   -Volumen absoluto: Organic (2,480 compras) y Ads (1,759 compras) concentran la mayoría de las conversiones frente a Email        (918) y Referral (549).
   -Tasa relativa: Email (14.99%) y Ads (14.74%) superan ligeramente a Referral (13.88%) y Organic (13.79%).
   -Prueba $\chi^2$: $\chi^2 = 8.6621$, gl = 3, $p = 0.0341$, V de Cramér = 0.0147. Existe una asociación
   -estadísticamente detectable por el tamaño muestral, pero de impacto práctico muy leve.

3. Segmentación por Tipo de Usuario (user_type)
   -Volumen y tasa: Nuevo (3,738 compras; 14.36%) vs. Recurrente (1,968 compras; 14.09%).
   -Prueba $\chi^2$: $\chi^2 = 0.5135$, gl = 1, $p = 0.4736$, V de Cramér = 0.0036. No se rechaza $H_0$; el mayor volumen de        compras en usuarios nuevos responde al tamaño de su base, no a una mayor propensión a convertir.

Recomendaciones de Negocio
1. Implementar la página B como landing principal: Es la ganadora indiscutible en adquisición (conversión) y monetización (ticket promedio). Se recomienda monitorear su estabilidad diaria tras el lanzamiento.
2. No segmentar la landing por tipo de usuario: No existe evidencia de que el historial previo (Nuevo vs. Recurrente) altere la conversión.
3. Gestionar canales según su rol: Mantener la inversión y escala en Organic y Ads por volumen, y probar estrategias de activación/retención en Email para aprovechar su ligera ventaja relativa.

Tecnologías Utilizadas
-Python 3
-Pandas & NumPy (manipulación y análisis de datos)
-SciPy & Statsmodels (pruebas de hipótesis: Welch t-test, Z-test, Chi-cuadrado)
-Matplotlib & Seaborn (visualización de datos)
-Jupyter Notebook

Cómo ejecutar este proyecto
1.Clona este repositorio.
2.Asegúrate de tener instaladas las librerías (pandas, numpy, scipy, statsmodels, matplotlib, seaborn).
3.Coloca el archivo landing_experiment.csv en la ruta esperada o ajusta pd.read_csv(...).
4.Ejecuta las celdas del notebook en orden secuencial.




   



