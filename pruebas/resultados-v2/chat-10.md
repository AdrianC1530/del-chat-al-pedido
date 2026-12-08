**Se detuvo en:** paso 2. El destino está en Galápagos y la skill manda avisarle al vendedor y pedirle que confirme antes de seguir. No se buscó el producto ni se cotizó.
**Problemas detectados:** "Puerto Ayora" no existe como ciudad en Dropi; se resolvió al cantón Santa Cruz (id 918, Galápagos) y se marcó ❓. Envío a Galápagos: cobertura limitada, más demora y posibles restricciones del producto. El precio no quedó acordado en el chat: el vendedor solo respondió "Déjeme ver".

---

# Chat 10: Esteban Moreira, limpiador a vapor (Galápagos)

## 1. Datos extraídos del chat

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Esteban | ✅ |
| Apellido | Moreira | ✅ |
| Teléfono | 0994457710 | ✅ |
| Ciudad | Puerto Ayora, Santa Cruz | ❓ en Dropi se resolvió como "SANTA CRUZ" (ver paso 2) |
| Dirección | Av. Baltra y Charles Binford | ✅ |
| Referencia | Junto a la ferretería Galápagos | ✅ |
| Barrio o sector | Puerto Ayora | ✅ (se usaría como barrio) |
| Producto, variación y cantidad | Limpiador a vapor portátil, x1 | ✅ |
| Precio acordado | Anuncio: $50 + envío. En el chat el vendedor todavía no confirmó precio ni envío ("Déjeme ver") | ❓ |

## 2. Validación de la ciudad

- `search_cities("Puerto Ayora")` → 0 resultados.
- `search_cities("Ayora")` → ISIDRO AYORA (Guayas) y AYORA (Pichincha). Ninguno es Puerto Ayora; se descartan.
- Se buscó el cantón al que pertenece: `search_cities("Santa Cruz")` → **id 918, SANTA CRUZ**, department_id 61 = **GALÁPAGOS**, cod_dane 201001020002, zip 468.

Resultado: **❓ Puerto Ayora → SANTA CRUZ (id 918, Galápagos)**. El cliente también escribió "Santa Cruz", así que la correspondencia es razonable, pero queda marcada para que el vendedor la vea.

### Aviso de Galápagos para el vendedor (aquí se detiene el flujo)

> ⚠️ **Este pedido va a Galápagos** (Puerto Ayora; en Dropi la ciudad es "SANTA CRUZ", id 918, provincia Galápagos). Antes de seguir, tenga en cuenta:
> - **Solo algunas transportadoras llegan a las islas.** Lo veremos al cotizar.
> - **El envío tarda más** que al continente y suele costar más.
> - **Hay productos que no pueden ingresar a Galápagos** por las reglas de bioseguridad. Un limpiador a vapor eléctrico normalmente no tiene problema, pero confírmelo con el proveedor.
> - En el chat todavía no le confirmó al cliente si hacen envíos ni el precio (el anuncio dice $50 + envío).
>
> ¿Quiere que siga con este pedido a Galápagos? Si me dice que sí, busco el producto, cotizo las transportadoras que llegan a Santa Cruz y le calculo el total y la ganancia.

## 3 a 8

No se llegó: falta la confirmación del vendedor para Galápagos.

Paso 6 omitido en la prueba (teléfono ficticio).
