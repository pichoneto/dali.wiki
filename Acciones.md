Como ya se ha visto antes, las acciones son simples objetos que tienen un identificador único y pueden contener una propiedad que actúa como carga ("payload") de los nuevos valores que se quieran asignar al estado. A continuación se presenta parte de la lista de acciones usadas en el proyecto indicando el tipo ("type"), carga ("payload") y una breve descripción:

- **{type: SELECT_NAV_ITEM, payload: {id}}**: selecciona una vista.
- **{type: ADD_NAV_ITEM, payload: {id, name, parent, children, level, type, position}}**: añade una vista.
- **{type: REMOVE_NAV_ITEM, payload: {ids, parent, boxes}}**: borra una vista.
- **{type: REORDER_NAV_ITEM, payload: {itemId, newParent, type, newIndId, newChildrenInOrder}}**: reordena las vistas (se pueden cambiar las relaciones de parentesco).
- **{type: ADD_BOX, payload: {ids, type,  draggable, resizable, content, toolbar, config, state, initialParams}}**: añade un `DaliBox`.
- **{type: SELECT_BOX, payload: {id}}**: selecciona un `DaliBox`.
- **{type: MOVE_BOX, payload: {id, x, y}}**: asigna una nueva posición a un `DaliBox`.
- **{type: DUPLICATE_BOX, payload: {id, parent, container, children, newIds, newId }}**: duplica un `DaliBox`, incluyendo sus descendientes.
- **{type: UPDATE_BOX, payload: {id, content, toolbar, state}}**: actualiza el contenido de un `DaliBox`. Esto normalmente se debe a que se ha forzado la actualización del plugin o se ha hecho un cambio en su estado que ha hecho que el HTML generado por su plantilla cambie.
- **{type: DELETE_BOX, payload: {id, parent, container, children}}**: borra un `DaliBox`.
- **{type: RESIZE_SORTABLE_CONTAINER, payload: {id, parent, height}}**: cambia el tamaño de un `SortableContainer`.
- **{type: CHANGE_COLS, payload: {id, parent, distribution}}**: cambia la distribución de columnas en un `SortableContainer`.
- **{type: CHANGE_ROWS, payload: {id, parent, column, distribution}}**: cambia la distribución de filas en una columna dada de un `SortableContainer`.
- **{type: TOGGLE_TEXT_EDITOR, payload: {caller, value}}**: activa la edición de texto de un `DaliBox`.
- **{type: UPDATE_TOOLBAR, payload: {id, tab, accordions, name, value}}**: actualiza la barra de herramientas, ya sea porque cambia la distribución de botones o alguno de sus valores.
- **{type: COLLAPSE_TOOLBAR, payload: {id}}**: despliega o repliega la barra de herramientas.