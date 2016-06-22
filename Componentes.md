A continuación, se va a hacer una pequeña reseña de todos los componentes creados y la relación entre ellos.

###DaliApp#
Es el componente principal, padre del resto y el único que está conectado con Redux. Es de destacar su método **componentDidMount** ya que la mayoría de los eventos de la API se escuchan o lanzan desde este componente y es en esta función donde se registra eso. Por ejemplo, es el que hace que se carguen los plugins o el que escucha el evento de **render** y en función de los detalles lanza la acción de **UPDATE_BOX** o la de **ADD_BOX** realizando un procesamiento previo. También escucha el evento de **getPluginsInView** y devuelve, en función de lo especificado, los plugins en la vista actual o en la dada y todos o sólo los que han registrado un alias.

Parte del procesamiento mencionado anteriormente que hace al recibir el evento de **render** es asignar los identificadores a los plugins si no los tuvieran ya o la altura especificada en el estado. También es aquí donde se reconoce si se desea que el plugin contenga otros por defecto y si es el caso, lo hace.

###DaliNavBar#
Es el menú que se encuentra en la parte superior. Contiene una serie de botones básicos (previsualizar, guardar, importar, etc.) y un selector de plugins por categoría. En función de lo seleccionado, `PluginRibbon` mostrará unos u otros.

###PluginRibbon#
Situado debajo de `DaliNavBar`, muestra los plugins que existen en la categoría seleccionada. Estos son añadidos usando un sistema de arrastrar y soltar. Además, puede expandirse o replegarse.

###DaliCarrousel#
Situado a la izquierda, es el menú de navegación para cambiar entre distintas vistas. Puede replegarse si se desea y está preparado para mostrarlas de diferentes modos (como si fuera índice, una lista de miniaturas, etc.)

###CarrouselList#
Hijo de `DaliCarrousel`, por el momento es la única manera de mostrar las vistas, como si fueran un índice. Contiene los controles para añadirlas o borrarlas y lo que hace es, leyendo del estado de la aplicación, Generar recursivamente las páginas y componentes `Section` (donde corresponda una sección).

###Section#
Muestra todas las vistas que dependen de la sección correspondiente en el estado y permite minimizarlas o maximizarlas. 

###PluginToolbar#
Situado a la derecha, es el componente encargado de pintar la barra de herramientas correspondiente al plugin seleccionado. Es relativamente complejo ya que la configuración de las barras de herramientas de los plugins así lo permite y además crea una serie de botones de manera automática en función de la configuración (por ejemplo, el botón de "Editar texto" si el plugin declaró que lo necesitaba).

###GridConfigurator#
Componente que se incluye de manera automática por cada `<plugin />` añadido en la plantilla. Aún se encuentra en una fase inicial pero permite configurar el número y la distribución de columnas de manera porcentual y el número y distribución de filas por cada columna.

###DaliCanvas#
Representa la vista seleccionada. Se encarga de pintar el título y todos los `DaliBox` según el estado de la aplicación, distinguiendo entre `DaliBox` y `DaliBoxSortable`. Además, está preparado para recibir plugins, por lo que cuando se arrastra uno desde `PLuginRibbon`, se activa mostrando una ayuda visual.

###DaliTitle#
Muestra el título asignado a la vista seleccionada de manera automática (si se cambia el nombre de la vista, esto se verá reflejado aquí) y permite desplegarlo, replegarlo u ocultarlo por completo.

###DaliBoxSortable#
Es un tipo de `DaliBox` especial (en el estado apenas se puede diferenciar de una normal) que se añade de manera automática cuando se crea un documento o una sección. No puede moverse ni cambiarse de tamaño, se situa al principio de la vista, ocupa todo el ancho disponible y va creciendo en función del contenido. Además tiene unos contenedores de plugins (**sortableContainer**) que se pueden reordenar entre si (de ahí el nombre). El objetivo de todo esto es crear la ilusión de estar trabajando con un documento, ya que todo el contenido va creciendo hacia abajo pero permite ciertas facilidades, ya que por ejemplo si se quisiera crear una lista de ejercicios, posicionarlos todos de manera absoluta (usando el sistema de cajas flotantes) sería algo tedioso y en caso de querer hacer algún cambio, ya sea de contenido o de posición, habría que mover el resto. Dentro de si puede contener `DaliBox`. 

También está preparado para recibir plugins de `PluginRibbon`, pero aquí el caso es más complejo que en `DaliCanvas` ya que pueden recibir tanto el propio `DaliBoxSortable`, como el **sortableContainer** (cualquiera de las celdas definidas) y también ha de estar preparado para permitir el intercambio de una celda a otra dentro de un mismo **sortableContainer** de un `DaliBox` mediante el sistema de arrastrar y soltar.

###DaliBox#
Es el componente principal y el más complejo con diferencia. Es el que se encarga de pintar la plantilla de un plugin y por tanto tiene muchas partes condicionadas al tipo de plugin. Por ejemplo, si se usa texto, se encarga de crear, mostrar y ocultar cuando debe la instancia de CKEditor asignada, además del espacio de trabajo. También tiene toda la lógica de la aplicación para permitir que se pueda cambiar de posición o de tamaño arrastrando o de mantener la relación de aspecto del plugin.

Por si no fuera suficiente, debido a la posibilidad de crear plugins dentro de plugins, tiene que ser capaz de crear dentro de si un contenido que no sabe cuál es. Esto se consigue gracias al método **renderChildren** que recorre el JSON devuelto de la plantilla del plugin, creando los elementos HTML que corresponda, y cuando se encuentra con un `<plugin />`, crea un `PluginPlaceholder` que recibe todas las "props" necesarias.

###PluginPlaceholder#
Se encarga de pintar dentro de un `DaliBox` los `DaliBox` correspondientes siguiendo el mismo sistema de filas y columnas usado en los **sortableContainer** de `DaliBoxSortable` (de hecho, un `PluginPlaceholder` se crea a partir de la propiedad **sortableContainers** del `DaliBox` padre, tal y como se indica en el estado de la aplicación).

###PageModal#
Es un modal simple que aparece al crear una nueva página para indicar de qué tipo se desea (de momento, diapositiva o documento).

###PluginConfigModal#
Es el modal encargado de mostrar lo que se indique en la plantilla de configuración de un plugin (si es que se especifica que lo necesite).

###Visor#
Es el modal encargado de mostrar una previsualización de la vista actual, pintando las plantillas del "modo visor" y permitiendo la interacción con ellas.