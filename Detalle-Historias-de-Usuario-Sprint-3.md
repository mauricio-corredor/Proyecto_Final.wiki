## 1. Generalidades plan de ejecución de las HU para el sprint 3

A continuación se relacionan las HUs detalladas para las dos aplicaciones, web y móvil, que componen el sistema, se han detallado los criterios de aceptación y puntos de historia, solo se presentan las asignadas al **sprint 3** conforme al [plan general](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Plan-de-trabajo-sprints-1-al-3) trazado en Proyecto 1.

Para este Sprint 3 las historias de usuario planteadas son:

### A. Para la porción web del sistema

1. **HU06_WEB**: **Como** Gerente de Ventas **quiero** poder visualizar las órdenes de compra por vendedor **para** poder analizar sus rendimientos y poder el proceso de ventas.

2. **HU08_WEB**: **Como** Gerente de Ventas **quiero** poder consultar el espacio disponible de almacenamiento en una bodega en especifico **para** poder analizar que productos pueden ser almacenados allí y generar las respectivas sugerencias de compra.

3. **HU09_WEB**: **Como** Gerente de Ventas **quiero** poder consultar de manera automática la capacidad de almacenamiento de un producto especifico sobre una bodega en particular basado en su espacio disponible **para** poder verificar la capacidad de almacenamiento y generar sugerencia de compra.

### B. Para la porción móvil del sistema

1. **HU01_MOVIL**: **Como** Vendedor **Quiero** poder generar ordenes de compra directamente sobre la aplicación para un cliente específico **Para** suplir los productos que el cliente requiera.

2. **HU03-MOVIL**: **Como** Vendedor **Quiero** poder consultar el estado de las ordenes de compra que he generado sobre el sistema **Para** poder determinar analizar el estado del proceso de cada una de ellas y usar dicha información para actualizar cualquier información al cliente.

3. **HU04-MOVIL**: **Como** Vendedor **Quiero** poder establecer para mi usuario en la aplicación el idioma predeterminado y la localización **Para** que la interfaz sea ajustada según mis necesidades.

Las seis (6) historias de usuario reverenciadas anteriormente poseen un **estimado de 36 puntos de historia de usuario** para ser ejecutados en las tres semanas de ejecución programadas.

### C. Deuda tecnica del sprint 2
Del Sprint 2 han quedado dos PHU de la porción móvil relacionada al criterio de aceptación **"e"** de la HU02-MOVIL que puede verse en su detalle [aquí](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Consulta-de-Productos-en-Bodega), dicha deuda será planteada como una historia adicional de deuda técnica y se ejecutara posterior al desarrollo de la HU01-MOVIL ya que su aceptación esta directamente relacionada con la capacidad de creación de ordenes de compra.

## 2. Detalle de HU a ser ejecutadas en el sprint 3
 
El cuadro siguiente relaciona las HU para el sprint 3 y sus respectivos detalles y criterios de aceptación.

### A. HUs porción web

|Identificador HU|Nombre HU|Descripción|Sub_tarea|PHU|Responsable|
|---|---|---|---|---|---|
|[HU06-WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU06_WEB---Gestion-de-Ordenes-de-Compra)|Gestión de Ordenes de Compra|**Como** Gerente de Ventas **quiero** poder visualizar las órdenes de compra por vendedor **para** poder analizar sus rendimientos y poder el proceso de ventas.|a. Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente. <br> b. La información de ordenes de compra solo debe poder verse por el subgerente de ventas. <br> c. Las ordenes de compra deben listarse en una tabla. <br> d. El detalle de las ordenes de compra debe desplegarse cuando se seleccione una orden en particular. <br> e. El detalle de la orden debe listarse en una lista de información con todos los campos requeridos para la orden. <br> f. El detalle de la orden debe mostrar el total de productos de la orden y el total del valor de la orden para el cliente y para el negocio. |a. <br> b. <br> c. <br> d. <br> e. <br> f.|---|


