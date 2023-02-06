## Escenarios de arquitectura | Proyecto: Aplicación CCP

|ID|HUA-001|
|--|--|
|Nombre|Consultar producto en bodega|
|Atributo de calidad|Latencia|
|Fuente|Vendedor|
|Estímulo|Consultar la existencia de un producto en bodega|
|Artefacto|El sistema completo|
|Ambiente|Operación normal|
|Respuesta esperada|Retornar existencia del producto|
|Medida de la respuesta|En menos de 2 segundos|

|ID|HUA-002|
|--|--|
|Nombre|Disponibilidad de consultas en el sistema|
|Atributo de calidad|Disponibilidad|
|Fuente|Vendedor|
|Estímulo|consultar de pedidos|
|Artefacto|El sistema completo|
|Ambiente|Operación normal (de 7am a 5pm, de lunes a viernes)|
|Respuesta esperada|Retornar información de los pedidos|
|Medida de la respuesta|El 99.99% de las veces|

|ID|HUA-003|
|--|--|
|Nombre|Disponibilidad de recepción en el sistema|
|Atributo de calidad|Disponibilidad|
|Fuente|Vendedor|
|Estímulo|Crear pedido|
|Artefacto|El sistema completo|
|Ambiente|Operación normal (de 7am a 5pm, de lunes a viernes)|
|Respuesta esperada|Se registra el pedido correctamente|
|Medida de la respuesta|El 99.99% de las veces|

|ID|HUA-004|
|--|--|
|Nombre|Escalabilidad de recepción en el sistema|
|Atributo de calidad|Escalabilidad|
|Fuente|Vendedor|
|Estímulo|Crear pedido|
|Artefacto|El sistema completo|
|Ambiente|Operación normal|
|Respuesta esperada|Se registra el pedido correctamente|
|Medida de la respuesta|30 ordenes por minuto|

|ID|HUA-005|
|--|--|
|Nombre|Escalabilidad de recepción en el sistema estresado|
|Atributo de calidad|Escalabilidad|
|Fuente|Vendedor|
|Estímulo|Crear pedido|
|Artefacto|El sistema completo|
|Ambiente|Operación estresada|
Respuesta esperada|Se registra el pedido correctamente|
|Medida de la respuesta|100 ordenes por minuto|

## Historias de arquitectura | Proyecto: Aplicación CCP

1. Yo como vendedor cuando hago la consulta por la existencia de un producto en bodega espero que se me retorne información sobre la existencia del producto en bodega. Esto en menos de 2 segundos durante operación normal.
2. Yo como vendedor cuando hago la consulta por un pedido en particular espero que se me retorne información sobre dicho pedido. Esto debe suceder el 99.99% de las veces durante las 7am a 5pm de lunes a viernes.
3. Yo como vendedor cuando hago la solicitud de crear un pedido en particular espero que se registre efectivamente la información sobre dicho pedido. Esto debe suceder el 99.99% de las veces durante las 7am a 5pm de lunes a viernes.
4. Yo como vendedor cuando hago la solicitud de crear un pedido en particular espero que se registre efectivamente la información sobre dicho pedido. Esto debe soportar hasta 30 solicitudes por minuto durante operación normal.
5. Yo como vendedor cuando hago la solicitud de crear un pedido en particular espero que se registre efectivamente la información sobre dicho pedido. Esto debe soportar hasta 100 solicitudes por minuto durante operación estresada.

