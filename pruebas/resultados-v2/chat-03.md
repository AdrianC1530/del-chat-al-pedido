**Se detuvo en:** paso 5, esperando la respuesta de la clienta (dirección incompleta).
**Problemas detectados:** dirección con una sola calle ("calle Bolívar"), sin calle secundaria ni referencia · venta "+ envío": valor a cobrar recalculado con doble cotización y redondeado de $41.61 a $41.75.

---

# Chat 03: Lucía Andrade, Ibarra

## Paso 1. Datos del chat

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Lucía | ✅ |
| Apellido | Andrade | ✅ |
| Teléfono | 0967741230 | ✅ |
| Ciudad | Ibarra | ✅ |
| Dirección | calle Bolívar | ⚠️ falta la calle secundaria (solo una calle) |
| Referencia | — | ⚠️ falta |
| Barrio o sector | — | (opcional, no detiene el pedido) |
| Producto, variación y cantidad | exprimidor (Exprimidor / licuador de frutas RAF) x1 | ✅ (falta confirmar en Dropi) |
| Precio acordado | $35 **+ envío**, contra entrega | ✅ |

## Paso 2. Ciudad
`search_cities("Ibarra")` devolvió 5 registros. El de nombre exacto es **IBARRA, id 774, IMBABURA, cod_dane 201001011005, zip 40**. Los demás son otras localidades (SAN ANTONIO IBARRA / SAN ANTONIO DE IBARRA, VELASCO IBARRA en Guayas) o un registro con otro nombre (SAN MIGUEL DE IBARRA, id 1079, Imbabura, sin zip). Se usa **IBARRA (774)**. Provincia: **IMBABURA**.

## Paso 3. Producto
`list_products("Exprimidor")` → coincidencia clara con la publicación:

| id | Nombre | Precio proveedor | Stock |
|---|---|---|---|
| 80257 | EXPRIMIDOR / LICUADOR DE FRUTAS RAF | USD 18.00 | 100 |

Producto SIMPLE, stock suficiente. Sugerencia: guarda el id **80257**.

## Paso 4. Cotización y ganancia
Acordado "$35 + envío":
1. Cotización con $35 → la más barata: GINTRACOM $6.35.
2. Total provisional $35 + $6.35 = $41.35 → nueva cotización con $41.35:

| Transportadora | Costo (USD) | Servicio | Error |
|---|---|---|---|
| GINTRACOM | 6.61 | normal | — |
| SERVIENTREGA | 6.87 | normal | — |
| LAARCOURIER | 7.50 | normal | — |
| VELOCES | no disponible | normal | La transportadora no está disponible para este envío. |

Recomendada: **GINTRACOM (id 4), $6.61**.

- Valor a cobrar = $35 + $6.61 = $41.61 → **redondeado a $41.75**. Vendedor: la clienta pagará $41.75 (subí $0.14 por redondeo).
- **Ganancia = 41.75 − 18.00 − 6.61 = USD 17.14** ✅.

> Nota de la prueba: cotizando con el valor final ($41.75), GINTRACOM sale $6.62; la ganancia real sería USD 17.13. La dirección cotizada es incompleta ("Calle Bolívar"); conviene recotizar cuando llegue la dirección completa.

## Paso 5. Mensaje para la clienta (copiar al chat)

> ¡Hola Lucía! Para enviarle su exprimidor sin demoras solo me falta: la calle secundaria (la calle que cruza con la Bolívar cerca de su casa) y una referencia de su casa (por ejemplo "frente a la tienda X" o el color de la casa). ¡Gracias!

**Detenido aquí:** espero a que el vendedor pegue la respuesta de la clienta. Con ella se completa el paso 1, se recotiza (paso 4) y se sigue con los pasos 6 y 7.
