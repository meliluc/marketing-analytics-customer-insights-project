## 📝 Descripción del proyecto

Este proyecto explora Customer Insights desde un enfoque integrado (EDA, Marketing Analytics, BI) usando un **dataset sintético** de campañas de marketing digital. A continuación, se detallan las secciones principales del flujo de trabajo:

### Etapas del Proyecto
- [**1. Exploratory Data Analysis (EDA)**](notebooks/01_EDA.ipynb): Limpieza, normalización de datos, creación de KPIs (CPA, CTR, CVR, ROAS, etc.) y análisis de distribuciones.
- [**2. Segmentación RFM & Clustering**](notebooks/02_RFM.ipynb): Aplicación de RFM (Recencia, Frecuencia, Monetario), clustering y creación de segmentos de clientes.
- [**3. Predicción de Churn**](notebooks/03_Churn.ipynb): Construcción y evaluación de modelo de churn (Random Forest), creación de probabilidades proxy si no se cuenta con probabilidad real.
- [**4. Preparación BI & Exportación**](notebooks/04_BI_Prep.ipynb): Normalización de hechos y dimensiones, exportación de CSV para Power BI y creación de archivos de hecho y dimensiones (`fact_marketing.csv`, `fact_churn.csv`, etc.).

### Herramientas Utilizadas
- **Python** (Pandas, Scikit-learn, Seaborn, etc.) para limpieza, feature engineering y modelado.
- **Google Colab** como entorno de desarrollo y notebooks.
- **Power BI** para modelado de datos en esquema estrella, visualización ejecutiva e implementación del dashboard.
- **Git / GitHub** para versionado, documentación y despliegue del proyecto.

### Archivos en el repositorio
| Archivo / Carpeta                   | Descripción                                                  |
|------------------------------------|--------------------------------------------------------------|
| `data/raw/marketing_campaign_performance.csv` | Dataset original descargado de Kaggle y utilizado para análisis |
| `notebooks/01_EDA.ipynb`           | Notebook con EDA inicial y KPIs básicos                      |
| `notebooks/02_RFM.ipynb`           | Notebook para análisis RFM y clustering                      |
| `notebooks/03_Churn.ipynb`         | Notebook con modelo de predicción de churn                   |
| `notebooks/04_BI_Prep.ipynb`       | Notebook para preparar datos para BI (CSV exportados)        |
| `dashboards/marketing_analytics.pbix` | Archivo del dashboard en Power BI (.pbix)                  |
| `dashboards/`                      | Capturas o screenshots del dashboard                         |
| `reports/data_dictionary.csv`      | Diccionario de datos generados durante el análisis           |
| `README.md`                        | Esta descripción y guía general del proyecto                 |

---

##  Vista General del Dashboard

- **Página 1 – Executive Overview**: Presenta KPIs globales, evolución de gasto y ROAS, segmentación por canal y filtros por Trimestre, Canal, Segmento.
- **Página 2 – Segmentación RFM**: Visualiza clientes según recencia, frecuencia y monetario; muestra clusters, heatmap, y distribución de clientes por segmento con insights dinámicos.
- **Página 3 – Churn Prediction**: Muestra tasa de abandono, clientes churned, análisis por cluster y segmento, y tabla con probabilidad de churn estimada.

Capturas del dashboard se pueden ver en la carpeta `dashboards/`.

---

## Contacto / Portafolio

> Este proyecto forma parte de mi portfolio como Data Analyst / Data Scientist orientada a Marketing Analytics.  
> Si querés conversar sobre el proyecto o tus necesidades en análisis de datos, podés contactarme por [LinkedIn](https://www.linkedin.com/in/melina-lucero) o correo melinaluceroant@gmail.com.
