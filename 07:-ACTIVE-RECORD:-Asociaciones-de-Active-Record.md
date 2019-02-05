>Cada vez que usted puede cosificar algo, puede crear algo que encarna un concepto, le da poder para trabajar con más fuerza con ello. Esto es exáctamente lo que va a pasar con `has:many :through`  -Josh Susser

Las asociaciones de Active Record le permiten expresar declarativamente relaciones entre clases modelo. El poder y legibilidad del API Asociaciones es una parte importante de lo que hace especial trabajar con Rails.

Este capítulo cubre los diferentes tipos distintos tipos de asociatividad de Active Record disponibles mientras ilumina casos de uso y personalizaciones disponibles para cada una de ellas. También miraremos las clases que nos dan acceso a las relaciones mismas.

## 7.1 La jerarquía de asociaciones

Las asociaciones típicamente aparecen como métodos en los objetos modelo de Active Record. Por ejemplo, el método `timesheets` puede representar las timsheets asociadas con un `user` dado.
```
user.timesheets
```

La gente se suele confundir acerca del tipo de objeto retornado por métodos de asociación porque ellos tiene una forma de enmascaramiento como los antiguos objetos Ruby planos y arrays. Por ejemplo, en las versiones previas de Rails, una colección de asociación parecería que retorna un arreglo de objetos, cuando de hecho el tipo retornado es realmente un association proxy. Rieles 4 cayeron en farsa. La inspección de cualquier asociación ahora revela que en realidad es un objeto proxy:
```
>> user.timesheets
=> #<ActiveRecord::Association::CollectionProxy []>
```

El `CollectionProxy` actúa como intermediario entre los objetos que posee la asociación y los reales objetos asociados. Afortunadamente, no es la forma Ruby de preocuparse de la clase real de un objeto. A qué mensajes responde un objeto es mucho más significativo.

Pero antes de profundizar en los detalles de los proxies de asociación, hablemos de las relaciones que Active Record le permite modelar, comenzando con el tipo más común.

## 7.2 Relaciones uno-a-muchos

Un ejemplo de relación uno-a-muchos en nuestro código ejemplo es la asociación entre entre las clases `User`, `Timesheet` y `ExpenseReport`:
```
Class User < ActiveRecord::Base
  has_many :timesheets
  has_many :expense_reports
end
```

Timesheets y expense reports deben ser linkeados en dirección opuesta también, así es posible referenciar el user al cual pertenecen los timesheets y los expense reports.
```
class Timesheet < ActiveRecord::Base
  belongs_to :user
end

class ExpenseReport < ActiveRecord::Base
  belongs_to :user
end
```

Cuando la declaración de relación es ejecutada, Rails usa algo de magia de metaprogramación para agregar código a sus modelos. En particular, objetos proxy collection son creados que le permiten manipular la relación fácilmente. 

> No cree asociaciones que tengan el mismo nombre como métodos instancia de `ActiveRecord::Base`. Ya que la asociación agrega un método con el nombre de su modelo, esto sobrescribirá el método heredado y romperá cosas. Por ejemplo, `attributes` y `connection` son malas opciones para nombres de asociación.

Si levanto la consola de Rails, debería poder agregar una nueva timesheet en blanco a mi usuario y luego verificar que esté ahí:
```
>> obie = User.find(1)
=> #<User id: 1...>
>> obie.timesheets << Timesheet.new
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1...]>
>> obie.timesheets
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1...]>
```

### 7.2.1 Agregar objetos asociados a una colección

Note que el objeto `Timesheet` obtuvo un `id` inmediatamente. Agregar un objeto a una colección `has_many` automaticamente guarda el el objeto, esto es, a menos que el padre del objeto (el dueño de la colección) no esté aún almacenado en la base de datos. Asegúrese de que este es el caso usando el método de Active Record `reload`, el cual vuelve a cargar los atributos de un objeto desde la base de datos:
```
>> obie.timesheets.reload
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1, user_id: 1 ...]>
```

Ahí está. La llave externa, `user_id` fue automáticamente seteada por el método `<<`. Este toma uno o más objetos de la asociación para agregarlos a una colección, y ya que aplana su lista de argumentos e inserta cada registro, `push` y `concat` se comportan idénticamente.

Pudimos haber usado el método `create` sobre el proxy de asociación, y habría funcionado esencialmente de la misma forma:
```
>> obie.timesheets.create
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1, user_id: 1 ...]>
```

Aunque a primera vista `<<` y `create` hacen la misma cosa, hay importantes diferencias en el cómo son implementadas que son cubiertas en la siguiente sección.

## 7.3 La asociación `belong_to`

El método de clase `belong_to` expresa una relación desde un objeto Active Record a un objeto de asociación único para lo cual tiene un atributo llave externa. El truco para recordar si una clase "belong_to" a otra, es considerar cual tiene una columna llave externa en su tabla de base de datos.

Asignar un objeto a una asociación "belong_to" seteará su atributo llave externa al id del objeto propietario pero no grabará el objeto a la base de datos automáticamente, como en el siguiente ejemplo:
```
>> timesheet = Timesheet.create
=> #<Timesheet id: 1409, user_id: nil ...>
>> timesheets.user = obie
=> #<User id: 1, login: "obie" ...>
>> timesheets.user.login
=> "obie"
>> timesheets.reload
=> #<Timesheet id: 1409, user_id: nil...>
```

### 7.3.1 Métodos

Definir una relación `belong_to` sobre una clase crea un método accesor con el mismo nombre sobre instancias de modelo, con un manojo de métodos adicionales muy útiles.

**7.3.1.1 Reloading**

Sólo invocando el método de asociación consultara la base de datos (si es necesario) y retornará una instancia del objeto relacionado. Si usted desea hacer el reload explicito al objeto relacionado desde la base de datos, Active Record provee un método `reload_<association_name>` para ese propósito. 

En la siguiente captura desde mi consola, consulté por un timesheet y eche un vistazo al `object_id` de su `user` relacionado. Note que la segunda vez yo invoque a la asociación  vía `user` en la línea 5, el `object_id` permanece igual porque el objeto relacionado ha sido puesto en cache. Sin embargo, al invocar `reload_user` en la línea 7 vuelve a cargar la relación, y obtenemos una nueva instancia de `user`.
```
>> ts = Timesheet.first
= #<Timesheet id: 3, user_id: 1 ...>
>> ts.user.object_id
=> 70279541443160
>> ts.user,object_id
=> 70279541443160
>> ts.reload_user && ts.user.object_id
=> 70279549419744
```

**7.3.1.2 Construyendo y creando objetos relacionados vía la asociación**

Además del método de acceso y recarga, durante la metaprogramación del método `belongs_to` también agrega métodos de fábrica para crear nuevas instancias de la clase relacionada y adjuntarlas automáticamente a través de la clave externa.

Siguiendo un pattern común, el método `build_<association_name>` no graba el objeto nuevo, pero el método `create_<association_name>` si lo hace. Ambos métodos toman un hash opcional de parámetros de atributo con los cuales inicializar los objetos recién instanciados. Ambos son esencialmente métodos convenientes de una-línea, que no me parecen particularmente útiles. ¡Simplemente no tiene sentido crear instancias en esa dirección!

Para ilustrar, simplemente mostré al código para construir un `User` desde `Timesheet` o crear un `Client` desde `BillingCode`, ninguno de los cuales podría pasar in un código real porque sólo no hace sentido hacer esto:
```
>> ts = Timesheet.First
=> #<Timesheet id: 3, user_id: 1 ...>

>> ts.build_user
=> #<User id: nil, email: nil ...>

>> bc = BillingCode.first
=> #<BillingCode id: 1, code: "TRAVEL" ...>

>> bc.create_client
=> "<Client id: 1, name=> nil, code=> nil ...>
```

Usted se encontrará creando instancias de objetos pertenecientes desde el lado `has_many` de la relación más frecuentemente.

### 7.3.2 Opciones

Las siguientes opciones pueden ser pasadas en un hash al método `belong_to` para personalizar el comportamiento de la asociación.

**7.3.2.1 `autosave: true`**

Si se guarda automáticamente el registro propietario cada vez que se guarda este registro. El valor predeterminado es `false`, porque este comportamiento generalmente no es necesario. Con la excepción de las columnas de caché de contador, cambiar un elemento secundario generalmente no significa cambios en el objeto principal.

Si es `true`, siempre guarda el objeto asociado o lo destruye si está marcado para destrucción cuando grabamos el objeto padre. Si es `false`, nunca graba o destruye el objeto asociado.

> Por defecto, los objetos asociados solo se graban si son nuevos registros.

**7.3.2.2 `:class_name`**

Asuma por un momento que buscamos establecer otra relación `belong_to` desde la clase `Timesheet` a `User`, esta vez modela la relación desde el aprobador del Timesheet. Usted puede partir agregando una columna `approver_id` a la tabla `timesheets` y una columna `authorized_approver` a la tabla `users` vía migración. Entonces usted puede agregar una segunda declaración `belong_to` a la clase `Timesheet`:
```
class Timesheet < ActiveRecord::Base
  belong_to :approver
  belong_to :user
```

Active Record no estará habilitado para averiguar que clase está tratando de linkear, con sólo la información provista, porque usted ha actuado (legítimamente) en contra de las convenciones de Rails para nombrar una relación de acuerdo a la clase relacionada. Es tiempo para un parámetro `:class_name`.
```
class Timesheet < ActiveRecord::Base
  belong_to :approver, class_name: 'User'
  belong_to :user
```

**7.3.2.3 `:counter_cache`**

Use esta opción para hacer que Rails automáticamente actualice un campo contador sobre el objeto asociado con el número de objetos pertenecientes. El valor de la opción puede ser `true`, en cuyo caso el nombre pluralizado de la clase preteneciente más `_count` es usado, o usted puede proporcionar su propio nombre de columna para ser usado:
```
counter_cache: true
counter_cache: :number_of_chindren
```

Si un porcentaje significativo de sus colecciones de asociación estará vacía en un determinado momento, puede optimizar el rendimiento al costo de un almacenamiento de base de datos adicional mediante el uso de cachés de contador generosamente. ¡La razón es que cuando el atributo de caché de contador está en cero, Rails ni siquiera intentará consultar la base de datos para los registros asociados!

>El valor de la columna contador cache debe ser seteada a cero por defecto en la base de datos! De otra forma, el cache del contador no funcionará del todo. Esto es porque la forma en que Rails implementa el comportamiento del cache del contador es agregando un simple callback que va directamente a la base de datos con un comando UPDATE e incrementa el valor del contador. Si usted no es cuidadoso y negligente para setear el valor por defecto a cero para la columna cache del contador en la base de datos o se equivoca en escribir el nombre de la columna, el cache del contador aún parecerá trabajar. Hay un método mágico sobre todas las clases con asociación `has_many` llamado `collection_count`, justo como un cache contador. Este retornará un contador basado en valor correcto sobre el objeto en memoria, incluso si usted no tiene una opción de cache de contador seteada o el valor de la columna cache contador es null!

En el caso que un cache de contador es alterado por el lado de la base de datos, usted puede contarle a Active Record que resetee un potencial valor añejo al contador correcto vía el método de clase `reset_counters`. Sus parámetros son el id del objeto y una lista de nombres de asociación.
```
Timesheet.reset_counters(5, :weeks)
```

