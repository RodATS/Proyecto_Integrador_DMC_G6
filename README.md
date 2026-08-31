# 🏭 Proyecto Integrador DMC – Grupo 6

## ACEITE MAX S.R.L. — Data Engineering & Business Intelligence

> **Proyecto Integrador | Diplomado de Data Engineering – DMC**

---

## 👥 Equipo

| Integrante      |
| --------------- |
| Mars Curioso    |
| César Vila      |
| Gabriela Colque |
| Rodrigo Torres  |
| Iván Untiveros  |

---

## 🏢 ¿Quiénes somos?

**Industrias ACEITE MAX S.R.L.** es una empresa peruana dedicada a la **producción, envasado y distribución mayorista de aceite vegetal comestible**, orientada principalmente a abastecer al sector comercial, distribuidores y al canal **HORECA** (hoteles, restaurantes y cafeterías), con presencia en Lima Metropolitana y provincias.

La empresa opera bajo un modelo **B2B**, integrando la producción propia y la distribución directa de aceite vegetal refinado en diferentes presentaciones:

* Botellas de 1L y 2L
* Botellas de 5L
* Baldes
* Latas de 18L

ACEITE MAX mantiene presencia comercial en importantes emporios y mercados mayoristas, como **La Victoria y Santa Anita**, así como en diferentes regiones del país.

Sus operaciones comerciales contemplan modalidades de venta **al contado y a crédito de corto plazo**, generando información transaccional relevante sobre ventas, clientes, productos, vendedores y distribución geográfica.

---

## 🎯 Misión

> Proveer productos oleaginosos de alta calidad a precios competitivos, garantizando un abastecimiento oportuno y una gestión comercial ágil que contribuya al desarrollo de nuestros clientes.

---

## 🔭 Visión

> Consolidarnos como una empresa referente en la distribución y envasado de aceite vegetal en el mercado nacional, reconocida por su eficiencia operativa, adopción tecnológica y excelencia en el servicio mayorista.

---

# 🚀 Proyecto

El proyecto consiste en **diseñar e implementar una solución integral de Data Engineering y Business Intelligence** que permita centralizar, procesar y transformar la información transaccional de ACEITE MAX en información confiable para la toma de decisiones.

La solución busca implementar una arquitectura moderna de datos que permita construir un flujo completo **End-to-End**, desde la extracción de información desde los sistemas transaccionales hasta la generación de indicadores y dashboards analíticos.

---

## 🎯 Objetivos

### Objetivo general

Implementar una plataforma de datos que permita **integrar, procesar, transformar y analizar la información comercial de ACEITE MAX**, facilitando la generación de insights y la toma de decisiones basada en datos.

### Objetivos específicos

* Centralizar la información proveniente de las fuentes transaccionales.
* Implementar un pipeline de ingesta y procesamiento de datos.
* Aplicar una arquitectura **Medallion** compuesta por las capas **Bronze, Silver y Gold**.
* Mejorar la calidad y consistencia de los datos.
* Resolver inconsistencias relacionadas con la información geográfica y **Ubigeo**.
* Construir un modelo analítico orientado al análisis de ventas, clientes y rentabilidad.
* Generar indicadores clave de negocio.
* Desarrollar dashboards interactivos en **Power BI**.
* Facilitar la identificación de oportunidades comerciales y problemas de desempeño.

---

# 🏗️ Arquitectura de datos

La solución seguirá una arquitectura basada en el **Medallion Architecture**, permitiendo organizar el procesamiento de datos en diferentes niveles de transformación.

```text
                  ┌─────────────────────┐
                  │     SQL Server      │
                  │   Fuente de datos   │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │       BRONZE        │
                  │ Datos sin transformar│
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │       SILVER        │
                  │ Limpieza y calidad  │
                  │ Transformaciones    │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │        GOLD         │
                  │ Modelo analítico    │
                  │ KPIs / Data Marts   │
                  └──────────┬──────────┘
                             │
                             ▼
                  ┌─────────────────────┐
                  │      Power BI       │
                  │ Dashboards & BI     │
                  └─────────────────────┘
```

### Tecnologías principales

| Componente                  | Tecnología             |
| --------------------------- | ---------------------- |
| Fuente transaccional        | SQL Server             |
| Almacenamiento              | AWS S3                 |
| Procesamiento               | PySpark                |
| Plataforma de procesamiento | Databricks             |
| Arquitectura                | Medallion Architecture |
| Visualización               | Power BI               |
| Lenguaje                    | Python / SQL           |

