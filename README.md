# Análisis de Calidad del Aire en la Ciudad Autónoma de Buenos Aires (2009–2026)

## 1. Resumen Ejecutivo y Objetivo
Este proyecto evalúa la evolución histórica, estacionalidad y cumplimiento normativo de la calidad del aire en la Ciudad Autónoma de Buenos Aires (CABA) a partir de registros horarios de monitoreo ambiental entre **octubre de 2009 y octubre de 2026**.

El análisis combina una auditoría técnica y limpieza de series temporales en **Python (Google Colab)** con un tablero ejecutivo interactivo en **Power BI**, contrastando los valores medidos frente a los umbrales legales de la **Ley N° 1.356 de CABA** y las **Guías de Calidad del Aire de la Organización Mundial de la Salud (OMS)**.

---

## 2. Estructura del Repositorio
* `analisis_calidad_aire_caba.ipynb`: Notebook completo con exploración inicial, auditoría de anomalías, limpieza, reindexación temporal, cálculo de ventanas móviles (`.rolling()`), KPIs y visualizaciones estáticas.
* `dashboard_calidad_aire_caba.pbix`: Tablero interactivo de 3 páginas en Power BI diseñado para exploración por barrio, año, estación y franja horaria.
* `data/calidad_aire_caba_limpio_pbi.csv`: Dataset procesado en formato largo listo para alimentar el modelo de datos de Power BI.

---

## 3. Decisiones Metodológicas y Limpieza de Datos
A partir de **148.286 registros horarios originales**, se aplicaron los siguientes criterios de rigor estadístico:
1. **Exclusión documentada de la estación Palermo:** Se descartó del análisis comparativo por presentar más del **95% de datos faltantes** (100% de nulos en NO<sub>2</sub> y PM<sub>10</sub>) y un marcado sesgo temporal, concentrando sus únicos registros de CO exclusivamente entre abril y mayo de 2010.
2. **Normalización temporal y reindexación continua:** Se depuraron valores fuera de rango en la columna horaria (`HORA` < 1 o > 24, <0,2% de registros) y se reconstruyó una grilla horaria continua (`1h`) para evitar que los promedios móviles unieran horas no consecutivas durante cortes de mantenimiento.
3. **Tratamiento de valores negativos y extremos:** Se invalidó un registro físicamente imposible (`-2.0` en NO<sub>2</sub> Centenario) y se conservaron los picos máximos tras verificar que correspondían a eventos reales simultáneos en toda la red (ej. julio de 2011, junio de 2014 e invierno de 2022).
4. **Cálculo de ventanas móviles legales:** Se evaluaron promedios móviles de **8 horas para CO** (límite Ley 1.356: `9 ppm`), **24 horas para PM<sub>10</sub>** (límite Ley 1.356: `150 µg/m³`) y registros horarios para **NO<sub>2</sub>** (límite Ley 1.356: `170 ppb`), exigiendo un mínimo del 75% de horas válidas por ventana.

---

## 4. KPIs de Salud del Aire y Principales Hallazgos

| Estación | KPI 1: Cumplimiento Legal (%) | KPI 2: Carga Contaminante Media (%) | KPI 3: Días Críticos Históricos |
| :--- | :---: | :---: | :---: |
| **Parque Centenario** | **99,850%** | **11,40%** | **18 días** |
| **Av. Córdoba** | **99,845%** | **12,39%** | **25 días** |
| **La Boca** | **99,819%** | **11,83%** | **18 días** |

### Conclusiones Clave
* **Diferenciación territorial:** **Av. Córdoba** presenta el mayor estrés crónico diario por tránsito automotor (liderando la carga contaminante media con 12,39% y 25 días críticos, siendo además la única estación con excedencias horarias de $\text{NO}_2$). **La Boca** concentra episodios más prolongados de material particulado ($\text{PM}_{10}$) y $\text{CO}$. **Parque Centenario** confirma su rol amortiguador como espacio verde urbano.
* **Fuerte estacionalidad y ciclicidad:** El **83% de las excedencias** se concentra en **Invierno (141h)** y **Primavera (128h)** debido a fenómenos de inversión térmica y transporte regional de humo, mientras que **Otoño registra 0 excedencias** en todo el período. A nivel intradiario, se observa un claro ciclo laboral con picos en horas de ingreso y egreso vehicular (`8–10 hs` y `18–20 hs`).
* **Mejora estructural hacia 2026:** Los episodios críticos se concentran en años pasados (2011, 2014, 2018 y el repunte climático de 2022), descendiendo prácticamente a cero entre **2024 y 2026**, período validado con una cobertura de sensores activa superior al **80%**.
* **La brecha entre cumplimiento legal y riesgo sanitario (Ley CABA vs. OMS):** Si bien CABA cumple la Ley 1.356 más del **99,8% del tiempo**, al evaluar $\text{PM}_{10}$ (24h) frente a la guía preventiva de la **OMS (`45 µg/m³`)**, las excedencias ascienden al **4,58% en Córdoba**, **5,23% en Centenario** y **8,32% en La Boca**.

<img width="871" height="494" alt="captura 1" src="https://github.com/user-attachments/assets/267aa93c-6851-4acf-8c69-f0ca5c28a1ab" />
<img width="869" height="495" alt="captura 2" src="https://github.com/user-attachments/assets/91c4905f-034c-4b7a-8321-ddab66e5155f" />
<img width="860" height="486" alt="captura 3" src="https://github.com/user-attachments/assets/474a4284-ac64-4c9c-8311-ef28f813ce59" />
---

## 5. Cómo explorar el proyecto
1. Clonar el repositorio.
2. Para auditar el procesamiento estadístico, abrir `analisis_calidad_aire_caba.ipynb` en Jupyter o Google Colab.
3. Para interactuar con los filtros por barrio, año y estación, abrir `dashboard_calidad_aire_caba.pbix` en Power BI Desktop.
