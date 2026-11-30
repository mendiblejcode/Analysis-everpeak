# Analysis-everpeak
Movilidad urbana vs. productividad económica en Latinoamérica (2024)

Análisis de datos en Python que busca responder una pregunta de negocio: ¿en qué ciudades latinoamericanas conviene priorizar la inversión en infraestructura de transporte? Para ello se cruza la congestión vehicular de 15 ciudades con su PIB per cápita.

Proyecto del caso EverPeak (bootcamp de Análisis de Datos, TripleTen).

Resumen de resultados
No hay una relación directa entre PIB per cápita y congestión. Ciudad de México tiene la mayor congestión con un PIB alto, mientras que Montevideo, con el PIB más alto del grupo, casi no tiene congestión.
Bogotá es la ciudad prioritaria para invertir en transporte: tiene congestión entre las cuatro más altas y un PIB per cápita menor que el de Lima y Buenos Aires. São Paulo también tiene congestión muy alta, aunque su PIB es medio-alto.
Anomalía detectada: el PIB per cápita de Santiago (2,277) es muy bajo frente al resto y conviene validarlo con la fuente antes de usarlo en decisiones.
Limitación: con 15 ciudades y un solo año no se puede hablar de una correlación significativa. Se recomienda ampliar a más años y sumar variables como población y vehículos por habitante.
Pregunta de negocio y datos
Fuente	Contenido	Tamaño
TomTom Traffic Index	Registros de congestión por ciudad (retraso por atascos, índice de tráfico, longitud y cantidad de atascos, tiempos de viaje)	~1,000,000 de filas
OECD Cities	PIB per cápita, desempleo, PM2.5 y población por ciudad y año	30 filas

Cobertura del análisis: año 2024, 15 ciudades de 7 países (Brasil, Colombia, Argentina, Perú, México, Uruguay y Chile).

Metodología
Carga y exploración: revisión de estructura, tipos de datos y nulos con .info().
Limpieza y estandarización:
nombres de columnas a snake_case;
fechas convertidas a datetime con errors='coerce';
columnas numéricas de la tabla económica (PIB, desempleo, PM2.5, población) limpiadas de separadores de miles, comas decimales y símbolos % para pasarlas a float.
Filtrado temporal: extracción del año con .dt.year y filtro de 2024, usando .copy() para no modificar los datos originales.
Agregación: promedio de cada indicador de tráfico por ciudad, país y año (groupby).
Unión: INNER JOIN entre tráfico y economía por city y year, que deja solo las ciudades con datos en ambas fuentes.
Visualización: boxplot de la congestión, histograma del PIB per cápita y gráficos de barras comparando ambos indicadores por ciudad.
Indicador propio: delay_por_pib (congestión dividida entre PIB per cápita), que ordena las ciudades según cuánta congestión tienen en relación con su nivel económico.
Exportación: dataset final limpio en CSV.
Estructura del repositorio
everpeak-analysis/
├── notebooks/
│   └── Ever_peak_Analysis.ipynb
├── data/
│   └── ladb_mobility_economy_2024_clean.csv
├── images/
└── README.md
Cómo reproducir el análisis
Clona el repositorio:
bash
git clone https://github.com/<tu-usuario>/everpeak-analysis.git
Instala las librerías necesarias:
bash
pip install pandas numpy seaborn matplotlib jupyter
Abre el notebook en notebooks/Ever_peak_Analysis.ipynb.
Los archivos originales (tomtom_traffic.csv y oecd_city_economy.csv) se cargaron desde la plataforma del curso. Para ejecutar el notebook de principio a fin, ajusta las rutas de pd.read_csv() a donde tengas esos archivos. El CSV final ya está incluido en data/.
Herramientas

Python · pandas · NumPy · seaborn · Matplotlib · Jupyter Notebook

Próximos pasos
Ampliar el análisis a más años para ver tendencias y no solo una foto de 2024.
Incorporar población y vehículos por habitante como variables explicativas.
Validar el PIB per cápita de Santiago con la fuente original.
Calcular la correlación entre congestión y variables económicas con una muestra mayor de ciudades.
Autor

Juan Fernando López Mendible Ingeniero Civil, Magíster en Ingeniería Ambiental, en transición al análisis de datos. LinkedIn
