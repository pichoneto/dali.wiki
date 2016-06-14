##Introducción#
Una de las principales características de Redux es que se basa en la inmutabilidad, es decir, cuando se quiere cambiar un objeto, no se le asigna el nuevo valor que se desee sino que se recrea por completo el objeto con el valor actualizado (el objeto no muta). La ventaja de esto es que se puede saber si el objeto ha mutado de manera inmediata (comparando por referencia en vez de por valor, y cuanto más profundo es el objeto, más se nota la diferencia) y si se tiene una librería gráfica que es capaz de repintar de manera eficiente la interfaz (como es el caso de React), se puede apreciar una mejora considerable del rendimiento general de la aplicación. 

Para cambiar el estado, principalmente se usa la función [`Object.assign`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) y la notación dispersa ([`...`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator)), ambas características definidas en las versiones 6 y 7 de Ecmascript, por lo que aún no están soportadas por todos los navegadores y se tienen que usar funciones traductoras al compilar para asegurar la compatibilidad. Sin embargo, esto no puede usarse en todos los casos necesarios y hay veces que lo que se hace es directamente asignar el nuevo objeto a la porción del estado deseado (por ejemplo, si se quiere reordenar un array de índices).

Para saber exactamente cómo funcionan estas dos características, lo mejor es consultar la documentación, pero a grandes rasgos lo que hacen es fusionar dos objetos y devolver uno nuevo, en el caso de `Object.assign`, el primer parámetro es un objeto vacío (es el que se devuelve y se rellena con el resultado de la función), el segundo es el objeto original (la parte del estado correspondiente) y el tercero es un objeto con las propiedades del segundo que se desean cambiar y sus nuevos valores. En el caso de la notación dispersa, se usa para indicar que se deben copiar todas las propiedades del objeto indicado y añadir las siguientes a un objeto nuevo (generalmente se usa para añadir elementos a un array). Sin embargo, se puede ver rápidamente que en el caso de querer borrar un elemento de un array, lo más sencillo es devolver uno nuevo filtrando el elemento no deseado.

Por otra parte, según las guías de diseño de Redux, es recomendable no tratar al estado como un árbol gigantesco de objetos sino de una manera algo más parecida a una base de datos, donde se tiene constancia de los identificadores de los objetos por un lado y de los mismos por otro. Esto ha demostrado ser cómodo en algunas ocasiones, ya que por ejemplo es muy sencillo saber el total de `DaliBox` que hay en una vista en un momento dado, recorrerlos o saber las relaciones de parentesco que hay entre ellos, dado que se guardan los identificadores de los `DaliBox` hijos y luego se dispone de un diccionario con todos ellos para acceder a sus datos en concreto.

##Descripción#
A continuación, se puede observar un estado de ejemplo y tras ello, una breve descripción de los elementos más relevantes.

