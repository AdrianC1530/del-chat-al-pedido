**Se detuvo en:** paso 8, antes de `create_order` (se asumió que el cliente respondió SÍ; la prueba no crea órdenes).
**Problemas detectados:** ciudad mal escrita ("Riobamaba" → RIOBAMBA, sin resultados con la grafía original) · producto ambiguo (3 limpiadores a vapor; elegí yo como vendedor de prueba) · venta "+ envío": valor recalculado y redondeado de $57.23 a $57.25.

---

# Chat 05: Jorge Guamán, Riobamba

## Paso 1. Datos del chat

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Jorge | ✅ |
| Apellido | Guamán | ✅ |
| Teléfono | 0981127743 | ✅ |
| Ciudad | Riobamaba | ❓ mal escrita (se corrige en el paso 2) |
| Dirección | Av. Daniel León Borja y Duchicela | ✅ |
| Referencia | casa blanca de 2 pisos al lado de la panadería | ✅ |
| Barrio o sector | — | (opcional, no detiene el pedido) |
| Producto, variación y cantidad | Limpiador a vapor portátil x1 | ✅ (falta confirmar en Dropi) |
| Precio acordado | $50 **+ envío**, paga al recibir | ✅ |

## Paso 2. Ciudad
- `search_cities("Riobamaba")` → 0 resultados.
- Corrección: `search_cities("Riobamba")` → **RIOBAMBA, id 842, CHIMBORAZO, cod_dane 201001008001, zip 43**.

**Corrección:** "Riobamaba" → **RIOBAMBA**. Provincia: **CHIMBORAZO**.

## Paso 3. Producto
`list_products("vapor")` trajo 3 limpiadores a vapor:

| id | Nombre | Precio proveedor | Stock |
|---|---|---|---|
| 128266 | Limpiadora a vapor portable | USD 30.00 | 50 |
| 142727 | LIMPIADOR A VAPOR VIRAL | USD 23.50 | 116 |
| 187178 | LIMPIADOR A VAPOR 2500W, ALTA PRESIÓN | USD 20.75 | 108 |

Pregunta al vendedor: *¿Cuál de estos es el que publicaste?* → **Como vendedor de prueba elegí 128266** (es el único "portable/portátil", como dice la publicación). Producto SIMPLE, stock 50. Sugerencia: guarda el id **128266**.

## Paso 4. Cotización y ganancia
Acordado "$50 + envío":
1. Cotización con $50 → la más barata: GINTRACOM $6.95.
2. Total provisional $50 + $6.95 = $56.95 → nueva cotización con $56.95:

| Transportadora | Costo (USD) | Servicio | Error |
|---|---|---|---|
| GINTRACOM | 7.23 | normal | — |
| SERVIENTREGA | 7.63 | normal | — |
| LAARCOURIER | 8.39 | normal | — |
| VELOCES | no disponible | normal | La transportadora no está disponible para este envío. |

Recomendada: **GINTRACOM (id 4), $7.23**.

- Valor a cobrar = $50 + $7.23 = $57.23 → **redondeado a $57.25**. Vendedor: el cliente pagará $57.25 (subí $0.02 por redondeo).
- **Ganancia = 57.25 − 30.00 − 7.23 = USD 20.02** ✅.

> Nota de la prueba: cotizando con el valor final ($57.25), GINTRACOM sale $7.25; la ganancia real sería USD 20.00.

## Paso 5. Datos faltantes
No falta nada del cliente (la ciudad mal escrita se resolvió con Dropi). No se envía mensaje de solicitud.

## Paso 6. Historial del comprador
Paso 6 omitido en la prueba (teléfono ficticio). Semáforo: no evaluado.

## Paso 7. Mensaje de confirmación para el cliente

> ¡Hola Jorge! Le confirmo su pedido:
> • Limpiador a vapor portátil x1
> • Total a pagar al recibir: $57.25 (incluye envío)
> • Dirección: Av. Daniel León Borja y Duchicela, casa blanca de 2 pisos al lado de la panadería, Riobamba
> • Llega en aprox. [días] días hábiles.
> Por favor responda **SÍ** para despacharlo. Tenga el valor exacto listo al recibir. ¡Gracias por su compra!

(Vendedor: completa [días]; la cotización de Dropi no trae el tiempo de entrega.)

*Prueba: se asume que el cliente respondió SÍ.*

## Paso 8. Resumen final

| Campo | Valor |
|---|---|
| Cliente | Jorge Guamán |
| Teléfono | 0981127743 |
| Ciudad / provincia | RIOBAMBA (id 842) / CHIMBORAZO |
| Dirección | Av. Daniel León Borja y Duchicela |
| Referencia | casa blanca de 2 pisos al lado de la panadería |
| Barrio | — (se usa el nombre de la ciudad) |
| Producto (id) | Limpiadora a vapor portable (128266) |
| Variación | — (producto simple) |
| Cantidad | 1 |
| Valor a cobrar | USD 57.25 |
| Envío | USD 7.23 |
| Transportadora | GINTRACOM (id 4) |
| Ganancia | USD 20.02 |
| Semáforo | no evaluado (paso 6 omitido en la prueba) |

**"¿Creo el pedido en Dropi? Responde CONFIRMAR."**

Payload que se enviaría a `create_order` (NO enviado en la prueba):

```json
{
  "name": "Jorge",
  "surname": "Guamán",
  "phone": "0981127743",
  "dir": "Av. Daniel León Borja y Duchicela, casa blanca de 2 pisos al lado de la panadería",
  "state": "CHIMBORAZO",
  "city": "RIOBAMBA",
  "colonia": "RIOBAMBA",
  "rate_type": "CON RECAUDO",
  "products": [
    { "id": 128266, "price": 57.25, "quantity": 1 }
  ],
  "distribution_company_id": 4,
  "notes": "Referencia: casa blanca de 2 pisos al lado de la panadería. Confirmado por el cliente por chat"
}
```

## Paso 9. Registro
No se agrega fila definitiva: la orden no se creó en la prueba. Fila que se agregaría:

| fecha | ID orden | ciudad | problemas detectados y corregidos | semáforo | transportadora | ganancia estimada |
|---|---|---|---|---|---|---|
| 2026-12-07 | (pendiente) | RIOBAMBA | ciudad mal escrita corregida; producto ambiguo (3 candidatos); total "+ envío" recalculado y redondeado | no evaluado | GINTRACOM | 20.02 |
