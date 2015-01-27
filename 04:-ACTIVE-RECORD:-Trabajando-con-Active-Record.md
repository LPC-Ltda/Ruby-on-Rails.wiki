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

La lista de atributos asociados con una clase modelo de Active Record no está codificada explícitamente. En tiempo de ejecución, el modelo Active Record examina el esquema de la base de datos diréctamente desde el servidor. Agregar, remover y cambiar atributos y sus tipos es realizado por la manipulación de bases de datos misma vía migraciones de Active Record.

La implicación práctica del patrón de Active Record es que usted tiene que definir su estrcutura de tabla de base de datos y asegurarse de existen en la base de datos antes de trabajar en la persistencia de sus modelos. Algunas personar pueden tener complicaciones con esta filosofía de diseño, especialmente si ellos vienen de una preparación de diseño top-down.

El camino de Rails es indudablemente tener clases de modelos que mapean cercanamente su esquema de base de datos. Por otro lado, recuerde que usted puede tener modelos que son clases Ruby simples y no heredan de _ActiveRecord::Base_. Entre otras cosas, es común usar clases de modelos Ruby (No Active Record) para encapsular data y lógica para el nivel de vista.

###5.3.1 Valores de atributos por defecto

Las migraciones le permiten definir valores de atributos por defecto al pasar una opción `:default` al método `column`, pero la mayor parte del tiempo usted deseará setear los valores de los atributos por defecto en el nivel de modelo, no a nivel de la base de datos. Los valores por defecto son parte de su dominio lógico y deben ser puestos junto al resto del dominio lógico de su aplicación en el nivel del modelo.

Un ejemplo común es el caso cuando su modelo debe retornar el string "n/a" en lugar de un `nil` o string vacío para un atributo que o ha sido llenado aún. Parece suficientemente simple y es una buena forma de aprender cómo los atributos existen en tiempo de ejecución.

Para comenzar, vamos a preparara una spec rápido que describe el comportamiento deseado.
```
describe TimesheetEntry do
  it "has a category of 'n/a' if not available" do
    entry = TimesheetEntry.new
    expect(entry.category).to eq('n/a')
  end
end
```

Corrimos este spec y falla, como esperamos. Active Record no nos provee con ningún método a nivel de clase para definir valores por defecto para modelos declarativamente. Así que parece que tendremos que crear un descriptor de acceso atributo explícito que proporciona un valor por defecto.

Normalmente, los accesos a atributos son manejados mágicamente por el interior de Active Record, pero en este caso sobre escribiremos la magia  con un getter explícito. Todo lo que necesitamos hacer es definir un método con el mismo nombre que el atributo y usar el operador Ruby ||, el cual cortocircuitará si `@category` no es nil.
```
class TimesheetEntry < ActionRecord::Base
  def category
    @category || 'n/a'
  end
end
```

Ahora corremos el spec y pasa. Genial. Lo hicimos? No mucho, debemos probar un caso donde un valor real de categoría sea retornado. Insertaré un ejemplo con una categoría que no sea nil:
```
describe TimesheetEntry do
  it "returns category when available" do
    entry = TimesheetEntry.new(category: "TR4W")
    expect(entry.category).to eq('TR4W')
  end

  it "has a category of 'n/a' if not available" do
    entry = TimesheetEntry.new
    expect(entry.category).to eq('n/a')
  end
end
```
 Uh-oh. El primer spec falla. Parece que nuestro string por defeto "n/a" esta siendo retornado sin importar que. Esto significa que `@category` no está siendo seteado. Podríamos saber siquiera si esta siendo seteado o no? Este es un detalle de implementación de Active Record o no?

El hecho de que Rails no use variables de instancia como `@category` para almacenar los atributos del modelo es de hecho un detalle de implementación. Pero las instancias de modelos tienen un par de métodos -`write_attribute` y `read_attribute`- convenietemente provistos por Active Record con el propósito de sobre escribir los accesos por defecto, lo cual es exactamente lo que hemos tratado de hacer. Reparemos nuestra clase _TimesheetEntry_.
```
class TimesheetEntry < ActiveRecord::Base
  def category
    read_attribute(:category) || 'n/a'
  end
end
```

