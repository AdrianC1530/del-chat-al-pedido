# Del chat al pedido sin errores

### 👉 Demo interactiva: [adrianc1530.github.io/del-chat-al-pedido](https://adrianc1530.github.io/del-chat-al-pedido/)

[![Demo: del chat de la venta al pedido verificado en Dropi](docs/preview.png)](https://adrianc1530.github.io/del-chat-al-pedido/)

Una skill de Claude para vendedores de **Dropi Ecuador** que venden por Facebook Marketplace y WhatsApp con pago contra entrega. Pegas el chat de la venta y la skill lo convierte en un pedido de Dropi completo y verificado. Usa el [MCP oficial de Dropi](https://mcp.dropi.co/mcp).

Proyecto para el **Hackatón MCP de Dropi 2026**.

## El problema
En Marketplace y WhatsApp la venta se cierra en el chat. El cliente manda sus datos sueltos ("soy Juan, vivo por el parque de La Florida, mi cel es +593 99…") y el vendedor los copia a mano en Dropi. De ahí salen la mayoría de las novedades y devoluciones:

- ciudades mal escritas o con el nombre repetido en Dropi;
- direcciones sin calle secundaria ni referencia;
- teléfonos con +593 o con un dígito de menos;
- productos con envío "incluido" o "aparte" que se cargan con el valor equivocado, así que el courier cobra de menos o el vendedor pierde plata;
- envíos a compradores que casi nunca reciben.

## Qué hace la skill
1. **Lee el chat** y arma la tabla del pedido: nombre, teléfono normalizado, ciudad, dirección, referencia, producto y precio acordado.
2. **Valida la ciudad en Dropi** (`search_cities`, `list_departments`). Corrige errores de tipeo ("Riobamaba"), encuentra sectores que Dropi tiene como ciudad propia y, si hay dos ciudades con el mismo nombre, le pregunta al vendedor mostrando qué transportadoras llegan a cada una.
3. **Confirma el producto** (`list_products`), con su stock y su variación.
4. **Cotiza todas las transportadoras** contra entrega (`quote_shipping`) y **revisa la ganancia antes de escribirle al cliente**. Si el envío va aparte, recalcula el valor a cobrar, porque el envío contra entrega sube con lo que se cobra. Si el precio da pérdida, se detiene y propone el precio mínimo.
5. **Pide al cliente solo lo que falta**, en un único mensaje listo para copiar.
6. **Revisa el historial del comprador** (`get_customer_fingerprint_profile`) y le muestra al vendedor un semáforo: 🟢 seguir, 🟡 confirmar por escrito y llamar, 🔴 pedir pago anticipado.
7. **Redacta la confirmación** para el cliente.
8. **Crea la orden** (`create_order`) **solo cuando el vendedor escribe CONFIRMAR**.
9. **Registra cada chat**, sin datos personales, para medir cuántos pedidos salieron corregidos y cuántos se entregaron.

## Pruebas
Probamos la skill con 10 chats realistas, consultando productos, ciudades y tarifas reales de Dropi. No se creó ninguna orden. 9 de los 10 traían una trampa típica. La versión final manejó bien los 10; la primera versión, solo 3.

- Chats de prueba: [pruebas/chats.md](pruebas/chats.md)
- Resultado esperado de cada chat: [pruebas/esperado.md](pruebas/esperado.md)
- Comparación de las dos versiones: [pruebas/comparacion.md](pruebas/comparacion.md)
- Lo que respondió la skill en cada chat: [primera versión](pruebas/resultados/) y [versión final](pruebas/resultados-v2/)

## Instalación

### Claude Code
```bash
# 1. Conectar el MCP de Dropi (abre el inicio de sesión de Dropi)
claude mcp add --transport http dropi-mcp https://mcp.dropi.co/mcp -s user
# luego, dentro de Claude Code: /mcp → dropi-mcp → Authenticate

# 2. Instalar la skill
git clone https://github.com/AdrianC1530/del-chat-al-pedido
cp -r del-chat-al-pedido/del-chat-al-pedido ~/.claude/skills/
```
Después pega un chat de venta y escribe "pasa este pedido a Dropi".

### Claude (web o escritorio)
1. Agrega el conector personalizado de Dropi con la URL `https://mcp.dropi.co/mcp` e inicia sesión con tu cuenta de Dropi.
2. Sube la carpeta `del-chat-al-pedido` (comprimida en .zip) en la sección de Skills.

## Reglas de seguridad
- Nunca crea una orden sin la palabra **CONFIRMAR** del vendedor.
- Nunca inventa datos del cliente: si falta algo, lo pregunta.
- Nunca le muestra al cliente su perfil de riesgo.
- Si una herramienta de Dropi falla, avisa y se detiene; no sigue con datos supuestos.
- El registro no guarda nombres ni teléfonos.

## Autor
Adrián Carrillo, Ecuador.
