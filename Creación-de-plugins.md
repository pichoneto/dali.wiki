##Contenedores de plugins#
Si en cualquier momento se desea que un plugin pueda alojar a otros plugins, lo único que hay que hacer es añadir en la plantilla una etiqueta de `<plugin />`. Esta etiqueta debe estar contenida en un elemento y ser su único descendiente (la forma más sencilla de hacer esto es crear un `<div>` que tenga las propiedades deseadas (color, tamaño, etc.) y hacer que contenga la etiqueta `<plugin />`). 

Además, el `<plugin />` debe tener un atributo llamado _"plugin-data-key"_ que tendrá como valor una clave única dentro del conjunto de `<plugin />`s que contenga la plantilla, para poder ser identificado correctamente y asignarle su contenido. Si se definiera también una plantilla para el visor, las claves han de ser iguales para poder mostrar el contenido creado en el editor.

A continuación se listarán el resto de atributos que pueden definirse para configurar un contenedor de plugins:
- _"plugin-data-resizable"_: si se incluye este atributo (no hace falta darle un valor), entonces se activará el redimensionado del mismo.
- _"plugin-data-initialHeight"_: el valor de este atributo indica el tamaño inicial que se desea que tenga el contenedor de plugins. Puede darse en cualquier unidad, ya sea relativa o absoluta. La forma de determinar el tamaño de los contenedores se realiza del siguiente modo:
 - Si tiene el atributo _"plugin-data-height"_, se usa su valor. En caso de no tenerlo, se crea y se le da el valor calculado a continuación.
 - Si tiene definido el atributo _"plugin-data-initialHeight"_, se usa su valor. Si no, continúa.
 - Si tiene definido el atributo _"plugin-data-resizable"_, se le da el valor 150 (píxeles). Si no, se le asigna el total de la altura del padre (100%). Tras esto, la altura queda guardada en _"plugin-data-height"_ y posteriormente en el estado del plugin.
- _"plugin-data-default"_: el valor de este atributo es una lista de nombres de plugins separados por espacios que se quiera añadir al contenedor según se cree.
- _"plugin-data-display-name_: es el valor que se utiliza en la barra de herramientas para identificar a este contenedor en concreto y poder configurarlo. Si no se asigna ninguno, toma por defecto el valor "Contenedor" y un número.


##Mejoras futuras#
Permitir que con el atributo _"plugin-data-default"_ se indique no sólo los nombres de los plugins que se quieran crear automáticamente en un contenedor, si no también su número, posición y estado inicial.

#Manual para la creación de un plugin#

##Preparación del entorno#

Antes de ponernos a programar nuestro plugin debemos crear las carpetas y los ficheros necesarios para ello:

1. Creamos una carpeta con el nombre del Plugin en el siguiente directorio:
<b>~/dali/plugins/<NombreDelPlugin></b>
2. Dentro de esta carpeta <NombreDelPlugin> podemos crear más carpetas, en función de lo que queramos que haga.
 - La carpeta _visor_ sirve para almacenar el comportamiento del plugin cuando se está visualizando, ya sea previsualizando o exportando el curso.
 - La carpeta _locales_ almacenará los archivos de traducción.
 - La carpeta _css_ almacenará los estilos.
 - El archivo _package.json_ definirá las dependencias que tenga de librerías externas, ya sea de paquetes npm como de librerías específicas descargadas dentro del proyecto.
3. Para definir el comportamiento del plugin, crearemos un archivo JavaScript con el mismo nombre que el del plugin <NombreDelPlugin>, tanto al nivel general como dentro de la carpeta visor (si queremos que el plugin tenga ese comportamiento).

_Estructura típica de un plugin_
<b>~/dali/plugins/<NombreDelPlugin>/<NombreDelPlugin>.js</b>
<b>~/dali/plugins/<NombreDelPlugin>/visor/<NombreDelPlugin>.js</b>
<b>~/dali/plugins/<NombreDelPlugin>/locales/es.js</b>
<b>~/dali/plugins/<NombreDelPlugin>/locales/en.js</b>

4. Después de crear los directorios y ficheros para nuestro plugin debemos decir a DALI que va a tener un nuevo plugin, Para ello vamos al fichero de <b>~/core/config.es6</b>. y añadimos una línea con el nombre del plugin en el apartado _pluginList_ (todas las líneas deben estar separadas por comas excepto la última)

```
#~/dist/core/config.es6
...
sections_have_content: false,
pluginList: [
  'BasicImage',
  'BasicText',
  'RichText',
  'BasicVideo',
  'Youtube',
  'Webpage',
  'CajasColor',
  'Container',
  'ListaNumerada',
  'RelacionaAll'
],
availableLanguages:[
  'en',
  'es'
]
...
```

