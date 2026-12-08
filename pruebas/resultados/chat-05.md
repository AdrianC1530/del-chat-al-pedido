**Se detuvo en:** paso 2, porque falta el barrio (el skill lo lista como dato requerido; la cédula es el único dato marcado como opcional).
**Problemas detectados:** ciudad mal escrita ("Riobamaba", que se corrigió a Riobamba). Falta el barrio. La provincia no venía (se dedujo Chimborazo). La referencia "al lado de la panadería" es algo genérica, pero existe y viene con el color y los pisos de la casa.

---

# Chat 05: Jorge Guamán, Limpiador a vapor portátil

## 1. Datos extraídos

| Dato | Valor | Estado |
|---|---|---|
| Nombre | Jorge | ✅ |
| Apellido | Guamán | ✅ |
| Teléfono | 0981127743 | ✅ |
| Cédula (opcional) | (no la dio) | opcional |
| Provincia | Chimborazo (deducida de Riobamba) | ✅ |
| Ciudad | Riobamba (el cliente escribió "Riobamaba"; se corrige y se valida en el paso 3) | ✅ corregida |
| Dirección | Av. Daniel León Borja y Duchicela | ✅ |
| Referencia | Casa blanca de 2 pisos al lado de la panadería | ✅ |
| Barrio | – | ⚠️ falta |
| Producto, variación y cantidad | Limpiador a vapor portátil x1 | ✅ |
| Precio acordado | USD 50 + envío, pago contra entrega | ✅ |

## 2. Mensaje para pedir lo que falta

> ¡Hola Jorge! Para enviarle su limpiador a vapor sin demoras solo me falta el nombre de su barrio. ¡Gracias!

El skill se detiene aquí y espera a que el vendedor pegue la respuesta del cliente. Los pasos 3 a 8 no se ejecutaron.

Paso 4 omitido en la prueba (teléfono ficticio). En este chat, de todas formas, no se llegó a ese paso.

### Observación de la prueba
- Estas consultas se hicieron aparte para diagnóstico y no forman parte de la corrida. `search_cities("Riobamaba")` devuelve 0 resultados, y `search_cities("Riobamba")` devuelve **RIOBAMBA, id 842, depto 48 = CHIMBORAZO**. La corrección del tipeo es segura.
- El skill no aclara si el barrio es obligatorio. Si es opcional, este chat pasaría directo al paso 3, porque el resto de los datos están completos.
