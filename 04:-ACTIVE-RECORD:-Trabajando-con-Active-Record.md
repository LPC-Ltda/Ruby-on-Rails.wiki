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

Por ejemplo, mire la clase _Client_ con algunas relaciones declaradas. Hablaremos de las asociaciones en extenso en el capítulo 7, "Asociaciones Active Record", pero lo único que quiero ilustrar es a que me refiero con "estilo macro".
```
class Client < ActiveRecord::Base
  has_many :billing_codes
  has_many :billable_weeks
  has_many :timessheets, through: :billable_weeks
end
```

Como resultado de estas tres declaraciones `has_many`, la clase _Client_ gana al menos tres nuevos atributos -objetos proxy que le permiten manipular las colecciones asociadas interactivamente.

Aún recuerdo la primera vez que me senté con amigo mio experimentado programador Java para enseñarle algo de Ruby on Rails. Después de minutos de profunda confusión, una ampolleta de luz casi visible apareció sobre su cabeza proclamo, "Oh, ellos son métodos!"

De hecho, son las antiguas llamadas regulares a métodos en el contexto de un objeto de clase. Dejamos los paréntesis fuera para enfatizar la intención declarativa. Es un tema de estilo, solo no me gustan con el paréntesis puesto en su lugar, como en el siguiente pedazo de código.
```
class Client < ActiveRecord::Base
  has_many(:billing_codes)
  has_many(:billable_weeks)
  has_many(:timessheets, through: :billable_weeks)
end
```

Cuando el intérprete Ruby carga _client.rb_, ejecuta estos métodos `has_many`, los cuales, una vez más, son definidos como métodos de la clase de Active Recors _Base_. Ellos son ejecutados en el contexto de la clase _Client_, agregando atributos que son subsecuentemente disponibles en el contexto en las instancias de _Client_. Este es un modelo de programación que es potencialmente extraño para principiantes pero rápidamente se vuelve la segunda naturaleza del programador Rails.

###5.2.2 Convención sobre configuración

Convención sobre configuración es uno de los principios guía de Ruby on Rails. Si seguimos las convenciones de Rails, muy poca configuración explícita es necesaria, lo cual contrasta con las resmas de configuración que es requerida para hacer incluso aplicaciones simples en otras tecnologías.

Esto no es que una nueva aplicación bootstrapeada venga con una configuración por defecto en su lugar ya, reflejando las convenciones que serán usadas. Es que las convenciones están respaldadas en el marco, realmente codificadas dentro de su comportamiento, y usted necesita sobre escribir el comportamiento por defecto cuando aplique.

Vale la pena mencionar que la mayoría de las configuraciones ocurren en cercana proximidad a lo que usted ha configurado. Usted verá las declaraciones de asociaciones, validaciones, y callbacks en la cima de la mayoria de los modelos Active Record.

Sospecho que la primera configuración explícita (sobre la convención) con la que muchos de nosotros debemos lidear en Active Record es el mapeo entre el nombre de la clase y la tabla de la base de datos, ya que por defecto Rails asume que el nombre de la base de datos es simplemente la forma en plural del nombre de la clase.

###5.2.3 Seteando nombres manualmente

Los métodos de seteo `table_name` y `primary_key` le permiten usar los nombres de tabla y llave primaria que usted guste, pero usted deberá especificarlos explícitamente en su clase modelo.
```
class Client < ActiveRecord::Base
  self.table_name = "CLIENT"
  self.primary_key = "CLIENT_ID"
end
```

Es sólo un par de líneas extras por modelo, pero en una aplicación grande esto agrega una complejidad innecesaria, así que no lo haga si realmente no tiene que.

Cuando usted usted no tiene la libertad de dictar las guías para asignar nombres para el esquema de su base de datos, por ejemplo cuando un grupo de DBA separado controla todos los esquemas de bases de datos, entonces usted probablemente no tendrá opción. Pero si usted tiene flexibilidad, usted debería sólo seguir las convenciones Rails. Ellas pueden no ser lo que usted solía hacer, pero seguirlas le ahorrará tiempo y dolores de cabeza.

###5.2.4 Esquemas de nombres heredados

Si usted está trabajando con esquemas heredados, usted estará tentado de setear automáticamente `table_name` por todos lados, lo necesite o no. Antes de acostumbrarse a hacer esto, aprenda las opciones adicionales disponibles que pueden ser mas DRY y harán su vida más fácil.

Asumimos que usted necesita apagar la pluralización de todas las tablas; usted puede setear el siguiente atributo en su _config/application.rb_.
```
config.active_record.pluralize_table_names = false
```

hay varios otros útiles atributos de _ActiveRecord::Base_, provistos para configurar Rails para trabajar con esquemas de nombres heredados.

**5.2.4.1 `primary_key_prefix_type`**

Accesos para el prefijo que se antepondrá a cada nombre de columna de llave primaria. Si `:table_name` es especificado, Active Record buscará _tableid_ en lugar de _id_ como la columna primaria. Si `:table_name_with_underscore` es especificado, Active Record buscará por `table_id` en lugar de `id`.

**5.2.4.2 `table_name_prefix`**

Algunos departamentos prefijan los nombres de tablas con el nombre de la base de datos. Setee este atributo para eliminar la inclusión de prefijos en los nombres de sus clases modelo.

**5.2.4.3 `table_name_suffix`

Similar al prefijo pero agrega un final común a todas los nombres de tablas.

## Definiendo atributos

