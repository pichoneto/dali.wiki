##Introducción#
Redux es un contenedor de estado predecible para aplicaciones Javascript. Ayuda a escribir aplicaciones que se comportan de manera consistente, se ejecutan en distintos entornos (cliente, servidor y nativo) y fáciles de testear. Además de eso, aporta grandes facilidades al desarrollo, como edición en vivo de código combinado con un debugger que permite saltos en el tiempo.

Se puede usar con cualquier librería de vistas, pero se lleva especialmente bien con React y es muy ligero (2kB incluyendo dependencias).

##Ideas clave#
Redux da una vuelta de tuerca sobre los pilares de [Flux](https://github.com/facebook/flux), pero evita su complejidad tomando ideas clave de [Elm](http://elm-lang.org/). Sus conceptos fundamentales se podrían enunciar del siguiente modo:
- Todo el estado de la aplicación se guarda en un árbol de objetos dentro de un único almacén (en inglés, "store").
- La única manera de cambiar el estado es emitir una acción, un objeto describiendo qué ha pasado.
- Para especificar cómo las acciones cambian el estado, se escriben funciones reductoras "puras" o reductores (en inglés, "reducers").

Si se compara con Flux, hay una diferencia muy importante y es que Redux ni tiene un Dispatcher ni soporta varios almacenes. Por contra, hay un único almacén con una única función reductora raíz. Al tiempo que la aplicación crece, en vez de ir añadiendo almacenes, lo recomendable es dividir el reductor raíz en reductores más pequeños que operen independientemente unos de otros en distintas partes del estado. Se puede comparar con React en el sentido de que hay un componente padre formado por muchos componentes hijos pequeños.

Esta arquitectura puede parecer demasiado compleja para aplicaciones pequeñas, pero lo bueno de este patrón es su habilidad para escalar y al mismo tiempo permite herramientas de desarrollo muy potentes ya que se puede detectar cada mutación del estado, su causa y sus consecuencias.