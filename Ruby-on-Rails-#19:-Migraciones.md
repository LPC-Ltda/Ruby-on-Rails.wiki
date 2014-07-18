Las migraciones son la forma que tiene Ruby de disponer la estructura de nuestra base de datos, además de un seguimiento de los cambios en nuestra base de datos. Gracias a esto último podemos deshacer cambios con mucha facilidad. Esto se consigue con un manejo de versiones de las bases de datos.

Operaciones más usuales

- Crear y cambiar tablas
- Renombrar columnas
- Cambiar columnas y tablas
- Borrar tablas y columnas

### Creación y Ejecución

Pasos para crear y ejecutar una migración

1.- Con el generador de Rails, crear un modelo

[Terminal]
rails g model Usuario nombre:string apellidos:string edad:integer

 invoke active_record
 create db/migrate/20130525094314_create_usuarios.rb
 create app/models/usuario.rb
 invoke test_unit
 create test/unit/usuario_test.rb
 create test/fixtures/usuarios.yml

2.- Esto genera la migración dentro de la estructura de nuestra aplicación db/migrate

 create db/migrate/20130525094314_create_usuarios.rb

Las migraciones posee una marca para diferenciar cada una de ellas, 20130525094314, y esta compuesta de Tiempo Universal Coordinado (UTC) con la siguiente indicación de dígitos.

- Año - 2013
- Mes - 05
- Dia - 25
- Hora - 09
- Minutos - 43
- Segundos - 14

3.- Para confirmar la migración debemos ejecutar

[Terminal]
rake db:migrate

### Funcionamiento Interno

Ruby on Rails mantiene un registro de las migraciones que se han ejecutado y de las que se deben ejecutar en la próxima vez que ejecutemos rake db:migrate. Existe una tabla dentro de la base de datos llamada schema_migrations, donde se almacenan los UTC de cada migración realizada y es ésta tabla la que se consulta para evitar duplicar migraciones. Desde nuestra herramienta SQLite Manager podremos comprobar la actualización de dicha tabla.

En el directorio db hay un archivo llamado schema.rb, en el que se documenta el histórico de las migraciones realizadas y que es lo que realizamos en cada una de ellas. Se genera automáticamente.

Clases ActiveRecord::Migration

Al abrir la migración anterior, nos encontramos que se trata de una clase llamada CreateUsuarios que hereda de la clase ActiveRecord::Migration

class CreateUsuarios < ActiveRecord::Migration
 def change
  create_table :usuarios do |t|
   t.string :nombre
   t.string :apellidos
   t.integer :edad
   
   t.timestamps
  end
 end
end

Este método utiliza una de las operaciones permitidas por las migraciones que es crear tablas. Como primer parámetro se le indica el nombre que tendrá la tabla y se le acompaña de un bloque.

El campo timestamp es insertado automáticamente dentro del bloque. Este es un método helpers que añade dos campos bastante comunes en las tablas, como son created_at (hora de creación del registro) y updated_at (hora de actualización del registro).

Esta acción se incluye por defecto, pero se puede modificar desde la vaariable de entorno

[config/application.rb]
config.active_record.timestamped_migration = false

Tipos Soportados:

- :binary - Almacenamiento de datos como imágenes, audios y videos.
- :boolean - Tipos booleanos.
- :date - Tipo fecha
- :datetime - Tipo fecha y hora
- :decimal - Números reales con precisión, y con opciones permitidas como :precision y :scale.
- :float - Números reales
- :integer - Números enteros
- :primary_key -Clave primaria
- :string - Cadena de caracteres
- :text - Textos largos
- :time - Tipo hora
- :timestamp - Tipo fecha y hora

Modificación de ActiveRecord::Migration

Se pueden agregar campos a la tabla en el archivo. Si aun no hemos realizado o confirmado la migración con el comando rake db:migrate. Por ejemplo, creamos una tabla sin especificar los campos.

[Terminal]
rails g model Producto

[UTC_create_productos.rb]
class CreateProductos < ActiveRecord::Migration
 def change
  create_table :productos do |t|
   t.timestamps
  end
 end
end

Se agregan los campos necesarios

