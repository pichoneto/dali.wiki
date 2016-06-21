##Introducción#
React es una librería Javascript para la creación de interfaces desarrollada por Facebook y que actualmente usan gran cantidad de empresas como AirBnb, BBC, DailyMotion, Fotocasa, IMDb aparte del propio Facebook para Instagram, Whatsapp Web o la propia red social. Se podría pensar que es la V del patrón MVC (modelo-vista-controlador).

##Ideas clave#
- *Declarativo*: las interfaces se construyen dando por hecho que va a haber una serie de datos y si los datos cambian, la interfaz también lo hace de manera automática.
- *Basado en componentes*: la forma de trabajar es crear componentes reutilizables que tienen una serie de características y que permiten encapsular el código y probarlo muy fácilmente.
- *DOM Virtual*: como todos los componentes (y por tanto la interfaz diseñada) está escrito en Javascript, se puede mantener una copia del DOM en memoria llamado DOM Virtual y cada vez que algo cambia, se genera un DOM Virtual nuevo y se repinta toda la interfaz. Sin embargo, se hace uso de una serie de algoritmos que comparan de manera muy eficiente los cambios mínimos que hay que realizar en la nueva interfaz, intentando evitar crear o eliminar nodos en la medida de lo posible, lo que hace que los cambios se actualicen muy rápido.

##Descripción#
Para crear un componente, se debe llamar al método *createClass* de React (o extender al objeto *Component* de React si se usa Ecmascript 6) que acepta un objeto con la definición del componente. Este objeto ha de tener un método llamado *render* que devolverá la interfaz que ha de pintar y además puede tener acceso a un estado propio, a unas propiedades heredadas del padre ("props") y puede declarar una serie de métodos que regulan el ciclo de vida del componente. 

Por otro lado, una de las ventajas de usar React es que abstrae en la medida de lo posible los problemas de compatibilidad entre navegadores. Un ejemplo de esto es el sistema de eventos, ya que cada vez que se lanza un evento, queda envuelto en un objeto llamado `SyntheticEvent` que es reutilizado (es decir, tras tratarse, se sobreescriben sus valores al lanzarse otro para ganar tiempo) y que da acceso a las propiedades más usadas de los eventos (cancelar, detener la propagación, etc.) y al evento nativo del navegador por si se quisiera. 

A continuación se van a detallar algunos de los métodos y propiedades más interesantes:

- *render*: este método genera la interfaz que va a tener el componente. Esto puede realizarse de dos modos, o bien usando el método de React *createElement* que acepta el tipo de componente a pintar (o una cadena de texto si se trata de una etiqueta de HTML), las "props" (un objeto) y los hijos que va a contener o bien usando JSX. JSX es una sintaxis especialmente diseñada para este objetivo y tiene un formato XML que crea la ilusión de que se está escribiendo directamente HTML (lo cual es bueno siempre que no se olvide que no es HTML, sino algo que se transforma en Javascript, esto ha dado quebraderos de cabeza en más de una ocasión) permitiendo intercalar código Javascript bajo ciertas condiciones. 

 Una diferencia clave es que los atributos se asignan usando el símbolo _=_ y si se desea que sea algo simple, como texto, se puede poner directamente pero en caso contrario, se ha de encerrar entre llaves (este es un ejemplo del intercalado de código, se podría poner por ejemplo un valor de las "props" o el resultado de un operador ternario. Otro ejemplo de esto sería que dentro de cualquier elemento, es posible mostrar el valor de una variable declarada anteriormente o en las "props" encerrándola entre llaves o recorrerla (por ejemplo, usando la función "map").

 Si estos atributos se declaran en un componente, entonces formarán parte de las "props" del mismo. Si se trata de un elemento HTML, entonces React lo interpretará como el atributo correspondiente, pero algunos han de ser tratados de manera especial, ya que los que contienen guiones y los eventos se pasan a la notación "Camel Case" (la primera letra de cada palabra a partir de la segunda se pone en mayúsculas), los prefijos específicos de los navegadores también se transforman, el atributo "class" debe sustituirse por "className" y el estilo se trata como un objeto en el que las claves son los atributos típicos de CSS usando esta notación y los valores son los deseados. La excepción a esto son los atributos que empiezan por "data-" y "aria-".

 Si además, se quisiera acceder a un elemento específico de la interfaz para luego tratarlo en algún método del componente, React proporciona un atributo especial llamado "ref" (de referencia) al que se le asigna una cadena de texto y que está disponible en *this.refs*.

- *this.props*: como ya se ha visto anteriormente, contiene las propiedades que el componente padre ha pasado al componente actual. Pueden ser cualquier cosa (objetos, variables, funciones) y debe usarse sólo para leer datos.
- *this.state*: contiene el estado del componente. Para modificarlo se llama a *setState*, que recibe un objeto y fusiona las propiedades dadas con las existentes, aunque hacerlo no es inmediato y generalmente, provocará un repintado.
- *this.refs*: contiene los elementos de la interfaz que tienen el atributo *ref*, aunque son nulos hasta que no se pinte la interfaz. Es útil para usar librerías externas sobre elementos como pudiera ser aplicar un plugin de JQuery.

