>Un objeto que envuelve una fila de una tabla o vista de una base de datos, encapsula el acceso a la base de datos, y agrega lógica de dominio sobre esa data -Martin Fowler, _Patterns of Enterprise Architecture_

El _pattern de Active Record_, identificado por Martin Fowler en su trabajo seminal, _Patterns of Enterprise Architecture_, mapea una clase dominio a una tabla de base de datos y una instancia de esa clase a cada fila de esa base de datos. Es una aproximación simple que, aunque no perfectamente aplicable a todos los casos, provee un marco poderoso para el acceso a la bases de datos y a la persistencia de objeto en su aplicación.

El framework Active Record de Rails  es una implemantación del pattern e incluyen mecanismo para representar modelos y sus relaciones, operaciones CRUD (create, read, update, y delete), búsquedas complejas, validaciones, callbacks, y muchas otras características. 

Al igual que el resto de Rails, Active Record descansa en gran medida en _convención sobre configuración_: Es fácil usarlo cuando usted comienza un proyecto con un nuevo schema de base de datos siguiendo estas convenciones, Sin embargo Active Record también provee seteo de configuración que le permiten adaptarlo para trabajar bien con esquemas de bases de datos heredados que no necesariamente estén conformes a las convenciones Rails.

De acuerdo a Martin Fowler, en el dicurso de apertura en la conferencia Rails en 2006, Ruby on Rails ha tomado exitosamente el patrón Active Record mucho más allá que donde cualquiera podría pensar que podía ir. Esto le muestra qué puede lograr cuando usted tiene un foco único sobre un conjunto de ideales, el cual en el caso de Rails es la simplicidad.

## 5.1 Lo básico

En aras de la exhaustividad, revisemos brevemente lo básico de cómo trabaja Active Record. Con el fin de crear un nueva clase de un modelo, lo primero que usted hace es declararlo como una subclase de `ApplicationRecord`, usando la sintaxis de extensión de clases de Ruby.
```
class Client < ApplicationRecord
end
```

> `ApplicationRecord` es el modelo padre por defecto para todos los modelos a partir de Rails 5. Esta es una clase abstracta heredada de `ActiveRecord::Base`. Si usted viene de versiones anteriores, no se preocupe, sus modelos que heredan desde `ActiveRecord::Base` funcionarán aun.

Por convención, una clase ActiveRecord llamada `Client` será mapeada a la tabla `clients`. Rails comprende la plurarización, tal como es cubierta en la sección "Pluralizacion" en el Capítulo 11. 

También por convención, Active Record esperará una columna `id` para usar como llave primaria. Este será un entero y el incremento de la llave debe ser manejado automáticamente por el servidor de base de datos cuando esté creando un nuevo registro. Note cómo la clase misma no hace mención del nombre de la tabla, columnas o sus tipos de datos.

Cada instancia de una clase Active Record provee acceso a la data de una fila de la tabla de la base de datos que la respalda, en una forma orientada al objeto. Las columnas de esa fila son representadas como atributos de el objeto, usando conversiones de tipo directo (Strings Ruby para varchar, fechas Ruby para fechas, etc.) y sin validación de data por defecto. Los atributos son inferidos desde la definición de columnas perteneciente a la tabla con la que esta relacionada. La agregación, remoción y cambio de los atributos y sus tipos es realizado al cambiar las columnas de la tabla en la base de datos.

Cuando usted está corriendo un servidor Rails en modo desarrollo, los cambios en el esquema de base de datos son reflejados en los objetos Active Record inmediatamente vía el web browser. Sin embargo, si usted hace cambios al esquema mientras usted tiene su consola Rails corriendo, los cambios no se reflejarán automáticamente, aunque es posible tomar los cambios manualmente tipeando `reload!` en la consola.

>Active Record es un gran ejemplo de la "Ruta Dorada" de Rails. Si se mantiene dentro de sus limitaciones, usted puede avanzar más lejos y rápido. Si se desvía del camino, usted se puede estancar en el lodo. Este camino dorado involucra muchas convenciones, como el nombrado de sus tablas en la forma plurar ("users"). Es común para desarrolladores que son nuevos en Rails y rivales de los evangelistas de los frameworks web quejarse acerca de que las tablas se puedan llamar en una forma particular, de cómo no hay restricciones a nivel de base de datos, que las llaves foráneas se manejan todas mal, que los sistemas de empresas deben tener llaves primarias compuestas, y más. Saque el reclamo ahora mismo de su sistema, porque todos esos comportamientos por defecto son simplemente "por defecto" y en la mayoría de los casos pueden ser sobre-escritos con una simple línea de código o un plugin.

## 5.2 Métodos estilo macro

La mayoría de las clases importantes que usted escribe mientras codifica una aplicación Rails son configuradas usando lo que yo llamo invocación de métodos estilo macro (también llamado en algunos círculos como lenguaje de dominio específico o DSL). Basicamente, la idea es tener un bloque de código altamente legible en la cima de su clase que deje inmediatamente claro como está configurada.

Las invocaciones estilo macro son usualmente ubicadas en la cima del archivos, y por buenas razones. Estos métodos declarativos le cuentan a Rails como manejar instancias, realizar validación de datos y callbacks, y relacionarse con otros modelos. Muchas de ellas hacen algo de metaprogramación, lo que significa que agregan comportamiento a su clase en tiempo de ejecución en la forma de variables de instancias y métodos.

### 5.2.1 Declaración de relaciones

Por ejemplo, mire la clase `Client` con algunas relaciones declaradas. Hablaremos de las asociaciones en extenso en el capítulo 7, "Asociaciones Active Record", pero lo único que quiero ilustrar es a que me refiero con "estilo macro".
```
class Client < ActiveRecord::Base
  has_many :billing_codes
  has_many :billable_weeks
  has_many :timessheets, through: :billable_weeks
end
```

Como resultado de estas tres declaraciones `has_many`, la clase `Client` gana al menos tres nuevos atributos -objetos proxy que le permiten manipular las colecciones asociadas interactivamente.

Aún recuerdo la primera vez que me senté con amigo un mio experimentado programador Java para enseñarle algo de Ruby on Rails. Después de minutos de profunda confusión, una ampolleta de luz casi visible apareció sobre su cabeza proclamo, "Oh, ellos son métodos!"

De hecho, son llamadas de métodos antiguos habituales, en el contexto del objeto de clase (en lugar de una de sus instancias). Dejamos los paréntesis fuera para enfatizar la intención declarativa. Es un tema de estilo, solo no me gustan con el paréntesis puesto en su lugar, como en el siguiente pedazo de código.
```
class Client < ActiveRecord::Base
  has_many(:billing_codes)
  has_many(:billable_weeks)
  has_many(:timessheets, through: :billable_weeks)
end
```

Cuando el intérprete Ruby carga `client.rb`, ejecuta estos métodos `has_many`, que son definidos como métodos de la clase `Base` de Active Recors. Ellos son ejecutados en el contexto de la clase `Client`, agregando atributos que están subsecuentemente disponibles en el contexto en las instancias de `Client`. Este es un modelo de programación que es potencialmente extraño para principiantes pero rápidamente se vuelve la segunda naturaleza del programador Rails.

### 5.2.2 Convención sobre configuración

_Convención sobre configuración_ es uno de los principios guía de Ruby on Rails. Si seguimos las convenciones de Rails, muy poca configuración explícita es necesaria, lo cual contrasta con las resmas de configuración que es requerida para hacer incluso aplicaciones simples en otras tecnologías.

Esto no es que una nueva aplicación con el contenido mínomo (bootstraped) venga con una configuración por defecto en su lugar ya, reflejando las convenciones que serán usadas. Es que las convenciones están respaldadas dentro del framework, codificadas en firme dentro de su comportamiento, y usted necesita sobre escribir el comportamiento por defecto con configuraciones explícitas sólo cuando aplique.

Vale la pena mencionar que la mayoría de las configuraciones ocurren con mucha proximidad a lo que usted ha configurado. Usted verá las declaraciones de asociaciones, validaciones, y callbacks en la cima de la mayoría de los modelos Active Record.

Sospecho que el primer ejemplo de configuración explícita (sobre la convención) con la que muchos de nosotros debemos lidear en Active Record es el mapeo entre el nombre de la clase y la tabla de la base de datos, ya que por defecto Rails asume que el nombre de la base de datos es simplemente la forma en plural del nombre de la clase.

###5.2.3 Seteando nombres manualmente

Los métodos de seteo `table_name` y `primary_key` le permiten usar los nombres de tabla y llave primaria que usted guste, pero usted deberá especificarlos explícitamente en su clase modelo.
```
class Client < ApplicationRecord
  self.table_name = "CLIENT"
  self.primary_key = "CID"
end
```

Es sólo un par de líneas extras por modelo, pero no lo haga si no es absolutamente necesario. Un ejemplo de necesidad es en las grandes organizaciones donde usted no tiene la libertad de dictar las directrices respecto a los nombres de sus schemas de bases de datos. En muchos de esos lugares un grupo DBA separado controla todos los schemas de bases de datos. Pero si usted tiene la flexibilidad de elegir los estándar de su schema, usted debe realmente sólo seguir las convenciones de Rails. Ellas pueden no ser lo que usted solía hacer, pero seguirlas le ahorrará tiempo y dolores de cabeza.

### 5.2.4 Esquemas de nombres heredados

