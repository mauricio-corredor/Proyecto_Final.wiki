<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 20.0px 'Helvetica Neue'"><b>Historias de Arquitectura<span class="Apple-converted-space">&nbsp;</span></b></p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; min-height: 15.0px"><br></p>


ID | HA-001
-- | --
Criterio de Calidad | Latencia
Descripción | Como vendedor cuando hago la consulta por la existencia de un producto en bodega, dado que el sistema opera normalmente quiero que se me retorne información sobre la existencia del producto en bodega. Esto debe suceder en menos de 2 segundos.
Criterios de Aceptación | - La consulta debe poder realizarse en menos de 2 segundos - Debe verse reflejada en pantalla la información sobre la existencia del producto en bodega


<br class="Apple-interchange-newline">




ID | HA-002
-- | --
Criterio de Calidad | Latencia
Descripción | Como vendedor cuando hago el registro de una orden de pedido, dado que el sistema opera normalmente quiero que se me retorne la fecha estimada del envío. Esto debe suceder en menos de 3 segundos.
Criterios de Aceptación | - El registro  del pedido debe poder realizarse en menos de 1 segundos      - El Procesamiento del pedido debe poder realizarse en menos de 2 segundos - Debe verse reflejada en pantalla la fecha estimada del envío


<br class="Apple-interchange-newline">





ID | HA-003
-- | --
Criterio de Calidad | Disponibilidad
Descripción | Como vendedor cuando hago la consulta por un pedido en particular, dado que el sistema opera normalmente quiero que se me  retorne información sobre dicho pedido. Esto debe suceder el 99.99% de las veces durante las 7am a 5pm de lunes a viernes.
Criterios de Aceptación | - El servicio de consultar pedido debe de estar disponible el 99.99% de las veces durante las 7am a 5pm de lunes a viernes  - Debe verse reflejada en pantalla la información sobre dicho pedido en   particular


<br class="Apple-interchange-newline">





ID | HA-004
-- | --
Criterio de Calidad | Disponibilidad
Descripción | Como vendedor cuando hago la solicitud de crear un pedido, dado que el sistema opera normalmente quiero que se registre efectivamente la información sobre dicho pedido. Esto debe suceder el 99.99% de las veces durante las 7am a 5pm de lunes a viernes.
Criterios de Aceptación | - El servicio de crear pedido debe de estar disponible el 99.99% de las veces durante las 7am a 5pm de lunes a viernes  - Debe verse reflejada en pantalla la notificación de que el pedido se creo de manera correcta


<br class="Apple-interchange-newline">






ID | HA-005
-- | --
Criterio de Calidad | Escalabilidad
Descripción | Como vendedor cuando hago la solicitud de crear un pedido, dado que el sistema opera normalmente quiero que se registre efectivamente la información sobre dicho pedido. Esto debe suceder 30 a 100 ordenes por minuto.
Criterios de Aceptación | - El servicio de crear pedido debe de escalar de 30 a 100 ordenes por minuto  - Debe verse reflejada en pantalla la notificación de que el pedido se creo de manera correcta


<br class="Apple-interchange-newline">






ID | HA-006
-- | --
Criterio de Calidad | Escalabilidad
Descripción | Como vendedor cuando hago la solicitud de crear un pedido, dado que el sistema opera normalmente quiero que se procese  correctamente el pedido. Esto debe suceder 30 a 100 ordenes por minuto.
Criterios de Aceptación | - El servicio de crear pedido debe de escalar de 30 a 100 ordenes por minuto  - Debe verse reflejada en pantalla la notificación de que el pedido se procesa de manera correcta el pedido


<br class="Apple-interchange-newline">