Ahora el epec pasa. Que tal un ejemplo de uso de `write_attribute`?
```
class SillyFortuneCookie < ActiveRecord::Base
  def message=(txt)
    write_attribute(:message, txt + ' in bed')
  end
end
```

Alternativamente, ambos ejemplos pueden ser escritos en las formas cortas de leer y escribir atributos, usando paréntesis cuadrados.
```
class Specification < ActiveRecord::Base
  def tolerance
    self[:toerance] || 'n/s'
  end
end

class SillyFortuneCookie < ActiveRecord::Base
  def message=(txt)
    self[:message] = txt + ' in bed')
  end
end
```

###5.3.2 Atributos serializados

Una de las características de Active Record más cool es la habilidad de marcar una columna del tipo text como serializada. Cualquier objeto (con más precisión, grafo de objetos) que se asigna a ese atributo será almacenado en la base de datos como YAML, formato de serialización nativa de Ruby

> Las columnas de texto usualmente tienen un máximo de 64K, y si sus atributos serializados exceden la restricción de tamaño, usted correrá dentro de un montón de errores. Por otro lado, si sus atributos serializados son tan grandes, usted deseará repensar lo que está haciendo. Al menos moverlos a una tabla separada y utilizar un tipo de columna más grande si el servidor lo permite.

Una de las primeras cosas que los nuevos desarrolladores de Rails hacen cuando descubren las declaraciones `serilaize` es usarlas para almacenar un hash de objetos arbitrarios relacionados con las preferencias del usuario. Por qué molestarse con la complejidad de una tabla de preferencias separada si usted puede denormalizar esa data dentro de la tabla de usuarios a cambio?
```
class User < ActiveRecord::Base
  serialize :preferences, Hash
end
```

El segundo parámetro opcional (usado en este ejemplo) toma una clase que limita el tipo de objeto que puede ser almacenado. El objeto serializado debe ser de esa clase al recuperarlo, o será levantada una _SerializationTypeMismatch_.

La API no nos da una forma simple de setear un valor por defecto. Esto es lamentable, porque sería bueno ser capaz de asumir que nuestros atributos de prefecencias está ya inicializados cuando deseamos usarlos.
```
user = User.new
# The following line will raise NoMethodError
# unless preferences has a default
user.preferences[:inline_help] = false
```

A menos que un valor haya ya sido seteado para el atributo, este será `nil`. Usted puede estar tentado a setear un string YAML por defecto para el atributo serializado al nivel de la base de datos para que no sea `nil`cuando usted esté usando un objeto recién creado:
```
add_column :users, :preferences, :text. default: "--- {}"
```

Sin embargo, esta aproximación no trabaja con MySQL 5.x, el cual ignora valores por defecto para valores de columnas de texto y binarias. Una posible solución es sobrecargar el método de lectura del atributo con lógica que seteará el valor por defecto si es `nil`
```
def preferences
  read_attribute(:preferences) || write_atribute(:preferences, {})
end
```

Yo prefiero este método sobre el otro, usando un callback `after_initialize`, porque este incurre en un pequeño golpe al desempeño cuando el atributo de preferencias es realmente usado y no al momento de hacer una cada instancia del objeto _User_ en su sistema.

###5.3.3 `ActiveRecord::Store`

Con la versión 3.2 Rails introduce la declaración `store`, la cual usa `serialize` detrás de la escena para declarar el almacenamiento llave/valor en una única columna.
```
class User < ActiveRecord::Base
  store :preferences
end
```

Un beneficio agregado de usar `store` es que su atributo serializado asignado es setado a un hash vacío por defecto, de esta forma elimina la necesidad de setear un valor por defecto sobre-escribiendo un método de lectura del atributo o setar una a nivel de base de datos, como fue hecho en la sección previa.

