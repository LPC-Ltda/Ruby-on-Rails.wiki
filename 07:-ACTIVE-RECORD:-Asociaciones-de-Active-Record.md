>Cada vez que cosificar algo, usted puede crear algo que encarna un concepto, le da poder para trabajar con ella con más fuerza. Esto es exáctamente lo que va a pasar con `has:many :trough`  -Josh Susser

Las asociaciones de Active Record le permiten expresar declarativamente relaciones entre clases modelo. El poder y legibilidad del API Asociaciones es una parte importante de lo que hace especial trabajar con Rails.

Este capítulo cubre los diferentes tipos distintos tipos de asociatividad de Active Record disponibles mientras ilumina casos de uso y personalizaciones disponibles para cada una de ellas. También miraremos las clases que nos dan acceso a las relaciones mismas.

##7.1 La jerarquía de asociaciones

Las asociaciones típicamente aparecen como métodos en los objetos modelo de Active Record. Por ejemplo, el método `timesheets` puede representar las timsheets asociadas con un `user` dado.
```
user.timesheets
```

Sin embargo, la gente se puede confundir acerca del tipo de objeto por asociación con estos métodos. Esto es porque ellos tiene una forma de enmascaramiento como los antiguos objetos Ruby planos. Por ejemplo, en las versiones previas de Rails, una colección de asociación parecería que retorna un arreglo de objetos, cuando de hecho el tipo retornado es realmente un association proxy. A partir de Rails 4, si le preguntamos a una colección de asociación cual es el tipo de retorna le contará que e un _ActiveRecord::Associations::CollectionProxy_:
```
>> user.timesheets
=> #<ActiveRecord::Association:CollectionProxy []>
```

Esto está mintiendole, aunque muy inocentemente. Los métodos de asociación para asociaciones `has_many` son realmente instancias de _HasManyAssociation_.

El _CollectionProxy_ actua como intermediario entre el objeto que posee la asociación y el objeto actual asociado. Los métodos que son desconocidos para el proxy son enviados al objeto objetivo mediante `method_missing`.

Afortunadamente no es la forma de Ruby preocuparse por la clase actual de un objeto. Qué mensajes responde un objeto es mucho más significante.

La clase padre de todas las asociaciones `has_many` es `CollectionAssociation` y la mayoría de los métodos que define trabajan en forma similar. Antes de profundizar en los detalles de los proxies de asociación,  profundicemos en el tipo más fundamental de asociación usada en las aplicaciones Rails: el par `has_many`/`belongs_to`, usado para definir relaciones uno-a-muchos.

##7.2 Relaciones uno-a-muchos

En nuestra recurrente aplicación muestra, un ejemplo de relación uno-a-muchos es la asociación entre las clases `User`, `Timesheet` y `ExpenseReport`:
```
Class User < ActiveRecord::Base
  has_many :timesheets
  has_many :expense_reports
end
```

Timesheets y expense reports deben ser linkeados en dirección opuesta también, así es posible referenciar el user al cual pertenecen los timesheets y los expense reports.
```
class Timesheet < ActiveRecord::Base
  belong_to :user
end

class ExpenseReport < ActiveRecord::Base
  belong_to :user
end
```

Cuando la declaración de relación es ejecutada, Rails usa algo de magia de metaprogramación para agregar código a sus modelos. En particular, objetos de colección de proxy son creados que le permiten manipular la relación fácilmente. Para mostrar, juege con estas relaciones en la consola. Primero crearemos un usuario.
```
>> obie = User.create login: 'obie', password: '1234', password_confirmation: '1234', email: obiefernandez@gmail.com'
=> #<User...>
```

Ahora verificamos que tenga colecciones para timesheets y expense reports.
```
>> obie.timesheets
Timesheet Load (0.4ms) SELECT "timesheets".* FROM "timesheets" WHERE "timesheets"."user_id" = ? [[nil, 1]]
SQLite3::SQLException: no such column: timesheets.user_id: SELECT "timesheets".* FROM "timesheets" WHERE "timesheets","user_id" = ?
```

Como Davis diría, "Whoops!" Olvidé agregar las columnas de llave externa a las trablas `timesheets` y `expense_reports`, así con el fin de avanzar generaré una migración para los cambios:
```
$ rails generate migration add_user_foreign_keys
    invoke active_record
    create db/migrate/20130330201532_add_user_foreign_keys.rb
```

Entonces abriré `db/migrate/20130330201532_add_user_foreign_keys.rb` y agregaré las columnas faltantes. (Utilizando `change_table` significaría escribir muchas más líneas de código, así que me quedo con la sintaxis `add_column` tradicional, que todavía funciona bien).
```
class AddUserForeignKeys < ActiveRecord::Migration
  def change
    add_column :tomesheets, :user_id, :integer
    add_column :expense_reports, :user, :integer
  end
end
```

Ejecutando `rake db:migrate` se aplican los cambios:
```
$ rake db:migrate
== AddUserForeignKeys: migrating ==========================
-- add_column(:timesheets, :user_id, :integer)
    -> 0.005s
-- add_column(:expense_reports, :user_id, :integer)
    -> 0.0005s
== AddUserForeignKeys: migrated (0.0018s) ==================
```

La prematura optimización es la raíz del mal. Sin embargo, los desarrolladores más experimentados de Rails no les importa agregar índices de las llaves externas al momento de crearlas. En el caso de nuestro ejemplo de migración, usted agregaría las siguientes instrucciones:
```
add_index :timesheets, :user_id
add_index :expense_reports, :user_id
```
La carga de su asociación (lo cual es más común que la creación de ítems), tendrá una carga grande en su desempeño.
Ahora estaría habilitado para para agregar un nuevo timesheet en blanco a mi usuario y chequear `timesheets` para asegurarme que esté ahí.
```
>> obie = User.find(1)
=> #<User id: 1..>
>> obie.timesheets << Timesheet.new
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1 ...]>
>> obie.timesheets
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1 ...]>
```
Note que el objeto `Timesheet` obtiene inmediatamente in `id`.

###7.2.1 Agregar objetos asociados a una colección

Como puede deducir del ejemplo previo, al agregar un objeto a una colección `has_many` automáticamente graba el objeto -esto es, a menos que el objeto padre aún no esté almacenado en la base de datos. Vamos a asegurarnos de que es el caso con el método de `reload` de Active Record, que vuelve a obtener los atributos de un objeto a partir de la base de datos:
```
>> obie.timesheets.reload
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1, user_id: 1 ...]>
```

Ahí está, la llave externa, `user_id` fue automáticamente seteado por el método `<<`. Este toma uno o más objetos asociados para agregarlos a una colección, y ya que este aplana su lista de argumentos e inserta cada registro, `push` y `concat` se comportan idénticamente.

En el ejemplo del timesheet en blanco, pudimos haber usado el método `create` sobre el proxy de asociación, y habría funcionado escencialmente de la misma forma:
```
>> obie.timesheets.create
=> #<ActiveRecord::Associations::CollectionProxy [#<Timesheet id: 1, user_id: 1 ...]>
```