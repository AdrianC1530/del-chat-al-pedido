*Prueba 0, del 6 de diciembre de 2026, con el primer borrador de la skill. Los números de paso son de ese borrador. Aquí apareció el primer fallo: con un precio que da pérdida, igual redactaba la confirmación.*

**Prueba completada hasta el paso 8, sin crear la orden. El pedido sale completo y con cobertura, pero a $11 con envío incluido se pierde $0.39.**

## 1. Datos extraídos del chat

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Maria Fernanda | ✅ |
| Apellido | Lopez | ✅ |
| Teléfono | 0987654321 | ✅ 10 dígitos, empieza en 09 |
| Cédula | — | opcional, no la dio |
| Provincia | Pichincha | ✅ deducida de Quito |
| Ciudad | Quito | ✅ la dijo el cliente |
| Dirección | Jorge Garces y Diego de Vasquez | ✅ principal y secundaria, sin número |
| Referencia | Casa esquinera verde | ✅ |
| Barrio | Carcelén | ✅ |
| Producto y cantidad | Cepillo para perro x1 | ✅ |
| Precio acordado | $11 con envío incluido, contra entrega | ✅ |

## 2. Datos faltantes
Ninguno, así que no hace falta escribirle al cliente.

## 3. Ciudad validada en Dropi
QUITO (id 802, provincia PICHINCHA) tiene cobertura. La otra coincidencia, Puerto Quito, queda descartada.

## 4. Historial del comprador
Omitido por indicación de la prueba; no hay semáforo.

## 5. Producto
- **CEPILLO MASAJEADOR PARA MASCOTAS** (id 181115), sin variaciones, 200 en stock.
- Precio del proveedor: $6. Precio sugerido: $11, que es el de venta asumido en la prueba.
- Lo elegí porque es el único cepillo de mascotas cuyo sugerido coincide con los $11 del chat. Hay otros dos en el catálogo: "Cepillo pulverizador para mascotas" (sugerido $15) y "Cepillo De Mascotas Secador quita pelusa" (sugerido $9). En un pedido real confirmaría cuál es.

## 6. Cotización contra entrega a Quito

| Transportadora | Servicio | Costo (USD) | Error |
|---|---|---|---|
| **GINTRACOM** (recomendada) | normal | **5.39** | — |
| VELOCES | normal | 5.54 | — |
| LAARCOURIER | normal | 5.75 | — |
| SERVIENTREGA | normal | 6.68 | — |

**Ganancia estimada: 11 − 6 − 5.39 = −$0.39.**

Con el envío dentro de los $11, este pedido da pérdida aun con la transportadora más barata. Para ganar el mínimo de $3 habría que cobrar unos $14.50 en total, o $11 más envío. En un pedido real me detendría aquí hasta que el vendedor decida el precio.

## 7. Mensaje de confirmación para el cliente

> ¡Hola Maria Fernanda! Le confirmo su pedido:
> • Cepillo masajeador para mascotas x1
> • Total a pagar al recibir: $11 (incluye envío)
> • Dirección: Jorge Garces y Diego de Vasquez, casa esquinera verde, Carcelén, Quito
> • Llega en aprox. [días] días hábiles por Gintracom.
> Por favor responda **SÍ** para despacharlo. Tenga el valor exacto listo al recibir. ¡Gracias por su compra!

La cotización de Dropi no devuelve el tiempo de entrega, así que el vendedor debe completar los días; no los inventé. Según la prueba, el cliente respondió SÍ.

## 8. Resumen final

| Campo | Valor |
|---|---|
| Cliente | Maria Fernanda Lopez |
| Teléfono | 0987654321 |
| Ciudad / provincia | QUITO / PICHINCHA |
| Dirección | Jorge Garces y Diego de Vasquez, casa esquinera verde |
| Barrio | Carcelén |
| Producto | CEPILLO MASAJEADOR PARA MASCOTAS (id 181115) |
| Variación | No aplica |
| Cantidad | 1 |
| Precio de venta | $11.00 |
| Envío | $5.39 |
| Transportadora | GINTRACOM, con recaudo |
| Total que paga el cliente | $11.00 |
| Ganancia estimada | **−$0.39** |
| Semáforo | No evaluado (paso 4 omitido) |

No se llamó `create_order` ni se agregó fila a `registro-pedidos.csv`, porque no hay ID de orden.