> Puede parecer un poco más intuitivo colocar la opción `counter_cache` en el lado `has_many` de la asociación. Sin embargo, hacerlo (al menos en Rails 5.0.1) dará como resultado un mensaje de error críptico como `ActiveModel :: MissingAttributeError: can't write unknow attribute 'true'`. Peor aún, se eleva desde las entrañas de Active Record y no desde la línea en su código donde cometió el error. Lo mismo ocurre con otras opciones no válidas. Solo algo para archivar en tu mente en caso de que te suceda.

**7.3.2.4 `dependent: :destroy` o `:delete`**

Especifica una regla en que el registro dueño asociado debe ser destruido o sólo borrado desde la base de datos, dependiendo del valor de la opción sea `:destroy` o `:delete` respectivamente.

La opción `:destroy` gatillará un callback del dependiente, mientras que `:delete` no.

El uso de esta opción _puede_ hacer sentido para el par `has_one`/`belong_to`. Sin embargo, es poco probable que usted  desee este comportamiento en una relación `has_many`/`belong_to`; simplemente no parece tener sentido codificar cosas de esta forma. 

> si el registro dueño tiene su opción `:dependent` seteada sobre la asociación `has_many` correspondiente, entonces destruir un registro asociado tendrá el efecto en cadena de destruir todos sus hermanos.

**7.3.2.5 `foreign_key: column_name`**

Especifica el nombre de la columna de la llave externa que debe ser usada para encontrar el objeto asociado. Rails normalmente inferirá esto usando el nombre de la asociación más un `_id`. Usted puede sobre-escribir el nombre de la llave primaria inferida con esta opción si es necesario.
```
# Without the explicit option, Rails would gess administrator_id.
belong_to :administrator, foreign_key: 'admin_user_id'
```

**7.3.2.6 `inverse_of: name_of_has_association`**

Explícitamente declara el nombre de la asociación inversa en una relación bi-direccional. Considerada una optimización, el uso de esta opción le permite a Rails retornar la misma instancia de un objeto sin importar de que lado de la relación se accede.

Esto es cubierto en detalle en la sección "inverse_of: name_of_belongs_to_association" en este capítulo.

**7.3.2.7 optional**

Vea la sección `"required"`

**7.3.2.8 `polymorphic: true`**

Setee la opción `:polymorphic` a `true` para especificar que un objeto esta relacionado con su asociación en una forma _polimórfica_, la cual es la forma Rails de decir que el tipo (nombre de la clase) de su objeto relacionado está almacenado en la base de datos junto a su llave externa. Al hacer una relación `belongs_to` polimórfica, usted abstrae la asociación para que cualquier otro modelo en el sistema pueda llenarla.

En un sentido, las asociaciones polimórficas le permiten transar integridad relacional por conveniencia en las relaciones hijas que son vueltas a usar a través de su aplicación. Los ejemplos comunes son fotos adjuntas, notas de comentarios, líneas de ítems, etc.

> El sentido de conveniencia de un desarrollador es el sentido de abuso de otro.

Ilustraremos escribiendo una clase `Comment` que se adjunta a sus temas polimórficamente. La asociaremos tanto a los expense reports como a los Timesheets. El Listado 7.1 tiene la información del esquema y el código de la migración, seguido del código para las clases involucradas. Note la columna `:subject_type`, la cual almacena el nombre de la clase de la clase asociada.

>Listado 7.1 Clase Comment usando relación `belongs_to` polimórfica

```
create_table :comments do |t|
  t.text :body
  t.references :subject, polymorphic: true

  # References can be used as a  shortcut for following two statements
  # t.integer :subject_id
  # t.string :subject_type

  t.timestamps 
end

class Comment < ActiveRecord::Base
  belongs_to :subject, polymorphic: true
end

class ExpenseReport < ActiveReport::Base
  belongs_to :user
  has_many :comments, as: :subject
end

class Timesheet < ActiveRecord::Base
  belongs_to :user
  has_many :comments, as: :subject
end
```

Como usted puede ver en las clases `ExpenseReport` y `Timesheet` del Listado 7.1, hay una sintaxis correspondiente donde usted le da a Active Record una pista de que la relación es polimórfica especificando `as: :subject`. No hemos cubierto las opciones de `has_many` aún en este capítulo, y las relaciones polimórficas tienen su propia sección en el Capítulo 9, "Active Record avanzado".

**7.3.2.9 `primary_key: column_name`**

Usted no debiera necesitar nunca usar esta opción, excepto quizá con esquemas de base de datos extraños heredados. Le permite especificar una columna subrrogante sobre el registro propietario para usar objetivo de la clave externa en lugar de la llave primaria usual.

**7.3.2.10 required**

Requiere que el objeto asociado esté presente. (Por defecto es `true`)

En Rails 5, las asociaciones `belongs_to` automáticamente agrega una validación requiriendo que el registro asociado esté presente. Esto hace sentido en una vasta mayoría de casos -usted no desea grabar un registro _huerfano_ a la base de datos. También se está volviendo cada vez más aceptable en el mundo de Rails poner restricciones de clave foránea en las relaciones, lo que significa que tratar de guardar un objeto al que le falte la asociación belongs to podría provocar una falla en el nivel de la base de datos.

Si usted está modelando una asociación belong to opcional entonces recuerde setear esta opción a `false` (o setee `optional: true`.)

Interesantemente, esta opción fue introducida en Rails 4 con valor por defecto `false`. También podría obtener el mismo comportamiento en versiones anteriores de Rails, pero tendrá que optar por usar validates_presence_of y hacer referencia al nombre de la asociación.

> Si usted está migrando una gran aplicación a Rails 5 y realmente desea apagar este comportamiento, tiene suerte. Vaya a `config/initializers/new_framework_defaults.rb` y setee `config.active_record-belongs_to_required_by_default` a `false`.

**7.3.2.11 `touch: true`**

Si se setea a `true`, _"Toca"_ el timestamp `updated_at` del registro padre.
```
class Timesheet < ActiveRecord::Base
  belongs_to :user, touch: true
```

También trabaja con una columna timestamp específicada por `column_name`, si es proporcionada. Esta opción es útil para poner en cache esquemas donde los timestamps son usados para invalidar contenido de vistas en cache. La opción `column_name` es particularmente útil aquí si usted desea hacer un cache de fragmento fino de la vista del registro padre.

Por ejemplo, setiemos los fundamentos para hacer justo eso con la asociación `User/Timesheet`:
```
$ rails generate migration AddTimesheetsUpdateAtToUsers timesheets_updated_at:datetime
    invoke active_record
    create     db/migrate/20130413175038_add_timesheets_updated_at_to_user.rb

$ rake db:migrate
== AddTimesheetsUpdateAtToUsers: migrating ====================
-- add_column(:users, :timesheets_update_at, :datetime)
    -> 0.0005s
== AddTimesheetsUpdateAtToUsers: migrated (0.0005s) ============

class Timesheet < ActiveRecord::Base
  belong_to :user, touch: :timesheets_updated_at
  ...
```

> Note que la operación touch es una operación `UPDATE` _directo a la base de datos_. Ya que no descansa sobre operaciones update Active Record normales, usted no puede descansar en el comportamiento touch para gatillar validaciones o grabar pasivamente otros atributos que usted pueda haber cambiado sobre el objeto asociado.

**7.3.2.12 `validate: true`**

Por defecto es `false` en las asociaciones `belong_to`, contrario al seteo de su contraparte `has_many`. Le cuenta a Active Record que valide el registro padre, pero _sólo en circunstancias donde pueda normalmente grabar el registro padre_, como cuando el registro es nuevo y un guardar es requerido con el fin de obtener el valor de una llave externa.

> Use `validates_associated` si usted desea validación de asociaciones fuera del grabado automático.

### 7.3.3 Scopes

A veces surge la necesidad de tener una relación que deba satisfacer una serie de condiciones para que ésta sea válida. Para facilitar esto, Rails nos permite proporcionar un criterio de búsqueda, o un _scope_, a una definición de relación como un segundo bloque de argumento opcional. El scope de Active Record es cubierto en detalle en el Capítulo 9, "Active Record avanzado".

**7.3.3.1 `where(*conditions)`**

Para ilustrar el suministro de una condición a una relación de `belongs_to`, Asuma que la tabla `users` tiene una columna llamada `approver`:
```
class Timesheet < ActiveRecord::Base
  belong_to :approver, -> { where(approver: true) }, class_name: 'User'
end
```

Ahora, para que la asignación de un usuario al campo `approver` funcione, ese usuario debe estar autorizado. Continuaré y agregaré una spec que indica la intención de mi código y me permite mostrarlo en acción. Primero, dirijo mi atención a `spec/models/timesheet_spec.rb`.
```
require 'spec_helper'

describe Timesheet do
  subject(:timesheet) { Timesheet.create }

  describe '#approver' do
    it 'may have a user associated as an approver' do
      timesheet.approver = User.create(approver: true)
      expect(timesheet.approver).to be
    end
  end
end
```

Es un buen comienzo, pero también quiero asegurarme de que ocurra algo para evitar que el sistema asigne un usuario no autorizado al campo `approver`, así que agrego otra especificación:
```
it 'cannot be associated with  nonauthorized user' do
  timesheet.approver = User.create(approver: false)
  expect(timesheet.approver).to_not be
end
```

Sin embargo, tengo mis sospechas sobre la validez de es spec y, como casi esperaba, realmente no funciona de la forma en que quiero que funcione:
```
1) Timesheet#approver cannot be associated with a nonauthorized user
        Failure/Error: expect(timesheet.approver).to_not be
            expected #<User id: 1, approver: false ...> to evaluate to false
```

El problema es que Active Record (para bien o para mal -probablemente para mal) me permite hacer una asignación inválida. La opción `scope` sólo aplica durante la consulta para obtener la asociación de vuelta desde la base de datos. Tendré algo más de trabajo si quiero lograr el comportamiento deseado, pero voy a seguir adelante y mostraré al cabo la conducta real de Rails reparando mis specs. Lo haré pasando `true` al argumento opcional `force_reload` del método `approver`, lo cual le cuenta que debe volver a cargar su objeto objetivo:
```
describe Timesheet do
  it 'may have a user associated as an approver' do
    timesheet.aprover = User.create(approver: true)
    timesheet.save
    expect(timesheet.approver(true)).to be
  end

  it ''cannot be associate with a nonauthorized user' do
    timesheet.aprover = User.create(approver: false)
    timesheet.save
    expect(timesheet.approver(true)).to_not be
  end
end
```

Estas dos specs pasan, pero note que grabé el `timesheet` ya que sólo asignarle el valor no graba el registro. Entonces, como mencioné, tomé ventaja del parámetro `force_reload` para hacer que Rails vuelva a cargar `approver` desde la base de datos y no sólo me de la misma instancia que originalmente le asigné.

La lección a aprender es que proveer un `scope` a una relación nunca afecta la asignación de los objetos asociados, sólo el cómo se leen ellos de vuelta de la base de datos. Para reforzar la regla que un aprobador de timesheet debe estar autorizado, usted necesitó agregar un callback `before_save` a la clase `Timesheet` misma. Los callbacks son cubiertos en detalle al comienzo del Capitulo 9, "Active Record avanzado".

