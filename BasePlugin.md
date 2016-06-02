##Sobre el nombre#
El archivo BasePlugin.js contiene la definición de `Dali.Plugin`, que supone una capa de abstracción sobre los plugins para facilitar al desarrollador su creación. Es por esto que el archivo se llama de este modo, porque es una especie de base para los plugins, y a partir de ahora, cuando se quiera hacer referencia a `Dali.Plugin`, se hará indistintamente de este modo o usando `BasePlugin`.

##Funcionalidad#
La razón de la necesidad de esta "clase" es porque a la hora de definir la funcionalidad que se desea en un plugin, se detectaron patrones en el código que eran repetidos muy a menudo o llamadas a funciones con parámetros que hacían que el código fuera un poco confuso. Por esto, se decidió mover todo lo común de los plugins a `BasePlugin`, para simplificar el proceso de creación de plugins.

En cierto modo, `BasePlugin` se comporta como una clase estática, ya que aunque se instancie para cada uno de los plugins, estas instancias son indistinguibles dentro de un mismo tipo de plugin. Es por esto que `BasePlugin` necesita tener cierta información sobre la instancia con la que está trabajando en concreto, para poder aplicar los cambios necesarios usando las funciones definidas y luego reenviárselos al núcleo de la aplicación.

##Estructura#
Tiene las siguientes propiedades privadas:
- **descendant**: es una variable que almacena la instancia del plugin que se desea para poder acceder a sus métodos. Al instanciar `BasePlugin`, queda ya guardado el tipo de plugin que se usa y se puede acceder a través de esta variable, ya que no cambia.
- **state**: es una variable que almacena el estado concreto definido para el plugin. Cada vez que se llama a algún método, se actualiza si es ne cesario, ya que es gracias a esto por lo que se puede distinguir entre instancias del mismo tipo de plugin. En caso de que el plugin contuviera a otros, tiene una propiedad generada automáticamente llamada "__pluginContainerIds" que contiene información sobre los contenedores de plugins definidos en la plantilla.
- **id**: almacena el id asignado en el núcleo al `DaliBox` que contiene a este plugin para poder saber a quién aplicar los cambios que se deseen.
- **initialParams**: objeto que almacena una serie de parámetros iniciales que debe tener en cuenta el núcleo a la hora de crear el `DaliBox` contenedor del plugin, como por ejemplo la posición.
- **extraFunctions**: lista de funciones "extra" registradas en el plugin para que puedan ser accesibles desde otros plugins.
- **defaultFor**: función que recibe tres parámetros, "arg", "value" y "warn". Asigna el valor "value" a "arg" en caso de que este no estuviera definido y lanza el mensaje "warn" por la consola si está definido. Sirve para asignar valores por defecto a variables.
- **assignPluginContainerIds**: método que, dado el JSON al que es convertido el HTML generado por las plantillas definidas en el plugin, modifica los `<plugin />` asignándoles los atributos correspondientes encontrados en la propiedad "__pluginContainerIds" del estado si los hubiera. La primera vez que se renderiza el plugin no es usado, pero al ser creados los `sortableContainer`s en el núcleos y asignados unos identificadores, estos se guardan en esa propiedad del estado del plugin mencionada anteriormente. Gracias a esto es por lo que al volver a renderizar el plugin, los plugins contenidos en él no son borrados.

Tras esto, vienen los métodos "públicos":
- **create**: 