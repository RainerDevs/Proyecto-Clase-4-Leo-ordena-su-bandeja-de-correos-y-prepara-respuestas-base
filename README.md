# Proyecto-Clase-4-Leo-ordena-su-bandeja-de-correos-y-prepara-respuestas-base
# Clase 4 · Leo ordena su bandeja de correos y prepara respuestas base

---
## Descripción del proyecto

En este proyecto usé un asistente de IA generativa(ChatGPT) para ayudar a Leo, quien trabaja en atención a clientes de una tienda en línea de artículos para el hogar, a dejar de contestar uno por uno desde cero los correos de su bandeja. Con 10 correos de ejemplo y las políticas de la tienda diseñé un proceso de cinco pasos y, en cada uno, identifiqué qué tipo de tarea le pedí a la IA: resumir, extraer, clasificar o redactar.

El resultado es: (1) el proceso paso a paso, (2) una clasificación de los 10 correos con categoría, urgencia y razón, (3) una respuesta base por categoría con huecos entre corchetes para lo que la IA no puede saber, (4) la lista de correos que debe atender una persona y por qué, y (5) una revisión de las respuestas contra las políticas, con los errores que encontré y corregí.

Lo más importante que aprendí es que la IA ayuda mucho a ordenar y redactar, pero no sabe el estatus real de un pedido ni puede decidir excepciones, por eso esas partes quedan entre corchetes o pasan a una persona.

---

## 1. Mi proceso

| Paso | Qué le pedí al asistente | Tipo de tarea | Por qué es ese tipo |
|---|---|---|---|
| 1 | Condensar las políticas en una lista corta de reglas y plazos (qué se puede hacer, en cuántos días, quién lo atiende). | **Resumir** | Las políticas son varios párrafos y necesitaba una versión corta para consultarla mientras clasificaba y redactaba. |
| 2 | Sacar de cada correo: nombre, número de pedido, fecha de compra o de recepción, ciudad, qué pide y si trae adjuntos. | **Extraer** | Son datos que ya están escritos en el correo; solo hay que sacarlos, sin interpretarlos. |
| 3 | Proponer entre 3 y 6 categorías, poner cada correo en una con su urgencia y una razón de una frase, y marcar los que caben en más de una. | **Clasificar** | Es ordenar los correos en grupos con un criterio. La urgencia sale de los plazos de las políticas y de los datos del paso 2. |
| 4 | Escribir una respuesta base por categoría, con corchetes en lo que cambia o no se puede saber (estatus, fechas, disponibilidad). | **Redactar** | Es crear texto nuevo, usando solo las reglas del paso 1. |
| 5 | Revisar cada respuesta contra las políticas: marcar cada promesa como "respaldada" o "no respaldada" y buscar temas que quedaron sin contestar. | **Clasificar** | Cada frase se clasifica en respaldada o no respaldada. Las correcciones las hice yo. |

---

## 2. Mi clasificación

### Categorías que definí

- **A. Consulta de envío o de producto:** preguntas sobre dónde está un pedido o sobre un producto antes de comprar.
- **B. Producto dañado o incompleto:** el pedido llegó con daño o le falta algo.
- **C. Cambios, devoluciones y cancelaciones:** el cliente quiere cambiar, devolver o cancelar.
- **D. Cobros y facturas:** temas de dinero o de documentos fiscales.
- **E. Quejas y clientes molestos:** quejas formales, menciones de autoridades o clientes muy enojados. Se escalan a una persona.

### Tabla de los 10 correos

| # | Cliente | Categoría | Urgencia | Razón |
|---|---|---|---|---|
| 1 | Patricia Lara | A | Media | Pregunta dónde está su pedido; compró el 7 de octubre y ya pasaron 8 días hábiles, más que los 3 a 5 días de las ciudades principales. |
| 2 | Héctor Mendoza | B | Alta | El horno llegó dañado ayer y trae fotos; el plazo para avisar (3 días naturales) vence el 21 de octubre. |
| 3 | Daniela Ortiz | D | Baja | Pide factura de una compra del 28 de septiembre; el mes de la compra ya terminó, así que ya no se puede emitir. |
| 4 | Julián Ramos | C | Baja | Quiere cambiar el color de unas sábanas sin abrir, recibidas el viernes 16; está dentro de los 15 días naturales (hasta el 31 de octubre). |
| 5 | Silvia Cortés | E | Crítica | Es su tercer correo sin respuesta y amenaza con Profeco y redes: lo atiende la supervisora Marcela Reyes hoy mismo. |
| 6 | Andrés Beltrán | A | Media | Pregunta color y tiempo de entrega a Mérida antes de comprar; no hay un problema, pero es una venta posible hoy. |
| 7 | Fernanda Ibarra | D | Alta | Cobro duplicado de $1,890; se revisa en 2 días hábiles (hasta el 21 de octubre). |
| 8 | Rodrigo Salinas | C | Crítica | Quiere cancelar un pedido hecho hoy; solo se puede si no ha salido del almacén, así que cada hora cuenta. |
| 9 | Lucía Vargas | B | Alta | Reporta una bolsa de tornillos faltante y pide factura; recibió el jueves 15, así que el plazo de 3 días naturales venció el domingo 18. |
| 10 | Mauricio Duarte | E | Alta | Está enojado y quiere reembolso, pero no da pedido ni motivo, y pide que no le escriban. |