**7.3.3.2 `includes`**

En las versiones previas de Rails, la definición de relaciones tenía una opción `:include` que puede tomar una lista de nombres de asociación de segundo orden (sobre el registro dueño) esto puede ser cargado ansiosamente cuando el objeto actual fue cargado. A partir de Rails 4, la forma de hacer esto es simplemente entregar la cláusula `includes` como parte de argumento scope.
```
belong_to :post, -> { includes(:author) }
```

En general, esta técnica es usada para bajar N+1 operaciones select hasta N más el número de asociaciones que son incluidas. Es raro que se use esta técnica sobre un `belong_to` más que por el lado `has_many`.

Si es necesario, debido a las condiciones u órdenes que hacen referencia a tablas distintas a la principal, una instrucción SELECT con el necesario LEFT OUTER JOINS será construida al vuelo para que toda la data necesaria para construir el grafo del objeto completo sea consultada en una gran consulta a la base de datos.

Con el uso juicioso de la utilización del scope de relación para incluir asociaciones de segundo orden y una cuidadosa evaluación comparativa, usted puede algunas veces mejorar el desempeño de su aplicación dramáticamente, principalmente por la eliminación de N+1 consultas.  Por otro lado, traer mucha data desde la base de datos e instanciar grandes árboles de objetos puede ser muy costoso, así que usar un scope `inlcudes` no es una "bala plateda". Como dicen, su kilometraje puede variar.

**7.3.3.3 `select`**

Reemplaza la cláusula SQL select que normalmente es generada cuando se carga esta asociación, la cual usualmente toma la forma `table_name.*`. Esto sólo entrega flexibilidad adicional que normalmente nunca es necesaria.

**7.3.3.4 `readonly`**

Bloquea la referencia al registro padre para que usted no pueda modificarlo. Teóricamente, esto puede hacer sentido en términos de restringir su contexto de programación muy específicamente, pero nunca he encontrado un uso para esto. Aún para propósitos ilustrativos, aquí hay un ejemplo donde he hecho una asociación `user` sobre `Timesheet` readonly:
```
class Timesheet < ActiveRecord::Base
  belong_to :user, -> { readonly }
  ...

>> t = Timesheet.first
=> #<Timesheet id: 1, login: "admin" ...>

>> t.user.save
ActiveRecord::ReadOnlyRecord: ActiveRecord::ReadOnlyRecord
```

## 7.4 La asociaciones `has_many`

Tal como suena, la asociación `has_many` le permite definir una relación en la cual un modelo tiene muchos otros modelos que le pertenecen. La sola legibilidad de constructos de código cómo `has_many` es la mayor razón para que la gente se enamore de Rails.

El método de clase `has_many` es frecuentemente usado sin opciones adicionales. Si Rails puede adivinar el tipo de clase en la relación a partir del nombre de la asociación, no se necesita configuración adicional. Este pedazo de código le parecerá familiar:
```
class User < ActiveRecord::Base
  has_many :timesheets
  has_many :expense_reports
```

Los nombres de la asociación pueden ser singularizados y coincidirán con los nombres de los modelos en la aplicación, así todo funcionará como se espera.

### 7.4.1 Métodos

Fundamentalmente, los proxies de asociación `has_many` son envoltorios de lujo alrededor de un arreglo de Ruby y tienen todos los métodos de un array normal. Los scopes con nombre y todos los métodos de clase de `ActiveRecord::Base` y las relaciones de Arel también están disponibles en las colecciones de asociación, incluyendo `find`, `order`, `where`, etc.
```
user.timesheets.where(submitted: true).order('updated_at desc')
user.timesheets.late # assuming a scope :late defined on the Timesheet class
```

Los siguientes métodos de `CollectionProxy` están disponibles en las colecciones de asociación `has_many`.

**7.4.1.1 `<<(*records)` y `create(attributes = {})

Ambos métodos agregarán un solo objeto asociado o muchos, dependiendo de si se les pasa un array o no. Ambos también activan las devoluciones de llamada `:before_add` y `:after_add` (cubiertas en la sección de opciones de este capítulo para `has_many`).

Finalmente, el comportamiento del valor de retorno de ambos métodos varía enormemente. El método `create` devuelve la nueva instancia creada, que es lo que cabría esperar dado su contraparte en `ActiveRecord::Base`. Por otro lado, el método `<<` devuelve el proxy de asociación, que habilita el encadenamiento y también es un comportamiento natural para array Ruby.

> Desafortunadamente, el método `<<` devolverá `false` y no él mismo si alguno de los registros que se agregan causa que la operación falle. Por lo tanto, no debe depender de que el valor de retorno de `<<` sea algo en lo que puede continuar encadenando métodos adicionales.

**7.4.1.2 `any?` y `many?`**

El método `any?` se comporta como su contraparte Enumerable si usted le entrega un block, de otra forma este es lo pouesto a `empty?`. Su método compañero `many?`, el cual es una extensión Active Support de Enumerable, retorna `true` si el tamaño si la colección es más grande que uno, o si un block es entregado, si dos o más elementos coinciden con el criterio entregado.

**7.4.1.3 `average(column_name, options = {})`

Envoltorio conveniente para `calculate(:average, ...)`

**7.4.1.4 `build(attributes={}, &block)`**

Tradicionalmente, el método `build` ha correspondido al método `new` de las clases Active Record, excepto que este automaticamente setea la llave propietaria y lo agrega a la colección de asociación en una sola operación. Sin embargo, a partir de Rails 2.2, el método `new` tiene el mismo comportamiento y probablemente debe ser usado en lugar de `build`.
```
user.timesheets.build(attributes)
user.timesheets.new(attributes) # same as calling build
```

Una posible razón para seguir aún usando `build` es por conveniencia, si un parámetro `attributes` es un array de hashes (en lugar de sólo uno), entonces `build` es ejecutado para cada uno. Sin embargo, usted puede lograr este tipo de comportamiento usando `accepts_nested_attributes_for` en la clase dueña, cubierto en el Capítulo 11 "Todo acerca de los Helpers", en la sección acerca de los `fields_for`.

**7.4.1.5 `calculate(operation, column_name, options = {})`**

Provee los valores agregados (:sum, :average, :minimun y :maximun) dentro del alcance de registros asociados. Cubierto en detalle en el Capítulo 9, "Active Record Avanzado".

**7.4.1.6 `clear`**

El método `clear` es similar a invocar `delete_all` (cubierto después en esta sección); sin embargo, en lugar de retornar un array de objetos borrados, este es encadenable.

**7.4.1.7 `count(column_name=nil, options={})`**

Cuenta todos los registros asociados en una base de datos. El primer parámetro, `column_name`, le da la opción de contar sobre una columna en lugar de generar COUNT (*) en el SQL resultante. Si la opción `:counter_sql` es seteada para la asociación, será usada para la consulta; de otra forma, usted puede pasar un valor personalizado vía el hash de opciones de este método.

Suponiendo que las opciones `:counter_sql` o `:finder_sql` no se establecen en la asociación, ni se pasan a `count`, el método de conteo de la clase objetivo es usado, con el objetivo de contar solo los registros asociados.

**7.4.1.8 `create(atributtes, &block)` y `create!(attributes, &block)`**

Hace una nueva instancia de un registro con su atributo de llave externa seteado al id del dueño, lo agrega a la colección de asociación y lo graba, todo un una única llamada de método. La variante bang levanta un `Active::RecordInvalid` si falla al guardar, mientras que la variante no bang retorna `true` o `false`, como usted puede esperar del comportamiento del método create en otros lugares.

El registro propietario debe estar guardado al usar create; de otra forma, una excepción `ActiveRecord::RecordNotSaved` es levantada.
```
>> User.new.timesheets.create
ActiveRecord::RecordNotSaved: You cannot call create unless the parent is saved
```

Si se pasa un bloque para `create` o `create!`, se generará la instancia recién creada después de que se asignen los atributos pasados ​​pero antes de guardar el registro en la base de datos.

**7.4.1.9 `delete(*records)` y `delete_all`**

Los métodos `delete` y `delete_all` son usados para servir asociaciones específicas o todas ellas, respectivamente. Ambos métodos operan transaccionalmente.

Al invocar `delete_all` se ejecuta un UPDATE de SQL que setea las llaves externas para todas los objetos asociados actualmente a nil, desasociándolos efectivamente de su padre.

>Los nombres de los métodos `delete` y `delete_all` pueden ser engañosos. Por defecto, ellos no borran nada de la base de datos -ellos sólo cortan la asociación al limpiar el campo de llave externa del registro asociado. Este comportamiento esta relacionado a la opción `:dependent`, la cual por defecto esta en `:nullify`. Si la asociación es configurada con la opción `:dependent` seteada a `:delete` o `:destroy`, entonces los registros asociados serán realmente borrados de la base de datos.

**7.4.1.10 `destroy(*records)` y `destroy_all`**

Los métodos `destroy` y `destroy_all` son usados para remover una o todas las asociaciones de una base de datos. Ambos métodos operan transaccionalmente.

El método `destroy_all` no toma parámetros; es un asunto de todo o nada. Cuando se llama, comienza una transacción e invoca `destroy` sobre cada objeto en la asociación, causando que todos ellos sean borrados de la base de datos con instrucciones SQL DELETE individuales. 

> Hay temas de carga que considerar si usted planea usar `destroy_all` con grandes colecciones de asociaciones, ya que muchos objetos pueden ser cargados en la memoria de una sola vez.

**7.4.1.11 `empty?`**

Simplemente llama a `size.zero?`.

**7.4.1.12 `find(id)`**

Encuentra un registro asociado a un `id` -una operación muy común cuando se trata con recursos REST anidados. Levantará una excepción `ActiveRecord::RecordNotFound` si el `id` o la `foreign_key` del registro dueño no es encontrada.

**7.4.1.13 `first(*args)`**

Retorna el primer registro asociado. Al pasar a `first` un argumento entero imita la semántica del `Array #first` de Ruby, retornando el número de registros.
```
>> c = Client.first
=> #<Client id: 1, name: "Taigan", ...>
>> c.billing_codes.first(2)
=> [#<BillingCode id: 1, client_id: 1, code: "MTG"...>,
    #<BillingCode id: 2, client_id: 1, code: "DEV"...>]
```

> Si eres un hipster de Rails 5, puedes usar el alias más cool de este método, `take`.

**7.4.1.14 `ids`**

Retorna un arreglo de llaves primarias para los objetos asociados golpeando la base de datos con una operación pluck.

**7.4.1.15 `include?(record)`**

Comprueba si el registro proporcionado existe en la colección de asociación y si todavía existe en la tabla de base de datos subyacente.

**7.4.1.16 `last(*args)`**

Retorna el último registro asociado. Refiérase a la descripción de `first` antes en esta sección para más detalles -esta se comporta igual salvo por lo obvio.

**7.4.1.17 `length`**

Retorna el tamaño de la colección cargándola y llamando `size` sobre el array.

**7.4.1.18 `maximum(column_name, options = {})`**

Envoltorio conveniente para `calculate(:maximum, ...)` cubierto en detalle en el Capítulo 9, "Active Record avanzado".

