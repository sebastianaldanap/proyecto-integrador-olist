# Proyecto integrador Data Analyst: análisis del dataset público Brazilian E-Commerce

Proyecto grupal de análisis de datos sobre 99,441 pedidos de una tienda en línea de Brasil, realizados entre septiembre de 2016 y octubre de 2018.

**Fuente:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Los datos pertenecen a Olist; las condiciones de uso están en la página del dataset. Los archivos originales no se incluyen en este repositorio.

**Carpetas:** `notebooks/` (cuadernos de Databricks), `docs/` (documentación) y `screenshots/` (capturas).

---

## Carga de los datos y revisión de su calidad (EDA)

**Responsable:** Sebastian Aldana · **Herramientas:** Databricks (Unity Catalog), Python y SQL

Los 9 archivos se cargaron en Databricks, en el catálogo `olist_proyecto`, como tablas de la capa **Bronce** (los datos tal como llegaron). Después se revisó su calidad y se documentaron **36 hallazgos**, cada uno con la regla de limpieza recomendada.

| Archivo | Qué contiene |
|---|---|
| `notebooks/01_crear_catalogo_y_schemas` | Crea el catálogo y las capas |
| `notebooks/02_carga_bronce` | Carga los 9 archivos como tablas |
| `notebooks/03_eda_calidad_datos` | Revisa la calidad de los datos |
| [`docs/eda_hallazgos.md`](docs/eda_hallazgos.md) | Los 36 hallazgos y sus reglas |
| [`docs/diccionario_datos.md`](docs/diccionario_datos.md) | Descripción de las columnas de las 9 tablas |

---

## DASHBOARD
Con los datos limpios se realizo un dashboard para observar el avance del negocio respecto a sus ventas.

![docs](./docs/imagen-dashboard.jpeg) 

---

## Alerta automática (Power Automate)

**Responsable:** Sebastian Aldana · **Herramientas:** Power BI Service, Power Automate, Excel (OneDrive) y Outlook

Cuando se activa una alerta de Power BI, un flujo **registra la incidencia en un Excel de OneDrive** y **envía un correo con formato por Outlook**.

| Elemento | Detalle |
|---|---|
| Indicador | Unidades vendidas, en una tarjeta de un panel de Power BI |
| Umbral | Por encima de 9,000. Es un umbral **de demostración**, no una meta de negocio |
| Registro y aviso | Una fila en la tabla `Incidencias` y un correo, con fecha, valor, umbral y enlace al panel |

<details>
<summary>Ver capturas de funcionamiento</summary>

![Flujo de Power Automate](./screenshots/power_automate/02_flujo_power_automate.png)

![Historial de ejecuciones del flujo](./screenshots/power_automate/03_historial_ejecuciones.png)

![Registro de incidencias en Excel](./screenshots/power_automate/04_excel_incidencias.png)

![Correo de alerta recibido](./screenshots/power_automate/05_correo_alerta.png)

</details>

Configuración y observaciones: [`docs/alerta_power_automate.md`](docs/alerta_power_automate.md).