Si usted está trabajando con esquemas heredados, estará tentado de setear `table_name` automáticamente por todos lados, lo necesite o no. Antes de acostumbrarse a hacer esto, aprenda las opciones adicionales disponibles que pueden ser mas DRY y harán su vida más fácil.

Asumamos que usted necesita apagar la pluralización de todas las tablas; usted puede setear el siguiente atributo en su `config/application.rb`.
```
config.active_record.pluralize_table_names = false
```

hay varios otros útiles atributos de `ActiveRecord::Base`, provistos para configurar Rails para trabajar con esquemas de nombres heredados.

**5.2.4.1 `primary_key_prefix_type`**

Accesors para el tipo de prefijo que se antepondrá a cada nombre de columna de llave primaria. Si `:table_name` es especificado, Active Record buscará `tableid` en lugar de `id` como la columna primaria. Si `:table_name_with_underscore` es especificado, Active Record buscará `table_id` en lugar de `id`.

**5.2.4.2 `table_name_prefix`**

Algunos departamentos prefijan los nombres de tablas con el nombre de la base de datos. Setee este atributo para eliminar la necesidad de incluir prefijos en los nombres de todas sus clases modelo.

**5.2.4.3 `table_name_suffix`

Similar al prefijo pero agrega un final común a todas los nombres de tablas.

##5.3 Definiendo atributos

La lista de atributos asociados con una clase modelo de Active Record no está codificada explícitamente. En tiempo de ejecución, el modelo Active Record examina el esquema de la base de datos diréctamente desde el servidor. El agregar, remover y cambiar atributos y sus tipos es realizado por la manipulación de bases de datos misma vía migraciones de Active Record.

La implicancia práctica del patrón de Active Record es que usted tiene que definir su estructura de tabla de base de datos y asegurarse de existen en la base de datos antes de trabajar en la persistencia de sus modelos. Algunas personar pueden tener complicaciones con esta filosofía de diseño, especialmente si ellos vienen de una preparación de diseño top-down.

El camino de Rails es indudablemente tener clases de modelos que se relacionan cercanamente su schema de base de datos. Por otro lado, recuerde que usted puede tener modelos que son clases Ruby simples y no heredan de `ActiveRecord::Base`. Entre otras cosas, es común usar clases de modelos Ruby (No Active Record) para encapsular data y lógica para el nivel de vista.

###5.3.1 Valores de atributos por defecto

Las migraciones le permiten definir valores de atributos por defecto al pasar una opción `:default` al método `column`, pero la mayor parte del tiempo usted deseará setear los valores de los atributos por defecto en el nivel de modelo, no a nivel de la base de datos. Los valores por defecto son parte de su dominio lógico y deben ser puestos junto al resto del dominio lógico de su aplicación en el nivel del modelo.

Un ejemplo común es el caso cuando su modelo debe retornar el string "n/a" en lugar de un `nil` o string vacío para un atributo que no ha sido llenado aún. Parece suficientemente simple y es una buena forma de aprender cómo los atributos existen en tiempo de ejecución.

Para comenzar, vamos a preparara una spec rápido que describe el comportamiento deseado.
```
describe TimesheetEntry do
  it "has a category of 'n/a' if not available" do
    entry = TimesheetEntry.new
    expect(entry.category).to eq('n/a')
  end
end
```

Corrimos este spec y falla. Active Record no nos provee con ningún método a nivel de clase para definir valores por defecto para modelos declarativamente. Así que parece que tendremos que crear un accesor de atributo explícito que proporcione un valor por defecto.

Normalmente, los accesor a atributos son manejados mágicamente por el interior de Active Record, pero en este caso sobre escribiremos la magia  con un getter explícito. Todo lo que necesitamos hacer es definir un método con el mismo nombre que el atributo y usar el operador Ruby ||, el cual cortocircuitará si `@category` no es nil.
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

El hecho de que Rails no use variables de instancia como `@category` para almacenar los atributos del modelo es de hecho un detalle de implementación. Pero las instancias de modelos tienen un par de métodos -`write_attribute` y `read_attribute`- convenietemente provistos por Active Record con el propósito de sobre escribir los accesors por defecto, lo cual es exactamente lo que hemos tratado de hacer. Reparemos nuestra clase `TimesheetEntry`.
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
    self[:tolerance] || 'n/s'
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

> Las columnas de texto usualmente tienen un máximo de 64K, y si sus atributos serializados exceden la restricción de tamaño, usted correrá dentro de un montón de errores. Por otro lado, si sus atributos serializados son tan grandes, usted deseará repensar lo que está haciendo. Al menos moverlos a una tabla separada o utilizar un tipo de columna más grande si el servidor lo permite.

Una de las primeras cosas que los nuevos desarrolladores de Rails hacen cuando descubren las declaraciones `serialize` es usarlas para almacenar un hash de objetos arbitrarios relacionados con las preferencias del usuario. Por qué molestarse con la complejidad de una tabla de preferencias separada si usted puede denormalizar esa data dentro de la tabla de usuarios a cambio?
```
class User < ActiveRecord::Base
  serialize :preferences, Hash
end
```

El segundo parámetro opcional (usado en este ejemplo) toma una clase que limita el tipo de objeto que puede ser almacenado. El objeto serializado debe ser de esa clase al recuperarlo, o será levantada una `SerializationTypeMismatch`.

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

Yo prefiero este método sobre el alternativo, usando un callback `after_initialize`, porque este incurre en un pequeño golpe al desempeño sólo cuando el atributo de preferencias es realmente usado y no al momento de hacer cada instancia del objeto `User` en su sistema.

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
store :preferences, accessors: [:inline_help]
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

Alternatívamente, usted puede usar la declaración `store_accessor` para declarar accesors de lectura/escritura para atributos serializados.
```
store_accessor :inline_help
```

##5.4 CRUD: Create, Read, Update, y Delete

Las cuatro operaciones estándar de un sistema de bases de datos que se combinan para formar el acrónimo popular CRUD. Esto suena a algo negativo, porque es un sinónimo de _basura_ o _acumulación indeseada_, la palabra _crud_ en ingles tiene una connotación negativa. Sin embargo en los círculos de Rails, el uso de la palabra CRUD es benigna. De hecho, en capítulos anteriores, diseñar su aplicación para que funcione primariamente como operaciones CRUD que cumplen REST es considerado una buena práctica!

###5.4.1 Creando nuevas instancias Active Record

La forma más directa de crear una nueva instancia de un modelo Active Record es usando un constructor regular de Ruby: el método de clase `new`. Los nuevos objetos pueden ser instanciados ya sea vacíos (al omitir parámetros) o preseteados con atributos pero no grabados aún. Sólo pase un hash cuyos campos llaves coincidan con los nombres de las columnas de la tabla. En ambas instancias, las llaves de atributos válidos están determinados por los nombres de columnas de la tabla asociada -Por lo tanto usted no puede tener atributos que no sean parte de las columnas de la tabla.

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

Active Record tiene un método de clase práctico `create` que crea una nueva instancia, la hace persistente en la base de datos, y retorna todo en una sola operación:
```
>> c = Client.create(name: "Nile River, Co.", code: "NRC")
=> #<Client id: 1, name: "Nile River, Co.", code: "NRC" ...>
```

El método `create` toma un bloque opcional igual que el método `new`.

###5.4.2 Leyendo objetos Active Record