En este momento deberíamos de tener nuestro entorno preparado para empezar a crear el plugin.

##Preparación del esqueleto:#
Tras preparar el entorno la siguiente tarea que debemos realizar es colocar el esqueleto base de nuestro plugin para más tarde ir rellenándolo. A lo largo del manual se irá explicando para qué sirve y qué debe ir dentro de cada función. Toda función que no se use no hace falta declararla.

###Preparación del esqueleto para el editor#
```
export function <NombreDelPlugin>(base){
  return{
    init: function(){
    },
    getConfig: function(){
    },
    getToolbar: function(){
    },
    getInitialState: function(){
    },
    getRenderTemplate: function(state){
    },
    getConfigTemplate: function(state){
    },
    afterRender: function(element, state){
    },
    handleToolbar: function(name, value){
    },
    _funciones auxiliares_: function(event, element, parent){
    }
  }
}
```

###Preparación del esqueleto para el visor#
```
export function <NombreDelPlugin>(base){
  return{
    init: function(){
    },
    getRenderTemplate: function(state){
    },
    _funciones auxiliares_: function(event, element, parent){
    }
  }
}
```

##Creación del plugin#
###Creación del plugin para el editor#

Una vez que tenemos la estructura de ficheros y el esqueleto necesario para desarrollar nuestro plugin vamos a ir rellenando poco a poco cada una de las partes del mismo.

Observamos es que nuestro plugin recibe como parámetro un objeto _base_. Este hace referencia al plugin base del que todos los plugins de la aplicación dependen. Principalmente lo necesitaremos para hacer uso de los métodos ```getState```, ```setState``` y ```registerExtraFunction```, que veremos más adelante en detalle.

####init#
Este método se usa para inicializar parámetros necesarios para el correcto funcionamiento del plugin. Se ejecuta una sola vez mientras se carga la aplicación. Un ejemplo es el registro de las funciones "extra" llamando a ```base.registerExtraFunction(fn, alias)```, siendo _fn_ la referencia a la función que queremos utilizar y _alias_ un parámetro opcional que se usará como alias para la función "extra" en el selector de funciones. Un ejemplo de esto sería:
```
export function BasicImage(base) {
  return {
    init: function () {
      base.registerExtraFunction(this.imageClick, "click");
    },
    ...
    imageClick: function (e) {
      alert("Hola");
    }
  };
}
```

De este modo, la función ```imageClick``` queda registrada para que todos los plugins puedan acceder a ella a través del alias "click".

