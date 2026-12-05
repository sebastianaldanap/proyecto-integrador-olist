# Diccionario de datos: capa Bronce

Describe las 9 tablas del dataset Brazilian E-Commerce que se cargaron en la capa Bronce (catálogo `olist_proyecto`, schema `bronce`). Las notas hacen referencia a los hallazgos de [`eda_hallazgos.md`](eda_hallazgos.md).

**Cómo leer este documento**

- En Bronce todas las columnas están guardadas como texto, sin cambios. La columna "Tipo en Plata" indica el tipo al que se convierten en la capa Plata.
- Cada tabla tiene además una columna `_rescued_data`, que agrega Databricks al leer el archivo. Está vacía en todas las filas y no forma parte del dataset original (hallazgo 1). No se incluye en las tablas de abajo.
- Los importes están en reales brasileños.

## Resumen de las tablas

| Tabla | Qué representa | Filas |
|---|---|---|
| `customers` | Clientes y su ubicación | 99,441 |
| `orders` | Pedidos y las fechas de su recorrido | 99,441 |
| `order_items` | Productos que forman cada pedido | 112,650 |
| `order_payments` | Pagos de cada pedido | 103,886 |
| `order_reviews` | Reseñas de los clientes | 99,224 |
| `products` | Catálogo de productos | 32,951 |
| `sellers` | Vendedores y su ubicación | 3,095 |
| `geolocation` | Puntos de ubicación por código postal | 1,000,163 |
| `category_translation` | Traducción de las categorías de producto | 71 |

## Relaciones entre tablas

| Tabla | Columna | Se conecta con |
|---|---|---|
| `orders` | `customer_id` | `customers.customer_id` |
| `order_items` | `order_id` | `orders.order_id` |
| `order_items` | `product_id` | `products.product_id` |
| `order_items` | `seller_id` | `sellers.seller_id` |
| `order_payments` | `order_id` | `orders.order_id` |
| `order_reviews` | `order_id` | `orders.order_id` |
| `products` | `product_category_name` | `category_translation.product_category_name` |
| `customers`, `sellers` | código postal | `geolocation.geolocation_zip_code_prefix` |

## customers

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `customer_id` | Identificador del cliente **en cada pedido**. Cambia con cada compra | Texto | No sirve para contar clientes (hallazgo 32) |
| `customer_unique_id` | Identificador del cliente real. Se repite si compra varias veces | Texto | Es el que se usa para contar clientes (hallazgo 32) |
| `customer_zip_code_prefix` | Primeros dígitos del código postal | Texto | 278 clientes tienen un código que no existe en `geolocation` (hallazgo 34) |
| `customer_city` | Ciudad del cliente | Texto | Sin variantes por tildes ni mayúsculas (hallazgo 35) |
| `customer_state` | Estado del cliente, con sigla de 2 letras | Texto | 27 valores uniformes (hallazgo 24) |

## orders

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `order_id` | Identificador del pedido | Texto | Único (hallazgo 7) |
| `customer_id` | Cliente que hizo el pedido | Texto | Todos existen en `customers` (hallazgo 16) |
| `order_status` | Estado del pedido (8 valores: entregado, enviado, cancelado, no disponible, facturado, en proceso, creado y aprobado) | Texto | Las ventas se calculan solo con pedidos entregados (hallazgo 30) |
| `order_purchase_timestamp` | Fecha y hora de la compra | Fecha y hora | Sin fechas faltantes |
| `order_approved_at` | Fecha y hora de aprobación del pago | Fecha y hora | 160 vacías (hallazgo 2) |
| `order_delivered_carrier_date` | Fecha y hora en que se entregó a la transportadora | Fecha y hora | 1,783 vacías. 166 anteriores a la compra (hallazgos 2 y 20) |
| `order_delivered_customer_date` | Fecha y hora de entrega al cliente | Fecha y hora | 2,965 vacías (8 en pedidos entregados). 23 anteriores al envío (hallazgos 2, 3, 21 y 23) |
| `order_estimated_delivery_date` | Fecha estimada de entrega informada al cliente | Fecha y hora | Sin fechas faltantes |

## order_items

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `order_id` | Pedido al que pertenece el producto | Texto | Junto con `order_item_id`, identifica la fila (hallazgo 7). 775 pedidos no tienen productos (hallazgo 33) |
| `order_item_id` | Número del producto **dentro del pedido** (1, 2, 3...). No es una cantidad | Número entero | Sumarla no da unidades vendidas. Para eso se cuentan las filas |
| `product_id` | Producto vendido | Texto | Todos existen en `products` (hallazgo 16) |
| `seller_id` | Vendedor del producto | Texto | Todos existen en `sellers` (hallazgo 16) |
| `shipping_limit_date` | Fecha límite para que el vendedor entregue el producto a la transportadora | Fecha y hora | 4 ventas con una fecha casi 3 años posterior a la compra (hallazgo 19) |
| `price` | Precio del producto | Número decimal | Sin ceros ni negativos. Máximo de 6,735 (hallazgo 14) |
| `freight_value` | Valor del flete del producto | Número decimal | 383 en cero, probablemente envíos gratis (hallazgo 15) |