Encontrar un objeto existente por su llave primaria es muy simple y es probablemente una de las primeras cosas que todos aprendimos acerca de Rails cuando comenzamos con el framework. Sólo invoque `find` con la clave de la instancia específica que usted desea recuperar. Recuerde que si no se encuentra una instancia una excepción `RecordNotFound` es levantada.
```
>> first_project = Project.find(1)
=> #<Project id: 1 ...>
>> boom_clients = Client.find(99)
ActiveRecord::RecordNotFound: Couldn't find Client with ID-99
>> all_clients = Client.all
=> #<ActiveRecord::Relation [#<Client id: 1, name: "Paper Jam Printers"],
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

Finalmente, el método `find` también  comprende arreglos de ids y levanta una excepción `RecordNotFound` si no puede encontrar todos los ids específicados:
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

El método privado `read_attribute` de Active Record. cubierto brevemente en una sección anterior, es útil conocerlo y viene bien cuando deseamos sobre-escribir un accesor de atributo por defecto. Para ilustrar, estando aún en la consola Rails,  sigo adelante y reabro la clase `Client` y sobre-escribo el accesor `name` para retornar el valor desde la base de datos, sólo revertido.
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

Por suerte que no es también dolorosamente obvio mostrar por que usted necesita `read_atribute` en este escenario. La recursión es una perra si no es esperada:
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

El ejemplo precedente ilustra una forma de hacer una validación básica, ya que chequea que el valor no sea blanco antes de permitir la asignación. Sin embargo, como verá en el capítulo 8, "Validaciones", hay mejores formas de hacerlo.

**5.4.3.1 Notación hash**

Otra forma de acceder a los atributos es usando el operador `[attribute_name]`, el cual le da acceso al atributo como si fuera un hash regular.
```
>> first_client['name']
=> "Paper Jam Printers"
>> first_client[:name]
=> "Paper Jam Printers"
```

>_String versus Symbol_. Muchos métodos Rails aceptan parámetros símbolos y strings indiferentemente, y esto puede ser muy confuso. Cual es más correcto? La regla general es: use símbolos cuando se trata del nombre de algo y strings cuando sea un valor. Usted usará símbolos cuando se trata de llaves de opciones o hashes.

**5.4.3.2 El método `attributes`**

Hay también un método `attributes` que retorna un hash con cada atributo y sus valores correspondientes como el retornado por `read_attribute`. Si usted usa su propios métodos de lectura y escritura personalizados, es importante recordar que `attributes` no usa lectores de atributos personalizados cuando accesa sus valores, pero `attributes=` (lo cual le permite hacer asignaciones masivas) invoca escritores de atributos personalizados.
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

###5.4.4 Accesando y manipulando atributos antes de sean convertidos en un tipo de datos

Los adaptadores de conexión de Active Record -clases que implementan el comportamiento específico de la base de datos- obtienen sus resultados como string, y Rails se ocupa de convertirlos a otros tipos de datos si es necesario basado en el tipo de la columna de la base de datos. Por ejemplo, los tipos enteros son casteados a instancias de la clase de Ruby `Fixnum`, y así...

Incluso si usted está trabajando con una nueva instancia de un objeto Active Record y ha pasado en el constructor valores como string, ellos serán casteados a sus tipos propios cuando usted trate de acceder a estos valores como atributos.

Algunas veces usted deseará leer (o manipular) el dato de atributo puro sin que el cast de tipo ocurra primero, y esto puede ser hecho usando el accesor `attribute_before_type_cast` que es automáticamente creado en su modelo.

Por ejemplo, considere la necesidad de tratar con strings de tipo de cambio tipados para su usuario final. A menos que usted esté encapsulando valores de tipo de cambio en un clase tipo de cambio (muy recomendado, por lo demás), usted necesita tratar con ese maldito signo dolar y las comas.

Asumiendo que nuestro modelo `Timesheet` tiene un atributo tasa definido del tipo `:decimal`, el siguiente código le sacará los caracteres raros antes del cast de tipos para una operación segura.
```
class Timesheet < ActiveRecord_Base
  before_validation :fix_rate

  def fix_rate
    self.[:rate] = rate_before_type_cast.tr('$, ','')
  end
