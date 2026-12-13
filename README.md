# connectatel-customer-analysis
Análisis estadístico y segmentación de clientes de ConnectaTel utilizando Python, enfocado en patrones de consumo, identificación de outliers y oportunidades comerciales. Proyecto Sprint 7 - TripleTen.

# 📊 ConnectaTel | Análisis y segmentación de clientes

**Autora:** Ximena Mendoza  
**Proyecto:** Sprint 7 - TripleTen  
**Herramienta principal:** Python

## 🎯 Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones, para identificar patrones de consumo, segmentos de usuarios y oportunidades de mejora en su oferta comercial.

## 📂 Datasets utilizados

- **users:** Información demográfica de 4,000 usuarios, incluyendo edad, ciudad, tipo de plan y fechas de registro.
- **usage:** 40,000 registros de consumo relacionados con llamadas y mensajes.

## 🛠️ Herramientas y librerías

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

## 🔎 Etapas del análisis

1. Exploración inicial de los datasets.
2. Diagnóstico de calidad de los datos.
3. Tratamiento de valores nulos, inválidos y sentinels.
4. Agrupación de métricas de consumo por usuario.
5. Integración de datasets mediante LEFT JOIN.
6. Análisis estadístico descriptivo.
7. Visualización de distribuciones mediante histogramas.
8. Identificación de outliers mediante boxplots y el método IQR.
9. Segmentación de clientes por edad y nivel de uso.
10. Elaboración de recomendaciones estratégicas para el negocio.

## 📈 Principales hallazgos

### Segmentación por nivel de uso

| Segmento | Usuarios | Porcentaje |
|---|---:|---:|
| Uso medio | 2,943 | 73.575% |
| Bajo uso | 778 | 19.45% |
| Alto uso | 278 | 6.95% |
| Sin información | 1 | 0.025% |
| Total | 4,000 | 100% |

### Segmentación por edad

| Segmento | Usuarios | Porcentaje |
|---|---:|---:|
| Adulto | 2,018 | 50.45% |
| Adulto Mayor | 1,222 | 30.55% |
| Joven | 760 | 19% |
| Total | 4,000 | 100% |

### Distribución por tipo de plan

- Básico: 64.875%
- Premium: 35.125%

Se identificaron valores atípicos superiores en la cantidad de mensajes, llamadas y minutos de consumo. Se decidió conservarlos debido a su posible relevancia comercial, recomendando una validación adicional de los consumos extremos.

## 💡 Recomendaciones estratégicas

- Priorizar estrategias de retención y fidelización para los clientes de Uso medio.
- Evaluar oportunidades de migración al plan Premium para clientes de Alto uso.
- Considerar planes más flexibles para clientes de Bajo uso.
- Personalizar las estrategias comerciales según el perfil demográfico.
- Realizar un análisis cruzado entre edad, nivel de uso y tipo de plan.
- Implementar controles de calidad desde la captura de información.

## ▶️ Cómo ejecutar el proyecto

1. Descargar el notebook disponible en este repositorio.
2. Abrirlo en Jupyter Notebook o Google Colab.
3. Obtener los datasets originales proporcionados por TripleTen.
4. Verificar y ajustar las rutas de acceso a los archivos.
5. Instalar las librerías necesarias, si no están disponibles.
6. Ejecutar las celdas en orden, desde el inicio hasta el análisis ejecutivo.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sximenamendozal-create/connectatel-customer-analysis/blob/main/S7_ProyectoPython_ConnectaTel_Ximena_Mendoza.ipynb)

## 📌 Conclusión

El análisis permitió transformar los datos de consumo en información relevante para la toma de decisiones comerciales.

La concentración de clientes en el segmento de Uso medio y el predominio de usuarios de 30 años en adelante proporcionan un punto de partida para desarrollar estrategias más focalizadas de retención, personalización y optimización de planes.

Como siguiente paso, se recomienda incorporar información sobre ingresos, tarifas y costos para evaluar la rentabilidad de los segmentos identificados.