Es posible agregar una opción `:accessors` a la declaración `store`, la cual declara accesos de lectura/escritura en su modelo Active Record.
```
store _preferences, accessors: [:inline_help]
```

Escribir un método accesor store creará un par llave/valor dentro del atributo hash serializado, como se muestra en el siguiente ejemplo:

```
>> user = User.new
=> #<User id: nil, preferences: {}, ...>
>> user.inline_help = false
=> false
>> user.preferences
=> {"inline_help"=>false}
```

Alternatívamente, usted puede usar la declaración `store_accessor` para declarar accesos de lectura/escritura para atributos serializados.
```
store_accessor :inline_help
```

## CRUD: Create, Read, Update, y Delete

Las cuatro operaciones estándar de un sistema de bases de datos que se combinan para formar el acrónimo popular CRUD. Esto suena a algo negativo, porque es un sinónimo de _basura_ o _acumulación indeseada_, la palabra _crud_ en ingles tiene una connotación negativa. Sin embargo en los círculos de Rails, el uso de la palabra CRUD es benigno. De hecho, en capítulos anteriores, diseñar su aplicación para que funcione primariamente como operaciones CRUD que cumplen REST es considerado una buena práctica!

###5.4.1 Creando nuevas instancias Active Record

La forma más directa de crear una nueva instancia de un modelo Active Record es usando un constructor regular de Ruby: el método de clase `new`. Los nuevos objetos pueden ser instanciados ya sea vacios (al omitir parámetros) o preseteados con atributos pero no grabados aún. Sólo pase un hash cuyos campos llaves coincidan con los nombres de las columnas de la tabla. En ambas instancias, las llaves de atributos válidos están determinados por los nombres de columnas de la tabla asociada -Por lo tanto usted no puede tener atributos que no sean parte de las columnas de la tabla.

Usted puede descubrir si un objeto Active Record está grabado mirando el valor de su id o, usando los métodos `new_record?` y `persisted?`:
```
c = Client.new
=> #<Client id: nil, name: nil, code:nil>
>> c.new_record?
=> true
>> c.persisted?
=> false
```

Los constructores de Active Record toman un bloque opcional, el cual puede ser usado para hacer una inicialización adicional. El bloque es ejecutado después de que cualquier atributo pasado dentro sea seteado para la instancia:
```
>> c = Client.new do |client|
>> client.name = "Nile River Co."
>> client.code = "NRC"
>> end
=> #<Client id:1, name: "Nile River Co.", code: "NRC">
```

Active Record tiene un método de clase práctico `create` que crea una nueva instancia, la hace persistente en la base de datos, y retorna en una operación:
```
>> c = Client.create(name: "Nile River, Co.", code: "NRC")
=> #<Client id: 1, name: "Nile River, Co.", code: "NRC" ...>
```

El método `create` toma un bloque opcional igual que el método `new`.

### Leyendo objetos Active Record

Encontrar un objeto existente por su llave primaria es muy simple y es probablemente una de las primeras cosas que todos aprendimos acerca de Rails cuando comenzamos con el framework. Sólo invoque `find` con la clave de la instancia específica que usted desea recuperar. Recuerde que si no se encuentra una instancia una excepción _RecordNotFound_ es leventada.
```
>> first_project = Project.find(1)
=> #<Project id: 1 ...>
>> boom_clients = Client.find(99)
ActiveRecord::RecordNotFound: Couldn't find Client with ID-99
>> #<ActiveRecord::Relation [#<Client id: 1, name: "Paper Jam Printers"],
    code: "PJP" ...>, #<Client id: 2, name: "Goodness Steaks",
    code: "GOOD_STEAKS" ...>]>
>> first_client = Client.first
=> #<Client id: 1, name: "Paper Jam Printers", code: "PJP", ...>
```

A propósito, es muy común para métodos en Ruby retornar diferentes tipos dependiendo de los parámetros usados, como ilustra el ejemplo. Dependiendo de cómo es invocado `find`, usted obtendrá un objeto Active Record único o un arreglo de ellos.