end
```

###5.4.5 Volviendo a cargar (Reloading)

El método `reload` hace una consulta a la base de datos y resetea los atributos de un objeto Active Record. El argumento opcional options es pasado para encontrar cuando recargar, así usted puede hacer, por ejemplo, `record.reload(lock: true)` para recargar el mismo registro con un lock de fila exclusivo. (Ver la sección "Lockeo de base de datos" después en este capítulo).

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

No podemos enfatizar esto lo suficiente: Usted debe usar `find_by_sql` sólo cuando realmente lo necesite! Primero, reduce la portabilidad de bases de datos. Cuando usted usa las operaciones de búsqueda normales de Active Record, Rails toma el cuidado de manejar las diferencias entre las bases de datos subyacentes por usted.

Note que Active Record ya tiene mucha funcionalidad empaquetada para abstraer las instrucciones SELECT -funcionalidad que no vale la pena volver a inventar. Hay muchos casos en los cuales pareciera que usted debe usar `find_by_sql` pero realmente no es necesario. Un caso común es cuando hacemos una consulta LIKE:
```
>> Client.find_by_sql("select * from clients where code like 'A%'")
=> [#<Client id: 1, name: "Amazon, Inc" ...>]
```

Y resulta que usted puede poner fácilmente una clausula LIKE dentro de una opción de condiciones:
```
>> param = "A"
>> Client.where("code like ?", "#{param}%")
=> [#<Client id: 1, name: "Amazon, Inc" ...>]
```

>
Previniendo ataques de inyección de SQL. Bajo la cubierta, Rails _sanitiza_ su código permitiendo que usted parametrice su consulta. La sanitización previene ataques de inyección de SQL (http://guides.rubyonrails.org/security.html#sql-injection). Active Record ejecuta su SQL usando el método `connection.select_all`, iterando sobre el arreglo de hashes resultante e invocando su método `initialize` de Active Record para cada _fila_ en el conjunto de resultados.
Como se vería el ejemplo de esta sección sin parametrizar?
```
>> Client.where("code like '#{params[:code]}%'")
=> [#<Client id: 1, name: "Amazon, Inc" ...>] # NOOOOOOOOO
```
Note la ausencia del signo de interrogación como un placeholder de una variable. Siempre recuerde que interpolar valores provistos por el usuario dentro de un fragmento SQL de cualquier tipo es siempre muy inseguro! Sólo imagine que puede pasar a su proyecto si un usuario malicioso llama una búsqueda insegura con `params[:code]` seteado a lo siguiente:
```
"Amazon'; DELETE FROM users;'
```
Este ejemplo particular puede fallar en su propio experimento. Lo retornado es muy específico al tipo de base de datos/driver que usted está usando. Algunos drivers de bases de datos populares pueden incluso tener características para ayudarlo a prevenir inyección de SQL. Yo pienso que es mejor estar seguro a lamentar.
>

El método `count_by_sql` funciona en una forma similar a `find_by_sql`.
```
>> Client.count_by_sql("select count(*) from clients")
=> 132
```

Una vez más, usted debe tener una razón especial para usarlo en lugar de las opciones más concisas de Active Record.

###5.4.8 El Cache de consulta

Por defecto, Rails intenta optimizar el desempeño encendiendo un cache de consultas simple. Este es un hash almacenado sobre el thread actual -uno pra cada conexión base de datos activa. (La mayoría de los procesos Rails tendrán sólo uno).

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

El archivo log muestra cuando la data está siendo leída desde el cache de consultas en lugar de la base de datos. Sólo mire las líneas que comienzan con CACHE en lugar de Modelo Load.
```
Place Load (0.1ms) SELECT * FROM places WHERE (places.id = 15749)
CACHE (0.0ms) SELECT * FROM places WHERE (places.id = 15749)
CACHE (0.1ms) SELECT * FROM places WHERE (places.id = 15749)
```

**5.4.8.2 Envió al cache de consultas en controladores**

Por razones de desempeño, el cache de consultas de Active Record está encendido por defecto para el procesamiento de acciones del controlador.

**5.4.8.3 Limitaciones**

El caché de consulta Active Record se mantiene deliberadamente muy simple. Ya que relaciona instancias del modelo en el cache con el SQL usado para obtenerlas desde la base de datos, no puede conectar múltiples invocaciones a `find` que son escritas diferentemente pero que tienen el mismo significado y resultado.

Por ejemplo, "select foo from bar where id=1" y "select foo from bar where id = 1 limit 1" son consideradas diferentes consultas y utilizarán diferentes entradas en el cache.

###5.4.9 Actualizar

La forma más simple de manipular valores de atributos es simplemente tratar su objeto Active Record como un viejo objeto Ruby plano, lo cual significa, vía asignación directa usando `myprop=(some_value)`.

Hay un número de otras formas diferentes de actualizar un objeto Active Record, como se ilustra en esta sección. Primero, miremos como usar el método de clase `update` de `ActiveRecord::Base`:
```
class ProjectController < ApplicationController
  def update
    Project.update(params[:id], params[:project])
    redirect_to projects_path
  end

  def mass_update
    Project.update(params[:projects].keys, params[:projects].values])
    redirect_to projects_path
  end
```

La primera forma de `update` tomó un id numérico único y un hash de valores de atributos, mientras que una segunda forma toma una lista de ids y una lista de valores y es útil en escenarios donde el envío de un formulario desde una página web con múltiples filas modificables está siendo procesado.

El método de clase `update` invoca la validación primero y no guarda el registro si la validación falla. Sin embargo, retorna el objeto sin importar si la validación pasa o no. Esto significa que si usted desea conocer si la validación pasó o no, necesita dar seguimiento a la llamada `update` con una llamada a `valid?`.
```
class ProjectController < ApplicationController}
  def update
    project = Project.update(params[:id], params[:project])
    if project.valid? # Uh-oh, do we want to run validate again?
      redirect_to project
    else
      render 'edit'
    end
  end
end
```

Un problema es que ahora estamos llamando a `valid?` dos veces, ya que `update`también lo llamó. Quizá una mejor opción es usar un método de instancia `update` una vez como parte de una instrucción `if`:
```
class ProjectController < ApplicationController
  def update
    project = Project.find(params[:id])
    if project.update(params[:project])
      redirect_to project
    else
      render 'edit'
    end
  end
end
```

Y por supuesto, si usted ha realizado algo de programación básica de Rails, reconocerá este patrón, ya que es usado en el código scaffolding generado. El método `update` toma un hash de valores de atributos y retorna verdadero o falso, dependiendo de si grabó exitosamente o no, lo cual depende de si pasó la validación o no.

###5.4.10 Actualizando por condición

Active Record tiene otro método de clase útil para actualizar múltiples registros de una vez: `update_all`. Este mapea muy parecido a la forma en que usted pensaría usar una instrucción `update... where` de SQL. El método `update_all` toma dos parámetros la parte set de una instrucción SQL y la condición, expresada como parte de una cláusula where.

El método retorna el número de registros actualizados.

Pienso que este es uno de esos métodos que es generalmente más útil en un contexto de scripting que en un método de controlador, pero usted puede sentir diferente. Aquí hay un ejemplo rápido de cómo puedo reasignar todos los proyectos en el sistema a un nuevo administrador.
```
Project.update_all({manager: 'Ron Campbell'}, technology: 'Rails')
```

El método `update_all` también acepta parámetros string, los cuales le permite potenciar la potencia de SQL!
```
Project.update_all("cost=cost*3", "lower(technology) LIKE '%microsoft%'")
```

###5.4.11 Actualizando una instancia particular

La forma más básica de actualizar un objeto Active Record es manipular sus atributos directamente y luego llamar a `save`. Es bueno notar que `save` insertará un registro en la base de datos si es necesario o actualizará un registro existente con la misma llave primaria.
```
>> project = Project.find(1)
>> project.manager = 'Brett M.'
>> project.save
=> true
```

El método `save` retornará true si fue exitoso y false si falló por alguna razón. Hay otro método -`save!`- que usará excepciones en cambio. Cual usar depende de si usted planea tratar con los errores directamente o delegar el problema a otro método adicionado a la cadena.

Esto es más una preocupación de estilo, aunque el `save` no-bang y métodos `update` que retornan un valor booleano son frecuentemente usados en acciones de controlador, como cláusula para una condición:
```
class StoryController < ApplicationController
  def points
    story = Story.find(params[:id])
    if story.update_attribute(:points, params[:value])
      render text: "#{story.name} updated"
    else
      render text: "Error updating story points"
    end
  end
end
```

###5.4.12 Actualizando atributos específicos

Los métodos de instancia `update_attribute` y `update` toma un par llave/valor o un hash de atributos, respectivamete, para ser actualizado en su modelo y guardado en la base de datos en una operación.

El método `update_attribute` actualiza un atributo único y guarda el registro, pero las actualizaciones realizadas con este método no están sujetas a chequeo de validación. En otras palabras, este método lo permite hacer persistente un modelo de Active Record en la base de datos incluso si el objeto completo es no-válido. Los callback del modelo son ejecutados pero el `updated_at` aún es golpeado.

> Por otro lado. `update` es sujeto de chequeo de validación y es frecuentemente usado en acciones de actualización y pasado el hash params que contiene los valores actualizados.
Active Record también provee un método de instancia `update_column`, el cual acepta un par llave/valor simple. Aunque similar a `update_attribute`, el método `update_column` no sólo se salta el chequeo de validaciones sino que además no corre callbacks y se salta golpear el timestamp `updated_at`.
Introducido en Rails 4, el método `update_columns` trabaja exáctamente igual a `update_column`, pero en lugar de aceptar un par llave/valor único como un parámetro, acepta un hash de atributos.

>Si usted tiene asociaciones en el modelo, Active Record automáticamente crea los métodos convenientes para la asignación masiva. En otras palabras, un modelo `Project` que `has_many :users` expondrá un atributo de escritura `user_ids`, el cual será usado para su método `update`. Esta es una ventaja si usted está actualizando asociaciones con cajas de chequeo, porque usted sólo nombra las cajas de chequeo `project[user_ids][]` y Rails manejará la magia. En algunos casos, permitir al usuario setear asociaciones de esta forma puede ser un riesgo de seguridad.

###5.4.13 Actualizadores de conveniencia

Rails provee un número de métodos de actualización de conveniencia en la forma de `increment`, `decrement` y `toogle`, los cuales hacen exactamente lo que sus nombres sugieren con atributos numéricos y booleanos. Cada uno tiene sus variantes bang (como `toggle!`) que adicionalmente invoca a `update_attribute` después de modificar el atributo.

###5.4.14 Tocando registros

Hay ciertos casos donde actualizar un campo hora para indicar que el registro se ha visto es lo único que usted requiere, y Active Record provee un método conveniente para hacerlo en la forma de `touch`. Esto es especialmente útil para la auto-expiración del cache, lo cual es cubierto en el Capitulo 17, "Cache y desempeño".

Usar este método sin argumentos actualiza el campo timestamp `updated_at` a la hora actual sin gatillar ningún callback ni validación. Si un atributo timestamp es entregado, actualizará ese atributo a la hora actual junto con `updated_at`.
```
>> user = User.first
>> user.touch # => sets updated_at to now.
>> user.touch(:viewed_at) # sets viewed_at y updated_at to now
```

Si una opción `:touch` es provista a una relación `belong_to`, hara un touch al padre cuando al hijo sea tocado (touched).
```
class User < ActiveRecord::Base
  belong_to :client, touch: true
end

>> user.touch # => also calls user.client.touch
```

###5.4.15 Atributos `readonly`

Algunas veces usted desea designar ciertos atributos como `readonly`, lo cual previene que sean actualizados después de que sus objetos padres sean creados. La característica es principalmente para ser usada en conjunto con atributos calculados. De hecho, Active Record usa internamente este atributo para atributos `counter_cache`, ya que ellos son mantenidos con sus propias instrucciones especiales SQL de actualización.

El único momento cuando un atributo puede ser seteado es cuando el objeto no ha sido guardado aún. El siguiente ejemplo ilustra el uso de `attr_readonly`. Note el potencial que se obtiene cuando se trata de actualizar el atributo `readonly`.
```
class Customer < ActiveRecord::Base
  attr_readonly :social_security_number
end

>> customer = Customer.new(social_security_number: "130803020")
=> #<Customer id: 1, social_security_number: "1300803020", ...>
>> customer.social_security_number
=> "1300803020"
>> customer.save

>> customer.social_security_number = "0000000000" # Note, no error raised!
>> customer.social_security_number
=> "0000000000"

>> customer.save
>> customer.reload
>> customer.social_security_number
=> "1300803020" # the original readonly value is preserved
```

El hecho que tratar de setear un nuevo valor para un atributo `readonly` no levante un error molesta mi sensibilidad, pero entiendo como esto puede hacer el uso de esta característica un poco menos intensiva en código.

Usted puede obtener una lista de todos los atributos `readonly` vía el método de clase `readonly_attributes`.
```
>> Customer.readonly_attributes
=> #<Set: {"social_security_number"}>
```

###5.4.16 Borrando y Destruyendo

Finalmente, si usted desea remover un registro desde su base de datos, usted tiene dos opciones: delete o destroy. Si usted ya tiene una instancia del modelo puede destruirla:
```
>> bad_timesheet = Timesheet.find(1)

>> bad_timesheet.destroy
=> #<Timesheet id: 1, user_id: "1", submitted: nil,
      created_at: "2006-11-21 05:40:27", updated_at: "2006-11-21 05:40:27">
```

El método `delete` ejecuta una instruccion SQL para remover la data del objeto desde la base de datos. El método `destroy` removerá el objeto desde la base de datos y previene que lo vuelva a modificar:
```
>> bad_timesheet.user_id = 2
RuntimeError: can't modify frozen Hash
```

Note que llamar `save` sobre un objeto destruido fallará silenciosamente. Si usted necesita chequear si un objeto ha sido destruido, usted puede usar el método `destroyed?`.

El método `destroy` también tiene un método bang complementario, `destroy!`. Al llamar a `destroy!` sobre un objeto que no puede ser destruido resultará en el levantamiento de una excepción `ActiveRecord::RecordNotDestroyed`.

Usted puede llamar a `destroy` y `delete` como métodos de clase, pasando el id(s) a delete. Ambas variantes aceptan tanto un parámetro único como un arreglo de ids:
```
Timesheet.delete(1)
Timesheet.destroy([2, 3])
```

Los nombres pueden parecer inconsistentes, pero no lo es. El método `delete` usa SQL directamente y no carga ninguna instancia (así que es más rápido). El metodo `destroy` carga la instancia del objeto Active Record y entonces llama a `destroy` como un método de instancia. La diferencia semántica son sutiles pero entran en juego cuando usted ha asignado callbacks `before_destroy` o tiene asociaciones de dependencia -objetos hijos que deben ser borrados automáticamente junto a su objeto padre.

##5.5 Lockeo de base de datos

_Lockeo_ es un término para las técnicas que previenen que usuarios concurrentes de una aplicación sobre-escriban el trabajo del otro. Active Record normalmente no usa ningún tipo de lockeo de base de datos cuando carga filas de la data de un modelo desde una base de datos. Si una aplicación Rails dada tendrá sólo un usuario actualizando data al mismo tiempo, entonces usted no debe preocuparse por esto.

Sin embargo, cuando más de un usuario puede estar accesando y actualizando al mismo tiempo data simultáneamente, entonces es de vital importancia para usted como desarrollador pensar en la concurrencia. Pregúntese a si mismo que tipo de colisiones o condiciones de carrera pueden ocurrir si dos usuarios tratan de actualizar un modelo dado al mismo tiempo?

Hay un número de aproximaciones para tratar la concurrencia en las aplicaciones de bases de datos, dos de las cuales están soportadas nativamente por Active Record: lockeo optimista y pesimista. Existen otras aproximaciones, como lockear las tablas de bases de datos completas. Cada aproximación tiene fortalezas y debilidades, por lo que es probable que una aplicación use una combinación de aproximaciones para máxima confiabilidad.

###5.5.1 Lockeo optimista

El lockeo optimista describe la estrategia de detectar y resolver colisiones si ellas ocurren y es comúnmente recomendado en situaciones multiusuarios donde las colisiones son poco frecuentes. Los registros de la base de datos no están realmente nunca lockeados en el lockeo optimista, haciendo que el nombre sea un poco inapropiado.

El lockeo optimista es una estrategia bastante común debido a que muchas aplicaciones se han diseñado de tal manera que un usuario en particular en su mayoría estará actualizando los datos que conceptualmente le pertenecen a él y no a otros usuarios, haciendo que sea raro que dos usuarios puedan competir por actualizar un mismo registro. La idea detrás el lockeo optimista es que ya que las colisiones ocurrirán con poca frecuencia, trataremos con ellas sólo si ellas ocurren.

**5.5.1.1 Implementación**

Si usted controla el schema de su base de datos, el lockeo optimista es muy simple de implementar. Sólo agregue una columna del tipo integer llamada `lock_version` a una tabla dada, con un valor por defecto de cero.
```
class AddLockVersionToTimesheet < ActiveRecord::Migration
  def change
    add_column :timesheet, :lock_version, :integer, default: 0
  end
end
```

Simplemente agregar esa columna `lock_version` cambia el comportamiento de Active Record. Ahora si el mismo registro es cargado como dos instancias del modelo y grabadas diferentes, la primera instancia ganará la actualización, y la segunda podría causar que se levante una excepción `ActiveRecord::StaleObjectError`.

Podemos ilustrar el comportamiento del lockeo optimista con un spec simple:
```
describe Timesheet do
  it "locks optimistically" do
    t1 = Timesheet.create
    t2 = Timesheet.find(t1.id)

    t1.rate = 250
    t1.rate = 175

    expect(t1.save).to be_true
    expect(t2.save).to raise_error(ActiveRecord::StaleObjectError)
  end
end
```

El spec pasa, porque al llamar `save` sobre la segunda instancia levanta la excepción `ActiveRecord::StaleObjectError`. Note que el método `save` (sin un bang) retorna false y no levanta una excepción si el save falla debido a una validación, pero otros problemas -como el lockeo en este caso- pueden en efecto causar el levantamiento de una excepción.

Para usar una columna de la base de datos llamada distinto a `lock_version`, cambie el seteo usando `locking_column`. Para hacer el cambio globalmente, agregue la siguiente línea a su archivo `config/application.rb`:
```
config.active_record.locking_column = :alternate_lock_version
```

Como otros seteos Active Record, usted puede también cambiarlo según el modelo usado con una declaración en su clase de modelo:
```
class Timesheet < ActiveRecord::Base
  self.locking_column = :alternate_lock_version
end
```

**5.5.1.2 Manejando `StaleObjectError`**

Ahora por supuesto, después de agregar el lockeo optimista, usted no deseará sólo dejarlo en eso, o que el usuario final que pierde en la colisión simplemente vea una pantalla de error. Usted debe tratar de manejar el `StaleObjectError` con tanta gracia como le sea posible.

Dependiendo de la criticidad de la data que está siendo actualizada, usted deseará invertir tiempo en diseñar una solución amigable para el usuario que de alguna forma preserve los cambios que el perdedor intentó hacer. Como mínimo, si la data para la actualización es fácil de volver a construir, hágale saber al usuario que su actualización falló con un código del controlador que luzca algo como lo siguiente:
```
def update
  timesheet = Timesheet.find(params[:id])
  timesheet.update(params[:timesheet])
  # redirect somewhere
rescue ActiveRecord::StaleObjectError
  flash[:error] = "Timesheet was modified while you where aditing it."
  redirect_to [:edit, timesheet]
end
```

Hay ciertas ventajas del lockeo optimista. No requiere ninguna característica especial en la base de datos, y es muy fácil de implementar. Como usted vio en el ejemplo, muy poco código es necesario para manejar el `StaleObjectError`.

La principal desventaja del lockeo optimista es que las operaciones update son un poco lentas porque la versión del lock debe ser chequeado y esto tiene el potencial para una mala experiencia de usuario, ya que los usuarios no saben de la falla hasta que potencialmente pierden data.

###5.5.2 Lockeo pesimista

El lockeo pesimista requiere un soporte especial de base de datos (construido en la principales bases de datos)  y lockean filas específicas de la base de datos durante la operación de actualización. Esto previene que otro usuario lea data que está siendo actualizada con el fin de prevenirlos de trabajar con data robada.

El lockeo pesimista trabaja en conjunción con transacciones como en el siguiente ejemplo:
```
Timesheet.transaction do
  t = Timesheet.lock.first
  t.approved = true
  t.save!
end
```

Es también posible llamar `lock!` sobre una instancia de modelo existente, la cual simplemente llama a `reload(lock: true) bajo la cubierta. Usted no deseará hacer esto en una instancia con cambios de atributos ya que esto podría causar que se perdieran al volver a cargar. Si usted decide que no desea lockear más, puede pasar `false` al método `lock!`.

El lockeo pesimista toma lugar en el nivel de la base de datos. La instrucción SELECT generada por Active Record tendrá una clausula FOR UPDATE (o similar) agregada a él, causando que todas las otras conecciones serán lockeadas de acceso a las filas retornadas por la instrucción select. El lock es liberado una vez que se hace un commit de la transacción. Teóricamente hay situaciones donde el lock no será liberado hasta que la conexión sea terminada o ocurra el time out.

###5.5.3 Consideraciones

Las aplicaciones web escalan mejor con lockeo optimista, el cual, como hemos discutido no utiliza ningún lockeo a nivel de base de datos. Sin embargo, usted tiene que agregar lógica de aplicación para manejar los casos de falla. El lockeo pesismista es un poco más simple de implementar pero puede conducir a situaciones donde un proceso Rails este esperando que otro libere el lock de la base de datos -esto es, espeando sin servir ningun otro requerimiento entrante. Recuerde que los procesos Rails son típicamente de thread único.

En mi opinión, el lockeo pesimista no es muy peligroso como lo es en otras plataformas, ya que en Rails no siempre hara persistente transacciones de bases de datos a través de más de un requerimiento HTTP. De hecho, es imposible hacer esto en una arquitectura que no comparte nada. (Si usted está corriendo Rails con JRuby y haciendo cosas locas como almacenar instancias de objetos Active Record en el espacio de una sesión compartida, todas las apuestas están en contra).

Una situación para ser cauteloso será una donde usted tenga muchos usuarios compitiendo para acceder a un registro particular que tomo tiempo actualizar. Para mejores resultados, haga pequeña su transacción lockeada pesimista y asegúrese que se ejecuta rápidamente.

##5.6 Cláusulas where

En la mención anterior al método `find` de Active Record en el capítulo, no vimos la riqueza de opciones disponibles adicionales a los métodos para encontrar una llave primaria, el `first`, `last` y `all`. Cada método discutido aquí retorna un `ActiveRecord::Relation` -un objeto encadenable que es perezosamente evaluado contra la base de datos sólo cuando los registros actuales lo necesitan.

###5.6.1 `where(*conditions)`

Es muy común necesitar filtrar un conjunto resultado de una operación find (sólo un SELECT de SQL bajo la cubierta) agregando condiciones (a la cláusula WHERE). Active Record le da un número de formas de hacer justo eso con el método `where`.

El parámetro condiciones puede ser especificado como un string o un hash. Los parámetros son inmediatamente sanitizados para evitar un ataque de inyección de SQL.

Al pasar un hash de condiciones construirá una cláusula where que contiene la unión de todos los pares llave/valor. Si todo lo que usted necesita es igualdad, versus digamos, un criterio _like_, le aconsejo que use la notación hash, ya que es el más legible de los estilos.
```
Product.where(sku: params[:sku])
```

La notación hash es suficientemente inteligente para crear una cláusula IN si usted asocia un arreglo de valores con una llave particular.
```
Product.where(sku: [9400,9500,9900])
```

La forma simple string puede ser usada para instrucciones que no involucran data originada fuera de su aplicación. Es más útil para hacer comparaciones LIKE, así como mayor que/menor que y para el uso de funciones SQL no disponibles en Active Record. Si usted elige usar el estilo string, los argumentos adicionales para el metodo `where` son tratados como variables  de la consulta para insertar dentro de la cláusula where.
```
Product.where('description like ? and color = ?', "%#{terms}%", color)
Product.where('sku in (?)', selected_skus)
```

>
`where.not`. La consulta de Active Record interfacea la mayoría de las partes abstractas de SQL desde el desarrollador. Sin embargo, hay una condición que siempre requiere usar una condición string pura en una cláusula where, específicamente una condición NOT con <> O !=, dependiendo de la base de datos. Partiendo con Rails 4, el método de consulta `not` ha sido agregado para rectificar esto.
Para usar el nuevo método de consulta, debe ser encadenado a la cláusula `where` sin argumentos:
```
Article.where.not(title: 'Rails 3')
# >> SELECT "articles".* FROM "articles"
        WHERE ("articles"."title" != 'Rails 3')
```
El método de consulta `not` puede también aceptar un arreglo para asegurarse que múltiples valores no estén en el campo:
```
Article.where.not(title: ['Rails 3', 'Rails 5'])
# >> SELECT "articles".* FROM "articles"
        WHERE ("articles"."title" NOT IN ('Rails 3', 'Rails 5'))
```
>

**5.6.1.1 Variables bind**

Cuando usamos parámetros múltiples en la condición, puede ser difícil de comprender que se supone que los cuatro a cinco signos de interrogación representan exáctamente. En esos casos, usted puede cambiarlos por variables bind nombradas. Eso se hace al reemplazar los signos de interrogación con símbolos y proporcionando un hash con valores para los símbolos coincidentes como segundo parámetro.
```
Product.where("name = :name AND sku = :sku AND created_at > :date",
                          name: "Space Toilet", sku: 80800, date: '2009-01-01')
```

Durante una rápida discusión en IRC acerca de esta forma final, Robby Russell me dio el siguiente retazo inteligente:
```
Message.where("subject LIKE :foo OR body LIKE :foo", foo: '%woah%')
```

En otras palabras, cuando usted está usando ´placeholders nombrados (versus caracteres de signo de interrogación), usted puede usar la misma variable bind más de una vez. Como, whoa!

Condiciones hash simples como esta con muy comunes y útiles, pero ellas pueden sólo generar condiciones basadas en la igualdad con el operador SQL `AND`.
```
User.where(login: login, password: password).first
```

Si usted desea una lógica distinta a AND, usted tendrá que usar una de las otras formas disponibles.

**5.6.1.2 Condiciones booleanas**

Es particularmente importante tener cuidado en las especificaciones de condiciones que incluyan valores booleanos. Las bases de datos tienen diferentes formas de representar valores booleanos en las columnas. Algunas tienen tipos de datos booleanos nativos, y otras usan un carácter único, frecuentemente `1` y `0` o, `T` y `F` (incluso `Y` y `N`). Rails maneja transparentemente los temas de conversión de datos si usted pasa un objeto booleano Ruby como su parámetro:
```
Timesheet.where('submitted = ?', true)
```

**5.6.1.3 Condiciones nil**

El experto en Rails Xavier Noria nos recuerda tener cuidado con condiciones específicas que puedan ser nil. Al usar un signo de interrogación no le permitimos a Rails averiguar un `nil` proporcionado como valor de una condición será probablemente traducido a un `IS NULL` en la consulta SQL resultante.

Compare los dos ejemplos siguientes de find y sus correspondientes consultas SQL para comprender este resultado común. El primer ejemplo no trabaja como pretende, pero el segundo si.
```
>> User.where('email = ?', nil)
User Load (151.4ms) SELECT * FROM users WHERE (email = NULL)

>>User.where(:email => nil)
User Load (15.2ms) SELECT * FROM users WHERE (user.email IS NULL)
```

###5.6.2 `order(*clauses)

El método `order` toma uno o más símbolos (que representan nombre de columnas) o un fragmento de SQL, especificando el orden deseado para el conjunto resultado:
```
Timesheet.order('created_at desc')
```

La especificación de SQL es que asume por defecto el orden ascendente si la opción es omitida, lo cual es exactamente lo que ocurre si usted usa símbolos.
```
Timesheet.order(:created_at)
```

A partir de Rails 4, `order` puede también aceptar argumentos hash, eliminando la necesidad de escribir SQL para las cláusulas descendientes.
```
Timesheet.order(created_at: :desc)
```

>Las especificaciones de SQL no prescriben ningún ordenamiento particular si no hay una cláusula "order by" especificada en la consulta. Esto hace tropezar a la gente, ya que existe la creencia común de que "ORDER BY id ASC" esta por defecto.

**5.6.2.1 Ordenamiento aleatorio**

El valor de la opción `:order` no es validado por Rails, lo cual significa que usted puede pasar cualquier código que sea entendido por la base de datos subyacente, no sólo tuplas columna/dirección. Un ejemplo de por que esto es útil es cuando se desea obtener un registro aleatorio:
```
# MySQL
Timesheet.order('RAND()')

# Postgres
Timesheet.order('RANDOM()')

# Microsoft SQL Server
Timesheet.order('NEWID()')  # uses random uuids to sort

# Oracle
Timesheet.order('dbms_random.value').first
```

Recuerde que ordenar grandes bases de datos aleatoriamente es sabido que funciona terriblemente mal en la máyoría de las bases de datos, particularmente MySQL.

> Una forma inteligente, de buen desempeño y portable de obtener un registro aleatorio es generar un desplazamiento aleatorio en Ruby.
```
Timesheet.limit(1).offset(rand(Timesheet.count)).first
```

###5.6.3 `limit(number)` y `offset(number)`

El método `limit` toma un valor entero y lo establece como límite al número de filas a retornar desde la consulta. El método `offset`, el cual puede ser encadenado a `limit`, especifica el número de filas a saltar en el conjunto resultado y es cero-indexada. (Al menos lo es en MySQL. Otras bases de datos pueden ser uno-indexadas) Juntas estas opciones son usadas para paginar resultados.

Por ejemplo, una llamada para encontrar la segunda página de 10 resultados en una lista de timesheets es la siguiente:
```
Timesheet.limit(10).offset(10)
```

Dependiendo de lo particular del modelo de datos de su aplicación, puede tener sentido poner un límite a la cantidad máxima de objetos Active Record alcanzados en una consulta específica. Dejar que los usuarios gatillen consultas sin límites empujando miles de objetos Active Record a Rails al mismo tiempo es una receta para el desastre.

###5.6.4 `select(*clauses)`

Por defecto, Active Record genera consultas SELECT * FROM, pero esto puede ser cambiado si, por ejemplo, usted desea hacer un join pero no incluir las columnas joineadas o si usted desea agregar una columna calculada a su conjunto resultado, como esto:
```
>> b = BillableWeek.select("mon_hrs + tues_hrs as two_day_total").first
=> #<BillableWeek ...>
>> b.two_day_total
=> 16
```

Ahora si usted realmente desea usar objetos con atributos adicionales que usted ha agregado vía el método `select`, no olvide la cláusula *:
```
>> b = BillableWeek.select(:*, "mon_hrs + tues_hrs as two_day_total").first
=> #<BillableWeek id: 1 ...>
```

Tenga en mente que las columnas no especificadas en la consulta, ya sea por * o explícitamente, no será poblada en los objetos resultantes! Asi, por ejemplo, continuando con el primer ejemplo, al tratar de acceder a `created_at` en `b` tiene un resultado inesperado:
```
ActiveModel::MissingAttributeError: missing attribute: created_at
```

###5.6.5 `from(*tables)`

El método `from` le permite la porción de nombre(s) de tabla de la instrucción SQL generada por Active Record. Usted puede proveer un valor personalizado si usted necesita incluir tablas extra para joins o para referenciar una vista de base de datos.

Aquí un ejemplo de uso de una aplicación que hace tagging de características:
```
def self.find_tagged_with(list)
  select("#{table_name}.*).
    from("#{table_name}, tags, taggins").
    where("#{table_name}.#{primary_key} = taggins.taggable_id) and taggins.tag.id = tags.id and tags.name IN (?)", Tag.parse(list))
end
```

(Si usted está sorprendido porque `table_name` es usado en lugar de un valor explícito, esto es porque este código está mezclado dentro de una clase objetivo usando módulos de Ruby. Este tema es cubierto en el Capítulo 9, "Active Record avanzado")

###5.6.6 `exists?`

Un método conveniente para chequear la existencia de registros en la base de datos es incluida en Active Record como el método apropiadamente llamado `exists`. Esta toma argumentos similares a `find` y en lugar de retornar registros retorna un booleano por si la consulta tiene o no resultados.
```
>> User.create(login: "mack")
=> #<User id: 1, login: "mack">
>> User.exists?(1)
=> true
>> User.exists?(login: "mack")
=> true
>> User.exists?(id: [1,3,5])
=> true
>> User.where(login: "mack").exists?
=> true
```

###5.6.7 `extending(*modules, &block)`

Especifica uno o muchos módulos con métodos que pueden extender el alcance con métodos adicionales.
```
module Pagination
  def page(number)
    # pagination code
  end
end

scope = Model.all.extending(Pagination)
scope.page(params[:page]
```

###5.6.8 `group(*args)`

Especifica una cláusula SQL GROUP BY para agregar a la consulta generada por Active Record. Generalmente usted deseará combinar `:group` con la selección `:select`, ya que el SQL válido requiere que todas las columnas selccionadas en un SELECT agrupado sean funciones o columnas agregadas.
```
>> users = Account.select('name, SUM(cash) as money').group('name').to_a
=> [#<User name: "Joe", money: "3500">, #<User name: "Jane", money: "9245">]
```

Tenga en mente que estas columnas extras que usted recupera algunas veces son strings si es que Active Record no trata de cambiarles el tipo. En estos casos, usted tendrá que usar `to_i` y `to_f` para convertir strings a tipos numéricos.
```
>> users.first.money > 1_000_000
ArgumentError: comparison of string with 1000000 failed from (irb):8:in '>'
```

###5.6.9 `having(*clauses)`

Si usted necesita realizar una consulta agrupada con una cláusula SQL HAVING, use el método `having`:
```
>> User.group("created_at").having(["created_at > ?", 2.days.ago])
=> [#<User name: "Joe", created_at: "2013-03-05 19:30:11">]
```

###5.6.10 `includes(*associations)`

Active Record tiene la habilidad de eliminar "N+1" consultas dejándole especificar que asociaciones "cargar ansiosamente" usando el método `include` u opción en sus buscadores. Active Record cargará esta relaciones con el mínimo número de consultas posible.

Para "cargar ansiosamente" asociaciones de primer grado, provea al `include` un arreglo de nombres de asociaciones. Cuando las accese, no volverá a ocurrir un golpe a la base de datos para cargar cada una.
```
>> users = User.where(login: "mack").includes(:billable_weeks)
=> [#<User login: "mack">]
>> users.first.billable_weeks.each { |week| puts week }
=> #<Week start_date: "2008-05-01 00:00:00">
```

Para asociaciones de segundo grado, entregue un hash con un arreglo como valor para la llave del hash.
```
>> clients = Client.includes(users: [:avatar])
=> [#<Client id: 1, name: "Hashrocket">]
```

Usted puede agregar más inclusiones siguiendo el mismo patrón.
```
>> Client.includes(users: [:avatar, { timesheet: billeable_weeks }])
=> [#<Client id: 1, name: "Hashrocket">]
```

Similarmente a `includes`, usted puede usar `eager_load` o `preload` con la misma sintaxis.
```
>> Client.eager_load(users: [:avatar, { timesheet: billeable_weeks }])
=> [#<Client id: 1, name: "Hashrocket">]

>> Client.preload(users: [:avatar, { timesheet: billeable_weeks }])
=> [#<Client id: 1, name: "Hashrocket">]
```

###5.6.11 `joins`

El método `join` puede ser útil cuando usted está agrupando y agregando data desde otras tablas pero no desea cargar los objetos asociados.
```
Buyer.select('buyers.id, count(carts.id) as cart_count').
    joins('left join carts on carts.buyer_id = buyers.id').
    group(´buyers.id')
```

Sin embargo, el uso más común del método `join` es permitirle obtener ansiosamente objetos en una instrucción SELECT única, una técnica que discutiremos detenidamente en el Capítulo 7 "Asociaciones de Active Record".

###5.6.12 `none`

Siendo introducido en Rails 4 es `ActiveRecord::QueryMethods.none`, un relación encadenable que causa que una consulta retorne cero registros. El método consulta retorna `ActiveRecord::NullRelation`, la cual es una implementación de patrón de objeto nulo. Esto es usado en instancias donde usted tiene un método que retorna una relación, pero hay una condición en la cual usted no desea que la base de datos sea consultada. Todas las subsecuentes condiciones encadenadas trabajarán sin tema, eliminando la necesidad de chequear si el objeto con el que usted está trabajando es una relación.
```
def visible
  case role
  when :reviewer
    Post.published
  when :bad_user
    Post.none
  end
end

# If chained, the following code will not break for users
# with a :bad_user role
posts = currents_user.visible.where(name: params[:name])
```

###5.6.13 `readonly`

Encadenando el método `readonly` marca los objetos retornados como `readonly`. Usted puede cambiar sus atributos, pero no podrá guardarlos de vuelta en la base de datos.
```
>> c = Comment.readonly.first
=> #<Comment id: 1, body: "Hey beeyotch!">
>> c.body = "Keep it clean!"
=> c.save
ActiveRecord::ReadOnlyRecord: ActiveRecord::ReadOnlyRecord
```

### `references`

El método de consulta `references` es usado para indicar que una asociación es referenciada por un string SQL y por lo tanto debe ser joineada en lugar de ser cargada separadamente. A partir de Rails 4.1 agregar una condición string de una referencia incluida resultará en que una excepción será levantada.

Aquí un ejemplo que selecciona todos los Equipos que tienen un miembro llamado Tyrion:
```
>> Team.includes(:members).where('members.name = ?', 'Tyrion')
    SQLite3::SQLException: no such column: members.name: SELECT "teams".*
    FROM "teams" WHERE (members.name = 'Tyrion')
    ActiveRecord:StatemenInvalid: SQLite3::SQLException: no such column:
    members.name: SELECT "teams".* FROM "teams" WHERE (member.name = 'Tyrion')
    ...
```

Para que este ejemplo trabaje en Rails 4.1, debemos incluir el método de consulta `references` con el nombre de la asociación a joinear.
```
Team.include(:members).where("members.name = ?", 'Tyrion').references(:members)
```

Sin embargo si usted está usando la sintaxis hash con las condiciones de asociación, esto podría aún realizar un LEFT OUTER JOIN sin que una excepción sea levantada:
```
Team.includes(:members).where(members: { name: 'Tyrion' })
```

Note que los fragmentos de string SQL de ordenamiento sobre las asociaciones incluidas todavía funcionarán de la misma forma sin necesidad de referencias:
```
Team.includes(:members).order('members.name')
```

###5.6.15 `reorder`

Al usar `reorder` usted puede reemplazar cualquier orden definido existente sobre una relación dada.
```
>> Member.order('name DESC').reorder(:id)
Member Load (0.6ms) SELECT "members".* FROM "members" ORDER BY
"members","id" ASC
```

Cualquier llamado subsecuente a `order` será agregado a la consulta.
```
>> Member.order('name DESC').reorder(:id).order(:name)
Member Load (0.6ms) SELECT "members".* FROM "members" ORDER BY
"members".name ASC, "members","id" ASC
```

###5.6.16 `reverse_order`

Un método conveniente para revertir una cláusula de orden existente sobre una relación.
```
>> Member.order(:name).reverse_order
Member Load (0.6ms) SELECT "members".* FROM "members" ORDER BY
"members".name DESC
```

###5.6.17 `uniq`/`distinct`

Si usted necesita realizar una consulta con una cláusula SQL DISTINCT, usted puede usar el método `uniq`.
```
>> User.select(:login).uniq
User Load (0.2ms) SELECT DISTINCT login FROM "users"
```

###5.6.18 `unscope(*args)`

El método de consulta `unscope` es útil cuando usted desea remover una relación indeseada sin reconstruir la cadena de relación entera. Por ejemplo, para remover una cláusula order de la relación, agrege `unscope(:order)':
```
>> Member.order('name DESC').unscope(:order)
SELECT "members".* FROM "members"
```

Adicionalmente, uno puede pasar un hash como argumento para hacer un `unscope` de valores `:where` específicos. Esto causará que los valores especificados no sean incluidos en la cláusula where.
```
Member.where(name: "Tyrion", active: true).unscope(where: :name)
```

Es equivalente a
```
Member.where(active: true)
```

La siguiente es una lista de los métodos de consulta aceptados por `unscope`:

* `:from`
* `:group`
* `:having`
* `:includes`
* `:joins`
* `:limit`
* `:lock`
* `:offset`
* `:order`
* `:readonly`
* `:select`
* `:where`

###5.6.19 `arel_table`

Para los casos en los cuales usted desee generar SQL personalizado a través de Arel, usted puede usar el método `arel_table` para obtener acceso a la tabla para la clase.
```
>> users = User.arel_table
>> users.where(users[:login].eq("mack")).to_sql
=> "SELECT 'users'.'id', 'users'.'login' FROM 'users' WHERE 'users'.'login' = 'mack'"
```

Usted puede consultar la documentación de Arel directamente y cómo construir consultas personalizadas usando su DSL. (https://github.com/rails/arel/)

##5.7 Conexión a múltiples bases de datos en diferentes modelos

Las conexiones son creadas vía `ActiveRecord::Base.establish_connection` y recuperadas por `ActiveRecord::Base.connection`. Todas las clases heredadas de `ActiveRecord::Base` usarán esta conexión. Que pasa si usted quiere que alguno de sus modelos use una conexión diferente? Usted puede agregar conexiónes de una clase específica.

Por ejemplo, digamos que usted necesita acceder a data que reside en una base de datos heredada diferente a la base de datos que usted usa para el resto de su aplicación Rails. Crearemos una nueva clase base que pueda ser usada por modelos que accesan la base de datos heredada. Comenzando por agregar los detalles de la base de datos adicional bajo su propia clave en `database.yml`. Luego llamar a `establish_connection` para hacer que `LegacyProjectBase` y todas sus subclases usen la conexión alternativa.
```
class LegacyProjectBase < ActiveRecord::Base
  establish_connection :legacy_database
  self.abstract_class = true
  ...
end
```

Incidentalmente, para hacer que este ejemplo trabaje con subclases, usted debe especificar `self.abstract_class = true` en el contexto de la clase. De otra forma, Rails considera que las subclases de `LegacyProject` usarán herencia de tabla única (STI), lo cual discutiremos en extenso en el Capítulo 9 "Active Record Avanzado".

>
Usted puede fácilmente apuntar su clase base a diferentes bases de datos dependiendo del ambiente de Rails:
```
class LagacyProjectBase < ActiveRecord::Base
  establish_connection "legacy_#{Rails.env}"
  self.abstract_class = true
  ...
end
``` 
Entonces sólo agregue múltiples entradas a `database.yml` para hacer coincidir los distintos nombres de conexión -en el caso de nuestro ejemplo, `legacy_development`, `legacy_test`, etc.
>

El método `establish_connection` toma una llave string (o símbolo)  apuntando a la configuración ya definida en `database.yml` Alternativamente, usted puede pasarle un hash de opciones literales, aunque es desordenado poner este tipo data de configuración dentro de su archivo modelo en lugar de en `database.yml`.
```
class TempProject < ActiveRecord::Base
  establish_connection adapter: 'sqlite3', database: ':memory:'
  ...
end
```

Rails pone las conexiones a las base de datos en un pool de conexiones dentro de la instancia de la clase ActiveRecord::Base. El pool de conexiones es simplemente un objeto `Hash`  indexado por la clase Active Record. Durante la ejecución, cuando se necesita una conexión, el método `retrieve_connection` caminará hacia arriba en la jerarquia de clases hasta que una conexión coincidente sea encontrada.

##5.8 Usando la conexión a base de datos directamente

Es posible usar la conexión a la base de datos subyacente de Active Record directamente, y algunas veces es útil hacerlo desde scripts personalizados y para pruebas one-off o ad hoc. Acceder a la conexión vía el atributo `connection` de cualquier clase Active Record. Si todos sus modelos usan la misma conexión, entonces use el atributo connection de `ActiveRecord::Base`.
```
ActiveRecord::Base

ActiveRecord::Base.connection.execute("show tables").values
```

La operación más básica que usted puede hacer con una conexión es simplemente que `execute` una instrucción SQL desde el módulo `DatabaseStatements`. Por ejemplo, El Listado 5.1 muestra un método que ejecuta un archivo SQL instrucción por instrucción.

>Listado 5.1 Ejecuta un archivo SQL línea a línea usando la conexión de Active Record

```
def execute_sql_file(path)
  File.read(path).split(';').each do |sql|
    begin
      ActiveRecord::Base.connection.execute(#{sql}\n") unless sql.blank?
    rescue
      $stderr.puts "warning: #{$!}"
    end
  end
end
```

###5.8.1 El módulo `DatabaseStatements`

El módulo `ActiveRecord::ConnectionAdapters::DatabaseStatements` mezcla un número de métodos útiles dentro del objeto connection que hacen posible trabajar con la base de datos directamente en lugar de usar los modelos de Active Record. Hemos obviado a propósito algunos de estos métodos porque son usados internamente por Rails para construir instrucciones SQL dinámicamente, y pienso que no tienen mucha aplicación para desarrolladores.

Para facilitar la lectura en los siguientes ejemplos `select_`, asuma que el objeto connection ha sido asignado a `conn`:
```
conn = ActiveRecord::Base.connection
```

**5.8.1.1 `begin_db_transaction()`**

Comienza una transacción de base de datos manualmente (y apaga el comportamiento autocommit de Active Record).

**5.8.1.2 `commit_db_transaction()`**

Hace el commit de la transacción (y enciende el comportamiento auto-commit de Active Record nuevamente).

**5.8.1.3 `delete(sql_atatement)`**

Ejecuta una instrucción SQL DELETE provista y retorna el número de filas afectadas.

**5.8.1.4 `execute(sql_statement)`**

Ejecuta una instrucción SQL provista en el contexto de esta conexión. Este método es abstracto en el módulo `DatabaseStatements` y es sobre-escrito por implementaciones de adaptadores de bases de datos específicos. De esta forma el tipo resultado es un conjunto de objetos resultado correspondiente al adaptador en uso.

**5.8.1.5 `insert(sql_statement)`**

Ejecuta una instrucción SQL INSERT y retorna el último id autogenerado desde la tabla afectada.

**5.8.1.6 `reset_secuence!(table, column, sequence = nil)**

Usado en Oracle y Postgres; actualiza la secuencia nombrada al máximo valor de la columna de la tabla especificada.

**5.8.1.7 `rollback_db_transaction()`**

Hace el roll back de la transacción activa actualmente (y enciende el auto-commit). Es llamada automáticamente cuando un block de transacción levanta una excepción o retorna false.

**5.8.1.8 `select_all(sql_statement)`**

Retorna una arreglo de hashes de registros con el nombre de columna como llave y el valor de la columna como valor.
```
conn.select_all("select name from businesses limit 5")
=> [{"name"=>"Hopkins Painting"}, {"name"=> "Whelan & Scherr"},
{"name"=>"American Top Security Svc"}, {"name"=>"Life Style Homes"},
{"name"=>"378 Liquor Wine & Beer"}]
```

**5.8.1.9 `select_one(sql_statement)`**

Trabaja similarmente a `select_all` pero retorna sólo la primera fila del conjunto resultado setado como un hash único con los nombres de las columnas como llaves y los valores de las columnas como valores. Note que este método no agrega una cláusula límit a su instrucción SQL automáticamente, así que considere agregar una para consultas sobre conjuntos de datos grandes.
```
>> conn.select_one("select name from businesses")
=> {"name"=>"new York New York Salon"}
```

**5.8.1.10 `select_value(sql_statement)`**

Trabaja como `select_one`, excepto que retorna un valor único: el valor de la primera columna de la primera fila del conjunto resultado.
```
>> conn.select_value("select * from bussinesses limit 1")
=> "Cimino's Pizza"
```

**5.8.1.11 select_values(sql_statement)`**

Trabaja como `select_value`, excepto que retorna un arreglo de los valores de la primera columna en todas las filas del conjunto resultado.
```
>> conn.select_values("select * from businesses limit 5")
=> ["Ottersberg Christine E Dds", "Bally Total Fitness", "Behboodikah,
Mahnaz Md", "Preferred Personnel Solutions", "Throughbred Carpets"]
```

**5.8.1.12 `update(sql_statement)`**

Ejecuta la instrucción update provista y retorna el número de filas afectadas. Trabaja exactamente como `delete`

###5.8.2 Otros métodos de conexión

La lista completa de métodos disponibles para `connection` que retornan una instancia del adaptador de base de datos subyacente es enorme. La mayoría de las implemetaciones de adaptadores Rails definen propias versiones personalizadas de estos métodos. Esto hace sentido, ya que todas las bases de datos tienen pequeñas variaciones en el cómo ellas manejan SQL y grandes variaciones en el cómo manejan los comandos extendidos, como por ejemplo obtener metadata.

Una ojeada a `abstract_adapter.rb` nos muestra las implementaciones de métodos por defecto:
```
...

# Returns the human-readable name of the adapter. Use mixed case - one
# can always use downcase if needed.
def adapter_name
  'Abstract'
end

# Does this adapter support migrations? Backend specifics, as the
# abstract adapter always return +false+.
def supports_migrations?
  false
end

# Can this adapter determine the primary key for tables not attached
# to an Active Record class, such as join tables? Backend specific, as
def support_primary_key?
  false
end

...
```

En la siguiente lista de descripción de métodos y códigos ejemplo, Accesaré la conexión de nuestra aplicación de muestra `time_and_expenses` en la consola Rails, y nuevamente, asignaré `connection` a la variable local llamada `conn`.

**5.8.2.1 `active?`**

Indica cuando la conexión está activa y lista para realizar consultas.

**5.8.2.2 `adapter_name`**

Retorna el nombre legible para humanos del adaptador:
```
>> conn.adapter_name
=> "SQLite"
```

**5.8.2.3 `disconnect!`y `reconnect!`**

Cierra la conexión activa o cierra y abre una nueva en su lugar, respectivamente.

**5.8.2.4 `raw_connection`**

Provee acceso a la conexión de base de datos subyacente. Útil para cuando usted necesita ejecutar una instrucción propietaria o usted está usando características del driver de base de datos Ruby que no están necesariamente expuestas en Active Record. (Al tratar de llegar a un ejemplo de código de este método, yo fui capaz de estrellar la consola de Rails con facilidad. No hay muchas formas de chequear errores por excepciones que pueda levantar mientras trabaja con `raw_connection`.)

**5.8.2.5 `supports_count_distinct?`**

Indica si el adaptador soporta el uso de DISTINCT con COUNT en una instrucción SQL. Este es true para todos los adaptadores excepto SQLite, el cual requiere trabajo adicional cuando hace operaciones como cálculo.

**5.8.2.6 `supports_migrations?`**

Indica si el adaptador soporta migraciones.

**5.8.2.7 `tables`**

Produce una lista de tables en el schema de base de datos subyacente. Esta incluye tablas que no son usualmente expuestas como modelos Active Record, como `schema_info` y `sessions`.
```
>> conn.tables
=> ["schema_migrations", "users", "timesheets", "expense_reports",
"billable_weeks", "clients", "billing_codes", "sessions"]
```

**5.8.2.8 `verify!(timeout)`

Perezosamente verifica esta conexión, llamando a `active?` solo si no ha sido llamado por `timeout` segundos.

##5.9 Otras opciones de configuración

Adicionalmente a las opciones de configuración usadas para dar instrucciones a Active Record acerca del cómo manejar el nombre de las tablas y llaves primarias, hay un número de otros seteos que gobiernan funciones miscelaneas. Seteelas en un inicializador.

**5.9.0.1 `ActiveRecord::Base.default_timezone`**

Le cuenta a Rails si usar `Time.local` (usando `:local`) o `Time.utc` (usando `:utc`) cuando sacan fechas y horas desde la base de datos. Por defecto es `:local.172`.

**5.9.0.2 `ActiveRecord::Base.schema_format`**

Especifica el formato a utilizar cuando se vacía el schema de base de datos con ciertas tareas rake por defecto. Use la opción `:sql` para tener el schema vaciado como instrucciones SQL potencialemente específicas de base de datos. Sólo tenga cuidado de las incompatibilidades si usted está tratando de usar la opción `:sql` con diferentes bases de datos para development y testing. La opción por defecto es `:Ruby`. lo cual vacía el schema como un archivo `ActiveRecord::Schema` que puede ser cargado dentro de cualquier base de datos que soporta migraciones.

**5.9.0.3 `ActiveRecord::Base.store_full_sti_class`**

Especifica si Active Record almacenará los nombres de constantes completos incluyendo namespace cuando use herencia de tabla única (STI), cubierto en el Capítulo 9, "Active Record Avanzado".