```json
{
   "present":{
      "pageModalToggled":{
         "value":false,
         "caller":0
      },
      "boxesById":{
         "bs-1465904435114":{
            "id":"bs-1465904435114",
            "parent":"se-1465904435108",
            "container":0,
            "type":"sortable",
            "level":-1,
            "col":0,
            "row":0,
            "position":{
               "x":0,
               "y":0
            },
            "width":"100%",
            "text":null,
            "draggable":false,
            "resizable":false,
            "showTextEditor":false,
            "children":[
               "sc-1465904445563"
            ],
            "sortableContainers":{
               "sc-1465904445563":{
                  "children":[
                     "bo-1465904445570"
                  ],
                  "height":150,
                  "colDistribution":[
                     100
                  ],
                  "cols":[
                     [
                        100
                     ]
                  ]
               }
            }
         },
         "bo-1465904445570":{
            "id":"bo-1465904445570",
            "parent":"bs-1465904435114",
            "container":"sc-1465904445563",
            "type":"normal",
            "level":0,
            "col":0,
            "row":0,
            "position":{
               "x":0,
               "y":0
            },
            "width":"100%",
            "height":"100%",
            "content":{
               "node":"root",
               "child":[
                  {
                     "node":"element",
                     "tag":"div",
                     "attr":{
                        "style":{
                           "width":"100%",
                           "height":"100%"
                        },
                        "key":0
                     },
                     "child":[
                        {
                           "node":"element",
                           "tag":"img",
                           "attr":{
                              "style":{
                                 "width":"100%",
                                 "height":"100%",
                                 "borderRadius":"0%",
                                 "border":"0px solid #000000"
                              },
                              "src":"http://nemanjakovacevic.net/wp-content/uploads/2013/07/placeholder.png",
                              "key":0
                           }
                        }
                     ]
                  }
               ]
            },
            "text":null,
            "draggable":true,
            "resizable":false,
            "showTextEditor":false,
            "children":[],
            "sortableContainers":{

            }
         }       
      },
      "boxSelected":-1,
      "boxLevelSelected":0,
      "boxes":[
         "bs-1465904435114",
         "bo-1465904445570"
      ],
      "navItemsIds":[
         "se-1465904435108"
      ],
      "navItemSelected":"se-1465904435108",
      "navItemsById":{
         "0":{
            "id":0,
            "children":[
               "se-1465904435108"
            ],
            "boxes":[

            ],
            "level":0,
            "type":""
         },
         "se-1465904435108":{
            "id":"se-1465904435108",
            "name":"Section 1",
            "isExpanded":true,
            "parent":0,
            "children":[
               "pa-1465904455196"
            ],
            "boxes":[
               "bs-1465904435114"
            ],
            "level":1,
            "type":"section",
            "position":0,
            "titlesReduced":"expanded"
         }
      },
      "displayMode":"list",
      "toolbarsById":{
         "bs-1465904435114":{
            "id":"bs-1465904435114",
            "controls":{
               "main":{
                  "__name":"Main",
                  "accordions":{
                  }
               }
            },
            "config":{
            },
            "showTextEditor":false,
            "isCollapsed":false
         },
         "bo-1465904445570":{
            "id":"bo-1465904445570",
            "controls":{
               "main":{
                  "__name":"Main",
                  "accordions":{
                     "basic":{
                        "__name":"Basic",
                        "buttons":{
                           "url":{
                              "__name":"URL",
                              "type":"text",
                              "autoManaged":false,
                              "value":"http://nemanjakovacevic.net/wp-content/uploads/2013/07/placeholder.png"
                           },
                           "__aspectRatio":{
                              "__name":"Aspect Ratio",
                              "type":"checkbox",
                              "value":"checked",
                              "autoManaged":true
                           }
                        }
                     },
                     "style":{
                        "__name":"Style",
                        "buttons":{
                           "opacity":{
                              "__name":"Opacity",
                              "type":"number",
                              "value":1,
                              "min":0,
                              "max":1,
                              "step":0.1,
                              "autoManaged":true
                           },
                           "borderSize":{
                              "__name":"Border Size",
                              "type":"number",
                              "value":0,
                              "min":0,
                              "max":10,
                              "autoManaged":false
                           },
                           "borderColor":{
                              "__name":"Border Color",
                              "type":"color",
                              "value":"#000000",
                              "autoManaged":false
                           },
                           "borderRadius":{
                              "__name":"Border Radius",
                              "type":"number",
                              "value":"0",
                              "min":"0",
                              "max":"50",
                              "autoManaged":false
                           },
                           "borderStyle":{
                              "__name":"Border Style",
                              "type":"select",
                              "value":"solid",
                              "options":[
                                 "none",
                                 "hidden",
                                 "dotted",
                                 "dashed",
                                 "solid",
                                 "double",
                                 "groove",
                                 "ridge",
                                 "inset",
                                 "outset",
                                 "initial",
                                 "inherit"
                              ],
                              "autoManaged":false
                           }
                        }
                     },
                     "sortable":{
                        "__name":"Sortable",
                        "buttons":{
                           "width":{
                              "__name":"Width (%)",
                              "type":"number",
                              "value":100,
                              "min":0,
                              "max":100,
                              "step":5,
                              "autoManaged":true
                           },
                           "height":{
                              "__name":"Height (%)",
                              "type":"number",
                              "value":100,
                              "min":0,
                              "max":100,
                              "step":5,
                              "autoManaged":true
                           }
                        }
                     }
                  }
               },
               "other":{
                  "__name":"Other",
                  "accordions":{
                     "extra":{
                        "__name":"Extra",
                        "buttons":{
                           "test":{
                              "__name":"Test",
                              "type":"text",
                              "isAttribute":true,
                              "autoManaged":true
                           },
                           "alias":{
                              "__name":"Alias",
                              "type":"text",
                              "value":"",
                              "autoManaged":true,
                              "isAttribute":true
                           }
                        }
                     }
                  }
               }
            },
            "config":{
               "name":"BasicImage",
               "category":"image",
               "needsConfigModal":false,
               "needsTextEdition":false,
               "aspectRatioButtonConfig":{
                  "name":"Aspect Ratio",
                  "location":[
                     "main",
                     "basic"
                  ],
                  "defaultValue":"checked"
               },
               "icon":"fa-picture-o"
            },
            "state":{
               "url":"http://nemanjakovacevic.net/wp-content/uploads/2013/07/placeholder.png",
               "aspectRatio":"unchecked",
               "borderSize":0,
               "borderStyle":"solid",
               "borderRadius":0,
               "borderColor":"#000000",
               "thumbnailVisibility":"hidden",
               "__pluginContainerIds":{

               }
            },
            "showTextEditor":false,
            "isCollapsed":false
         }
      },
      "isBusy":""
   }
}
```