---

# 🔄 Flujo de datos

El flujo de procesamiento contempla las siguientes etapas:

### 1. Ingesta

Extracción de información desde **SQL Server** y almacenamiento de los datos en **AWS S3**.

### 2. Bronze

Almacenamiento de los datos en su estado original, preservando la información proveniente de las fuentes de origen.

### 3. Silver

Aplicación de procesos de:

* Limpieza de datos.
* Estandarización de formatos.
* Eliminación de duplicados.
* Tratamiento de valores nulos.
* Validación de tipos de datos.
* Corrección de inconsistencias geográficas.
* Homologación de códigos de Ubigeo.

### 4. Gold

Construcción de datasets y modelos orientados al análisis del negocio, incluyendo métricas comerciales, clientes, productos, vendedores y ubicación geográfica.

### 5. Business Intelligence

Los datos procesados serán consumidos desde **Power BI** para construir dashboards orientados a diferentes perspectivas del negocio.

---

# 📊 Indicadores y análisis

La solución permitirá calcular y analizar diferentes **KPIs comerciales**, entre ellos:

### 💰 Ventas

* Ventas totales.
* Ventas por producto.
* Ventas por periodo.
* Ventas por región y distrito.
* Variación interanual (**YoY**).
* Ticket promedio.

### 📈 Rentabilidad

* Margen de ganancia.
* Rentabilidad por producto.
* Rentabilidad por cliente.
* Rentabilidad por vendedor.

### 👥 Clientes

* Número de clientes.
* Clientes activos.
* Clientes nuevos.
* Evolución de clientes.
* Comportamiento de compra.

### 👨‍💼 Vendedores

* Ventas por vendedor.
* Ticket promedio.
* Margen generado.
* Cumplimiento de objetivos.

### 🗺️ Análisis geográfico

* Ventas por departamento.
* Ventas por provincia.
* Ventas por distrito.
* Identificación de zonas con mayor concentración de ventas.
* Análisis mediante Ubigeo.

---

# 📊 Dashboard

La solución contempla la construcción de dashboards en **Power BI**, organizados en diferentes perspectivas:

### 1. Resumen Ejecutivo

Vista general del desempeño del negocio mediante los principales KPIs.

### 2. Ventas

Análisis detallado de la evolución y composición de las ventas por:

* Periodo.
* Producto.
* Región.
* Distrito.
* Vendedor.

### 3. Clientes

Análisis del comportamiento y desempeño de la cartera de clientes.

### 4. Rentabilidad

Análisis de márgenes y rentabilidad por diferentes dimensiones del negocio.

---

# 📁 Estructura del repositorio

La estructura propuesta para centralizar los componentes del proyecto es:

```text
Proyecto_Integrador_DMC_G6/
│
├── README.md
│── src/
│   ├── ingestion/
|       └── notebooks/
│          └── ingesta/
|              ├── SQL
|              └── python
│   ├── transformations/
│       ├── 02_bronze/
|              ├── SQL
|              └── python
│       ├── 03_silver/
|              ├── SQL
|              └── python
│       └── 04_gold/
|              ├── SQL
|              └── python
│
├── powerbi/
│   └── dashboards/
│
├── docs/
│   ├── arquitectura/
│   ├── diccionario_datos/
│   └── evidencias/
│
└── requirements.txt
```

> **Nota:** La estructura podrá modificarse conforme se integren los componentes desarrollados por cada integrante.

---

# 🔐 Gestión de datos

Por seguridad, **no se deberán almacenar credenciales, contraseñas, tokens, claves de acceso ni información sensible** directamente en el repositorio.

Se recomienda utilizar:

* Variables de entorno.
* Archivos `.env` excluidos mediante `.gitignore`.
* Secret Scopes de Databricks.
* AWS IAM / credenciales administradas.
* Otros mecanismos seguros de gestión de secretos.

---

# 🎓 Contexto académico

Este proyecto es desarrollado como parte del **Proyecto Integrador del Diplomado de Data Engineering de DMC**, aplicando los conocimientos adquiridos durante el programa en un caso de negocio orientado a la construcción de una solución de datos **End-to-End**.

---

## 📌 Estado del proyecto

🚧 **En desarrollo**

El repositorio será actualizado progresivamente conforme se integren los componentes de:

* Data Engineering.
* Procesamiento y transformación.
* Modelamiento de datos.
* Business Intelligence.
* Documentación.
