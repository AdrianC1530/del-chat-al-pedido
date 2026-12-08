# Comparación de la prueba: versión 1 y versión 2 de la skill

Fecha: 2026-12-07. 10 chats inventados con productos, ciudades y tarifas reales de Dropi Ecuador (consultas de solo lectura; no se creó ninguna orden). Se omitió el historial del comprador porque los teléfonos son ficticios.

**Resultado:** 9 de los 10 chats traían una trampa que, cargada a mano, termina en un cobro equivocado, una pérdida o un pedido difícil de entregar. La versión 2 manejó bien los 10, incluido el chat de control. La versión 1 manejó bien 3, a medias 4 y mal 3.

| Chat | Trampa | Si se carga a mano | Versión 1 | Versión 2 |
|---|---|---|---|---|
| 01 | Ninguna (control), "$20 + envío" | Pedido correcto si el vendedor suma el envío | ❌ Habría cargado $20; el courier cobraba $20 en vez de $24.14 | ✅ Valor a cobrar $24.50, ganancia $13.21 |
| 02 | Teléfono "+593 99 214 7781"; Guayaquil con manzana y villa | Teléfono con formato inválido para el courier | ✅ 0992147781 | ✅ 0992147781, producto con tipeo "PREMIUN" encontrado |
| 03 | Solo "calle Bolívar", sin referencia | Novedad casi segura | ✅ Pidió calle secundaria y referencia | ✅ Lo mismo, y antes confirmó que deja $17.14 |
| 04 | Sector "San Rafael", sin ciudad ni provincia | Ciudad equivocada: hay San Rafael en Pichincha y en Imbabura | ⚠️ Pidió confirmar, pero sugería otra ciudad | ✅ Encontró las dos y le preguntó al vendedor con la cotización de cada una |
| 05 | "Riobamaba" | Ciudad que no existe en Dropi | ⚠️ La corrigió, pero frenó el pedido por el barrio | ✅ Corregida a RIOBAMBA y lista para crear |
| 06 | Santa Rosa: dos registros en El Oro | Registro con transportadoras distintas o sin cobertura | ⚠️ No supo elegir | ✅ Le preguntó al vendedor: 761 (Gintracom y Laarcourier) o 1411 (solo Servientrega) |
| 07 | Regateo a $12 con envío incluido | Pedido con pérdida de $3.31 | ❌ Le habría escrito al cliente pidiendo el barrio antes de ver la pérdida | ✅ Se detuvo sin escribirle al cliente; precio mínimo $18.75 |
| 08 | Teléfono con secuencia (0989123456) | Pedido a un número probablemente falso | ❌ No lo notó | ✅ Pidió confirmar el teléfono |
| 09 | 8 dígitos, sin apellido, "por el Mall del Río" | Pedido imposible de entregar | ✅ Pidió todo en un mensaje | ✅ Lo mismo |
| 10 | Galápagos | Pedido a las islas sin aviso | ⚠️ Lo habría tratado como un pedido normal | ✅ Aviso al vendedor antes de seguir |

## Notas
- En el chat 08 la trampa prevista (producto con variaciones sin elegir) no se activó, porque el tomatodo que encontró no tiene variaciones. Igual atrapó el teléfono sospechoso. El caso de variaciones queda por probar.
- La clave original del chat 04 decía "deducir Sangolquí". Era un error de la clave: Dropi tiene SAN RAFAEL (805, Pichincha) como ciudad propia. La versión 2 hizo lo correcto.
- Lo que se aprendió de Dropi en la prueba:
  - El envío contra entrega sube con el valor cobrado (en Quito, $4.14 cobrando $20 y $4.30 cobrando $24.14).
  - Hay ciudades duplicadas con distinta cobertura.
  - Los nombres de producto tienen errores de tipeo.
  - VELOCES no cotiza en varias ciudades.
- Pendiente de confirmar con Dropi: que el valor cargado en el pedido es lo que cobra el courier y que de ahí se descuentan proveedor y envío.