Por conveniencia, `first`, `last` y `all` existen para aliviar el uso del método `find`.
```
>> Product.last
=> #<Product id: 1, name: "leaf", sku: nil,
    created_at: "2010-01-12 03:34:41", updated_at: "2010-01-12 03:34:41">
```

Finalmente, el método `find` tambén  comprende arreglos de ids y levanta una excepción _RecordNotFound_ si no puede encontrar todos los ids específicados:
```
>> Product.find([1, 2])
ActiveRecord::RecordNotFound: Couldn't find all Products with IDs (1, 2)
    (found 1 results, but was looking for 2)
```

###5.4.3 Atributos de lectura y escritura

Después de que usted ha recuperado una instancia del modelo desde la base de datos, usted puede acceder a sus columnas de muchas formas. La más simple (y fácil de leer) es simplemente con la notación punto:
```
>> first_client.name
=> "Paper Jam Printers"
>> first_client.code
=> "PJP"
```

El método privado `read_attribute` de Active Record. cubierto brevemente en una sección anterior, es útil conocerlo y viene bien cuando deseamos sobre-escribir un accesor de atributo por defecto. Para ilustrar, estando aún en la consola Rails,  sigo adelante y reabro la clase _Client_ y sobre-escribo el accesor `name` para retornar el valor desde la base de datos, sólo revertido.
```
>>class Client < ActiveRecord::Base
>>  def name
>>    read_attribute(:name).reverse
>>  end
>>end
=> nil
>> first_client.name
=> "sretnirP maJ repaP"
```

Esperemos que no sea dolorosamente obvio mostrar por que usted necesita `read_atribute` en este escenario. La recursión es una perra si no es esperada:
```
>> class Client < ActiveRecord::Base
>>   def name
>>     self.name.reverse
>>   end
>> end
=> nil
>> first_client.name
SystemStackError: stack level too deep
              from (irb) :21:in 'name'
              from (irb) :21:in 'name'
              from (irb) :24
```

Como se puede esperar  por la existencia de un método `read_attribute` (y como cubrimos en el capítulo anterior), hay también un método `write_attribute` que le permite cambiar valores de atributos. Tal como lo hicimos con los métodos de atributos getter, usted puede sobre-escribir el método setter y proveer su propio comportamiento:
```
class Project < ActiveRecord::Base
  # The description for a project cannot be changed to a blank string
  def description=(new_value)
    write_attribute(:description, new_value) unless new_value?
  end
end
```

El ejamplo precedente ilustra una forma de hacer una validación básica, ya que chequea que el valor no sea blanco antes de permitir la asignación. Sin embargo, como verá en el capítulo 8, "Validaciones", hay mejores formas de hacerlo.

**5.4.3.1 Notación hash**

Otra forma de acceder a los atributos es usando el operador `[attribute_name]`, el cual le da acceso al atributo como si fuera un hash regular.
```
>> first_client['name']
=> "Paper Jam Printers"
>> first_client[:name]
=> "Paper Jam Printers"
```

>_String versus Symbol_. Muchos métodos Rails aceptan parámetros símbolos y strings indiferentemente, y esto puede ser muy confuso. Cual es más correcto? La regla general es use símbolos cuando se trata del nombre de algo y strings cuando sea un valor. Usted usará símbolos cuando se trata de llaves de opciones o hashes.

**5.4.3.2 El método `attributes`**

