
| Identificador | HU01_MOVIL |
|---------------|-------|
| **Nombre** | Creación de ordenes de compra|
|**Prioridad**|3|
| **Descripción** | **Como** Vendedor **Quiero** poder generar ordenes de compra directamente sobre la aplicación para un cliente específico **Para** suplir los productos que el cliente requiera. |
| **Criterios de aceptación** |* Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente, de la aplicación móvil |
| | * El formulario de creación o modificación de ordenes de compra solo debe poder verse por el vendedor.|
| | * El formulario debe mostrarse en un espacio independiente y dedicado para la gestión de las ordenes de compra|
| | * Para crear una orden, debe requerir una confirmación de creación de la orden .|
|| * La alimentación de información debe llevarse a cabo por medio de un formulario donde se establezca la información del cliente y del vendedor|
|| * La orden debe mostrar al usuario los datos de los productos adicionados a ella, la cantidad, su valor unitario y el valor total, así mismo el total de la orden y los impuestos a cancelar. |
|| * El formulario debe permitir eliminar productos directamente desde la orden.|
|| * la orden debe poder permitir al usuario su cancelación, lo cual causa que la orden sea eliminada junto con los productos en ella.|
|| * La orden debe poder permitir al usuario su creación, dicha acción enviada una petición de creación al backend y como respuesta de este se debe conformar su creación.|
| | * Cada orden de compra debe poder identificarse con un identificador seguro y único |
|**Mockups**|<img width="608" alt="image" src="https://user-images.githubusercontent.com/78182716/224576691-5179439c-7daa-4dac-b9ad-61172c9bcdd0.png">|
|**Autor**|D.Moreno|