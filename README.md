# Práctica SQL · SQL Murder Mystery y Centinela Tech

Práctica de SQL en dos partes:

1. **SQL Murder Mystery**: resolución de un caso de asesinato encadenando consultas SQL sobre una base de datos SQLite.
2. **Centinela Tech**: diseño, implementación y explotación de una base de datos relacional normalizada (3NF) para un e-commerce ficticio de electrónica de seguridad. Incluye modelo entidad-relación, implementación en Google BigQuery, generación de datos sintéticos con Python, consultas de análisis de negocio y **controles de detección de incidencias** con enfoque de seguridad y cumplimiento (GRC).

---

## Parte 1 · SQL Murder Mystery

<img src="parte_1_sql_murder_mystery/banner.png" alt="SQL Murder Mystery" width="800">

Investigación de un asesinato ocurrido en *SQL City* el 15 de enero de 2018, basada en el juego de Joon Park y Cathy He ([mystery.knightlab.com](https://mystery.knightlab.com)).

Partiendo del informe policial, se encadenan 14 consultas SQL —filtros, búsquedas por patrón, ordenación, uniones entre tablas y agregaciones— que cruzan testigos, socios de un gimnasio, matrículas y registros de eventos hasta identificar al asesino y, en el reto final, a quien lo contrató.

📓 Investigación completa: [`parte_1_sql_murder_mystery/investigacion.ipynb`](parte_1_sql_murder_mystery/investigacion.ipynb)

---

## Parte 2 · Centinela Tech

![Centinela Tech](parte_2_modelo_bigquery/docs/banner.png)

### El problema de negocio

**Centinela Tech** es un e-commerce ficticio de electrónica de seguridad: videovigilancia, grabación, alarmas, sensores, control de accesos, cerraduras inteligentes, redes y ciberseguridad, y accesorios. Vende a clientes de España, Portugal, Francia, Italia y Alemania.

Hasta ahora gestiona su operación con hojas de cálculo dispersas. Necesita una base de datos centralizada que le permita:

- **Operar**: gestionar el catálogo por categorías, los pedidos con sus líneas, los estados de envío y los pagos con sus incidencias (reembolsos, pendientes, fallidos).
- **Analizar**: calcular ingresos y márgenes por categoría, segmentar clientes por país y canal de captación, medir la satisfacción y detectar tendencias de ventas.
- **Controlar**: detectar incidencias de cobro y de logística que supongan un riesgo para el negocio.

### Modelo de datos

![Diagrama entidad-relación](parte_2_modelo_bigquery/docs/er_diagram.png)

Siete tablas normalizadas hasta la **tercera forma normal (3NF)**:

| Tabla | Contenido | Relación principal |
|---|---|---|
| `customers` | clientes, país, ciudad y canal de captación | 1 cliente → N pedidos |
| `categories` | categorías del catálogo | 1 categoría → N productos |
| `products` | catálogo con precio, coste, stock y estado | 1 producto → N líneas de pedido |
| `orders` | cabecera del pedido, estado, envío y fechas | 1 pedido → N líneas · 1 pago |
| `order_items` | productos de cada pedido (resuelve la relación N:M pedidos–productos) | 1 línea → 0..1 valoración |
| `payments` | método, estado, importe y fecha del cobro | — |
| `reviews` | valoraciones ligadas a la línea comprada | — |

**Decisiones de diseño clave:**

- **`unit_price` en `order_items`**: guarda el precio en el momento de la venta. Así, un cambio de precio en el catálogo no altera los ingresos históricos.
- **El margen no se almacena**: se calcula (`precio − coste`) para no guardar un dato derivado que podría quedar desactualizado.
- **`payments.amount` es el importe realmente cobrado**, no una copia del total vendido. Esto permite conciliar ventas y cobros.
- **Valoraciones ligadas a la línea de pedido**: garantizan que solo se valora un producto comprado y entregado.

📄 Justificación completa de 1NF, 2NF y 3NF: [`docs/normalizacion.md`](parte_2_modelo_bigquery/docs/normalizacion.md)

### Enfoque de seguridad y GRC

Además de lo que pide el enunciado, el proyecto aplica criterios de **gobierno, riesgo y cumplimiento (GRC)**:

**Gestión de credenciales**
- Acceso a BigQuery mediante una **cuenta de servicio dedicada** (`bigquery-loader`), separada de la cuenta personal y revocable en cualquier momento.
- La clave nunca aparece en el código: se lee desde un fichero `.env`. Tanto `.env` como la carpeta `credentials/` están excluidos de Git mediante `.gitignore`.

**Protección de datos**
- Dataset ubicado en la **Unión Europea** (`EU`), coherente con un negocio que trata datos personales de clientes europeos (RGPD).
- Todos los datos son **sintéticos** (generados con Faker): el repositorio no contiene datos personales reales.

**Integridad de los datos**
- BigQuery declara las claves primarias y foráneas, pero **no las hace cumplir**. Por eso los datos se validan con **30 comprobaciones** en Python antes de cargarlos (claves, orden de fechas, volúmenes) y, después de la carga, con consultas SQL que confirman **0 registros huérfanos**.

**Controles de detección**

| Control | Riesgo que cubre | Incidencias detectadas |
|---|---|---|
| Pedidos entregados sin cobrar | pérdida económica, fallo de proceso o fraude | 17 (3.347,70 €) |
| Conciliación vendido / cobrado | errores de facturación o manipulación de importes | 7 (183,61 €) |
| Envíos atascados (> 15 días) | pérdidas en transporte, reclamaciones | 37 |

> Las incidencias de cobro se introdujeron **de forma intencionada** en una proporción pequeña al generar los datos (~1,5 % de los pedidos entregados), para demostrar que los controles funcionan. Se pueden desactivar con `INJECT_PAYMENT_INCIDENTS = False` en `02_generate_data.ipynb`.

### Resultados destacados

Algunas conclusiones de las consultas de análisis ([`03_queries_verification.ipynb`](parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb)):

- **Crecimiento y estacionalidad**: los ingresos netos pasan de 68.298 € en 2024 a 148.323 € en 2025 y 368.466 € en 2026 (datos hasta el 15/12), con picos en noviembre (Black Friday) y diciembre.
- **Rentabilidad**: *Videovigilancia* es la categoría con más margen bruto (56.760 €, 43,1 %), mientras que *Accesorios* tiene el margen más bajo (32,1 %).
- **Volumen**: los productos más vendidos en unidades son sensores y accesorios; el primero es el *Detector de rotura de cristal* (141 unidades).
- **Logística**: el tiempo medio de entrega es de 4,0 días en España frente a 5,7–6,2 días en el resto de países.

> Los datos son sintéticos: estas cifras demuestran que el modelo permite responder a las preguntas de negocio, no describen un negocio real.

---

## Estructura del repositorio

```
tc-sql-tarquis/
├── parte_1_sql_murder_mystery/
│   ├── banner.png                   # imagen de la Parte 1
│   ├── investigacion.ipynb          # investigación del caso (14 consultas)
│   └── sql-murder-mystery.db        # base de datos SQLite del juego
├── parte_2_modelo_bigquery/
│   ├── data/                        # vacía: los datos viven en BigQuery
│   ├── docs/
│   │   ├── banner.png               # imagen de cabecera
│   │   ├── er_diagram.png           # diagrama entidad-relación
│   │   └── normalizacion.md         # justificación 1NF, 2NF y 3NF
│   └── notebooks/
│       ├── 01_setup_bigquery.ipynb          # dataset, tablas y claves
│       ├── 02_generate_data.ipynb           # datos sintéticos, validación y carga
│       └── 03_queries_verification.ipynb    # integridad, análisis y controles GRC
├── .env.example                     # plantilla de configuración
├── .gitignore                       # excluye .env, credentials/ y venv/
├── README.md
└── requirements.txt
```

---

## Cómo ejecutarlo

### Requisitos
- Python 3.10 o superior (probado con 3.14)
- VS Code con la extensión Jupyter, o Jupyter Notebook
- Una cuenta de Google Cloud. El [sandbox de BigQuery](https://cloud.google.com/bigquery/docs/sandbox) es suficiente y no requiere tarjeta de crédito.

### 1. Clonar el repositorio y crear el entorno virtual

```bash
git clone https://github.com/tarquistwr-hash/tc-sql-tarquis.git
cd tc-sql-tarquis
python -m venv venv            # en Windows también: py -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Mac/Linux
pip install -r requirements.txt
```

### 2. Configurar Google Cloud
1. Crear un proyecto en Google Cloud y abrir BigQuery (se activa el sandbox y la API de BigQuery).
2. En **IAM y administración → Cuentas de servicio**, crear una cuenta de servicio con el rol **BigQuery Admin**.
3. Crear una clave **JSON** para esa cuenta y guardarla como `credentials/service-account.json`.

### 3. Configurar el `.env`
Copiar `.env.example` como `.env` en la raíz del repo y rellenar los valores:

```
GCP_PROJECT_ID=tu-proyecto-gcp
BQ_DATASET_ID=centinela_tech
GOOGLE_APPLICATION_CREDENTIALS=./credentials/service-account.json
```

> `.env` y `credentials/` están en el `.gitignore`: nunca se suben al repositorio.

### 4. Ejecutar los notebooks
Seleccionar el kernel del entorno `venv` y ejecutar **en este orden**:

| Notebook | Qué hace |
|---|---|
| `01_setup_bigquery.ipynb` | crea el dataset y las 7 tablas con sus claves (⚠️ si ya existían, las borra y las recrea vacías) |
| `02_generate_data.ipynb` | genera los datos, los valida y los carga |
| `03_queries_verification.ipynb` | integridad, análisis y controles GRC |

La **Parte 1** no necesita Google Cloud: basta con abrir `parte_1_sql_murder_mystery/investigacion.ipynb` y ejecutarlo.

> En el sandbox, las tablas caducan a los 60 días. Para volver a tenerlas, basta con ejecutar de nuevo los notebooks 01 y 02 (los datos son reproducibles gracias a una semilla fija).

---

## Limitaciones y posibles mejoras

- **Coste histórico**: el margen se calcula con el coste *actual* del producto, porque el modelo no guarda el coste en el momento de la venta. Mejora: añadir `unit_cost` a `order_items`, igual que se hace con `unit_price`.
- **Mínimo privilegio**: el enunciado pide el rol *BigQuery Admin*, que permite más de lo necesario. En un entorno real bastaría con *BigQuery Data Editor* sobre el dataset y *BigQuery Job User* sobre el proyecto.
- **Controles manuales**: los controles GRC se ejecutan a mano desde el notebook. En producción se programarían de forma periódica, con alertas automáticas cuando aparezca una incidencia.
- **Cumplimiento RGPD**: el modelo no registra el consentimiento del cliente para el tratamiento de sus datos ni la fecha de cada modificación (auditoría). Mejora: añadir columnas de consentimiento y de trazabilidad (`created_at`, `updated_at`).
- **Entorno sandbox**: sin facturación, las tablas caducan a los 60 días y no se permiten instrucciones de modificación de datos (`INSERT`, `UPDATE`, `DELETE`); por eso la carga se hace con trabajos de carga desde pandas.
- **Datos sintéticos**: las cifras no representan un negocio real.

---

## Autor

**Alejandro Tarquis Melgares**
Profesional de la seguridad en transición de la seguridad física a la digital: ciberseguridad y GRC.

[LinkedIn](https://www.linkedin.com/in/alejandrotarquis/) · [GitHub](https://github.com/tarquistwr-hash)
