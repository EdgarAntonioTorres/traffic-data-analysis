# Análisis de Densidad del Tráfico en Ciudades Futuristas

## Descripción

Este proyecto realiza un análisis exploratorio de datos (EDA) sobre la densidad del tráfico en un entorno urbano futurista. El dataset contiene más de 1.2 millones de registros que representan instantáneas de las condiciones de tráfico en seis ciudades ficticias, considerando factores como el clima, la economía, el tipo de vehículo y la hora del día.

Además del análisis, los datos procesados se almacenan en una base de datos MySQL para su posterior consulta y uso.

---

## Estructura del Proyecto

```
├── Traffic.ipynb                  # Notebook principal con el análisis
├── TrafficR.ipynb                 # Notebook con R
├── futuristic_city_traffic.csv    # Dataset fuente
└── README.md
```

---

## Dataset

**Archivo:** `futuristic_city_traffic.csv`  
**Registros:** 1,219,567  
**Ciudades:** AquaCity, Ecoopolis, MetropolisX, Neuroburg, SolarisVille, TechHaven

### Columnas

| Columna | Tipo | Descripción |
|---|---|---|
| `City` | Categórica | Ciudad futurista |
| `Vehicle Type` | Categórica | Tipo de vehículo (Car, Drone, Flying Car, Autonomous Vehicle) |
| `Weather` | Categórica | Condición climática (Clear, Rainy, Snowy, Solar Flare, Electromagnetic Storm) |
| `Economic Condition` | Categórica | Condición económica (Booming, Stable, Recession) |
| `Day Of Week` | Categórica | Día de la semana |
| `Hour Of Day` | Numérica | Hora del día (0-23) |
| `Speed` | Numérica | Velocidad del vehículo |
| `Is Peak Hour` | Booleana | Indica si es hora pico (1/0) |
| `Random Event Occurred` | Booleana | Indica si ocurrió un evento aleatorio (1/0) |
| `Energy Consumption` | Numérica | Consumo de energía del vehículo |
| `Traffic Density` | Numérica | Densidad del tráfico (variable objetivo) |

---

## 🔍 Análisis Realizados

### Comparativa por ciudad
MetropolisX y AquaCity presentan la mayor densidad de tráfico, mientras que Neuroburg es la ciudad con menor congestión y mayor estabilidad en el flujo vehicular.

### Impacto del clima
El clima despejado genera la mayor densidad de tráfico (0.296), mientras que las llamaradas solares producen la menor (0.263), lo que sugiere que las condiciones adversas desincentivan la circulación.

### Impacto económico
Los períodos de auge económico y estabilidad están asociados a una alta densidad de tráfico (≈0.35), mientras que la recesión la reduce drásticamente (0.13).

### Días laborales vs. fines de semana
Contra lo esperado, los fines de semana presentan una densidad ligeramente mayor (0.283) que los días laborales (0.275), atribuible a actividades de ocio.

### Velocidad y consumo energético por tipo de vehículo
Los drones son el vehículo más rápido (60.6) y más eficiente energéticamente (32.97), mientras que los Flying Cars son los más lentos (57.14) y con mayor consumo energético (71.74).

### Patrones horarios
Todas las ciudades muestran picos de tráfico en horas de la mañana y la tarde, con una notable disminución nocturna.

---

## Integración con MySQL

El notebook incluye funciones para:
- Conectar a una base de datos MySQL local.
- Crear la tabla `datos_trafico` con el esquema adecuado.
- Insertar los datos del DataFrame en la tabla.
- Validar que los datos fueron insertados correctamente.

---

## Tecnologías y Librerías

- **Python 3.11**
- `pandas` — Manipulación y análisis de datos
- `numpy` — Operaciones numéricas
- `matplotlib` & `seaborn` — Visualizaciones
- `regex` — Procesamiento de texto
- `mysql-connector-python` — Conexión con MySQL

---

## Cómo ejecutar

1. Clona el repositorio e instala las dependencias:

```bash
pip install pandas numpy matplotlib seaborn regex mysql-connector-python
```

2. Asegúrate de tener el archivo `futuristic_city_traffic.csv` en la misma carpeta que el notebook.

3. Configura las credenciales de tu base de datos MySQL dentro del notebook (host, usuario, contraseña y nombre de la base de datos).

4. Abre y ejecuta `Traffic.ipynb` celda a celda con Jupyter Notebook o JupyterLab.

```bash
jupyter notebook Traffic.ipynb
```

---

## Principales Hallazgos

- **MetropolisX** es la ciudad más congestionada, con alta variabilidad y picos pronunciados en horas pico.
- **Neuroburg** destaca como la ciudad más eficiente, con tráfico estable y baja densidad.
- El **clima** y la **condición económica** son factores determinantes en la densidad del tráfico.
- Los **drones** son el medio de transporte más eficiente tanto en velocidad como en consumo energético.
- Los **eventos aleatorios** tienen un impacto mínimo en la densidad del tráfico global.