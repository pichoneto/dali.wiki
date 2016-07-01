##Contenedores de plugins#
Si en cualquier momento se desea que un plugin pueda alojar a otros plugins, lo único que hay que hacer es añadir en la plantilla una etiqueta de `<plugin />`. Esta etiqueta debe estar contenida en un elemento y ser su único descendiente (la forma más sencilla de hacer esto es crear un `<div>` que tenga las propiedades deseadas (color, tamaño, etc.) y hacer que contenga la etiqueta `<plugin />`). 

Además, el `<plugin />` debe tener un atributo llamado _"plugin-data-key"_ que tendrá como valor una clave única dentro del conjunto de `<plugin />`s que contenga la plantilla, para poder ser identificado correctamente y asignarle su contenido. Si se definiera también una plantilla para el visor, las claves han de ser iguales para poder mostrar el contenido creado en el editor.

A continuación se listarán el resto de atributos que pueden definirse para configurar un contenedor de plugins:
- _"plugin-data-resizable"_: si se incluye este atributo (no hace falta darle un valor), entonces se activará el redimensionado del mismo.
- _"plugin-data-initialHeight"_: el valor de este atributo indica el tamaño inicial que se desea que tenga el contenedor de plugins. Puede darse en cualquier unidad, ya sea relativa o absoluta. La forma de determinar el tamaño se realiza del siguiente modo:
 - Si tiene el atributo _"plugin-data-height"_, se usa su valor. En caso de no tenerlo, se crea y se le da el valor calculado a continuación.
 - Si tiene definido el atributo _"plugin-data-initialHeight"_, se usa su valor. Si no, continúa.
 - Si tiene definido el atributo _"plugin-data-resizable"_, se le da el valor 150 (píxeles). Si no, se le asigna el total de la altura del padre (100%). Tras esto, la altura queda guardada en _"plugin-data-height"_ y posteriormente en el estado del plugin.
- _"plugin-data-default"_: el valor de este atributo es una lista de nombres de plugins separados por espacios que se quiera añadir al contenedor según se cree.

##Mejoras futuras#
Permitir que con el atributo _"plugin-data-default"_ se indique no sólo los nombres de los plugins que se quieran crear automáticamente en un contenedor, si no también su número, posición y estado inicial.

Reemplazar el valor de 150 píxeles por el de una constante definida en un fichero aparte.

#Manual para la creación de un plugin#

##Preparación del entorno#

Antes de ponernos a programar nuestro plugin debemos crear las carpetas y los ficheros necesarios para ello:

1. Creamos una carpeta con el nombre del Plugin en el siguiente directorio:
<b>~/dali/dist/Plugins/<NombreDelPlugin></b>
2. Dentro de esta carpeta <NombreDelPlugin> tenemos que crear  otra subcarpeta que se llame visor en ella irá el fichero correspondiente al plugin para su visualización en el previsualizador y en exportación.
 <b>~/dali/dist/Plugins/<NombreDelPlugin>/Visor</b>
3. Dentro de ambas carpetas debemos crear dos ficheros de igual nombre, uno en cada una,  uno servirá para el plugin en edición y otro para el visor.

      <b>~/dali/dist/plugins/NombreDeLaCarpeta/nombrePlugin.js</b>.  
      <b>~/dali/dist/plugins/NombreDeLaCarpeta/visor/nombrePlugin.js</b>.  

4. Después de crear los directorios y ficheros para nuestro plugin debemos decir a DALI que va a tener un nuevo plugin, Para ello vamos al fichero de <b>~/dist/lib/plugin.js</b>. y añadimos una línea con el nombre del plugin. 

```
#~/dist/lib/plugins.js
Dali.Plugins=(function(){
   var pluginInstancesList = {};
    var plugins = [
        'pluginA',
        'pluginB',
        'pluginC',

        //---

        'Añadimos el nombre del plugin'
    ];
…
```

En este momento deberíamos de tener nuestro entorno preparado para empezar a crear el plugin.

##Preparación del esqueleto:#
Tras preparar el entorno la siguiente tarea que debemos realizar es colocar el esqueleto base de nuestro plugin para más tarde ir rellenandolo. A lo largo del manual se irá explicando para qué sirve y qué debe ir dentro de cada función.

###Preparación del esqueleto para el editor#
```
Dali.Plugins[“NombrePlugin”] = function (base){
	return{
		getConfig: function(){
		},
		getToolbar: function(){
		},
		getInitialState: function(){
		},
		getRenderTemplate: function(state){
		},
		handleToolbar: function(name,value){
		},
		funciones: function(event,element,parent){
		}
	}
}
```

###Preparación del esqueleto para el visor#
```
Dali.Visor.Plugins[“NombrePlugin”] = function(){
	return{
		getRenderTemplate: function(state){
		},
		funciones: function(event,element,parent){
		}
	}
}
```

Una vez preparado el esqueleto debemos rellenar el plugin.

##Creación del plugin#
###Creación del plugin para el editor#

Una vez que tenemos la estructura de ficheros y el esqueleto necesario para desarrollar nuestro plugin vamos a ir rellenando poco a poco cada una de las partes del mismo.

Lo primero que vamos a hacer es configurar nuestro plugin, nos dirigimos a ```getConfig()``` y aquí debemos devolver un objeto en el que damos la información de  configuración de nuestro plugin.

 * nombre - <b>name</b> - será el nombre con el que aparecerá nuestro plugin en la barra de plugins.
 * categoria - <b>category</b> - debemos decir a qué categoría de plugins pertenece
 * icono - <b>icon</b> le damos el nombre del icono dentro de una biblioteca de favicons para que aparezca con esa miniatura dentro del programa.

Un ejemplo de getConfig sería el siguiente:

```
//---
      getConfig: function(){
            return {
                name: “NombrePlugin”,
                category: 'text',
                icon: 'fa-object'
            }
        },
//---
```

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


