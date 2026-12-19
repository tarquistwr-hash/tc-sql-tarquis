# Justificación de la normalización (1NF, 2NF y 3NF)

Modelo de datos de un e-commerce de electrónica de seguridad (videovigilancia, alarmas, sensores, control de accesos, cerraduras inteligentes, redes y accesorios).

Diagrama: [`er_diagram.png`](./er_diagram.png)

## Resumen del modelo

| Tabla | Clave primaria | Claves foráneas | Qué representa |
|---|---|---|---|
| `customers` | `customer_id` | — | Clientes |
| `categories` | `category_id` | — | Categorías de producto |
| `products` | `product_id` | `category_id` → `categories` | Catálogo |
| `orders` | `order_id` | `customer_id` → `customers` | Pedidos (cabecera) |
| `order_items` | `order_item_id` | `order_id` → `orders`, `product_id` → `products` | Líneas de pedido |
| `payments` | `payment_id` | `order_id` → `orders` | Pago de cada pedido |
| `reviews` | `review_id` | `order_item_id` → `order_items` | Valoraciones de productos comprados |

Relaciones:

- 1 categoría → N productos
- 1 cliente → N pedidos
- 1 pedido → N líneas de pedido
- 1 producto → N líneas de pedido
- 1 pedido → 1 pago
- 1 línea de pedido → 0 o 1 valoración

La relación entre pedidos y productos es **N:M** (un pedido tiene varios productos y un producto aparece en muchos pedidos). Por eso se resuelve con la tabla intermedia `order_items`, que tiene una fila por cada producto distinto de cada pedido.

---

## 1NF — Primera forma normal

**Regla:** cada columna guarda un único valor (atómico) y no hay grupos repetidos.

**Cómo se cumple:**

- El nombre del cliente se separa en `first_name` y `last_name`, para poder ordenar o filtrar por cada parte sin trocear texto.
- Los productos de un pedido no se guardan como lista (`"10, 22, 35"`) ni en columnas repetidas (`product_1`, `product_2`…). Cada producto es una fila en `order_items`.
- Las cantidades no se representan repitiendo filas: 2 unidades del mismo producto son una sola fila con `quantity = 2`.

---

## 2NF — Segunda forma normal

**Regla:** cumple 1NF y, si la clave primaria es compuesta (varias columnas), ningún atributo depende solo de una parte de ella.

**Cómo se cumple:** todas las tablas tienen una clave primaria de **una sola columna** (`customer_id`, `order_item_id`…). Sin claves compuestas, no puede haber dependencias parciales.

Ejemplo de lo que se evita: si `order_items` usara como clave `(order_id, product_id)` y además guardara `product_name`, ese nombre dependería solo de `product_id` (una parte de la clave), y se violaría la 2NF. En este modelo `order_items` no guarda ningún dato propio del producto: solo la FK `product_id` y los datos de la línea (`quantity`, `unit_price`, `discount_pct`).

Se usa una clave propia `order_item_id` en vez de la compuesta para que `reviews` pueda apuntar a una línea con una sola columna.

---

## 3NF — Tercera forma normal

**Regla:** cumple 2NF y ninguna columna que no es clave depende de otra columna que tampoco es clave (no hay dependencias transitivas).

**Cómo se cumple:**

- `products` guarda `category_id`, no `category_name`. El nombre de la categoría depende de la categoría, no del producto, así que está solo en `categories`.
- `orders` guarda `customer_id`, no datos del cliente (nombre, email). Se obtienen con un `JOIN`.
- `reviews` guarda solo `order_item_id`. El cliente y el producto valorados se obtienen siguiendo las claves (`order_items` → `orders` → `customers` y `order_items` → `products`), en lugar de repetirlos.
- El margen de un producto (`price - cost`) no se guarda: se calcula en las consultas. Guardarlo crearía un dato que depende de otras dos columnas no clave.

---

## Respuestas a las preguntas de diseño de la guía

### ¿Por qué `unit_price` está en `order_items` y no se lee de `products.price`?

Porque son datos distintos:

- `products.price` es el precio **actual** del catálogo y puede cambiar.
- `order_items.unit_price` es el precio **al que se vendió** en ese pedido.

Si los pedidos leyeran `products.price`, una subida de precio cambiaría los ingresos de todas las ventas pasadas. Guardar el precio en la línea hace que el registro de una venta no cambie una vez realizada. No es una redundancia: `unit_price` depende de la línea de pedido (y de la fecha de la venta), no del producto.

### ¿Por qué `country` está en `customers` y no en una tabla `countries` aparte?

Porque una tabla `countries` solo guardaría el nombre del país, sin más atributos. No eliminaría ninguna repetición útil y obligaría a hacer un `JOIN` adicional en cada consulta geográfica.

Tampoco hay una dependencia transitiva estricta entre `city` y `country`: el nombre de una ciudad no identifica un único país (existen ciudades con el mismo nombre en países distintos), así que `country` depende del cliente y no de `city`.

Si en el futuro se necesitaran datos propios de cada país (moneda, IVA, zona de envío), entonces sí estaría justificada una tabla `countries`.

### Si `orders` guardara `customer_name` además de `customer_id`, ¿qué forma normal se violaría?

La **3NF**. El nombre depende del cliente, no del pedido: `order_id` → `customer_id` → `customer_name` es una dependencia transitiva.

Consecuencia práctica: si un cliente cambia su nombre y no se actualizan todos sus pedidos, el mismo `customer_id` aparecería con nombres distintos y la base de datos se contradiría. Guardando solo `customer_id`, el nombre existe en un único sitio (`customers`).

---

## Otras decisiones de diseño

- **Dirección de envío en `orders`** (`shipping_address`, `shipping_city`, `shipping_country`): no es una copia de la dirección del cliente, sino un dato del pedido. Un cliente puede enviar cada pedido a un sitio distinto, y la dirección usada debe conservarse aunque el cliente cambie la suya.
- **`payments.amount`**: no es una repetición de la suma de las líneas del pedido. Es el importe **efectivamente cobrado**, que puede no coincidir con lo vendido si hay pagos fallidos, pendientes o reembolsos. Comparar ambos valores permite detectar incidencias de cobro.
- **Fechas de envío y entrega admiten valores vacíos**: un pedido pendiente aún no tiene `shipped_date` ni `delivered_date`.
- **Claves en BigQuery**: BigQuery permite declarar claves primarias y foráneas, pero no las hace cumplir (no impide insertar una FK que apunte a un registro inexistente). La integridad referencial se garantiza en la generación de datos y se verifica con consultas.