Hay también un método àttributes` que retorna un hash con cada atributo y sus valores correspondientes como el retornado por `read_attribute`. Si usted usa su propios métodos de lectura y escritura personalizados, es importante recordar que `attributes` no usa lectores de atributos personalizados cuando accesa sus valores, pero `attributes=` (lo cual le permite hacer asignaciones masivas) invoca escritores de atributos personalizados.
```
>> first_client.attributes
=> {"name"=>"Paper Jam Printers", "code"=>"PJP", "id"=>1}
```

Siendo capaz de agarrar un hash de todos los atributos de una sola vez cuando usted desea iterar sobre todos ellos o pasarlos en masa a otra función. Note que el hash retornado desde `attributes` no es una referencia a una estructura interna de un objeto Active Record. Es una copia, lo cual significa que cambiar sus valores no tendrá efecto sobre el objeto desde el cual proviene.
```
>> atts = first_client.attributes
=> {"name"=>"Paper Jam Printers", "code"=>"PJP", "id"=>1}
>> atts["name"] = "Def Jam Printers"
=> "Def Jam Printers"
>> first_client.attributes
=> {"name"=>"Paper Jam Printers", "code"=>"PJP", "id"=>1}
```

Para hacer cambios a los atributos de un objeto Active Record en masa, es posible pasar un hash al escritor `attributes`.

###5.4.4 Accesando y manipulando atributos antes de sean ancasillados

Los adaptadores de conección de Active Record -clases que implementan el comportamiento específico de la base de datos- obtienen sus resultados como string, y Rails se ocupa de convertirlos a otros tipos de datos si es necesario basado en el tipo de la columna de la base de datos. Por ejemplo, lo tipos enteros son casteados a instancias de la clase de Ruby _Fixnum_, y así...

Incluso si usted está trabajando con una nueva instancia de un objeto Active Record y ha pasado en el constructor valores como string, ellos serán casteados a sus tipos propios cuando usted trate de acceder a estos valores como atributos.

Algunas veces usted deseará leer (o manipular) el dato de atributo puro sin que el cast de tipo ocurra primero, y esto puede ser hecho usando el accesor `attribute_before_type_cast` que es automáticamente creado en su modelo.

Por ejemplo, considere la necesidad de tratar con strings de tipo de cambio tipados para su usuario final. A menos que usted esté encapsulando valores de tipo de cambio en un clase tipo de cambio (muy recomendado, por lo demás), usted necesita tratar con ese maldito signo dollar y las comas.

Asumiendo que nuestro modelo _Timesheet_ tiene un atributo tasa definido del tipo `:decimal`, el siguiente código le sacará los caracteres raros antes del cast de tipos para una operación segura.
```
class Timesheet < ActiveRecord_Base
  before_validation :fix_rate

  def fix_rate
    self.[:rate] = rate_before_type_cast.tr('$, ','')
  end
end
```

###5.4.5 Volviendo a cargar (Reloading)

El método `reload` hace una consulta a la base de datos y resetea los atributos de un objeto Active Record. El argumento opcional options es pasado para encontrar cuando recargar para que usted lo pueda hacer, por ejemplo, `record.reload(lock: true)` para recargar el mismo registro con un lock de fila exclusivo. (Ver la sección "Lockeo de base de datos" después en este capítulo).

###5.4.6 Clonación

Producir una copia de un objeto Active Record es hecho simplemente llamando a `clone`, lo cual produce una copia superficial del objeto. Es importante notar que las asociaciones no pueden ser copiadas, incluso si ellas son almacenadas internamente como variables de la instancia.

###5.4.7 Consultas SQL personalizadas

El método de clase `find_by_sql` toma una consulta select de SQL y retorna un arreglo de objetos Active Record basado en el resultado. Aquí un ejemplo, el cual no necesitará nunca en una aplicación real:
```
>> Client.find_by_sql("select * from clients")
=> [#<Client id: 1, name: "Paper Jam Printers",
        code: "PJP" ...>, #<Client id: 2, name: "Goodness Steaks",
        code: "GOOD_STEAKS" ...>]
