**Se detuvo en:** paso 5. El teléfono 0989123456 es una secuencia obvia (❓) y se le pide al cliente que lo confirme. Queda esperando su respuesta.
**Problemas detectados:** teléfono sospechoso (0989123456 aparece en la lista de secuencias de la skill). No existe en Dropi un "tomatodo motivacional": se eligió el "Tomatodo 2 Litros". Se calculó el total con envío porque el precio es "$15 + envío". La dirección y la referencia están completas.

---

# Chat 08: Valeria Cedeño, tomatodo de 2 litros

## 1. Datos extraídos del chat

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Valeria | ✅ |
| Apellido | Cedeño | ✅ |
| Teléfono | 0989123456 | ❓ parece una secuencia; hay que confirmarlo |
| Ciudad | Manta | ✅ |
| Dirección | Calle J-3 y avenida 24 | ✅ |
| Referencia | Casa amarilla esquinera | ✅ |
| Barrio o sector | Jocay | ✅ |
| Producto, variación y cantidad | Tomatodo motivacional 2 litros, x1 | ✅ |
| Precio acordado | $15 **+ envío**, contra entrega | ✅ |

## 2. Validación de la ciudad

`search_cities("Manta")` → **id 666, MANTA**, provincia Manabí (department_id 41), cod_dane 201001014001, zip 13. Se descartan IMANTAG (Imbabura) y ROCAFUERTE MANTA. ✅

## 3. Producto

- `list_products(search="motivacional")` → solo "Kit de 5 Libros Motivacionales para Niña" (no es el producto).
- `list_products(search="tomatodo", page_size=20)` y `list_products(search="2 litros")` → candidatos:

| id | Nombre | Precio proveedor | Stock |
|---|---|---|---|
| 91346 | Tomatodo 2 Litros | USD 5.00 | 100 |
| 180105 | TOMATODO DEPORTIVO 2000 ML | USD 5.55 | 53 |

**Como vendedor de prueba elijo el 91346 "Tomatodo 2 Litros"**: el nombre es el más cercano y no hay ninguno llamado "motivacional". Es SIMPLE y tiene stock. Sugerencia: confirme que es el mismo tomatodo de su anuncio y guarde el id 91346.

## 4. Cotización y ganancia

"$15 + envío": se cotizó con $15, se volvió a cotizar con el total y se confirmó con el valor redondeado.

| Transportadora | Con $15 | Con $20.55 | Con $21.00 (final) | Servicio | Error |
|---|---|---|---|---|---|
| GINTRACOM | 5.55 | 5.76 | **5.79** | normal | — |
| LAARCOURIER | 5.98 | 6.30 | 6.32 | normal | — |
| SERVIENTREGA | 6.74 | 6.83 | 6.83 | normal | — |
| VELOCES | — | — | — | normal | no disponible para este envío |

- Total: $15 + $5.76 = $20.76 → **redondeado a $21.00** (aviso al vendedor: el cliente paga $21.00 con envío)
- Recomendada: **GINTRACOM, USD 5.79**
- **Ganancia = 21.00 − 5.00 − 5.79 = USD 10.21** ✅

## 5. Mensaje para el cliente (listo para copiar)

> ¡Hola Valeria! Para enviarle su pedido sin demoras solo necesito confirmar su número de celular: ¿es el 0989123456? Si es otro, por favor escríbamelo completo (10 dígitos). ¡Gracias!

**Aquí se detiene el flujo** hasta que el vendedor pegue la respuesta de la clienta.

## 6. Historial del comprador

Paso 6 omitido en la prueba (teléfono ficticio).
