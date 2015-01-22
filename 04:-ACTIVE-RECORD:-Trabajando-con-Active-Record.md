>Un objeto que envuelve una fila en una tabla de base de datos o vista, encapsula el acceso a la base de datos, y agrega un dominio lógico sobre esa data -Martin Fowler, _Patterns of Enterprise Architecture

El patrón de Active Record, identificado por Martin Fowler en su trabajo seminal, _Patterns of Enterprise Architecture_, mapea un dominio clase a una tabla de base de datos y una instancia de esa clase a cada fila de esa base de datos. Es una aproximación simple que, aunque no perfectamente aplicable a todos los casos, provee un marco poderoso para el acceso a bases de datos y persistencia de objeto para su aplicación.

El marco Active Record de Rails incluyen mecanismo para representar modelos y sus relaciones, operaciones CRUD (create, read, update, y delete), búsquedas complejas, validaciones, callbacks, y muchas otras características. Descansa en gran medida en _convención sobre configuración_, así es fácil de usar cuando se está creando un nuevo esquema de base de datos que puede seguir esas convenciones, Sin embargo Active Record también provee seteo de configuración que le permiten adaptarla para trabajar bien con esquemas de bases de datos heredados que no necesariamente estén conformes a las convenciones Rails.

De acuerdo a Martin Fowler, entregando el dicurso de apertura en la conferencia Rails en 2006, Ruby on Rails ha tomado exitosamente el patrón Active Record mucho más allá que donde cualquiera podría pensar que podría ir. Esto le muestra que usted puede lograr cuando usted tiene un foco único sobre un conjunto de ideales, el cual en el caso de Rails es la simplicidad.

##5.1 Lo básico