**7.4.1.19 `minimum(column_name, options = {})`**

Envoltorio conveniente para `calculate(:minimum, ...)` cubierto en detalle en el Capítulo 9, "Active Record avanzado".

**7.4.1.20 `new(attributes, &block)`**

Genera una instancia para un nuevo registro con su atributo llave externa seteado al id del padre y lo agrega a la colección de asociaciones, en una llamada al método.

**7.4.1.21 `pluck(*column_names)`**

Retorna una array de valores de atributos, cubierto en detalle en el Capítulo 9, "Active Record avanzado".

**7.4.1.22 `replace(other_array)`**

Reemplaza la colección de registros actualmente dentro del proxy con `other_array`. Trabaja borrando los objetos que existen en la colección actual pero no en `other_array` e inserta (usando `concat`) objetos que no existen el la colección actual pero que existen en `other_array`.

**7.4.1.23 `select(select=nil, &block)`**

El método `select` permite la especificación de una o más columnas se seleccione para un conjunto de resultados de asociación.
```
>> user.timesheets.select(:submited).to_a
=> [#<Timesheet id: nil, submitted: false>,
    #<Timesheet id: nil, submitted: true>]
>> user.timesheets.select([:id, :submited]).to_a
=> [#<Timesheet id: 1, submitted: false>,
    #<Timesheet id: 2, submitted: true>]
```

Sólo los atributos especificados serán poblados en el objeto resultante! Por ejemplo, continuando con el primer ejemplo,  tratando de acceder a `updated_at` sobre cualquiera de los resultados timesheets retornados resultará en una excepción `ActionModel::MissingAttributeError` será levantada.
```
>> timesheet = user.timesheets.select(:submitted).first
=> #<Timesheet id: nil, submitted: false>
>> timesheet.updated_at
ActiveModel::MissingAttributeError: misssing attribute: updated_at
```

Una de las razones principales para usar este método es realizar cálculos en la base de datos. Si usted está haciendo esto y aún necesita un objeto completo para trabajar con él, pase `:*` como el primer argumento.
```
>> user.timesheets.select(:*, "calc_something(col1, col2) as delta").to_a
=> [#<Timesheet id: 1, ..., delta: 1234>,
```

Alternatívamente, pasar un bloque al método `select` se comporta similarmente a `Array#select`. El conjunto resultado desde el scope de la base de datos será convertido a un array de objetos e iterado usando `Array#select`, incluyendo sólo los objetos donde el block especificado retorna `true`.

**7.4.1.24 `size`**

Si la colección ya ha sido cargada y su objeto dueño nunca ha sido grabado, el método `size` simplemente retorna el tamaño del actual array subyacente de objetos asociados. 

De otra forma, una consulta SELECT COUNT(*) es ejecutada para obtener el tamaño de la colección asociada sin tener que cargar ningún objeto. 

> Una serie de opciones de configuración pueden afectar el comportamiento del método `size`. Por ejemplo, la consulta está acotada (bounded) a la opción `:límite` de la asociación, si hay algún conjunto. Además, si hay una opción `counter_cache` en la asociación, entonces se usa el valor del atributo de caché de contador en el padre en lugar de ejecutar una consulta de base de datos.

Cuando usted sabe que está partiendo desde un estado no cargado y es probable que haya registros asociados en la base de datos que usted necesite cargar sin importar que, es más eficiente usar `length` en lugar de `size`.

Algunas opciones de asociación, tales como `:group` y `:uniq` entran en juego cuando se calcula el tamaño -básicamente ellas siempre forzarán que todos los objetos sean cargados desde la base de datos para que el tamaño resultante del array de asociación pueda ser retornado.

**7.4.1.25 `sum(column_name, options = {})`**

Envoltorio conveniente para `calculate(:sum, ...)` cubierto en detalle en el Capítulo 9, "Active Record avanzado".

**7.4.1.26 `uniq`**

Itera sobre la colección objetivo y llena un `Array` con los valores únicos presentes. Tenga en mente que la igualdad de objetos Active Record está determinada por la identidad, lo cual significa que el valor del attributo `id` es el mismo para ambos objetos comparados.

### 7.4.2 Opciones

A pesar de la facilidad de uso de has_many, existe una sorprendente cantidad de potencia y personalización posibles para aquellos que conocen y entienden las opciones disponibles.

**7.4.2.1 `after_add: callback`**

Se llama después de que un registro es agregado a la colección vía el método `<<`. No es gatillado por el método `create` de la colección, así que es necesaria una consideración cuidadosa cuando descansamos en los callbacks de asociaciones. Un callback lambda puede ser llamado directamente versus un símbolo, el cual correlaciona a un método sobre el registro propietario que toma el hijo recién creado como un parámetro. Es también posible pasar un arreglo de lambda o símbolos.

Agregue opciones de métodos callback a un `has_many` pasando uno o más símbolos correspondientes a nombres de método u objetos `Proc`. Ver Listado 7.2 en la opción `:before_add` por un ejemplo.

**7.4.2.2 `after_remove: callback`**

Llamado después de que un registro ha sido removido desde la colección con el método `delete`. Un callback lambda será llamado directamente versus un símbolo, el cual correlaciona a un método del registro padre que toma al hijo recién creado como parámetro. También es posible pasar un arreglo de lambdas o símbolos. Ver listado 7.2 en la opción `before_add` por un ejemplo.

**7.4.2.3 `as: association_name` **

Especifica la asociación polimórfica `belong_to` para usar en la clase relacionada (Ver Capítulo 9 "Active Record Avanzado" para más acerca las relaciones polimórficas).

**7.4.2.4 `autosave: true`**

Indica si graba automáticamente _todos los registros modificados_  en una colección asociada cuando el padre es grabado. Por defecto es `false`, pero note que el comportamiento normal de Active Record es grabar los registros de _nuevas_ asociaciones automáticamente cuando el padre es grabado.

Si es `true`, los objetos de asociación son destruidos si están marcados para cuando se graba el objeto padre.

**7.4.2.5 `before_add: callback`**

Gatillado cuando el registro es agregado a la colección vía el método `<<`. (Recuerde que `concat` y `push` son alias de `<<`).

Un callback lambda puede ser llamado directamente versus un símbolo, el cual correlaciona a un método sobre el registro padre, que toma el hijo recién creado como parámetro. Es también posible pasar un arreglo de lambda o símbolos.

Levantar una excepción en el callback evitará que el objeto sea agregado a la colección (básicamente porque el callback es gatillado justo después del chequeo de tipo no coincidente y no hay cláusula de rescate que se encuentre dentro del `<<`).

> Listasdo 7.2 Un ejemplo simple del uso del callback `before_add`

```
has_many :unchangable_posts,
         class_name: "Post",
         before_add: :raise_exception

private

def raise_exception(object)
  raise "You can't add a post"
end
```

Por supuesto, esto habría sido mucho más corto de codificar usando un `Proc` ya que es una única línea. El parámetro `owner` es el objeto con la asociación. El parámetro `record` es el objeto que ha sido agregado.
```
has_many :unchangeable_posts, 
         class_name: "Post",
         before_add: -> (owner, record) { raise "can't do it!" }
```

Aquí está una vez más con un lambda, el cual no chequea el bloque de parámetros:
```
has_many :unchangable_posts,
                  class_name: "Post",
                  before_add: lambda { raise "You can't add a post" }
```

**7.4.2.6 `before_remove: callback`**

Llamado antes de que un registro sea removido desde una colección con el método `delete`. Ver `before_add` para más información. Así como con `:before_add`, se levanta una excepción si se detiene la operación de remoción.
```
class User < ActiveRecord::Base
  has_many :timesheets,
           before_remove: :check_timesheet_destruction,
           dependent: :destroy

  protected

  def check_timesheet_destruction(timesheet)
    if timesheet.submitted?
      raise TimesheetError, "Cannot destroy a submitted timesheet."
    end
  end
```

Note que este es un ejemplo un tanto artificial, porque viola mi sentido de buenos principios de orientación al objeto. La clase `User` no puede ser realmente responsable de saber cuando esta bien borrar o no un timesheet. El método `check_timesheet_destruction` puede ser agregado más apropiadamente como un callback `before_destroy` en la clase `Timesheet`.

**7.4.2.7 `:class_name`**

La opción `:class_name` es común a todas las asociaciones. Esta le permite especificar, como un string, el nombre de la clase de la asociación y es necesario cuando el nombre de la clase no puede ser inferido desde el nombre mismo de la asociación.
```
has_many :draft_timesheets, -> { where(submitted: false) }, class_name: 'Timesheet'
```

**7.4.2.8 `dependent`

El comportamiento predeterminado al eliminar un registro que tiene muchas asociaciones es dejar los registros asociados en la base de datos. Sus campos de clave externa seguirán apuntando al registro que se eliminó. Eso es ehrm, no excelente, por lo que esta es una opción que casi siempre se está considerando.



**7.4.2.8 `dependent: :delete_all`**

Todos los objetos asociados son borrados de un sólo golpe usando un único comando SQL. Nota: Mientras esta opción es mucho más rápida que `:destroy`, no gatilla ningun callback de destroy en los objetos asociados - usted debe usar esta opción muy cuidadosamente. Esto debe ser usado sólo en asociaciones que dependan solamente del objeto padre.

**7.4.1.9 `dependent: :destroy`**

Todos los objetos asociados son destruidos junto con el objeto padre iterando sus métodos `destroy`.

**7.4.1.10 `dependent: :nullify`**

El comportamiento por defecto cuando se elimina un registro con asociación `has_many` es dejar esos registros asociados solos. Sus campos de llave externa aún apuntarán al registro que fue borrado. La opción `:nullify` le cuenta a Active Record limpiar las llaves externas que las unen al registro padre.

**7.4.1.11 `dependent: :restrict_with_exception`**

Si los objetos asociados están presentes cuando el registro padre es destruido, Rails levanta una excepción `ActiveRecord::DeleteRestrictionError`.

**7.4.1.12 `dependent: :restrict_with_error`**

Un error es agregado al registro padre si cualquier objeto asociado esta presente, volviendo atrás el borrado desde la base de datos.

**7.4.1.13 `foreign_key: column_name`**

Sobre-escribe el nombre de la llave externa basada en la convención que sería usada normalmente en las instrucciones SQL que carga la asociación. Normalmente esta sería el nombre de clase del registro dueño con un `_id` agregado a él.

**7.4.1.14 `inverse_of: name_of_belong_to_association`**

Declara explícitamente el nombre de la asociación inversa en una relación bi-direccional. Considerado una optimización, el uso de esta opción le permite a Rails retornar la misma instancia de un objeto sin importar de que lado de la relación ha sido accesado.

Considere lo siguiente, usando nuestro ejemplo recurrente _sin_ el uso de `inverse_of`.
```
>> user = User.first
>> timesheet = user.timesheets.first
=> <Timesheet id: 1, user_id 1...>
>> timesheet.user.equal? user
=> false
```

Si agregamos `:inverse_of` a la objeción de asociación sobre `User`
```
has_many :timesheets, inverse_of: :user
```

entonces `timesheet.user.equal? user` será `true`. Intente algo similar en alguna de sus aplicaciones para ver por usted mismo.

**7.4.1.15 `primary_key: column:name`**

