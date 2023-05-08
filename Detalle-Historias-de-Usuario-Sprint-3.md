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
|[HU06-WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU06_WEB---Gestion-de-Ordenes-de-Compra)|Gestión de Ordenes de Compra|**Como** Gerente de Ventas **quiero** poder visualizar las órdenes de compra por vendedor **para** poder analizar sus rendimientos y poder el proceso de ventas.|**a.** Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente. <br> **b.** La información de ordenes de compra solo debe poder verse por el subgerente de ventas. <br> **c.** Las ordenes de compra deben listarse en una tabla. <br> **d.** El detalle de las ordenes de compra debe desplegarse cuando se seleccione una orden en particular. <br> **e.** El detalle de la orden debe listarse en una lista de información con todos los campos requeridos para la orden. <br> **f.** El detalle de la orden debe mostrar el total de productos de la orden y el total del valor de la orden para el cliente y para el negocio. |a. 1 <br> b. 1 <br> c. 1 <br> d. 1 <br> e. 1<br> f. 1|r.arango <br>m.corredor|
|[HU08-WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU08_WEB---Gestion-de-Espacio-en-Bodegas)|Gestión de Espacio en Bodegas|**Como** Gerente de Ventas **quiero** poder consultar el espacio disponible de almacenamiento en una bodega en especifico **para** poder analizar que productos pueden ser almacenados allí y generar las respectivas sugerencias de compra.|**a.** Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente con los privilegios que correspondan al perfil. <br> **b.** La aplicacion debe presentar el espacio libre en cada de una de las bodegas en un formato tabular. <br> **c.** Dentro de la lista de bodegas con el espacio que corresponde a cada una, se debe listar el valor de espacio disponible de cada bodega y el valor de la suma total de espacio libre de todas las bodegas. <br> **d.** Al seleccionar una bodega en especial, se mostrará el detalle del espacio libre de la bodega seleccionada. |a. 1 <br> b. 1 <br> c. 1 <br> d. 1 |r.arango <br>v.quiroz|
|[HU09-WEB](https://github.com/mauricio-corredor/Proyecto_Final/wiki/HU09_WEB---Capacidad-de-Almacenamieno-de-un-Producto-en-una-Bodega)|Capacidad de Almacenamiento de un Producto en una Bodega|**Como** Gerente de Ventas **quiero** poder consultar de manera automática la capacidad de almacenamiento de un producto especifico sobre una bodega en particular basado en su espacio disponible **para** poder verificar la capacidad de almacenamiento y generar sugerencia de compra.|**a.** Para lograr el acceso a modulo, el usuario del sistema debe primero realizar login a la aplicación y validar que sea un usuario existente. <br> **b.** En el modulo de bodegas, se debe generar la capacidad de almacenamiento de dicha bodega con respecto a un producto en particular. <br> **c.** El resultado del calculo de la capacidad de almacenar un producto en una bodega, debe arrojar un numero de productos que podrían ser almacenados en la bodega seleccionada. |a. 1 <br> b. 2 <br> c. 1|m.corredor <br>v.quiroz|
||||**TOTAL PHU:**|**14**|---|


### B. HUs porción móvil

|Identificador HU|Nombre HU|Descripción|Sub_tarea|PHU|Responsable|
|---|---|---|---|---|---|
|[HU01-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Creación-de-ordenes-de-compra)|Creación de ordenes de compra|**Como** Vendedor **Quiero** poder generar ordenes de compra directamente sobre la aplicación para un cliente específico **Para** suplir los productos que el cliente requiera.|**a.** El formulario debe mostrarse en un espacio independiente y dedicado para la gestión de las ordenes de compra. <br> **b.** Para crear una orden, debe requerir una confirmación de creación de la orden. <br> **c.** La alimentación de información debe llevarse a cabo por medio de un formulario donde se establezca la información del cliente y del vendedor. <br> **d.** La orden debe mostrar al usuario los datos de los productos adicionados a ella, la cantidad, su valor unitario y el valor total, así mismo el total de la orden y los impuestos a cancelar. <br> **e.** El formulario debe permitir eliminar productos directamente desde la orden. <br> **f.** la orden debe poder permitir al usuario su cancelación, lo cual causa que la orden sea eliminada junto con los productos en ella. <br> **g.** La orden debe poder permitir al usuario su creación, dicha acción enviada una petición de creación al backend y como respuesta de este se debe conformar su creación. <br> **h.** Cada orden de compra debe poder identificarse con un identificador seguro y único |a. 2 <br> b. 1 <br> c. 1 <br> d. 2 <br> e. 1 <br> f. 1 <br> g. 1 <br> h. 1|d.moreno|
|[HU03-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Consulta-de-ordenes-de-compra)|Consulta de ordenes de compra|**Como** Vendedor **Quiero** poder consultar el estado de las ordenes de compra que he generado sobre el sistema **Para** poder determinar analizar el estado del proceso de cada una de ellas y usar dicha información para actualizar cualquier información al cliente.|**a.** La interfaz debe permitir al usuario listar las ordenes creadas por el únicamente. <br> **b.** El listado de ordenes debe mostrar el ID, Cliente y el estado de cada orden. <br> **c.** Se debe permitir hacer la búsqueda de una orden por el ID de la misma. <br> **d.** El estado de cada orden debe diferenciarse por color, uno para los tres estados que son "En proceso", "procesada" y 'Cancelada". <br> **e.** Si el listado es extenso se debe paginar los resultados indicando al usuario la cantidad de paginas. <br> **f.** Desde la pantalla de Consultar ordenes de debe permitir el retorno a la pantalla Home, Orden y Consulta productos.  |a. 1 <br> b. 1 <br> c. 1 <br> d. 1 <br> e. 1 <br> f. 1 |d.moreno|
|[HU04-MOVIL](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Configuración-de-idioma-y-localización)|Creación de ordenes de compra|**Como** Vendedor **Quiero** poder establecer para mi usuario en la aplicación el idioma predeterminado y la localización **Para** que la interfaz sea ajustada según mis necesidades.|**a.** Desde el icono de "Configuración" se debe remitir a la pantalla de configuración al usuario. <br> **b.** La interfaz debe presentar al usuario en forma de formulario tres opciones de configuración que son: Idioma predefinido, Localización y Ciudad. <br> **c.** Mediante la configuración de idioma predefinido se permitirá al usuario elegir si desea ver la interfaz en Español o en Ingles. <br> **d.** Lmediante la configuración de Localización permitirá al usuario establecer la forma especifica sobre como se mostraran los textos en la interfaz, solo se permite esta configuración para el idioma español. <br> **e.** La ciudad se debe establecer para permitir una mejor ubicación del usuario y Lis mostrarle en la interfaz general. <br> **f.** Se permitirá únicamente el almacenado de la información modificada, por tanto se debe tener un botón de guardar y con este salvar los cambios y retornar a la ventana de Home.  |a. 1 <br> b. 1 <br> c. 1 <br> d. 1 <br> e. 1 <br> f. 1 |d.moreno|
||||**TOTAL PHU:**|**22**|---|



La totalidad de HUs pueden verse en el plan general de desarrollo en el siguiente [link](https://github.com/mauricio-corredor/Proyecto_Final/wiki/Plan-de-trabajo-sprints-1-al-3).