```

No podemos enfatizar esto lo suficiente: Usted debe cuidar usar `find_by_sql` sólo cuando realmente lo necesite! Primero, reduce la portabilidad de bases de datos. Cuando usted usa las operaciones de búsqueda normales de Active Record, Rails toma el cuidado de manejar las diferencias entre las bases de datos subyacentes por usted.

Note que Active Record ya tiene mucha funcionalidad empaquetada para abstraer las instrucciones SELECT -funcionalidad que no vale la pena volver a inventar. Hay muchos casos en los cuales pareciera que usted debe usar `find_by_sql` pero realmente no es necesario. Un caso común es cuando hacemos una consulta LIKE:
```
>> Client.find_by_sql("select * from clients where code like 'A%'")
=> [#<Client id: 1, name: "Amazon, Inc" ...>]
```

Y resulta que usted puede poner fácilmente una clausula LIKE dentro de una opción de condiciones:
```
>> params = "A"
>> Client.where("code like ?", "#{param}%")
=> [#<Client id: 1, name: "Amazon, Inc" ...>]
```

> Previniendo ataques de inyección de SQL. Bajo la cubierta, Rails _sanitiza_ su código permitiendo que usted parametrice su consulta. La sanitización previene ataques de inyección de SQL (http://guides.rubyonrails.org/security.html#sql-injection). Active Record ejecuta su SQL usando el método `connection.select_all`, iterando sobre el arreglo de hashes resultante e invocando su método `initialize` de Active Record para cada _fila_ en el conjunto de resultados.
Como se vería el ejemplo de esta sección sin parametrizar?
```
>> Client.where("code like '#{params[:code]}%'")
=> [#<Client id: 1, name: "Amazon, Inc" ...>]
```

Note la ausencia del signo de interrogación como un placeholder de una variable. Siempre recuerde que interpolar valores provistos por el usuario dentro de un fragmento SQL de cualquier tipo es siempre muy inseguro! Sólo imagine que puede pasar a su proyecto si un usuario malicioso llama una búsqueda insegura con `params[:code]` seteado a lo siguiente:
```
"Amazon'; DELETE FROM users;'
```

Este ejemplo particular puede fallar en su propio experimento. Lo retornado es muy específico al tipo de base de datos/driver que usted está usando. Algunos drivers de bases de datos populares pueden incluso tener características para ayudarlo a prevenir inyección de SQL. Yo pienso que es mejor estar seguro a lamentar.

El método `count_by_sql` funciona en una forma similar a `find_by_sql`.
```
>> Client.count_by_sql("select count(*) from clients")
=> 132
```

Una vez más, usted debe tener una razón especial para usarlo en lugar de las opciones más concisas de Active Record.

###5.4.8 El Cache de consulta

Por defecto, Rails intenta optimizar el desempeño encendiendo un cache de consultas simple. Este es un hash almacenado sobre el thread actual -uno pra cada conección base de datos activa. (La mayoría de los procesos Rails tendrán sólo uno).

Donde quiera que un `find` ocurre (o cualquier otro tipo de operación select) y el cache de consultas esté activo, el conjunto resultado correspondiente es almacenado en un hash con el SQL que fue usado para consultar por ellos como una llave. Si la misma instrucción SQL es usada nuevamente en otra operación, el resultado en cache es usado para generar un nuevo conjunto de objetos del modelo en lugar de volver a preguntar a la base de datos nuevamente.

Usted pueda habilitar el cache de consultas manualmente para envolver operaciones en un bloque `cache`, como en el siguiente ejemplo:
```
User.cache do
  puts User.first
  puts User.first
  puts User first
end
```

Chequee su `development.log` y verá las siguientes entradas:
```
User Load (0.1ms) SELECT "users".* FROM "users" ORDER BY "users", "id"
ASC LIMIT 1
CACHE (0.0ms) SELECT "users".* FROM "users" ORDER BY "users", "id"
ASC LIMIT 1 LIMIT 1
CACHE (0.0ms) SELECT "users".* FROM "users" ORDER BY "users", "id"
ASC LIMIT 1
```

La base de datos fue consultada sólo una vez. Intente un experimento similar en su consola sin el block `cache` y usted verá que tres eventos `User Load` serán loggeados.

Las operaciones de guardar y borrar hacen que el cache sea limpiado para prevenir la propagación de instancias con estados no válidos. Si usted encuentra necesario hacerlo por cualquier razón, llame al método de clase `clear_query_cache` para limpiar el cache de consultas manualmente.

**5.4.8.1 Loggeo**

