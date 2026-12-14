# 🏥 Proyecto Big Data – Análisis de Pacientes y Servicios Médicos con Python, MongoDB y GitHub

## 📘 Descripción General

Este proyecto tiene como objetivo desarrollar un prototipo de análisis de datos en el sector salud, integrando herramientas modernas como Python, MongoDB, Git y Visual Studio Code.

El proyecto simula un caso real de un centro médico, desde la generación y depuración de datos de pacientes, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

## 🚀 Fases del Proyecto

### 🧩 1. Preparación del entorno y creación de la estructura
### 📁 2. Definición del esquema y generación de datos de pacientes
### 🧹 3. Procesamiento ETL y limpieza de datos
### 🍃 4. Almacenamiento de datos en MongoDB
### 📊 5. Visualización y generación de reportes
### ⚙️ 6. Integración continua con Jenkins

## 🧠 Competencias a Desarrollar

- Dominio básico de Big Data y bases de datos NoSQL.
- Manejo de Git y GitHub para el control de versiones.
- Uso de Visual Studio Code como entorno de desarrollo.
- Creación, limpieza y análisis de datos con Python, Pandas y NumPy.
- Conexión y manipulación de bases de datos MongoDB.
- Visualización de información utilizando Matplotlib.
- Integración continua mediante Jenkins.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   ├── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribucion_por_sexo.png
│   ├── distribucion_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   ├── job_jenkins1.png
│   ├── job_jenkins2.png
│   ├── job_jenkins3.png
│   ├── job_jenkins4.png
│   └── job_jenkins5.png
│
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
│
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Pacientes.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── README.md
└── main.py
```

## 🧰 Requisitos

1. Python 3.10+
2. MongoDB local (instalado y ejecutándose en `mongodb://localhost:27017/`).
3. Visual Studio Code con las siguientes extensiones:
   - Python
   - Jupyter
   - MongoDB for VS Code
   - GitLens

4. Librerías de Python:
   - Pandas
   - NumPy
   - Matplotlib
   - PyMongo

5. Jenkins para la integración continua.

## 📊 Visualizaciones del Proyecto

Se generarán los siguientes reportes analíticos:

1. Gráfico de barras: número de pacientes atendidos por servicio.
2. Gráfico circular: distribución de pacientes por sexo.
3. Histograma: distribución de edades de los pacientes.
4. Reporte tabular: promedio de montos por distrito.

## 🌐 Versionamiento

El control de versiones se realiza mediante Git y GitHub, permitiendo registrar los cambios realizados durante el desarrollo del proyecto.

Ejemplo de flujo de trabajo:

```bash
git branch
git status
git add .
git commit -m "Descripcion del cambio"
git remote -v
git push origin main
```

## 👨‍🏫 Autor

Proyecto desarrollado aplicando conceptos de Big Data, Python, MongoDB, GitHub y Jenkins.

**Jhon Anticona Fabian**

Fecha: 14.12.2026