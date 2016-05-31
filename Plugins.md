##Dali.Plugins#
Este objeto contiene los métodos necesarios para cargar los plugins y obtener las definiciones y las instancias de los mismos, además de una serie de propiedades y funciones internas.

- **pluginInstancesList**: este objeto contiene las instancias de los plugins.
- **plugins**: este array contiene los nombres de todos los plugins que se quieren cargar en la aplicación.
- **loadPluginFile**: dado el nombre de un plugin, esta función hace una llamada AJAX para cargar el fichero del plugin, tanto el del modo "editor" como el del modo "visor" (si lo tuviera). Por el formato que tienen los plugins, al ser cargados se añaden automáticamente a los objetos `Dali.Plugins` y `Dali.Visor.Plugins`.
- **pluginFactory**: esta función instancia el plugin como tal. Dada la dependencia que hay entre `Dali.Plugin` y los plugins concretos, se crea de un modo que ambos estén relacionados entre sí (el plugin recibe el `Dali.Plugin` como parámetro y al `Dali.Plugin` se le asigna la instancia mediante un método).
Hasta aquí eran propiedades privadas. Las siguientes están accesibles.
- **get**: dado el nombre de un plugin, devuelve su instancia.
- **getAll**: devuelve las instancias de todos los plugins.
- **getPluginsInCurrentView**: esta función hace una llamada a la API para obtener todos los tipos de plugin que se están utilizando en la vista actual.
- **loadAllAsync**: esta función crea un `Promise` por cada uno de los plugins declarados en el array **plugins** mencionado más arriba, llama a **loadPluginFile** y al finalizar añade a la lista **pluginInstancesList** la instancia del plugin creada con **pluginFactory**. Esta función devuelve una nueva `Promise` que con la lista de `Promise`s creadas anteriormente, lo que hace que todo el método sea asíncrono.

##Dali.Visor.Plugins#
Este objeto expone los métodos para trabajar con la lista de instancias de los plugins adecuadas al formato requerido por el visor y por el exportador (definición "modo visor"). Estos son:

- **get**: devuelve la instancia del plugin cuyo nombre es pasado como parámetro.

- **getAll**: devuelve las instancias de todos los plugins.

- **add**: crea una instancia de nueva de un plugin y la añade a la lista. En todo momento sólo va a haber una instancia de un plugin; si por alguna razón este método fuera llamado dos veces para el mismo plugin, la anterior instancia es sobreescrita. Recibe como parámetro el nombre del plugin. Si encuentra la definición del plugin específica para el "modo visor", usa esta para instanciar el plugin, en caso contrario, usa la definición del "modo editor".

Además, al cargar los plugins, sus definiciones se van guardando en este objeto.

##Mejoras futuras#
Compilar todos los archivos de plugins en uno solo para evitar tener que hacer una petición por plugin al servidor