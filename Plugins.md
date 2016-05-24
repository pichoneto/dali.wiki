##Dali.Plugins#
Este objeto contiene los métodos necesarios para cargar y obtener las definiciones y las instancias de los plugins, además de una serie de propiedades y funciones internas.

##Dali.Visor.Plugins#
Este objeto expone los métodos para trabajar con la lista de instancias de los plugins adecuadas al formato requerido por el visor y por el exportador (definición "modo visor"). Estos son:

- **get**: devuelve la instancia del plugin cuyo nombre es pasado como parámetro.

- **getAll**: devuelve las instancias de todos los plugins.

- **add**: crea una instancia de nueva de un plugin y la añade a la lista. En todo momento sólo va a haber una instancia de un plugin, si por alguna razón este método fuera llamado dos veces para el mismo plugin, la anterior instancia es sobreescrita. Recibe como parámetros el nombre del plugin y un booleano indicando si ha habido éxito al encontrar la definición del plugin específica para el "modo visor". Si es así, usa esta para instanciar el plugin, en caso contrario usa la definición del "modo editor".