## order_payments

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `order_id` | Pedido que se pagó | Texto | 1 pedido entregado no tiene pagos (hallazgo 31) |
| `payment_sequential` | Número del pago dentro del pedido. Un pedido puede pagarse con varios métodos | Número entero | Junto con `order_id`, identifica la fila (hallazgo 7) |
| `payment_type` | Método de pago: tarjeta de crédito, boleto, vale, tarjeta de débito o no definido | Texto | 3 pagos con `not_defined`, de valor 0 (hallazgo 25) |
| `payment_installments` | Número de cuotas | Número entero | 2 pagos con tarjeta tienen 0 cuotas (hallazgo 26) |
| `payment_value` | Valor del pago | Número decimal | 9 pagos de valor 0 (hallazgo 27). El total pagado coincide con el de los productos en el 99.75% de los pedidos (hallazgo 36) |

## order_reviews

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `review_id` | Código de la reseña | Texto | **No es único**: se repite en pedidos distintos (hallazgo 8) |
| `order_id` | Pedido reseñado | Texto | 547 pedidos tienen 2 o 3 reseñas. Se deja la más reciente (hallazgo 9) |
| `review_score` | Nota del cliente, de 1 a 5 | Número entero | Solo valores del 1 al 5 (hallazgo 24) |
| `review_comment_title` | Título del comentario | Texto | Opcional: 87,658 vacíos (hallazgo 4) |
| `review_comment_message` | Texto del comentario | Texto | Opcional: 58,256 vacíos (hallazgo 4) |
| `review_creation_date` | Fecha en que se envió la encuesta de satisfacción | Fecha y hora | Criterio principal para elegir la reseña más reciente (hallazgo 9) |
| `review_answer_timestamp` | Fecha y hora en que el cliente respondió | Fecha y hora | Desempata si dos reseñas tienen la misma fecha de creación (hallazgo 9) |

## products

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `product_id` | Identificador del producto | Texto | Único (hallazgo 7) |
| `product_category_name` | Categoría, en portugués | Texto | 610 vacías, se asigna `sin_categoria` (hallazgo 5). 13 productos sin traducción (hallazgo 17) |
| `product_name_lenght` | Cantidad de caracteres del nombre | Número entero | El nombre de la columna tiene una errata, se corrige a `length` (hallazgo 6). 610 vacías |
| `product_description_lenght` | Cantidad de caracteres de la descripción | Número entero | Misma errata (hallazgo 6). 610 vacías |
| `product_photos_qty` | Cantidad de fotos | Número entero | 610 vacías |
| `product_weight_g` | Peso en gramos | Número decimal | 4 productos con peso 0 y 2 vacíos (hallazgos 5 y 28) |
| `product_length_cm` | Largo en centímetros | Número decimal | 2 vacías (hallazgo 5) |
| `product_height_cm` | Alto en centímetros | Número decimal | 2 vacías (hallazgo 5) |
| `product_width_cm` | Ancho en centímetros | Número decimal | 2 vacías (hallazgo 5) |

## sellers

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `seller_id` | Identificador del vendedor | Texto | Único (hallazgo 7) |
| `seller_zip_code_prefix` | Primeros dígitos del código postal | Texto | 7 vendedores tienen un código que no existe en `geolocation` (hallazgo 34) |
| `seller_city` | Ciudad del vendedor | Texto | No se revisó la escritura (ver alcance del EDA) |
| `seller_state` | Estado del vendedor | Texto | No se revisó la escritura (ver alcance del EDA) |

## geolocation

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `geolocation_zip_code_prefix` | Primeros dígitos del código postal | Texto | 19,015 códigos distintos, con unos 39 puntos cada uno (hallazgo 11) |
| `geolocation_lat` | Latitud | Número decimal | 27 puntos fuera de Brasil (hallazgo 12) |
| `geolocation_lng` | Longitud | Número decimal | Misma regla que la latitud (hallazgo 12) |
| `geolocation_city` | Ciudad | Texto | No se usa para el modelo |
| `geolocation_state` | Estado | Texto | No se usa para el modelo |

La tabla tiene 261,831 filas idénticas, que se eliminan (hallazgo 10). 4 códigos postales se quedan sin ningún punto válido (hallazgo 13).

## category_translation

| Columna | Qué contiene | Tipo en Plata | Notas del EDA |
|---|---|---|---|
| `product_category_name` | Nombre de la categoría, en portugués | Texto | Único (hallazgo 7) |
| `product_category_name_english` | Nombre de la categoría, en inglés | Texto | Faltan 2 categorías: `pc_gamer` y `portateis_cozinha_e_preparadores_de_alimentos` (hallazgo 17) |

## Columnas que se agregan en la capa Plata

| Columna | Tabla | Qué indica |
|---|---|---|
| `entregado_sin_fecha` | `orders` | El pedido figura como entregado, pero no tiene fecha de entrega |
| `fecha_envio_inconsistente` | `orders` | Las fechas de envío o entrega están en un orden imposible |
| `precio_atipico` | `order_items` | El precio está entre el 1% más caro |