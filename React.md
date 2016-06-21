##Introducción#
React es una librería Javascript para la creación de interfaces desarrollada por Facebook y que actualmente usan gran cantidad de empresas como AirBnb, BBC, DailyMotion, Fotocasa, IMDb aparte del propio Facebook para Instagram, Whatsapp Web o la propia red social. Se podría pensar que es la V del patrón MVC (modelo-vista-controlador).

##Ideas clave#
- *Declarativo*: las interfaces se construyen dando por hecho que va a haber una serie de datos y si los datos cambian, la interfaz también lo hace de manera automática.
- *Basado en componentes*: la forma de trabajar es crear componentes reutilizables que tienen una serie de características y que permiten encapsular el código y probarlo muy fácilmente.
- *DOM Virtual*: como todos los componentes (y por tanto la interfaz diseñada) está escrito en Javascript, se puede mantener una copia del DOM en memoria llamado DOM Virtual y cada vez que algo cambia, se genera un DOM Virtual nuevo y se repinta toda la interfaz. Sin embargo, se hace uso de una serie de algoritmos que comparan de manera muy eficiente los cambios mínimos que hay que realizar en la nueva interfaz, intentando evitar crear o eliminar nodos en la medida de lo posible, lo que hace que los cambios se actualicen muy rápido.

##Descripción#
Para crear un componente, se debe llamar al método *createClass* de React (o extender al objeto *Component* de React si se usa Ecmascript 6) que acepta un objeto con la definición del componente. Este objeto ha de tener un método llamado *render* que devolverá la interfaz que ha de pintar y además puede tener acceso a un estado propio, a unas propiedades heredadas del padre ("props") y puede declarar una serie de métodos que regulan el ciclo de vida del componente.

- *render*: este método genera la interfaz que va a tener el componente. Esto puede realizarse de dos modos, o bien usando el método de React *createElement* que acepta el tipo de componente a pintar (o una cadena de texto si se trata de una etiqueta de HTML), las "props" (un objeto) y los hijos que va a contener o bien usando JSX. JSX es una sintaxis especialmente diseñada para este objetivo y tiene un formato XML que crea la ilusión de que se está escribiendo directamente HTML (lo cual es bueno siempre que no se olvide que no es HTML, sino algo que se transforma en Javascript, esto ha dado quebraderos de cabeza en más de una ocasión) permitiendo intercalar código Javascript bajo ciertas condiciones. A continuación se puede ver un fragmento de JSX:
 ```<Col id="colRight" xs={12} style={{height: '100%', width: (this.state.carouselShow? '83.333333%':'calc(100% - 80px)')}}>
                        <Row id="ribbonRow">
                            <PluginRibbon disabled={navItemsIds.length === 0 ? true : false}
                                          navItemSelected={navItemSelected}
                                          boxSelected={boxSelected}
                                          category={this.state.pluginTab}
                                          hideTab={this.state.hideTab}
                                          undoDisabled={undoDisabled}
                                          redoDisabled={redoDisabled}
                                          undo={() => {dispatch(ActionCreators.undo())}}
                                          redo={() => {dispatch(ActionCreators.redo())}}
                                          ribbonHeight={ribbonHeight+'px'}/>
                        </Row>
</Col>```