Especifica una llave sustituta para usar en lugar de la llave primaria propia del registro, cuyo valor debe ser usado cuando se consulta para llenar la colección de asociación.

**7.4.1.16 `:source` y `:source_type`**

Usar exclusivamente como opción adicional para apoyar el uso de asociaciones `has_many :through` con `belongs_to` polimórfico. Cubierto en detalle después en este capítulo.

**7.4.1.17 `through: association_name`**

Crea una colección de asociación vía otra asociación. Ver la sección en este capítulo titulado "has_many :through" para más información.

**7.4.1.18 `validate: false`**

En casos donde los registros hijos en la colección de la asociación pueden ser automaticamente grabados por Active Record, esta opción (verdadero por defecto) dicta si debe asegurarse de que sean válidos. Si usted desea chequear siempre la validez de los registros asociados cuando graba el registro padre, entonces use `validates_associated :association_names.































### 7.2.2 Métodos de colecciones de asociación

Las colecciones de asociación son básicamente un envoltorio elegante de un array de Ruby que tiene los métodos normales de un array. los scopes nombrados y todos los métodos de las clases `ActiveRecord::Base` están también disponibes en las colecciones de asociación, incluyendo `find`, `order`, `where`, etc.
```
user.timesheets.where(submited: true).order('updated_at desc')
user.timesheets.late  # assuming a scope :late defined on the Timesheet class
```
















###7.4.2 Scopes de `has_many`

La asociación `has_many` provee la habilidad de personalizar la consulta usada por la base de datos para obtener la colección de asociación. Esto es logrado al pasar un bloque scope a la definición del método `has_many` usando cualquiera de los métodos de consulta Active Record estándar, como se cubrió en el Capítulo 5, "Trabajando con Active Record". En esta sección, cubriremos los métodos scope más comunmente usados con asociaciones `has_many`.

**7.4.2.1 `where(*conditions)`**

Usando el método de consultas `where`, uno puede agregar condiciones extras a la consulta SQL generada por Active Record que trae los objetos en la asociación.

Usted puede aplicar condiciones extras a una asociación por una variedad de razones. Qué hay de la aprobación de comentarios?
```
has_many :comments,
```

Además, no hay ninguna regla que no se puede tener más de una asociación `has_many` exponiendo las mismas dos tablas relacionadas de maneras diferentes. Sólo recuerde que usted probablemente tendrá que especificar el nombre de clase también.
```
has_many :pending_comments, -> { where(approved: true) },
class_name: 'Comment'
```

**7.4.2.2 `extending(*extending_modules)`**

Especifica uno o más módulos con métodos que extienden el proxy de colección de asociación. Esto es usado como una alternativa para definir métodos adicionales en un block pasado al método `has_many` mismo. Esto es discutido en la sección "Extensión de Asociaciones" en este capítulo.

**7.4.2.3 `group(*args)`**

Agregar una clausula SQL GROUP BY a las consultas usadas para cargar los contenidos de la colección de asociación.

**7.4.2.4 `having(*clauses)`**

Debe ser usado en conjunción con el método de consulta `group` y agrega condiciones extras a la consulta SQL resultante usada para cargar el contenido de la colección de asociaciones.

**7.4.2.5 `includes(*associations)`**

Toma un arreglo de nombres de asociaciones de segundo orden (como un arreglo) que deben ser cargados ansiosamente cuando esta colección sea cargada. Con un uso juicioso del método de consulta `include` y una evaluación comparativa cuidadosa, usted puede algunas veces mejorar el desempeño de sus aplicaciones dramáticamente.

Para ilustrar, analicemos cómo `includes` afecta el SQL generado mientras navegamos las relaciones. Usaremos la siguiente versión simplificada  de `Timesheet`, `BillableWeek` y `BillingCode`:
```
class Timesheet < ActiveRecord::Base
  has_many :billeable_weeks
end

class BilleableWeek < ActiveRecord::Base
  belongs_to :timesheet
  belongs_to :billing_code
end

class BillingCode < ActiveRecord::Base
  belongs_to :client
  has_many :billeable_weeks
end
```

Primero, necesito setear mi data de prueba, así creo una instancia `timesheet` y le agrego un par de billable weeks. Entonces, asigno un billable code a cada billable week, el cual resulta en un grafo de objeto (con cuatro objetos linkeados juntos vía asociaciones).

A continuación hago un elegante `collect` de una línea, la cual le da un arreglo de los billing codes asociados con el timesheet:
```
>> Timesheet.find(3).billeable_weeks.collect(&:code)
=> ["TRAVEL", "DEVELOPMENT"]
```

Sin el método scope `includes` seteado sobre la asociación `billeable_weeks` de `Timesheet`, esa operación me cuesta los siguientes cuatro golpes a la base de datos (copiados desde el `log/development.log` y embellecidos un poco):
```
Timesheet Load (0.3ms) SELECT timesheets.* FROM timesheets WHERE (timesheets.id = 3) LIMIT 1
BillableWeek Load (1.3ms) SELECT billable_weeks.* FROM billable_weeks WHERE (billable_weeks.timesheet_id = 3)
BillingCode Load (1.2ms) SELECT billing_codes.* FROM billing_codes WHERE (billing_codes.id = 7) LIMIT 1
BillingCode Load (3.2ms) SELECT billing_codes.* FROM billing_codes WHERE (billing_codes.id = 8) LIMIT 1
```

Esto muestra el problema "N+1 selects" que inadvertidamente plaga muchos sistemas. Cada vez que necesito un billeable week, esto me cuesta N instrucciones select para obtener sus registros asociados. Ahora le proveemos a la asociación `billable_weeks` un block scope usando `includes`, después de los cual la clase `Timesheet` luce de la siguiente forma:
```
class Timesheet < ActiveRecord::Base
  has_many :billable_weeks, -> { includes(:billing_code) }
end
```

Simplemente! volviendo a correr nuestra instrucción de prueba produce el mismo resultado en la consola:
```
>> Timesheet.find(3).billeable_weeks.collect(&:code)
=> ["TRAVEL", "DEVELOPMENT"]
```

Pero mire lo diferente del SQL generado:
```
Timesheet Load (0.4ms) SELECT timesheets.* FROM timesheets WHERE (timesheets.id = 3) LIMIT 1
BillableWeek Load (0.6ms) SELECT billable_weeks.* FROM billable_weeks WHERE (billable_weeks.timesheet_id = 3)
BillingCode Load (2.1ms) SELECT billing_codes.* FROM billing_codes WHERE (billing_codes.id = 7) LIMIT 1
```

Active Record inteligentemente deduce cuales registros `BillingCode` serán exactamente necesitados y los obtiene usando una consulta. Para conjuntos de datos grandes, la mejora del desempeño puede ser dramática.

Es fácil encontrar los temas de N+1 select sólo mirando el scroll del log mientras clickea las diferentes pantallas de su aplicación. (Por supuesto asegúrese de mirar datos realistas o el ejercicio será inútil). Las pantallas que pueden beneficiarse de la carga ansiosa pueden causar una ráfaga de instrucciones SELECT de una línea -una para cada registro en una asociación dada que esté siendo usada.

Si usted se siente particularmente atrevido (quizá masoquista es un mejor término), usted puede tratar incluyendo una jerarquía profunda de asociaciones mezclando hashes dentro de su método de consulta `includes`, como en este ejemplo ficticio de un boletin board:
```
has_many :posts, -> { includes([:author, {comments: {author: :avatar}}]) }
```

Este retazo de ejemplo agarrará no sólo todos los comentarios para un `Post` sino todos sus autores y avatars también. Usted puede mezclar y hacer coincidir símbolos, arreglos y hashes en cualquier combinación para describir la asociación que usted desea cargar.

El mayor problema potencial con los includes profundos es traer mucha data desde la base de datos. Usted puede siempre comenzar con la solución más simple que funcionará y luego usar la evaluación comparativa y análisis para averiguar si las optimizaciones como la carga ansiosa ayudan a mejorar su desempeño.

>Dejemos que la gente aprenda a cargar ansiosamente arrastrándose por vidrios rotos, como nosotros lo hicimos. Esto crea carácter.

**7.4.2.6 `limit(integer)`**

Agrega una cláusula LIMIT al SQL generado por cargar esta asociación. Esta opción es potencialmente útil en la limitación de tamaño de las colecciones de asociaciones muy grandes. Use en conjunción con el método de consulta `order` para asegurarse que usted acaparando los registros más relevantes.

**7.4.2.7 `offset(integer)`**

Un entero que determina el desplazamiento desde donde las filas deben ser obtenidas cuando cargamos la colección de asociación. Asumo que esto esta aquí más por completitud, ya que es difícil imaginar un caso de uso válido.

**7.4.2.8 `order(*clauses)`**

Especifica el orden en el cual los objetos asociados son retornados vía un fragmento SQL "ORDER BY", tal como `"last_name, first_name DESC"`.

**7.4.2.9 `readonly`**

Setea todos los registros en una colección de asociación el modo readonly, lo cual previene que los graben.

**7.4.2.10 `select(expression)`**

Por defecto, esto es * como en SELECT * FROM pero puede ser cambiado por usted, por ejemplo, deseamos agregar una columna calculada adicional o columnas "piggyback" adicionales que serán joinneadas con los objetos asociados en la medida que sean cargados.

**7.4.2.11 `distinct`**

Saca los objetos duplicados desde la colección. Algunas veces es útil en conjunto con `has_many :through`.

##7.5 Relaciones muchos a muchos

Asociar objetos persistentes vía una tabla join puede ser uno de los aspectos engañosos del mapeo relacional de objetos para implementar correctamente un framework. Rails tiene un par de técnicas que le permiten representar relaciones muchos a muchos en su modelo. Comenzaremos con la vieja y simple `has_and_belongs_to_many` y luego cubriremos la nueva `has_many :through`.

###7.5.1 `has_and_belongs_to_many`

Antes de seguir con esta opción, debo limpiar mi conciencia estableciendo que `has_and_belongs_to_many` está prácticamente obsoleto en la mente de muchos desarrolladores Rails, incluido el autor de este libro. Use `has_many :through` a cambio y su vida será mucho más simple. La sección es preservada en esta edición casi exactamente como aparece en la edición anterior porque contiene buenas técnicas que ilumina acerca de los matices del comportamiento de Active Record.

El método `has_and_belongs_to_many` establece un link entre dos modelos Active Record asociados vía una tabla join intermediadora. A menos que la tabla join este explícitamente definida como una opción, Rails adivina su nombre por la concatenación los nombres de las tablas de clases joineadas en orden alfabético y separadas por un underscore.

Por ejemplo, estamos usando `has_and_belongs_to_many` (o `habtm` abreviado) para establecer una relación entre `Timesheet` y `BillingCode`, la tabla join será nombrada `billing_codes_timesheets` y la relación podrá ser definida en los modelos. Tanto la clase de migración como el modelo son listados:
```
class CreateBillingCodesTimesheets < ActiveRecord::Migration
  def change
    create_table :billing_codes_timesheets, id: false do |t|
      t.references :billing_code, null: false
      t.references :timesheet, null: false
    end
  end
end

class Timesheet < ActiveRecord::Base
  has_and_belongs_to_many :billings_codes
end

