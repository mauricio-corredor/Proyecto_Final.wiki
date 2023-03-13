El plan de trabajo se ha establecido bajo los siguientes parámetros.

1. Dimensionado para ser ejecutado en tres sprints, los dos primeros de dos (2) semanas y el tercero de tres (3) semanas.
2. Los noventa (90) puntos de historia de usuario han sido distribuidos en los tres sprints, asignando un promedio aproximado de 13 puntos por semana.
3. Cada release, uno por cada sprint, tendrá un MPV que será entregado y probado mediante la aplicación de pruebas unitarias tal y como se ha establecido en la estrategia de pruebas del proyecto, esta actividad esta embebida en cada HU.
4. De igual manera la infraestructura a desplegar en AWS se contempla a medida que se van ejecutando las HU por ende no existe una tarea especifica para esta actividad pero claramente esta contemplada dentro del estimado de PHU.
5. Las labores de DevOps están definidas mediante el Pipeline de AWS y se incluyen de igual manera en las tareas especificas de las HU.

Finalmente para la establecer de manera gráfica el plan de trabajo se ha hecho uso de una vista de ***user story map*** priorizando las diferentes Historias de usuario en los tres releases que están establecidos en las columnas mas a la derecha del cuadro. Cada Release tiene una finalidad definida en la columna de ***funcionalidad*** donde se establece la actividad principal y como esta esta dividida en cada sprint y el detalle de la HU involucrada en su cumplimiento.
 
en la parte baja de la tabla se resume la cantidad de historias de usuario asignadas a cada sprint asi como los puntos de historia de usuario que son necesarios invertir para su desarrollo.


|Épica|Funcionalidad|Release 1 | Release 2 | Release 3 |
|---|---|---|---|---|
|||***Historias de Usuario***|***Historias de Usuario***|***Historias de Usuario***|
|**Gestión de producto**|Creación y edición de productos|[HU01_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gesti%C3%B3n-de-Producto) Como Gerente de compras Quiero gestionar productos que maneja la compañía a través de una aplicación web Para poder definir aspectos de cada uno y poder hacer pedidos y vender dichos productos.|||
||Búsqueda y consulta de productos||[HU07_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gesti%C3%B3n-de-Productos) Como Gerente de compras Quiero buscar productos por sus atributos a través de una aplicación web Para poder contactar al proveedor o fabricante para su respectiva compra o gestión.||
||||[HU02-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Consulta-de-Productos-en-Bodega) Como Vendedor Quiero consultar la disponibilidad de productos en las bodegas del país donde ese encuentra el vendedor Para poder elaborar eficientemente las ordenes de compra de los clientes.||
|**Gestión de Bodegas**|Creación y edición de bodegas|[HU04_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gesti%C3%B3n-de-Bodegas) Como subgerente de logística Quiero poder agregar nuevas bodegas al sistema Para poder ampliar la planta de almacenamiento y por ende la capacidad de almacenado de productos para la compañía.|||
||Localización de productos en las bodegas||[HU05_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU05_WEB---Localizaci%C3%B3n-de-productos-en-las-bodegas) Como Subgerente logístico quiero identificar la localización física de un producto en especifico en las bodegas, basado en sus atributos para gestionar eficientemente el inventario de la compañía.||
||Gestión de Espacio en Bodegas|||[HU08_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU08_WEB---Gestion-de-Espacio-en-Bodegas) Como Gerente de Ventas quiero poder consultar el espacio disponible de almacenamiento en una bodega en especifico para poder analizar que productos pueden ser almacenados allí y generar las respectivas sugerencias de compra.|
||Capacidad de Almacenamiento de un Producto en una Bodega|||[HU09_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU09_WEB---Capacidad-de-Almacenamieno-de-un-Producto-en-una-Bodega) Como Gerente de Ventas quiero poder consultar de manera automática la capacidad de almacenamiento de un producto especifico sobre una bodega en particular basado en su espacio disponible para poder verificar la capacidad de almacenamiento y generar sugerencia de compra.|
|**Gestión de inventarios**|Consulta de inventario general||[HU02_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gesti%C3%B3n-de-Inventarios) Como subgerente de logística Quiero poder acceder al inventario general de las bodegas Para obtener información relevante como cantidad por bodega total y por bodega de los productos.||
|**Gestión de órdenes de compra**|Visualización de ordenes de compra|||[HU06_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU06_WEB---Gestion-de-Ordenes-de-Compra) Como Gerente de Ventas quiero poder visualizar las órdenes de compra por vendedor para poder analizar sus rendimientos y poder el proceso de ventas. |
|||||[HU03-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Consulta-de-ordenes-de-compra) Como Vendedor Quiero poder consultar el estado de las ordenes de compra que he generado sobre el sistema Para poder determinar analizar el estado del proceso de cada una de ellas y usar dicha información para actualizar cualquier información al cliente.|
||Creación de ordenes de compra|||[HU01_MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Creaci%C3%B3n-de-ordenes-de-compra) Como Vendedor Quiero poder generar ordenes de compra directamente sobre la aplicación para un cliente específico Para suplir los productos que el cliente requiera.|
|**Infraestructura**|Consumidor API Backend|[HU05-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Consumidor-API-backend) Como Desarrollador del sistema Quiero poder consumir el API del backend mediante el cual se accede a los datos de productos y ordenes de compra Para poder tener acceso a los datos del sistema y poder ofrecerlos a los servicios locales de la aplicación.|||
|**Internacionalización y Localización**|Configuración de idioma y localización|||[HU04-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Configuraci%C3%B3n-de-idioma-y-localizaci%C3%B3n) Como Vendedor Quiero poder establecer para mi usuario en la aplicación el idioma predeterminado y la localización Para que la interfaz sea ajustada según mis necesidades.|
|**Gestión de pedidos**|Visualizar pedidos|||[HU03_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gesti%C3%B3n-de-Pedidos) Como Gerente de compras Quiero poder visualizar los pedidos realizado por los vendedores Para analizarlos y aprobarlos de ser el caso.|
|**TOTAL HUs**||**3**|**4**|**7**|
|**TOTAL Puntos HU**||**23**|**26**|**41**|

 *(version 1.0 - 12 marzo de 2023)*