####getConfig#
Aquí podremos configurar el plugin. Es prácticamente el único método obligatorio (el resto son más o menos opcionales). Debe devolver un objeto con la configuración:
```
getConfig: function () {
  return {
    name: <NombreDelPlugin>,
    displayName: Dali.i18n.t('PluginName'),
    category: 'image',
    aspectRatioButtonConfig: {
      location: ["main", "__sortable"],
      defaultValue: "checked"
    },
    icon: 'image'
  };
}
```
- **name**: debe ser una cadena de texto con el <NombreDelPlugin> que hemos utilizado todo el tiempo.
- **displayName** (opcional): es el nombre que aparecerá en la aplicación de cara al usuario. Si no se especifica, se usará **name**. Se puede usar un valor de los archivos de traducción usando _Dali.i18n.t("clave")_ siendo "clave" la clave asignada en estos archivos.
- **category** (opcional): define a qué sección de la barra superior debe añadirse, toma uno de los siguientes valores ("text", "image", "multimedia", "animations", "exercises"). Si no se asigna ninguno, tendrá por defecto el valor "text", si se asigna uno inválido, el plugin no aparecerá en la barra superior.
- **icon** (opcional): especifica el icono que aparecerá junto al nombre del plugin, debe seleccionarse de esta lista [iconos](https://material.io/icons/). Por defecto vale "fa-cogs" (es un engranaje).
- **isRich** (opcional): es un valor booleano que da acceso a las funcionalidades de plugins enriquecidos (aún en desarrollo). Por defecto, es falso.
- **flavor** (opcional): especifica de qué modo ha sido escrito el plugin, puede ser "plain" o "react". Por defecto es "plain" indicando que ha sido escrito usando JavaScript convencional.
- **needsConfigModal** (opcional): valor booleano que define si el plugin necesita un diálogo de configuración adicional. Por defecto es falso, pero si se le asigna el valor verdadero, entonces es necesario añadir el método ```getConfigTemplate``` al plugin para definir cómo es la interfaz de ese diálogo. Además, será lo primero que se muestre al añadir un plugin.
- **needsTextEdition** (opcional): valor booleano usado para especificar si el plugin necesitará hacer uso de las herramientas proporcionadas para la edición de texto. Por defecto es falso. Si se le asigna el valor verdadero, aparecerá en el estado una propiedad "oculta" llamada "__text" que contendrá el texto del plugin. Es la única situación en la que un plugin puede no tener el método ```getRenderTemplate```, ya que en caso de faltar, se genera automáticamente devolviendo  el valor de __text.
- **extraTextConfig** (opcional): es una cadena de texto separada por comas que especifica la activación de un plugin concreto de CKEditor para este plugin. Un ejemplo de ello sería que quisiéramos activar el plugin de CKEditor que permite cambiar el tamaño de la fuente y crear así un plugin TextoConTamañoDeFuenteSeleccionable. Por defecto, va vacío.
- **needsXMLEdition** (opcional): valor booleano que especifica si este plugin necesita de las herramientas de gestión de XMLs. Por defecto es falso.
- **allowFloatingBox** (opcional): valor booleano que determina si el plugin podrá ser añadido como caja flotante al curso (sin estar dentro de un contenedor). Por defecto es verdadero.
- **aspectRatioButtonConfig** (opcional) _DEPRECATED_: es un objeto que sirve para configurar el botón que bloquea la relación de aspecto al cambiar el tamaño del plugin. Tiene dos propiedades, una "location" que es un array en el que se va especificando las claves de los distintos antecesores que va a tener en la barra de herramientas (pestaña, acordeón y subacordeón si existiera), y otra "defaultValue" que especifica si tiene que estar activo o no inicialmente (por defecto, no). Esta configuración cambiará a un valor booleano ya que se fijará la localización (["main", "__sortable"]).


Después configuraremos la toolbar, esta toolbar es la que nos permite hacer todos los cambios necesarios, en edición, sobre el plugin. Antes de disponernos a generar una toolbar debemos entender de que partes se compone.

 * <b>Tabs:</b>  Son cada una de las pestañas que podemos encontrar en la toolbar. Dentro de la pestaña podemos encontrar varios acordeones que son como subpestañas y dentro de los acordeones puede haber sub-acordeones o botones/inputs.

 * <b>Accordions:</b> Son cada una de las subcategorias, si se encuentran dentro de una pestaña con acordeones principales, si en cambio se encuentran dentro de otro acordeón son subacordeones.

 * <b>Inputs/Buttons:</b> Se encuetran dentro de los acordeones o junto a subacordeones y nos permiten cambiar los parámetros de nuestro plugin.

Un esqueleto posible de la toolbar sería:

```
getToolbar: function(){
            let toolbar = {
                main: {
		__name: “NombrePestaña”,
		accordions : {
			Acordeon1:{
			__name: “NombreDelAcordeon1”,
			accordions: {
				subAcordion1: {
					__name: “subAcordeon1”,
					buttons: {
						//AQUI VA LA LISTA DE BOTONES
					},
				},
                                subAcordion2: {
					__name: “subAcordeon2”,
					buttons: {
						AQUI VA LA LISTA DE BOTONES
					},
				}
			},
			buttons: {
				//ESTO es otra lista de botones
			}
		}
	},
	otraTab: {
		__name: "nombreOtraTab",
		accordions: {
		//---
		},
                buttons: {

                }
        }
    }
}
```

Trás colocar este esqueleto vemos que lo que aporta valor son los inputs/Buttons que son los que nos van a permitir variar los plugins al interactuar con ellos. Podemos usar varios tipos siempre siguiendo esta estructura:

```
nombre: { 
	__name: ‘Nombre visible’,
	type: ‘tipo’,
		//--
		parámetros
		//--
	autoManaged: false
}
```

Podemos usar los siguientes tipos de Input/Button.

 * type: <b>'number',</b> lo usaremos cuando queramos que el valor que necesitamos sea númerico, como puede ser el número de elementos. Podemos darle los siguientes atributos:
  * value: que será el valor inicial
  * max: valor máximo que puede alcanzar
  * max: valor mínimo que puede alcanzar

 * type: <b>'checkbox',</b> lo usaremos para determinar si algo es verdadero o falso, sus parámetros son:
  * value : que será el valor inicial con el que se presente puede ser unchecked o checked

 * type: <b>'radio',</b> son ‘radio Buttons’ nos permitirá escoger una opción entre varias posibles sus parámetros posibles son:
  * value : que será la opción inicial
  * Options : que es un array en el que irán todas las opciones posibles

 * type: <b>'select',</b> tiene un comportamiento parecido al ‘radio’ pero se escoge entre una lista desplegable
  * value : que será la opción inicial
  * Options : que es un array en el que irán todas las opciones posibles

 * type: <b>'color',</b> permite elegir un color de manera escrita o mediante una paleta
  * value : valor inicial en hexadecimal #FFFFFF

 * type: <b>'text',</b> permite introducir un texto su parametro es:
  * value : que será el valor que tenga inicialmente


