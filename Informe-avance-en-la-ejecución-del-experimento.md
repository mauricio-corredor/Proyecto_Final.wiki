## Resumen avance y resultado del desarrollo del experimento
## 1. Avance en la ejecución de los experimentos.
En esta semana nos enfocamos en tener el desarrollo de forma local a excepción del servicio SQS que está en la nube de AWS.
Se avanzó en los siguientes puntos.
   * Desarrollo de microservicio bodega
Se realizó un método post que servirá para enviar un mensaje a la cola SQS de AWS (llamada ColaInventario), la información que se envía es un JSON con los campos idProducto, pais, cantidad que servirá para actualizar el inventario.
Se está trabajando en el consumidor de la cola y actualizar la información de inventario.
   * Desarrollo de microservicio inventario:
Se realizó la integración con Redis, la cual servirá de almacenamiento de la información de productos y esta información se responderá en las peticiones de los productos.
Se está trabajando en la configuración de Redis para poder asegurar la respuesta de las peticiones en hasta 2 segundos.

## 2. Avance del análisis de resultados y justificación de las decisiones de diseño.
De momento no se tiene un análisis general pues se está trabajando por separado los microservicios y sus componentes, pero en las pruebas que se está realizando de cada microservicio se refleja una respuesta rápida por lo que se puede augurar buenos resultados del experimento y de las desiciones de diseño. Conforme vamos terminando el experimentos se tendrá resultados suficientes que nos permitirá tomar decisiones.