**Orden sugerido para atenderlos:** 5, 8, 2, 7, 9, 10, 1, 6, 4, 3.

### Correos que podían caer en más de una categoría

- **Correo 2 (B o C):** pide que le "cambien" el horno, pero como llegó dañado y avisó a tiempo, la política de producto dañado lo resuelve con reposición, por eso lo dejé en B.
- **Correo 5 (E o A):** también quiere saber de su pedido 48120, pero la amenaza con Profeco manda por política.
- **Correo 9 (B y D):** tiene dos temas, faltante y factura. Lo dejé en B porque es lo más urgente y delicado, pero hay que contestar los dos.
- **Correo 10 (E o C):** pide reembolso, pero sin pedido ni motivo no se puede tratar como devolución; por el enojo y la falta de datos lo dejé en E.

---

## 3. Mis respuestas base

Todo lo que está entre corchetes lo completa Leo antes de enviar. Las respuestas solo usan las reglas de las políticas.

### A. Consulta de envío o de producto

**A1. Seguimiento de un pedido**

> Hola [nombre]:
>
> Gracias por escribir a Tienda Pino Real. Revisamos tu pedido [número de pedido]. Su estatus actual es: [estatus del pedido y paquetería o guía].
>
> Nuestros tiempos de entrega son de 3 a 5 días hábiles en ciudades principales y de 5 a 8 días hábiles en el resto del país. [Si ya pasó ese tiempo: Sabemos que tu pedido ya rebasó ese plazo y lo estamos revisando con [almacén / paquetería]. Te escribiremos con [qué información y cuándo].]
>
> Quedamos atentos. Atendemos de lunes a viernes de 9:00 a 18:00.
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

**A2. Pregunta antes de comprar**

> Hola [nombre]:
>
> Gracias por tu interés en [producto]. Sobre el color [color que pregunta]: [disponibilidad confirmada en el catálogo].
>
> Para envíos a [ciudad], el tiempo de entrega es de [3 a 5 / 5 a 8] días hábiles. [Confirmar si la ciudad cuenta como ciudad principal.]
>
> Si tienes otra duda, con gusto te ayudamos de lunes a viernes de 9:00 a 18:00.
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

### B. Producto dañado o incompleto

> Hola [nombre]:
>
> Lamentamos que tu [producto] haya llegado [dañado / incompleto]. Gracias por avisarnos [y por enviar las fotos].
>
> Cuando el aviso llega dentro de los 3 días naturales posteriores a recibir el pedido, con fotos, reponemos el producto sin costo. [Si cumple: Ya registramos tu caso del pedido [número de pedido] y vamos a reponer [producto / pieza faltante] sin costo. Siguiente paso: [indicaciones y fecha estimada de envío de la reposición].]
>
> [Si faltan fotos: Para continuar necesitamos fotos de [el daño / el contenido de la caja y la pieza faltante]. ¿Nos las puedes enviar?]
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

### C. Cambios, devoluciones y cancelaciones

**C1. Cambio o devolución**

> Hola [nombre]:
>
> Gracias por escribirnos sobre tu pedido [número de pedido]. Aceptamos cambios y devoluciones hasta 15 días naturales después de recibir el pedido, con el producto sin uso y en su empaque. Tu pedido llegó el [fecha de recepción], así que puedes solicitarlo hasta el [fecha límite].
>
> [Si es cambio: Sobre el cambio a [producto / color nuevo]: [disponibilidad y diferencia de precio, si aplica]. Pasos para devolver el producto actual: [instrucciones].]
>
> [Si es devolución: Cuando el producto llegue a nuestro almacén, el reembolso se hace en 5 a 7 días hábiles. Pasos para enviarlo: [instrucciones].]
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

**C2. Cancelación**