[UTC_create_productos.rb]
class CreateProductos < ActiveRecord::Migration
 def change
  create_table :productos do |t|
   t.string :nombre
   t.float :precio
   t.text : descripcion

   t.timestamps
  end
 end
end

Además podemos agregarle una serie de atributos con información extra sobre el campo

- :limit - Límite del tamaño permitido para el campo
t.string :nombre, :limit => 20

- :null - Si le indicamos false (si lo permite la base de datos) el campo no podrá tener nulo como valor.
t.string :nombre, :null => false

- :default - valor por defecto del campo
t.string :precio, :default => 0.0

Además hay más métodos que podemos usar desde un método change:

- create_table - Crear tablas

- change_table - es similar a create_table pero con más opciones.

Ejemplo:

change_table :usuarios do |t|
 t.column
 t.index
 t.timestamp
 t.change
 t.change_default
 t.rename
 t.references
 t.belongs_to
 t.string
 t.text
 t.integer
 t.float
 t.decimal
 t.datetime
 t.timestamp
 t.time
 t.date
 t.binary
 t.boolean
 t.remove
 t.remove_references
 t.remove_belong_to
 t.remove_index
 t.removetimestamp
end

- add_column - agrega una columna
add_column :usuarios, :admin, :boolean: default => 0

- add_index - agrega indice
add_index :usuarios :nombre

- change_column - Cambia columna con nuevas opciones
add_column :usuarios, :admin, :boolean, :default => 1

- drop_table - Eliminar tabla
drop_table :usuarios

- remove_columns - Elimina columna. Disponible remove_column
remove_columns :usuarios, :nombre, :apellidos

- remove_index - Elimina índice
remove_index :usuarios, :name => :id

- rename_column - Renombrar columna
rename_column (:usuarios, :nombre, :usuario)

### Generar Migraciones

Al generador de migraciones recurrimos para realizar las modificaciones a nuestras tablas, ya que para crear nuevas tablas nos podemos apoyar en el generador de modelos.

### Agregar columna

[Terminal]
rails g migration AddPaisToUsuario pais:string

 invoke active_record
 create db/migrate/20130525193817_add_pais_to_usuario.rb

[db/migrate/UTC_add_pais_to_usuario.rb]
class AddPaisToUsuario
 def change
  add_column ;usuarios, :pais, :string
 end
end

### Borrar Columna

[Terminal]
rails g migration RemovePaisFromUsuario pais:string

 ...
 ...

Hay un cambio significativo en nuestra migración. Implementa dos métodos llamados up y down. Los primeros se ejecutan cuando ejecutamos la migración y el segundo cuando la invertimos, por ejemplo al volver a una versión anterior.

[db/migrate/UTC_remove_pais_to_usuario.rb]
class RemovePaisToUsuario < ActiveRecord::Migration
 def up
  remove_column :usuarios, :pais
 end

 def down
  add_column :usuarios, :pais, :string
 end
end

### Metodos Up y Down

Cuando tenemos que realizar más operaciones más allá de las que Rails nos ayuda, crearemos migraciones personalizadas, con los métods up y down.

[db/migrate/UTC_migración_personalizada.rb]
class MigtracionPersonalizada < ActiveRecord::Migration
 def up
  rename_column :usuarios, :pais, :ciudad
 end

 def down
  rename_column :usuarios, :ciudad, :pais
 end
end

### Control de Versiones

Las migraciones se almacenan en la carpeta db/migrate

### Versión

Podemos ir a una versión determinada de nuestra base de datos, por ejemplo si tenemos cinco actualizaciones de nuestra base de datos con cambios de nombre de columna, añadir índices, etc., y estamos en el caso de que tenemos que deshacer algunos campos agregados anteriormente, veremos el UTC de la migración válida y ejecutamos una migración.

rake db:migrate VERSION = 20130525113414

Los dígitos que indicamos a versión coinciden con la numeración UTC de nuestra migración.

El proceso interno que realizará, no será otro que ejecutar los métodos down o change de las clases. Ahora mismo si ejecutamos las migraciones volveremos a la versión 5.0

### Rollback

Ejecutamos el método down de la última migración.

rake db:rollback

### Up

Ejecutamos el método Up de una migración determinada

rake db:migrate:up VERSION = UTC

### Reset

Resetea nuestra base de datos

rake db:reset


