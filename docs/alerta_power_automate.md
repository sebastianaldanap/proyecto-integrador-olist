# Alerta automática con Power Automate

Describe la configuración de la alerta de Power BI y del flujo de Power Automate que registra y avisa cuando se supera un umbral.

## 1. Objetivo

Cuando el indicador de unidades vendidas supere un umbral, el sistema debe **registrar la incidencia en un Excel de OneDrive** y **enviar un correo con formato por Outlook**, sin intervención manual.

## 2. Configuración

### 2.1 Indicador y alerta en Power BI

| Elemento | Detalle |
|---|---|
| Informe | Copia del informe del grupo publicada en un área de trabajo personal de Power BI Service |
| Indicador | `Unidades_vendidas`: medida propia que cuenta las filas de la tabla `FACT_VENTAS` (`COUNTROWS`) |
| Dónde se vigila | Una tarjeta fijada en un panel llamado `Alertas`. Las alertas de Power BI solo se pueden crear sobre mosaicos de un panel |
| Alerta | `Alerta unidades vendidas` |
| Condición | Por encima de **9,000** |
| Frecuencia de aviso | Como máximo una vez por hora |

El umbral de 9,000 es **de demostración**: se eligió por debajo del valor actual de la tarjeta (10,000) para poder comprobar que el flujo funciona. No representa una meta de negocio.

### 2.2 Registro en Excel

| Elemento | Detalle |
|---|---|
| Archivo | `Registro_alertas_olist.xlsx`, en OneDrive |
| Tabla | `Incidencias` |

| Columna | Qué guarda |
|---|---|
| Fecha y hora | Momento de la alerta, en horario de Lima |
| Alerta | Título de la alerta |
| Valor actual | Valor de la tarjeta cuando se activó la alerta |
| Umbral | Umbral configurado |
| Estado | Texto fijo: `Alerta activada` |
| Enlace al panel | Dirección de la tarjeta en Power BI |

### 2.3 Flujo de Power Automate

El flujo se llama `Alerta unidades vendidas - Olist` y tiene tres pasos:

| Paso | Tipo | Qué hace |
|---|---|---|
| 1 | Desencadenador: alerta controlada por datos de Power BI | Se activa cuando salta la alerta |
| 2 | Acción: Excel Online (Business), agregar una fila a una tabla | Escribe una fila nueva en la tabla `Incidencias` |
| 3 | Acción: Office 365 Outlook, enviar un correo electrónico (V2) | Envía un correo con el título en negrita, los datos de la alerta y un enlace al panel |

La fecha y hora se calcula en el propio flujo con una conversión de zona horaria, porque Power Automate trabaja por defecto en horario UTC, que en Perú tiene 5 horas de diferencia.

## 3. Cómo se evalúa la alerta

Una alerta de Power BI se revisa **cuando se actualizan los datos** del informe, y no de forma continua. En la demostración, la actualización se hizo de forma manual desde el modelo semántico (opción "Actualizar ahora").

El modelo no tiene actualización programada, para que el flujo no se dispare repetidamente con un umbral de demostración. En un uso real habría que programar la actualización y fijar un umbral según una meta de negocio.

## 4. Pruebas realizadas

Se ejecutó el flujo dos veces. Ambas dieron el mismo resultado:

| Dato | Resultado |
|---|---|
| Valor actual | 10000 |
| Umbral | 9000 |
| Fila en Excel | Registrada |
| Correo | Recibido, con el formato esperado |

Las capturas están en [`screenshots/power_automate/`](../screenshots/power_automate/) y se muestran en el [README](../README.md).

## 5. Observaciones sobre el tablero

Al preparar la alerta se notaron dos puntos en el modelo del tablero. Se dejan por escrito con las cifras, para que el grupo pueda revisarlos. **No se pudo comprobar su causa**, porque no se tuvo acceso a la construcción de las tablas del modelo.

| # | Qué se observó | Cifras |
|---|---|---|
| 1 | La medida `Total_cantidad_vendida` suma la columna `order_item_id`. En el dataset de Olist, esa columna es el **número del producto dentro del pedido** (1, 2, 3...), y no una cantidad. Para contar unidades vendidas corresponde contar las filas | Con los mismos filtros, la suma muestra 11.8 mil y el conteo de filas, 10.0 mil (cerca de un 18% más) |
| 2 | La tabla `FACT_VENTAS` tiene exactamente 10,000 filas. La tabla de productos de cada pedido (`order_items`), analizada en la fase EDA, tiene 112,650 | 10,000 frente a 112,650 |

Posibles explicaciones del punto 2, sin confirmar: que la tabla sea una muestra, que tenga filtros, o que solo incluya algunos estados de pedido. Para descartarlo hay que revisar cómo se construyó la capa Oro.

Por esta razón, la alerta usa la medida propia `Unidades_vendidas` y no `Total_cantidad_vendida`.

## 6. Limitaciones

- El umbral es de demostración.
- La actualización de datos fue manual.
- El tipo de conexión del modelo (importación o consulta directa) no se verificó.
- El flujo se construyó sobre una copia del informe, y no sobre el informe original del grupo.