# urban-accessibility-python
Modelo de accesibilidad a espacios verdes para infancias y adultos mayores (ODS 11) - Tres de Febrero
Análisis de Accesibilidad a Espacios Verdes (ODS 11)
Municipio de Tres de Febrero, Buenos Aires
📝 Descripción
Este proyecto desarrolla un modelo de accesibilidad urbana enfocado en grupos vulnerables (infancias y adultos mayores). El objetivo es evaluar el cumplimiento del Objetivo de Desarrollo Sostenible 11 (Ciudades y Comunidades Sostenibles) mediante el análisis de la proximidad a espacios verdes públicos.

🛠️ Tecnologías Utilizadas
Lenguaje: Python 3.x

Librerías de Ciencia de Datos Espaciales: * Pandas: Gestión de datos alfanuméricos.

GeoPandas: Procesamiento de geometrías y capas vectoriales.

Matplotlib / Contextily: Visualización cartográfica y mapas base.

GIS: Integración de datos provenientes de QGIS y OpenStreetMap.

📊 Metodología y Datos
El modelo procesa datos de:

Capa de Población: Radios censales con datos demográficos segmentados por edad.

Capa de Espacios Verdes: Polígonos de plazas y parques.

Análisis de Proximidad: Cálculo de áreas de influencia y densidades para determinar áreas críticas de déficit.

🚀 Funcionalidades del Código
Limpieza de Datos: Tratamiento de datasets municipales y censales.

Cálculo de Indicadores: Automatización del cálculo de m² de espacio verde por habitante.

Visualización: Generación de mapas de calor y de accesibilidad para la toma de decisiones en planificación urbana.