- Todo está englobado en el objeto _present_ porque cuando la aplicación se está ejecutando, en realidad se guarda el estado actual, el pasado, el futuro y el historial de acciones, para poder deshacerlas y rehacerlas.
- _boxesById_ es un diccionario que contiene todas los `DaliBox` usando su identificador como clave. Se puede apreciar que  cada una tiene mucha información entre la que destaca:
 - _id_: si se trata de un `DaliBox`, el identificador empieza por "bo-", si es un `DaliBoxSortable`, por "bs-".
 - _parent_: el identificador del padre. Puede ser tanto una vista (página o sección) como otro `DaliBox`.
 - _container_: el identificador del contenedor. Si es hijo de un `DaliBox`, estará alojado en un `SortableContainer` y esta propiedad guarda el identificador del mismo (este `SortableContainer` y probablemente otros aparecerán como hijos del  `DaliBox` padre.
 - _children_: array de identificadores de hijos (se refiere a `SortableContainer`, no a `DaliBox`).
 - _sortableContainers_: diccionario que contiene la definición de todos los `SortableContainer` hijos del `DaliBox` actual. Estos tienen un array de identificadores (esta vez de `DaliBox`), altura y distribución de filas y columnas del `SortableContainer`.
 - _content_: JSON que describe el HTML de la plantilla del plugin.
 - _text_: variable que guarda la salida exacta del CKEditor para reestablecerla al volver a editar. Sólo se usa si el plugin ha activado la edición de texto.
- _boxSelected_ almacena el identificador del `DaliBox` seleccionado o -1 si no hay ninguno.
- _boxes_ es un array con todos los identificadores de todos los `DaliBox` en el curso.
- _navItemsIds_ es un array con todos los identificadores de todas las vistas (páginas y secciones) del curso.
- _navItemsById_ es un diccionario que contiene todas las vistas usando su identificador como clave (se usa "se-" para las secciones y "pa-" para las páginas). Es de destacar que siempre existe una vista fantasma con identificador 0 que es el padre del resto.
- _toolbarsById_ es un diccionario con todas las barras de herramientas de los `DaliBox`, usando como clave el identificador del `DaliBox` correspondiente. Las siguientes propiedades son especialmente relevantes:
 - _controls_: contiene la definición de los botones de la barra de herramientas tal y como se especifique en el plugin. Además, aparecen una serie de botones de manera automática, como pueden ser los controles de altura y anchura cuando el `DaliBox` está dentro de un `SortableContainer` o una caja de texto para especificar el alias.
 - _config_: almacena la configuración del plugin.
 - _state_: almacena el estado del plugin.

##Mejoras futuras#
Eliminar las propiedades del estado que ya no se usen o que sean redundantes