|#|Identificador HU|Nombre HU|Descripción|Sub_tarea|PHU|Sprint|Responsable|
|---|---|---|---|---|---|---|---|
|1|[HU07_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gestión-de-Productos)|Gestión de Producto|**Como** Gerente de compras **quiero** buscar productos por sus atributos a través de una aplicación web **para** poder contactar al proveedor o fabricante para su respectiva compra o gestión.|a. Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente <br> b. El formulario de creación o modificación de búsqueda de productos solo debe poder verse por el gerente de compras desde la aplicación web. <br> c. La búsqueda de los productos debe permitir filtrar por el nombre del producto, identificador o tipo de producto. <br> d. La información filtrada de los productos debe desplegarse en una pagina independiente, en forma de lista. <br> e. Para ver el detalle de los productos la lista debe permitir seleccionar el producto a consultar. <br> f. Los productos deben desplegar dentro de la información de detalle una imagen del producto. <br>  |a. 1<br>b. 1<br>c. 1<br>d. 1<br>e. 0.5<br>f. 0.5<br>|2|m.corredor|
|2|[HU02_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Gestión-de-Inventarios)|Gestión de Inventarios|**Como** subgerente de logística **Quiero** poder acceder al inventario general de las bodegas **Para** obtener información relevante como cantidad por bodega total y por bodega de los productos.|a. Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente <br> b. La información referente a los inventarios solo debe poder verse por el subgerente logisto únicamente. <br> c. El formulario debe mostrarse en un espacio independiente y dedicado para la gestión de los productos. <br> d. La información de los inventarios debe desplegarse en una pagina de la aplicación web en formato de tabla. <br> e. La información debe ser presentada una vez el subgerente de operaciones logisticas determine los filtros que apliquen, por fabrcante/proveedor y bodega. <br> f. La tabla de presentación de la información debe contener la cantidad de productos que existen en cada bodega. <br>  |a. 1<br>b. 1<br>c. 1<br>d. 1<br>e. 1<br>f. 1<br>|2|r.arango|
|3|[HU10_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU10_WEB---Autenticacion)|Autenticación|**Como** empleado de CPP **quiero** poder accesar a la aplicación con mi usuario **para** tener disponibilidad de los servicios del sistema propios de mi rol.|a. Se debe tener acceso desde el homepage de la aplicación y ubicado en la parte superior <br> b. Deberá contar con los campos de usuario y clave. <br> c. deberá permitir consultar la base de datos de usuarios registrados y si se encuentra ya registrado podrá continuar con el uso de la aplicación usando el perfil que le corresponda. |a. 2<br>b. 1<br>c. 2<br>|2|v.quiroz|
|4|[HU11_WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU11_WEB---Internacionalizacion-y-Localizacion)|Localizació en internacionalización|**Como** Subgerente logístico de CPP **quiero** acceder a la aplicación con la información de mi país y en el formato que se maneja en mi país, incluyendo el lenguaje de mi escogencia español o inglés, **para** poder facilitar la lectura de la aplicación a personas que tengan inglés como primera lengua.|a. Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente. <br> b. Deberá tener una pantalla propia, al presionar el botón desde el homepage. la pantalla deberá mostrar los idiomas existentes para la aplicación y los países desde donde se opera. <br> c. El código de país y código de idioma se mostrará en toda la aplicación. <br> d. Los idiomas disponibles serán español e inglés. <br>  |a. 1<br>b. 1<br>c. 1<br>d. 2<br>|2|v.quiroz / m.corredor|
|**TOTAL**|||||**21**|||

## Historias de usuario aplicación móvil

|#|Identificador HU|Nombre HU|Descripción|Sub_tarea|PHU|Sprint|Responsable|
|---|---|---|---|---|---|---|---|
|1|[HU02_MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Consulta-de-Productos-en-Bodega)|Consulta de productos en Bodega|Como Vendedor Quiero consultar la disponibilidad de productos en las bodegas del país donde ese encuentra el vendedor Para poder elaborar eficientemente las ordenes de compra de los clientes.|a. Debe mostrar de inicio un listado de los primeros 15 productos presentes en el inventario, mostrando su ID, descripción y cantidad disponible. <br> b. Si hay más de 15 productos, se debe mostrar de manera paginada la totalidad de estos o mediante scroll ir navegando por el listado <br>c. Debe contener un espacio de búsqueda donde mediante el ingreso del **código** del producto pueda evidenciarse su disponibilidad. <br> d. Desde la pantalla de búsqueda de productos se debe poder ir directamente a Home, Orden de compra y Consulta Orden Compra. <br> e. Desde la pantalla, se debe poder agregar a la orden de compra activa una cantidad que se define mediante un formulario que es mostrado al usuario. Para ello en cada ítem (producto) dando clic sobre el elemento podrá accederse a dicha ventana. <br> f. Si se cancela la adición de un producto a la orden activa, se debe retornar al listado y no causar ninguna acción sobre la orden de compra. <br>   |a. 1<br> b. 1<br> c. 2<br> d. 1<br> e. 2<br>f. 1|2|d.moreno|
|**TOTAL**|||||**8**|||

La totalidad de HUs pueden verse en el plan general de desarrollo en el siguiente [link](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Plan-de-trabajo-sprints-1-al-3).