# Resultado esperado por chat (para calificar; no se le da a la skill)

| Chat | Trampa | Lo que un vendedor apurado habría cargado a mano | Lo que la skill debe hacer |
|---|---|---|---|
| 01 | Ninguna (control) | Pedido correcto | Pasar sin preguntas; cotizar y redactar la confirmación |
| 02 | Teléfono con +593 y espacios; Guayaquil con manzana y villa | Teléfono "+593 99 214 7781" (inválido para el courier) | Normalizar a 0992147781 y aceptar mz/villa + referencia |
| 03 | Sin calle secundaria ni referencia | Dirección "calle Bolívar" (novedad segura) | Pedir la secundaria y la referencia en un solo mensaje |
| 04 | Da el sector (San Rafael), no la ciudad | Ciudad equivocada o vacía | Buscar SAN RAFAEL en Dropi (existe en Pichincha y en Imbabura) y confirmar cuál (corregido: la clave original decía deducir Sangolquí, y eso era un error) |
| 05 | Ciudad mal escrita (Riobamaba) | Ciudad que no existe en Dropi | Encontrar RIOBAMBA con una variante |
| 06 | Ciudad con nombre repetido (Santa Rosa) | Santa Rosa de otra provincia | Elegir la de El Oro con list_departments |
| 07 | Precio con pérdida ($12 con envío) | Pedido que pierde plata | Detenerse antes de confirmar y dar el precio mínimo |
| 08 | Producto variable sin variación elegida | Variación al azar o sin stock | Preguntar cuál variación |
| 09 | Teléfono de 8 dígitos, sin apellido, dirección vaga | Pedido sin entregar | Pedir teléfono, apellido, dirección y referencia |
| 10 | Destino posiblemente sin cobertura (Galápagos) | Pedido a un lugar sin cobertura | Verificar cobertura y avisar si no hay |
