
| Identificador | HU02_MOVIL |
|---------------|-------|
| **Nombre** | Consulta de Productos en Bodega|
|**Prioridad**|2|
| **Descripción** | **Como** Vendedor **Quiero** consultar la disponibilidad de productos en las bodegas del país donde ese encuentra el vendedor **Para** poder elaborar eficientemente las ordenes de compra de los clientes. |
| **Criterios de aceptación** |* Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente, de la aplicación móvil |
| | * Debe contener un espacio de búsqueda donde mediante el ingreso del nombre del producto pueda evidenciarse su disponibildiad.|
|| * Debe mostrar de inicio un listado de los primeros 15 productos presentes en el inventario, mostrando su ID, descripción y cantidad disponible.|
|| * Si hay mas de 15 productos, se debe mostrar de manera paginada la totalidad de estos.|
|| * Desde la pantalla, se debe poder agregar a la orden de compra activa una cantidad que se define mediante un formulario que es mostrado al usuario.|
|| * Una vez agregado a la orden un producto se retornará al usuario al listado de productos.|
|| * Desde la pantalla de búsqueda de productos se debe poder ir directamente a Home, Orden de compra y Consulta Orden Compra.|
|| * Si se cancela la adición de un producto a la orden activa, se debe retornar al listado y no causar ningúna acción sobre la orden de compra.|
|**Mockups**|<img width="607" alt="image" src="https://user-images.githubusercontent.com/78182716/224576290-e56d152a-167f-4af8-a729-c36f5dd49e4d.png">|
|**Autor**|D.Moreno|