class BillingCode < ActiveRecord::Base
  has_and_belongs_to_many :timesheets
end
```

Note que no es necesaria una llave primaria `id`; ya que la opción `id: false` fue pasada al método `create_table`. También, ya que ambas columnas de llave externa son necesarias, le pasamos una opción `null: false`. (En la codificación real, usted deseará asegurarse que ambas columnas llaves externas sean indexadas apropiadamente).

>
Un nuevo método de migración `create_join_table` fue agregado a Rails 4 para crear una tabla join usando el orden de los dos primeros argumentos. La migración del código anterior es equivalente a la siguiente:
```
class CreateBillingCodesTimesheets < ActiveRecord::Migration
  def change
    create_join_table :billing_codes, :timesheets
  end
end
```
>

**7.5.1.1 Relaciones auto-referenciales**

Que pasa con las relaciones muchos a muchos auto-referenciales? Linkear un modelo a sí mismo vía una relación `habtm` es fácil -usted sólo debe proveer opciones explícitas. En el Listado 7.3 he creado una tabla join y establecido un link entre objetos `BillingCode` relacionados. Nuevamente, tanto la migración como el modelo son listados:

>Listado 7.3 Billing Codes relacionados

```
class CreateRelateBillingCodes < ActiveRecord::Migration
  def change
    create_table :related_billing_codes, id: false do |t|
      t.column :first_billing_code_id, :integer, null: false
      t.column :second_billing_code_id, :integer, null: false
    end
  end
end

class BillingCode < ActiveRecord::Base
  has_and_belong_to_many :related,
      join_table: 'related_billing_codes',
      foreign_key: 'first_billing_code_id',
      association_foreign_key: 'second_billing_code_id',
      class_name: 'BillingCode'
end
```

**7.5.1.2 Relaciones bidireccionales**

Vale la pena notar que la relación `related` en el Listado 7.3 no es bidireccional.  Sólo porque usted asocia dos objetos en una dirección no significa que ellos estén asociados en la otra dirección, pero que pasa si usted necesita establecer automáticamente una relación bidireccional?

Primero escribamos un spec para la clase `BillingCode` para probar nuestra solución. Cuando agregamos bidireccional, no deseamos romper el comportamiento normal, así que primero mi ejemplo spec establece que la relación `habtm` normal funcione:
```
describe BillingCode do
  let(:travel_code) { BillingCode.create(code: 'TRAVEL') }
  let(:dev_code) { BillingCode.create(code: 'DEV') }

  it "has a working related habtm association" do
    travel_code.related << dev_code
    expect(travel_code.reload.related).to include(dev_code)
  end
end
```

Corrí el spec y pasó. Ahora puedo modificar el ejemplo para probar que el comportamiento bidireccional que voy a agregar funciona. Esto terminará luciendo similar al primer ejemplo.
```
describe BillingCode do
  let(:travel_code) { BillingCode.create(code: 'TRAVEL') }
  let(:dev_code) { BillingCode.create(code: 'DEV') }

  it "has a bidirectional habtm association" do
    travel_code.related << dev_code
    expect(travel_code.reload.related).to include(dev_code)
    expect(dev_code.reload.related).to include(travel_code)
  end
end
```

Por supuesto, la nueva versión falla, ya que no hemos agregado el nuevo comportamiento aún. Omito la salida del spec ya que no nos cuenta nada que ya no sepamos.

**7.5.1.3 Columnas extra sobre tablas join `has_and_belongs_to_many`**

Rails no tiene problema con agregar tantas columnas extras como desee a la tabla join `habtm`. Los atributos extra serán leídos y agregados sobre los objetos modelos accesados vía la asociación `habtm`. Sin ambargo, hablando desde la experiencia, las grandes molestias con las que tiene que tratar en el código de su aplicación hacen poco atractiva esta ruta.

Qué tipo de molestias? Primero, los registros retornados desde las tablas join con atributos adicionales serán marcados como readonly, porque no es posible grabar cambios para esos atributos adicionales.

Usted debe también considerar que la forma en que Rails construye estas columnas extra de la tabla join disponible puede causar problemas en otras partes de su código. Tener atributos extra apareciendo mágicamente sobre un objeto es cool, paro que pasa cuando usted intenta acceder a esas propiedades extra sobre un objetos que no ha sido obtenido vía la asociación `hsbtm`? Kabbom! Alistese para algunos ejercicios desconcertantes de debugging.

Los métodos de un proxy `habtm` actúan tal como lo hacen los de una relación `has_many`. Similarmente, `habtm` comparte opciones con `has_many`; sólo su opción `:join_table` es única. Esta le permite personalizar el nombre de la tabla join.

Resumiendo, `habtm` es una forma simple de establecer una relación muchos a muchos usando una tabla join. En la medida que usted no necesite capturar data adicional de la relación, todo está bien. Los problemas con `habtm` comienzan una vez que usted desea agregar columnas extra a la tabla join, después de lo cual usted deseará hacer un upgrade de la relación para usar `has_many :through` a cambio.

**7.5.1.4 "Modelos join reales" y `habtm`**

La documentación de Rails aconseja a los lectores que "es fuertemente recomendado que haga un upgrade de cualquier asociación `habtm` con atributos a un modelo join real". El uso de `habtm`, la cual fue una de las características originales en Rails, cayó en desgracia una vez que la habilidad de crear modelos join reales fue introducida vía las asociaciones `has_many :through`.

En realidad, `habtm` no será removida de Rails por un par de razones sensibles. Primera que nada, un abundante legado de aplicaciones Rails lo necesitan. Segundo, `habtm` provee una forma de hacer join de clases sin una llave primaria definida en la tabla join, lo cual es ocasionalmente útil. Pero la mayor parte del tiempo usted deseará modelar relaciones muchos a muchos con `has_many :through`.

###7.5.2 `has_many :through`

Un tipo muy conocido en Rails, Josh Susser, es considerado el experto en asociaciones Active Record -incluso su blog se llama `has_many :through`. Su descripción de la asociación `:through` escrita cuando la característica fue originalmente introducida en Rails 1.1 es muy concisa y bien escrita como yo no puedo esperar hacerlo mejor aquí está:

>La asociación `has_many :through` le permite especificar una relación uno a muchos indirectamente vía una tabla join intermediaria. De hecho, usted puede especificar más de una de tales relaciones vía la misma tabla, lo cual efectivamente reemplaza a `has_and_belongs_to_many`. La mayor ventaja es que la tabla join contiene objetos de modelo en pleno derecho completos con claves primarias y datos auxiliares. No más `push_with_attributes`; los modelos join sólo funcionan en la misma forma que lo hacen todos sus otros modelos Active Record. (http://blog.hasmanythrough.com/2006/2/28/association-goodness).

**7.5.2.1 Modelos join**

Para ilustrar la asociación `has_many :trough`, setearemos un modelo `Client` para que tenga muchos objetos `Timesheet` a traves de una asociación `has_many` normal llamada `billeable_weeks`.
```
class Client < ActiveRecord::Base
  has_many :billeable_weeks
  has_many :timesheets, through: :billeable_weeks
end
```

La clase `BilleableWeek` ya fue estaba en nuestra aplicación ejemplo y está lista para ser usada como un modelo join:
```
class BilleableWeek < ActiveRecord::Base
  belongs_to :client
  belongs_to .timesheet
end
```

Podemos también setear la relación inversa, desde timesheets a clients así:
```
class Timesheet < ActiveRecord::Base
  has_many :billable_weeks
  has_many :clients, through: billable_weeks
end
```

Note que `has_many :through` es siempre usado en conjunto con una asociación `has_many` normal. También note que la asociación `has_many` normal frecuentemente tendrá el mismo nombre en ambas clases que son joined juntas, lo cual significa que la opción `:through` leerá lo mismo en ambos lados.
```
through: :billable_weeks
```

Que pasa con el modelo join; tendrá siempre dos asociaciones `belongs_to`?
No.

Usted también puede usar `has_many :through` para fácilmente agregar asociaciones `has_many` o `has_one` sobre el modelo join. Perdóneme por cambiarme a un dominio no realista por el momento -es sólo a cambio de demostrar lo que estoy tratando de describir:
```
class Grandparent < ActiveRecord::Base
  has_many :parents
  has_many :grand_children, though: :parents, source: :children
end

class Parent < ActiveRecord::Base
  belongs_to :grandparent
  has_many :children
end
```

En aras de la claridad en capítulos posteriores, me referiré a este uso de `has_many :through` como agregación.

>Yo uso mucho `has_many :through`! ha casi reemplazado el viejo `has_and_belongs_to_many` porque le permite unir (join) modelos para hacer upgrade a objetos completos. Esto es como cuando usted está recién conociendo a alguien y ella comienza a hablarle de la relación (o eventualmente matrimonio). Este es un ejemplo de asociación que se promueve como algo más importante que el objeto individual en cada lado.

**7.5.2.2 Consideraciones de uso y ejemplos**

Usted puede usar asociaciones `has_many :through` no agregadas en casi la misma forma que cualquier otra asociación `has_many`. Por ejemplo, agregando un objeto a una colección `has_many :through` grabará el objeto como esperaba:
```
>> c = Client.create(name: "Trotter's Tomahawks", code "ttom")
=> #<Client id: 5 ...>

>> c.timesheets << Timesheet.new
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 2 ...>]>
```

El principal beneficio de `has_many :through` es que Active Record cuida de manejar las instancias del modelo join por usted. Si llamamos a `reload` sobre la asociación `billable_weeks`, veremos que hay un objeto week creado para nosotros:
```
>> c.billable_week.reload.to_a
=> [#<BillableWeek id: 2, tuesday_hours: nil, start_date: nil,
      timesheet_id: 2, billing_code_id: nil, sunday_hours: nil,
      friday_hours: nil, monday_hours: nil, client_id: 2, wednesday_hours: nil,
      saturday_hours: nil, thursday_hours: nil>]
```

El objeto `BillableWeek` que fue creado está apropiadamente asociado tanto con cliente y con el `Timesheet`. Desafortunadamente, hay un montón de otros atributos (por ejemplo `start_date` y la columna horas) que no fueron llenados.

Una posible solución es usar `create` en la asociación `billable_weeks` en lugar de incluir el nuevo objeto `Timesheet` como una de las propiedades proporcionadas.
```
>> bw = c.billable_weeks.create(start_date: Time.now, timesheet: Timesheet.new)
```

**7.5.2.3 Asociaciones agregadas**

Cuando usted esta usando `has_many :through` para agregar múltiples asociaciones hijas, hay más limitaciones significativas -esencialmente, usted puede consultar a corazón de su contenido usando `find` y sus amigos, pero usted no puede agregar o crear registros nuevos a través de ellos.

Por ejemplo, agreguemos una asociación `billable_weeks` a nuestro clase ejemplo `User`:
```
class User < ActiveRecord::Base
  has_many :timesheets
  has_many :billable_weeks, through: :timesheets
  ...
```

La asociación `billable_weeks` agrega todos los objetos billable weeks que le pertenecen a los timesheets del usuario.
```
class Timesheet < ActiveRecord::Base
  belongs_to :user
  has_many :billable_weeks. -> { include(:billing_code) }
  ...
