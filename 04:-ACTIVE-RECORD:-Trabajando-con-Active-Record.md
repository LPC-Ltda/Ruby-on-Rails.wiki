>Un objeto que envuelve una fila en una tabla de base de datos o vista, encapsula el acceso a la base de datos, y agrega un dominio lógico sobre esa data -Martin Fowler, _Patterns of Enterprise Architecture

El patrón de Active Record, identificado por Martin Fowler en su trabajo seminal, _Patterns of Enterprise Architecture_, mapea un dominio clase a una tabla de base de datos y una instancia de esa clase a cada fila de esa base de datos. Es una aproximación simple que, aunque no perfectamente aplicable a todos los casos, provee un marco poderoso para el acceso a bases de datos y persistencia de objeto para su aplicación.

El marco Active Record de Rails incluyen mecanismo para representar modelos y sus relaciones, operaciones CRUD (create, read, update, y delete), búsquedas complejas, validaciones, callbacks, y muchas otras características. Descansa en gran medida en _convención sobre configuración_, así es fácil de usar cuando se está creando un nuevo esquema de base de datos que puede seguir esas convenciones, Sin embargo Active Record también provee seteo de configuración que le permiten adaptarla para trabajar bien con esquemas de bases de datos heredados que no necesariamente estén conformes a las convenciones Rails.

De acuerdo a Martin Fowler, entregando el dicurso de apertura en la conferencia Rails en 2006, Ruby on Rails ha tomado exitosamente el patrón Active Record mucho más allá que donde cualquiera podría pensar que podría ir. Esto le muestra que usted puede lograr cuando usted tiene un foco único sobre un conjunto de ideales, el cual en el caso de Rails es la simplicidad.

##5.1 Lo básico

En aras de la exhaustividad, revisemos brevemente lo básico de cómo trabaja Active Record. Con el fin de crear un nueva clase de un modelo, lo primero que usted hace es declararlo como una subclase de _ActiveRecord::Base_, usando la sintaxis de extensión de clases de Ruby.
```
class Client < ActiveRecord::Base
end
```

Por convención, una clase ActiveRecord llamada _Client_ será mapeado a la tabla _clients_. Rails comprende la plurarización, como es cubierto en la sección "Pluralizacion" en el Capítulo 11, "Todo acerca de los Helpers". También por convención, Active Record esperará una columna _id_ para usar como llave primaria. Este será un entero y la incremento de la llave debe ser manejado automáticamente por el servidor de base de datos cuando esté creando un nuevo registro. Note cómo la clase misma no hace mención del nombre de la tabla, columnas o sus tipos de datos.

Cada instancia de una clase Active Record provee acceso a la data desde una fila de la tabla de la base de datos que la apoya en una forma orientada al objeto. Las columnas de esa fila son representadas como atributos de el objeto, usando conversiones de tipo directo (Strings Ruby para varchar, fechas Ruby para fechas, etc.) y sin validación de data por defecto. Los atributos son inferidos desde la definición de columnas perteneciente a la tabla con la que esta relacionada. La agregación, remoción y cambio de los atributos y sus tipos es realizado al cambiar las columnas de la tabla en la base de datos.

Cuando usted está corriendo un servidor Rails en modo desarrollo, los cambios en el esquema de base de datos son reflejados en los objetos Active Record inmediatamente vía el web browser. Sin embargo, si usted hace cambios al esquema mientras usted tiene su consola Rails corriendo, los cambios no se reflejarán automáticamente, aunque es posible tomar los cambios manualmente tipeando _reload!_ en la consola.

>Active Record es un gran ejemplo de la "Ruta Dorada" de Rails. Si se mantiene dentro de sus limitaciones, usted puede avanzar más lejos y rápido. Si se desvía del camino, usted se puede estancar en el lodo. Este camino dorado involucra muchas convenciones, como el nombrado de sus tablas en la forma plurar ("users"). Es común para desarrolladores que son nuevos en Rails y rivales de los evangelistas de los marcos web quejarse acerca de que las tablas se puedan llamar en una forma particular, de que no hay restricciones a nivel de base de datos, las llaves foráneas son manejadas todas mal, que los sistemas de empresas deben tener llaves primarias compuestas, y más. Saque el reclamo ahora mismo de su sistema, porque todos esos comportamientos por defecto son simplemente "por defecto" y en muchos casos pueden ser sobre-escritos con una simple línea de código o un plugin.

##5.3 Métodos estilo macro

La mayoría de las clases importantes que usted escribe mientras codifica una aplicación Rails son configuradas usando lo que yo llamo invocación de métodos estilo macro (también llamado en algunos círculos como lenguaje de dominio específico o DSL). Basicamente, la idea es tener un bloque de código altamente legible en la cima de su clase que deje inmediatamente claro como está configurada.

Las invocaciones estilo macro son usualmente ubicadas en la cima del archivos, y por buenas razones. Estos métodos declarativos el cuentan a Rails como manejar instancias, realizar validación de datos y callbacks, y relacionarse con otros modelos. Muchas de ellas hacen algo de metaprogramación, lo que significa que agregan comportamiento a su clase en tiempo de ejecución en la forma de variables de instancias y métodos.

###5.2.1 Declaración de relaciones