> Hola [nombre]:
>
> Recibimos tu solicitud para cancelar el pedido [número de pedido]. Solo podemos cancelar si el pedido todavía no sale del almacén. Estamos verificando su estatus.
>
> [Si no ha salido: Tu pedido quedó cancelado. [Información del reembolso o del cobro.]]
>
> [Si ya salió: Como ya salió del almacén, se trata como devolución: [pasos]. El reembolso se hace en 5 a 7 días hábiles después de que el producto llegue al almacén.]
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

### D. Cobros y facturas

**D1. Cobro duplicado**

> Hola [nombre]:
>
> Gracias por avisarnos y por enviar la captura. Vamos a revisar el cobro del pedido [número de pedido] en un máximo de 2 días hábiles, es decir, a más tardar el [fecha]. Si se confirma el cobro duplicado, el banco devuelve el cobro extra en 3 a 5 días hábiles.
>
> Te escribiremos con el resultado de la revisión. Por tu seguridad, nunca te pediremos por correo el número completo de tu tarjeta, contraseñas ni códigos de seguridad.
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

**D2. Factura**

> Hola [nombre]:
>
> Gracias por escribirnos sobre la factura del pedido [número de pedido], comprado el [fecha de compra].
>
> **[Variante dentro del mes:]** Las facturas se emiten durante el mes de la compra y se piden por correo con los datos fiscales. [Ya tenemos tus datos fiscales y la emitiremos: [siguiente paso y tiempo]. / Para emitirla necesitamos: [datos fiscales faltantes].]
>
> **[Variante fuera del mes:]** Las facturas solo se pueden emitir durante el mes de la compra. Como tu pedido se compró el [fecha de compra], lamentablemente ya no podemos emitirla. Lamentamos las molestias.
>
> Saludos,
> [tu nombre] · Atención a clientes · Tienda Pino Real

### E. Quejas y clientes molestos

**No hay respuesta base para el cliente.** Las quejas formales o menciones de autoridades las atiende la supervisora Marcela Reyes el mismo día. En lugar de una respuesta al cliente, Leo envía esta nota interna:

> **Para:** Marcela Reyes
> **Asunto:** [Queja / cliente molesto] [nombre del cliente] · pedido [número o "no indica"]
>
> - Qué pide el cliente: [resumen en una o dos líneas]
> - Menciona autoridades o redes sociales: [sí / no, cuáles]
> - Antecedentes: [correos previos y fechas]
> - Estatus del pedido: [estatus]
> - Plazo: hoy, [fecha]
> - Correo original adjunto. No se envió respuesta base al cliente.

---

## 4. Lo que no resuelve una respuesta base

**Pasan a una persona:**

- **Correo 5 (Silvia Cortés):** menciona Profeco y redes; por política la atiende Marcela Reyes hoy y no se contesta con respuesta base. Además, es su tercer correo, así que hay que revisar por qué no se le respondió antes.
- **Correo 9 (Lucía Vargas):** la factura sí está en tiempo (compró el 12 de octubre), pero el faltante se reportó fuera del plazo de 3 días naturales y sin fotos. Una persona debe decidir si hace una excepción (por ejemplo, si el correo se envió el domingo 18 estaría a tiempo; hay que revisar la hora) y pedirle las fotos. Hay que contestar los dos temas y revisar que sus datos fiscales sí vengan en el correo, porque no aparecen.
- **Correo 10 (Mauricio Duarte):** no da número de pedido ni motivo, pide dinero y que no le escriban, así que una respuesta base no sabe qué reembolsar ni cómo contestar sin enojarlo más. Una persona debe revisar su historial y decidir si le escribe una vez para pedirle el dato mínimo o si lo pasa a la supervisora.

**Usan respuesta base, pero una persona tiene que llenar datos antes de enviarla:**

- **Correo 1:** hay que consultar el estatus real y la causa del retraso.
- **Correo 8:** hay que revisar de inmediato si el pedido ya salió del almacén; el correo no se puede enviar antes de saberlo.
- **Correos 2, 4, 6 y 7:** hay que completar fechas, disponibilidad del producto, pasos de reposición o devolución y la revisión del cobro.

---

## 5. Mi revisión

Comparé cada respuesta contra las políticas y corregí lo siguiente: (1) la respuesta de producto dañado prometía reposición siempre, pero el correo 9 llegó un día después del plazo y sin fotos, así que ahora la reposición solo se promete si cumple el plazo y las fotos, y ese correo pasó a una persona; (2) la respuesta de cobros daba a entender que el dinero se devolvería, y la cambié a "si se confirma, el banco devuelve en 3 a 5 días hábiles"; (3) en el correo 6 no se podía afirmar el tiempo de entrega a Mérida porque las políticas no dicen si es ciudad principal, así que lo dejé entre corchetes. También cuidé que el correo 9 tuviera respuesta para sus dos temas.