```

Ahora vamos a la consola Rails y seteemos alguna data de ejemplo para que podamos usar la colección `billable_weeks` (sobre `User`).
```
>> quentin = User.first
=> #<User id: 1, login: "quentin" ...>

>>quentin.timesheets.to_a
=> []

>> ts1 = quentin.timesheets.create
=> #<Timesheet id: 1 ...>

>> ts2 = quentin.timesheets.create
=> #<Timesheet id: 2 ...>

>> ts1.billable_weeks.create(start_date: 1.week.ago)
=> #<BillableWeek id: 1, timesheet_id: 1 ...>

>> ts2.billable_weeks.create(start_date: 2.week.ago)
=> #<BillableWeek id: 2, timesheet_id: 2 ...>

>> quentin.billable_weeks.to_a
=> [#<BillableWeek id: 1, timesheet_id: 1 ...>, #<BillableWeek id: 2, timesheet_id: 2 ...>]
```

Sólo por entretenerse, veamos que pasa si tratamos de crear un `BillableWeek` con una instancia de `User`:
```
>> quentin.billable_weeks.create(start_date: 3.weeks.ago)
ActiveRecord::HasManyThroughCantAssociateThroughHasOneOrManyReflection: Cannot modify association 'User#billable_weeks' because the source reflection class ´BillableWeek' is associated to 'Timesheet' via :has_many.
```

Ahí va usted. Ya que `BillableWeek` sólo pertenece a un timesheet y no a user, Rails levanta una excepción HasManyThroughCantAssociateThroughHasOneOrManyReflection.

**7.5.2.4 Modelos join y validaciones**

Cuando usted está agregando una asociación no agregada `has_many :through` con `<<`, Active Record siempre creará un nuevo modelo join, incluso si uno ya existe para los dos registros que esta siendo unidos (join). Usted puede agregar restricciones `validates_uniqueness_of` sobre el modelo join para para capturar las uniones (joins) duplicadas que ocurran.

Así es cómo una restricción puede lucir sobre nuestro modelo join `BillableWeek`.
```
validates_uniqueness_of :client_id, scope: :timesheet_id
```

Esto dice, en efecto, " sólo habrá sólo un cliente por timesheet".

Si su modelo join tiene atributos adicionales con su propia lógica de validación, luego hay otra consideración importante para tener en mente. Agregar registros directamente a la asociación `has_many :through` causa un nuevo modelo join para ser automáticamente creado con un conjunto de atributos en blanco. Validación sobre las columnas adicionales del modelo join probablemente fallará. Si esto pasa, usted necesitará agregar nuevos registros para crear objetos modelo join y asociarlos apropiadamente a través de sus propios proxy de asociación.
```
timesheet.billable_weeks.create(start_date: 1.week.ago)
```

###7.5.3 Opciones de `has_many :through`

Las opciones para `has_many :through` son las mismas opciones que para `has_many` -recuerde que `:through` es sólo una opción de `has_many`! Sin embargo, el uso de algunas opciones de `has_many` cambia y se hacen más significativas cuando `:through` es usado. Primero que nada, las opciones `class_name` y `:foreign_key` ya no son más validas ya que ellas están implicadas desde la asociación objetivo sobre el modelo join. Las siguientes son el resto de las opciones que tienen significado especial cuando están junto a `has_many : through`.

**7.5.3.1 `source: association_name`**
La opción `:source` especifica cuales asociaciones usar sobre una clase asociada. Esta opción no es obligatoria porque normalmente Active Record asume que la asociación objetivo es la versión singular (o plural) del nombre de la asociación `has_many`. Si su nombre de asociación no coincide, entonces usted tendrá que setear `:source` explícitamente.

Por ejemplo, el siguiente código usa la asociación `sheet` de `BillableWeek` para llenar `timesheets`.
```
has_many :timesheets, through: :billable_weeks, source: :sheet
```

**7.5.3.2 `source_type: class_name`**

La opción `source_type` se necesita cuando usted establece un `has_many :through` a una asociación `belongs_to` polimórfica sobre el modelo join. Considere el siguiente ejemplo acerca de cliente y contactos:
```
class Client < ActiveRecord::Base
  has_many :client_contacts
  has_many :contacts, through: :client_contacts
end

class ClientContact < ActiveRecord::Base
  belongs_to :client
  belongs_to :contact, polymorphic: true
end
```

En este ejemplo de alguna forma artificioso, el hecho más importante es que un  `Client` tiene muchos contactos a través de su relación polimórfica al modelo join `ClientContact`. No hay una clase `Contact`; sólo deseamos estar habilitados para referirnos a los contactos en un sentido polimórfico, lo cual significa una `Person` o un `Business`.
```
class Person < ActiveRecord::Base
  has_many :client_contacts, as: :contact
end

class Business < ActiveRecord::Base
  has_many :client_contacts, as: :contact
end
```

Ahora tome un momento para considerar el tirón de espalda que Active Record debe realizar con el fin de averiguar cuales tablas consultar para los contactos de los clientes. Recuerde que no hay una tablas de contactos!
```
>> Client.first.contacts
```

Active Record necesitará teóricamente cuidar cada clase modelo que este linkeada al otro extremo de la asociación polimórfica contacts. De hecho, no puede hacer este tipo de tirón de espalda, el cual es probablemente una buena cosa si no nos preocupa el desempeño:
```
>> Client.first.contacts
ActiveRecord::HasManyThroughAssociationPolymoephicSourceError: Cannot have a has_many :through association 'Client#contacts' on the polymorphic object 'Contact#contact' without 'source_type'.
```

La única forma de hacer que este escenario funcione (de alguna forma) es dar algo de ayuda a Active Record especificando que tabla debiera buscar cuando usted pregunte por la colección `contacts`, y usted hacer que con la opción `source_type` se nombre la clase objetivo, simbolizada como esto:
```
class Client < ActiveRecord::Base
  has_many :client_contacts
  has_many :people, through: :client_contacts, source: :contact, source_type: :person

  has_many :businesses, through: :client_contacts, source: :contact, source_type: :business
end
```

Después de que el `:source_type` es especificado, la asociación puede funcionar como esperamos, pero lamentablemente no obtenemos una colección `contacts` de propósito general que funcione con, como imaginamos posible al comienzo.
```
>> Client.first.people.create!
=> [#<Person id: 1>]
```

Si usted esta trastornado por no poder asociar `people` y `business` juntos en una asociación de contactos, usted puede tratar escribiendo su propio método de acceso para los contactos de los clientes:
```
class Client < ActiveRecord::Base
  def contacts
    people_contacts + business_contacts
  end
end
```

Por supuesto, usted debe tener cuidado que llamar al método `contacts` puede resultar en al menos dos requerimientos a la base de datos y retornará un  `Array`, sin los métodos del proxy de asociación que usted puede esperar que tenga.

###7.5.4 Objetos de asociación única

El método scope `distinct` le cuenta a la asociación que debe incluir sólo objetos únicos, esto es especialmente útil cuando se usa `has_many :through` ya que dos `BillableWeeks` diferentes pueden referenciar el mismo `Timesheet`.
```
>> Client.first.timesheets.reload.to_a
[#<Timesheet id: 1 ...>, #<Timesheet id: 1...>]
```

No es extraordinario que dos instancias de modelo distintas del mismo registro de la base de datos estén en memoria al mismo tiempo -sólo no es usualmente deseable.
```
class Client < ActiveRecord::Base
  has_many :timesheets, -> { distinct }, through: :billable_weeks
end
```

Después de agregar el scope `distinct` a la asociación `has_many :through`, sólo una instancia por registro es retornada.
```
>> Client.first.timesheets-reload.to_a
=> [#<Timesheet id: 1 ...>]
```

##7.6 Relaciones uno a uno

Uno de los tipos de relaciones más básicos es la relación de objetos uno a uno. En Active Record declaramos una relación uno a uno usando los métodos `has_one` y `belongs_to` juntos. Como en el caso de las relaciones `has_many`, usted llama a `belongs_to` sobre el modelo cuya tabla de base de datos contiene la columna de llave externa linkeando los dos registros.

###7.6.1 `has_one`

Conceptualmente `has_one` trabaja casi exáctamente como lo hace `has_many`, excepto que cuando la consulta de la base de datos es ejecutada para obtener el objeto relacionado, una cláusula LIMIT 1 es agregada al SQL generado para que sólo una fila sea retornada.

El nombre de una relación `has_one` debe ser singular, lo cual hará que se lea naturalmente -por ejemplo, `has_one :last_timesheet`, `has_one :primary_account`, `has_one :profile_photo`, y así. Mire `has_one` en acción para agregar avatars para nuestros usuarios.
```
class Avatar < ActiveRecord::Base
  belongs_to :user
end

class User < ActiveRecord::Base
  has_one :avatar
  # ... the rest of our User code ...
end
```

Esta es suficientemente simple. Ejecutando esto en `rails console`, podemos mirar algunos de los nuevos métodos que `has_one` agrega a `User`.
```
>> u = User.first
>> u.avatar
=> nil

>> u.build_avatar(url: '/avatars/smiling')
=> #<Avatar id: nil, url: "/avatars/smiling", user_id: 1>

>> u.avatar.save
=> true
```

Como usted puede ver, podemos usar `build_avatar` para construir un nuevo objeto avatar y asociarlo con el usuario. Mientras es grandioso que `has_one` asocie un avatar con el usuario, no es nada que `has_many` no haga también. Así que mire que pasa cuando asignamos un nuevo avatar a el usuario.
```
>> u = User.first
>> u.avatar
=> #<Avatar id: 1, url: "/avatars/smiling", user_id: 1>

>> u.create_avatar(url: '/avatars/frowning')
=> #<Avatar id: 2, url: "/avatars/4567", user_id: 1>

>> Avatar.all.to_a
=> [#<Avatar id: 1, url: "/avatars/smiling", user_id: nil>, #<Avatar id: 2, url: "/avatars/4567", user_id: 1>]
```

La última línea desde la sesión de la consola es la más interesante, porque muestra que nuestro avatar inicial ahora ya no está más asociado con el usuario. Por supuesto, el avatar previo no es removido de la base de datos, lo cual es algo que deseamos en este escenario. Así usaremos la opción `dependent: :destroy` para forzar que los avatars sean destruidos cuando ya no  estén asociados a un usuario.
```
class User < ActiveRecord::Base
  has_one :avatar, dependent: :destroy
end
```

Con algo más de jugueteo con la consola, podemos verificar que funciona como pretendemos. Al hacerlo, usted notará que Rails sólo destruye el avatar que fue removido del usuario, así que la data mala que estaba en su computador desde antes puede aún permanecer. Tenga esto en mente cuando decida agregar `dependent: :destroy` a su código y recuerde borrar manualmente la data huérfana que pueda permanecer.

**7.6.1.1 Usando `has_one` con `has_many`**

Como he aludido antes, `has_one` es a veces utilizado para señalar un registro de importancia junto a una ya establecida relación `has_many`. Por ejemplo, digamos que deseamos fácilmente habilitar el acceso a la última timesheet en la cual un usuario está trabajando:
```
class User < ActiveRecord::Base
  has_many :timesheets

  has_one :latest_sheet, -> { order('created_at desc') }, class_name: 'Timesheet'
end
```

Tengo que especificar una `:class_name` para que Active Record conozca que tipo de objeto estamos asociando. (esto no puede averiguarse basado en el nombre de la asociación `:latest_sheet`).

Cuando agregamos una relación `has_one` a un modelo que ya tiene una `has_many` definida al mismo modelo relacionado, no es necesario agregar otro llamada al método `belongs_to` en el objeto objetivo sólo para la nueva `has_one`. Esto puede parecer un poco contraintuitivo al comienzo, pero si lo piensa, el mismo valor de la llave externa está siendo usado para leer la data desde la base de datos.

**7.6.1.2 Opciones de `has_one`**

Las opciones para `has_one` son similares a las para `has_many`. Para su conveniencia, cubrimos aquí brevemente las más relevantes.

**7.6.1.3 `:as`**

Le permite setear una asociación polimórfica, cubierta en el Capítulo 9. "Active Record Avanzado".

**7.6.1.4 `:class_name`**

Le permite especificar la clase que esta asociación usa
```
has_one :latest_timesheet, class_name: 'Timesheet'
```

`class_name: 'Timesheet'` especifica que `latest_timesheet` es realmente el último objeto `Timesheet` en la base de datos asociado con el usuario. Normalmente, esta opción es inferida por Rails desde el nombre de la asociación.

**7.6.1.5 `:dependent`**

La opción `:dependent` especifica como Active Record debe tratar los objetos asociados cuando el objeto padre es borrado. (Por defecto no hace nada con los objetos asociados, lo cual puede dejar objetos huérfanos en la base de datos). Hay unos pocos valores diferentes que usted puede pasar  y ellos trabajan justo como lo hace la opción `:dependent` de `has_many`. Si usted pasa `:destroy` le cuenta a Rails que destruya el objeto asociado cuando ya no esté asociado al objeto primario. Pasando `:delete` destruirá el objeto asociado sin llamar ninguno de los enganches normales de Rails. Pasando `:restrict_with_exception` hace que Rails levante una excepción si hay algún objeto presente, mientras que `:restrict_with_error` agrega un error al objeto propietario causando que la validación falle antes de grabar. Finalmente `:nulify` simplemente seteará el valor de la llave primaria a `nil` así la relación se romperá.

###7.6.2 Scopes de `has_one`

Los scopes para las asociaciones `has_one` son similares a las de `has_many`. Para su conveniencia, cubriremos aquí las más relevantes.

**7.6.2.1 `where(*condition)` 

Le permite especificar condiciones que los objetos deben cumplir para ser incluidos en la asociación.
```
class User < ActiveRecord::Base
  has_one :manager, -> ( where(type: 'manager') ), class_name: 'Person'
```

Aquí `manager` es especificado como un objetos person que tiene `type = 'manager'`. Yo casi siempre uso un block scope `where` en conjunción con `has_one`. Cuando Active Record carga la asociación, está agarrando una de las potencialmente muchas que tienen la llave externa correcta. En ausencia de algunas condiciones explícitas (o quizá un scope `order`), usted dejará en manos de la base de datos tomar una fila.

**7.6.2.2 `order(*clauses)`**

Le permite especificar un fragmento SQL que será usado para ordenar los resultados. Esto es especialmente útil con `has_one` cuando se intenta asociar lo último de algo u otra cosa.
```
class User < ActiveRecord::Base
  has_one :latest_timesheet, -> { order('created_at desc') }, class_name: 'Timesheet'
end
```

**7.6.2.3 `readonly`**

Setea el registro en la asociación al modo readonly, lo cual previene que se grabe.

##7.7 Trabajando con objetos sin grabar y Asociaciones

Usted puede manipular objetos y asociaciones antes de que ellas sean grabadas en la base de datos, pero hay ciertos comportamientos especiales de los que debe cuidarse, la mayoría relacionados con grabar objetos asociados. Si un objeto es considerado sin grabar se basa en el resultado del llamado a `new_record?`.

###7.7.1 Asociaciones uno a uno

Asignando un objeto a una asociación `belongs_to` no graba el padre del objeto asociado.

Asignando un objeto a una asociación `has_one` automáticamente graba ese objeto y el objeto es que es reemplazado (si hay uno) así sus llaves externas son actualizadas. La excepción a este comportamiento es si el objeto padre no esta grabado, ya que eso puede significar que no hay llave externa seteada. Si el seteo falla para alguno de los objetos que están siendo actualizados (debido a que uno de ellos no es valido), la operación de asignación retorna false y la asignación es cancelada. Este comportamiento hace sentido (si usted lo piensa), pero puede ser la causa de mucha confusión cuando usted no tiene cuidado con ello. Si usted tiene una asociación que no parece funcionar, chequee las reglas de validación de los objetos relacionados.

###7.7.2 Colecciones

Agregar un objetos a las colecciones `has_many` y `has_and_belongs_to_many` automáticamente los graba, a menos que el objeto padre (el propietario de la colección) no esté aún grabado en la base de datos.

Si un objeto agregado a una colección (vía `<<` o un medio similar) falla al grabarse apropiadamente, entonces la operación de adición retornará `false`. Si usted desea que su código sea un poco más explícito o usted desea agregar un objeto a una colección sin grabarlo automáticamente, entonces usted puede usar el método `build` de las colecciones. Este es exactamente lo mismo que `create` excepto que no lo graba.

Los miembros de una colección son automáticamente grabados o actualizados cuando sus padres son grabados o actualizados, a menos que `autosave: false` sea seteado en la asociación.

###7.7.3 Borrado

A las asociaciones que son seteadas con una opción `autosave: true` también se les otorga la habilidad de tener sus registros borrados cuando un registro inverso es grabado. Esto es para permitir que los registros de ambos lados de la asociación se conserven dentro de la misma transacción y es manejado a través del método `mark_for_destruction`. Considere nuestros modelos `User` y `Timesheet` nuevamente:
```
class User < ActiveRecord::Base
  has_many :timesheets, autosave: true
end
```

Si quisiera tener un `Timesheet` destruido cuando se guarda el `User`, márquelo para su destrucción.
```
user = User.where(name: "Durran")
timesheet = user.timesheets.closed
timesheet.mark_for_destruction # => Flags timesheet
user.save # => The timesheet gets deleted.
```

Ya que ambos son almacenados en la misma transacción, si la operación va a fallar, la base de datos no puede estar en un estado inconsistente. Ten en cuenta que si bien el registro hijo no ha sido borrado en este caso, todavía estaría marcado por la destrucción y cualquier intentos posterior de grabar la inversa una vez más tratarán de eliminarlo.

##7.8 Extensiones de asociación

Los objetos proxy que manejan el acceso a las asociaciones pueden ser extendidos con nuestro propio código de aplicaciones. Usted puede agregar sus propios métodos personalizados finders y factory para ser usados específicamente con una asociación particular.

Por ejemplo, digamos que usted busca una forma concisa de referirse a gente de una cuenta por su nombre. Usted puede crear una extensión sobre la asociación como la siguiente:

>Listado 7.4 Una extensión de asociación sobre una colección People

```
class Account < ActiveRecord::Base
  has_many :people do
    def named(full_name)
      first_name, last_name = full_name.split(" ", 2)
      where(first_name: first_name, last_name: last_name).first_or_create
    end
  end
end
```

Ahora tenemos un método `named` disponible para usar sobre la colección `people`.
```
account = Account.first
person = account.people.named("David Heinemeier Hansson")
person.first_name # => "David"
person.last_name # => "Heinemeier Hansson"
```

Si usted necesita compartir el mismo conjunto de extensiones entre muchas asociaciones, usted puede especificar un módulo de extensión en lugar de un block con definiciones de métodos. Aquí está la misma característica mostrada en el Listado 7.4, excepto que está roto en sus propios módulos Ruby:
```
module ByNameExtension
  def named(full_name)
    first_name, last_name = full_name.split(" ", 2)
    where(first_name: first_name, last_name: last_name).first_or_create
  end
end
```

Ahora podemos usarlo para extender diferentes relaciones en la medida que sean compatibles. (Nuestro contrato en el ejemplo consiste de un modelo con columnas `first_name` y `last_name`).
```
class Account < ActiveRecord::Base
  has_many :people, -> { extending(ByNameExtension) } 
end

clas Company < ActiveRecord::Base
  has_many :people, -> { extending(ByNameExtension) }
end
```

Si usted necesita usar múltiples módulos de extensión nombrados, usted puede pasar un arreglo de módulos al método de consulta `extending` en lugar de un único módulo, como esto:
```
has_many :people, -> { extending(ByNameExtension, ByRecentExtension) }
```

En el caso de conflicto de nombres, los métodos contenidos en los módulos agregados después en el arreglo reemplazan a los anteriores en el arreglo.

_Considere un método de clase en su lugar_

A menos que usted tenga una razón válida para reutilizar la extensión lógica con más de un tipo de modelo, usted estará mejor aprovechando el hecho de que los métodos de clase están automáticamente disponibles sobre asociaciones `has_many`.
```
class Person < ActiveRecord::Base
  belongs_to :account

  def self.named(full_name)
    first_name, last_name = full_name.split(" ", 2)
    where(first_name: first_name, last_name: last_name).first_or_create
  end
end
```

##7.9 La clase `CollectionProxy`

`CollectionProxy`, el padre de todos los proxies de asociación, contribuye con un puñado de métodos útiles que aplican a casi todos los tipos de asociaciones y pueden entrar al juego cuando usted está escribiendo extensiones de asociaciones.

**7.9.0.1 Owner, Reflection y Target**

El método `owner` provee una referencia al objeto padre que sostiene la asociación.

El objeto `refection` es una instancia de `ActiveRecord::Reflection::AssociationReflection` y contiene todas las opciones de configuración para la asociación. Esto incluye tanto el seteo por defecto como los que fueron pasados al método de asociación cuando fue declarado.

Finalmente, el `target` es la colección asociada de objetos (o los objetos asociados mismos en el caso de `belongs_to` y `has_one`).

Pude que no parezca sano exponer estos atributos públicamente y permitir su manipulación. Sin embargo, sin acceso a ellos, sería más difícil escribir extensiones de asociación avanzadas. Los métodos `loaded?`, `loaded`, `target`, y `target=` son públicos por razones similares.

El siguiente código ejemplo muestra el uso de `owner` dentro de un método de extensión `published_prior_to`, originalmente contribuido por Wilson Bilkovich:
```
class ArticleCategory < ActiveRecord::Base
  has_ancestry

  has_many :article do
    def published_prior_to(date, options = {})
      if owner.is_root?
        Article.where('published_at < ? and category_id = ?, date, proxy_owner)
      else
        # Self is the "articles" associations here, so we inherit its scope.
        self.all(options)
      end
    end
  end
end
```

La gema de extensión Active Record `has_ancestry` agrega la habilidad de organizar modelos de Active Record como una estructura árbol. La asociación auto-referencial esta basada en la columna string `ancestry`. La referencia `owner` es usada para chequear si el padre de esta asociación esta en el nodo cima del arbol.

**7.9.0.2 `reload` y `reset`

El método `reset` pone al proxy de la asociación de vuelta en su estado inicial, el cual es descargado (los objetos asociados en el cache son limpiados). El método `reload` invoca `reset` y luego carga objetos asociados desde la base de datos.