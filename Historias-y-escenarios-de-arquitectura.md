En el siguiente enlace se puede acceder al [documento en PDF](https://uniandes-my.sharepoint.com/:b:/r/personal/r_arango_uniandes_edu_co/Documents/Hoja_de_trabajo_Entrega_semana_2.pdf?csf=1&web=1&e=cgCdez).

## 1. Objetivos
1. Crecer un 25% cada año en el número de ordenes de compra puesta por los vendedores durante los 2 primeros años.
2. Crecer un 15% cada año en el número de clientes surtidos por CCP durante los primeros 3 años.
3. Crecer un 10% cada año en el número de productos vendidos por CCP durante los primeros 3 años.

## 2. Restricciones de negocio
1. El cliente solo cuenta con presupuesto para 4 meses para el diseño de la solución y 7 semanas para su implementación.
2. La solución tiene que estar presente en los 5 países donde opera CPP.

## 3. Restricciones de tecnología
1. El stack de lenguajes debe ser Nestjs, Angular y kotlin pues el equipo de desarrollo compuesto por 4 integrantes domina dichas tecnologías.
2. La aplicación para cliente móvil debe ser nativa para android.
3. Usaremos AWS como proveedor de nube pues el cliente no cuenta con
infraestructura on-premise


## 4. Escenarios de arquitectura | Proyecto: Aplicación CCP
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

## 5. Historias de arquitectura | Proyecto: Aplicación CCP

1. Yo **como** vendedor **cuando** hago la consulta por la existencia de un producto en bodega **espero** que se me retorne información sobre la existencia del producto en bodega. **Esto** en menos de 2 segundos **durante** operación normal.
2. Yo **como** vendedor **cuando** hago la consulta por un pedido en particular **espero** que se me retorne información sobre dicho pedido. **Esto** debe suceder el 99.99% de las veces **durante** las 7am a 5pm de lunes a viernes.
3. Yo **como** vendedor **cuando** hago la solicitud de crear un pedido en particular **espero** que se registre efectivamente la información sobre dicho pedido. **Esto** debe suceder el 99.99% de las veces **durante** las 7am a 5pm de lunes a viernes.
4. Yo **como** vendedor **cuando** hago la solicitud de crear un pedido en particular **espero** que se registre efectivamente la información sobre dicho pedido. **Esto** debe soportar hasta 30 solicitudes por minuto **durante** operación normal.
5. Yo **como** vendedor **cuando** hago la solicitud de crear un pedido en particular **espero** que se registre efectivamente la información sobre dicho pedido. **Esto** debe soportar hasta 100 solicitudes por minuto **durante** operación estresada.

