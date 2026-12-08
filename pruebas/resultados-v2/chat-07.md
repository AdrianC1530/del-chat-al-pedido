**Se detuvo en:** paso 4: la ganancia sale negativa (USD −3.31). Por regla, no se le escribe al cliente y se le pregunta al vendedor qué hacer.
**Problemas detectados:** precio regateado a $12 con envío incluido, por debajo del costo (proveedor $9.50 + envío $5.81). El producto en Dropi se llama "AFEITADORA PREMIUN" (con error de tipeo). Los datos del cliente están completos.

---

# Chat 07: Marco Salazar, afeitadora Premium

## 1. Datos extraídos del chat

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Marco | ✅ |
| Apellido | Salazar | ✅ |
| Teléfono | 0983345521 | ✅ |
| Ciudad | Ambato | ✅ |
| Dirección | Av. Cevallos y Montalvo | ✅ |
| Referencia | Junto al Banco Pichincha | ✅ |
| Barrio o sector | (no indicado) | opcional |
| Producto, variación y cantidad | Afeitadora Premium, x1 | ✅ |
| Precio acordado | $12 **con envío incluido** (el vendedor pidió $15 y aceptó la contraoferta) | ✅ (revisar ganancia) |

## 2. Validación de la ciudad

`search_cities("Ambato")` → **id 847, AMBATO**, provincia Tungurahua (department_id 49), cod_dane 20100101901, zip 42. El otro resultado (1410 SANTA ROSA (AMBATO)) es una parroquia distinta y se descarta. ✅

## 3. Producto

`list_products(search="afeitadora", get_stock=true, page_size=20)` devolvió 18 resultados. Los 3 más cercanos:

| id | Nombre | Precio proveedor | Stock |
|---|---|---|---|
| 200248 | AFEITADORA PREMIUN | USD 9.50 | 95 |
| 113758 | AFEITADORA 3 EN 1 PROFESIONAL | USD 15.50 | 140 |
| 62374 | AFEITADORA PERFILADORA | USD 9.00 | 160 |

**Como vendedor de prueba elijo el 200248 "AFEITADORA PREMIUN"**: es la "Afeitadora Premium" del anuncio, con el error de tipeo de Dropi. Es SIMPLE y tiene stock. Sugerencia: guarde el id 200248 para la próxima venta.

## 4. Cotización y ganancia

Envío incluido → valor a cobrar = **$12.00**.

| Transportadora | Costo | Servicio | Error |
|---|---|---|---|
| LAARCOURIER | **5.81** | normal | — |
| SERVIENTREGA | 6.70 | normal | — |
| GINTRACOM | — | — | no disponible (no aparece en la cotización) |
| VELOCES | — | — | no disponible (no aparece en la cotización) |

Más barata: **LAARCOURIER, USD 5.81**.

**Ganancia = 12.00 − 9.50 − 5.81 = USD −3.31** ❌

### Precio mínimo para ganar USD 3

Se cotizó con valores más altos (envío incluido, Laarcourier):

| Valor a cobrar | Envío Laarcourier | Ganancia |
|---|---|---|
| $12.00 | 5.81 | −3.31 |
| $18.50 | 6.18 | 2.82 |
| **$18.75** | **6.20** | **3.05** |

**Precio mínimo con envío incluido: $18.75.**

### Mensaje para el vendedor (aquí se detiene el flujo; no se le escribe al cliente)

> ⚠️ **Este pedido deja pérdida.** Con $12 y envío incluido:
> $12.00 − $9.50 (proveedor) − $5.81 (envío Laarcourier a Ambato) = **−$3.31**.
>
> Para ganar al menos $3, el cliente tendría que pagar **$18.75 con envío incluido**.
>
> ¿Qué hacemos?
> 1. Proponerle al cliente $18.75 (o $19) con envío incluido.
> 2. Cancelar la venta.
> 3. Despacharlo igual asumiendo la pérdida de $3.31.

## 5 a 8

No se llegó. Con ganancia negativa, la skill no le escribe al cliente hasta que el vendedor decida.

Paso 6 omitido en la prueba (teléfono ficticio).
