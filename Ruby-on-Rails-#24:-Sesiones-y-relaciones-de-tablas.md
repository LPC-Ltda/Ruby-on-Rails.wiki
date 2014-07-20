Las aplicaciones no tiene memoria, ya que tratan cada solicitud HTTP de forma independiente. Esto nos lleva a buscar un sistema que nos permita almacenar datos de forma temporal en nuestra base de datos. Esto es una sesión. Puede haber varias y cada una de ellas recibe un identificador único e independiente para cada cliente, pudiendo ser recuperadas a voluntad cuando las nececitemos.

Las sesiones en Rails operan con una estructura tipo hash, al igual que hace con las cookies. Hay una diferencia, las cookies se almacenan en forma local y las sesiones en la base de datos.

[Sintaxis]
<pre>
session[llave]
</pre>

### Configuración

Antes de implementar las sesiones se debe hacer una modificación en el archivo config/initializers/session_store.rb.

<pre>
# Be sure to restart your server when you modify this file
Estilo::Application.config.session_store :cookie_store, key: '_estilo_session'

# Use de database for sessions instead of the cookie-based default,
# wich souldn´t be used to store highly confidential information
# (create the session table with "rails generate session_migration")
Estilo::Application.config.session_store :active_record_store
</pre>

Podemos indicarle el modo con el que vamos a operar con las sesiones, pudiendo optar por hacerlo en forma local con cookie (:cookie_store), en la base de datos (:active_record_store) o en la memoria caché (:mem_cache_store)

Como suele ser habitual Rails propone los nombres de la tabla, una clave primaria y un campo de almacenamiento de valores.

<pre>
ActiveRecord::SessionStore::Session.table_name =
ActiveRecord::SessionStore::Session.primary_key =
ActiveRecord::SessionStore::session.data_column_name =
</pre>

Con esta variables podemos cambiar los valores asignados por defecto por Rails

### Creación

Con el generador de Rails podemos realizar todo el proceso automáticamente. El proceso originará una tabla dentro de nuestra base de datos denominada sessions con los siguientes campos por defecto:

- id - Un campo numérico con la clave primaria de la tabla
- session_id - Campos de texto long con un valor encriptado en MD5, donde se almacenará el identificador.
- Data - un texto long con el valor de la sesión.
- create_at y update_at - datos de la creación y modificación

Ejemplo
[Consola Rails]
<pre>
rails g session_migration
  invoke active_record
  create db/migrate/01982370987_add_sessions_table.rb

rake db:migrate
</pre>

Aunque también podemos usar otra vía para lograr lo mismo

<pre>
rake db:sessions:create

rake db:migrate
</pre>

Finalmente tenemos que elegir el nombre de la llave que almacenará la sesión y a partir de ahí tratarla como una variable tipo hash.

<pre>
session[:llave] = usuario.id
</pre>

### Relación entre tablas

La asociación se realiza entre dos modelos con la ayuda de ActiveRecord y su módulo ActiveRecord::Associations que ofrece métodos para realizar la asociación

### Relaciones uno a uno

Supongamos una tabla llamada usuarios con una llamada perfiles.

En la tabla perfiles tenemos un campo llamado como la clase de la tabla usuarios al que se le agrega un "id" al final separado de un underscore: usuario_id. Este es el método en que Rails conoce que guarda una relación con dicha tabla, pero no sabemos hasta el momento que tipo de relación tienen. Eso se indica en sus respectivas clases.

[usuario.rb]
<pre>
class Usuario &lt; ActiveRecord::Base
 attr_accessible :pass, :usuario
 # tiene un perfil
 has_one :perfil
end
</pre>

[perfil.rb]
<pre>
class Perfil &lt; ActiveRecord::Base
 attr_accessible :edad, :nombre, :usuario_id
 # pertenece a  usuarios
 belongs_to :usuario
end
</pre>

### HAS_ONE

Define las siguientes cosas

1.- Existe una clave foránea en la tabla Perfiles llamada usuario_id
2.- La clase del modelo a la cual nos referimos es Prfil
3.- La tabla a la que nos referimos es Perfiles

### Más opciones

Junto a la declaración podemos incluir una serie de opciones:

- :class_name - No es obligatorio usar el nombre en minúscula del modelo para indicar la relación, esta opción nos permite llamarla con el nombre que queramos.

[Modelo Usuario]
<pre>
clas Usuario &lt; ActiveRecord::Base
 has_one :hombres, :class_name => "Perfil"
end
</pre>

- :conditions - Podemos especificar las condiciones que deben cumplir los campos

[Modelo Usuario]
<pre>
class Usuario &lt; ActiveRecord::Base
 has_one :hombres, :class_name => "Perfil", :conditions => {:admin=>true}
end
</pre>

- :order - Especifica el orden en el cual será devuelto el objeto

- :dependent - Acción a realizar al eliminar un registro las opciones son:
 - :nullyfy - Setea a nil la llave relacionada
 - :destroy - elimina el regitro
 - :restrict - si existe elemento relacionado impide el borrado
 - :delete - elimina el registro

la diferencia entre :destroy y :delete es la llamada a los métodos callback.

[Modelo Usuario]
<pre>
class Usuario &lt; ActiveRecord::Base
 has_one :perfil, :dependent => :nullify | :destroy | :restrict | :delete
end
</pre>

- :foreing_key - Podemos indicar una clave foránea distinta a la que define Ruby
- :primary_key - Podemos indicar una clave primaria distinta a la que define Ruby
- :readonly - [el libro repite lo anterior]

### BELONGS_TO

Establece que:

1.- La tabla perfiles tiene un campo llamado usuario_id
2.- Existe una clase llamada Usuario
3.- Existe una tabla llamada usuarios

Las opciones son las mismas que en has_one

### Métodos

Cuando establecemos una relación uno a uno se generan métodos para facilitar el manejo de las tablas

- Mostrar datos asociados

[Rails Consola]
<pre>
usuario = Usuario.find(1)
usuario.perfil
</pre>

- Relación con asignación

[Rails Consola]
<pre>
perfil_creado = Perfil.create(:nombre=>"Luis", ...)

usuario = Usuario.find(1)
usuario.perfil = perfil_creado
</pre>

- build_association(atributos{}) - Crea un objeto nuevo con los atributos indicados

[Rails Consola]
<pre>
usuario = Usuario.find(1)
usuario.perfil.build_perfil(Perfil.new(:nombre=>"Luis",...))
usuario.perfil.save
</pre>

- create_association(atributos{})

[Rails Consola]
<pre>
usuario = Usuario.find(1)
usuario.create_perfil(Perfil.new(:nombre=>"Luis",...))
usuario.perfil.save
</pre>

Su método bang lanzará una excepción ActiveRecord::RecordInvalid si el registro no es válido.

Se puede ver un vídeo con el manejo de una relación uno a uno

### Relación uno a Muchos

La diferencia está en los modelos

[articulo.rb]
<pre>
class Articulo &lt; ActiveRecord::Base
 attr_accessible :cuerpo, :titulo
 has_many :comentarios
end
</pre>

[comentario.rb]
<pre>
class Comentario &lt; ActiveRecord::Base
 attr_accessible :articulo_id, :autor, :cuerpo
 belongs_to :articulo
end
</pre>

Tiene las mismas opciones que el caso uno a uno. Los datos son tratados como array, por lo que encontraremos métodos como :group, :limit, :select, :having. (Ver capitulo 20)

### Métodos

Los método asociados son:

- Mostrar datos asociados

[Rails Consola]
<pre>
articulo = Articulo.find(1)
articulo.comentario
</pre>

- Añadir (&lt;&lt;) (o guardará o actualizará automáticamente)

[Rails Consola]
<pre>
articulo = Articulo.find(1)
articulo.comentario &lt;&lt; (Articulo.new(:titulo=&gt;,...))
</pre>

- Delete - Elimina todos los registros relacionados

[Rails Consola]
<pre>
articulo.comentario.delete
</pre>

- Asignación (=) - Reemplazamos los objetos existentes por los asignados

- empty? - Devuelve verdadero si no hay objetos relacionados

- size - Devuelve el número de registros relacionados

- find - Para realizar búsquedas entre los objetos relacionados, funciona igual que el find de ActiveRecord

- exist?(objeto) - Comprobamos si el objeto pasado esta relacionado con el objeto que ha llamado al método

build(atributos{}) - Crea un objeto nuevo con los atributos indicados

[Rails Consola]
<pre>
articulo = Articulo.find(1)
articulo.comentario.build(Comentario.new(:titulo=>""...))
usuario.comentario.save
</pre>

- create(atributos{}) - crea objeto y lo guarda

[Rails Consola]
<pre>
articulo = Articulo.find(1)
articulo.comentario.create(Comentario.new(:titulo=>""...))
</pre>

### Relación Muchos a Muchos

Este caso se conoce como relación has_and_belongs_to_many (hbtm). Por ejemplo, una tabla con clubes y otra con estudiantes que pueden participar en alguno de ellos.

Hay que crear una tabla intermedia para vincular unos registros con otros. Esta tabla no necesita tener un modelo asociado.

En los modelos de las tablas de clubes y estudiantes quedan como sigue:

[estudiante.rb]
<pre>
class Estudiante &lt; ActiveRecord::Base
 attr_accessible :edad, :nombre
 has_and_belong_to_many :club
end
</pre>

[club.rb]
<pre>
class Club &lt; ActiveRecord::Base
 attr_accessible :nombre
 has_and_belong_to_many :estudiante
end
</pre>

Respecto a la tabla de unión, primero haremos una migración luego implementaremos algunas condiciones

- No se debe crear el campo id
- Crear el campo club_id y estudiante_id los cuales apunten a los modelos Club y Estudiante, respectivamente

Para el primer paso utilizaremos un método llamado create_table perteneciente a la clase ActiveRecord::Migration

[Consola Rails]
<pre>
rails g migration create_estudiantes_clubs
</pre>

Una vez generada indicaremos mediante código las características que tiene que cumplir, desde el archivo de migración creado.

[Migración]
<pre>
class CreateClubsEstudiantes &lt; ActiveRecord::Migration
 def up
  create_table :clubs_estudiantes, :id=>false do |t|
   t.references :clubs:
   t.references :estudiante
  end
  add_index :clubs_estudiantes, :estudiante_id
  add_index :clubs_estudiantes, :club_id
 end

 def down
  drop_table :clubs_estudiantes
 end
end
</pre>

Los métodos son similares a los de la relación uno a muchos.

### Through

Se crea la tabla intermedia con modelo asociado, se establecen las relaciones uno a muchos de cada tabla. Esto nos permite agregar campos a la tabla intermedia con información. Se usa la opción through para establecer el funcionamiento.

[club.rb]
<pre>
has_many :equipo
has_many :estudiante, through=> :equipo
</pre>

[estudiante.rb]
<pre>
has_many :equipo
has_many :club, through=> :equipo
</pre>

[equipo.rb]
<pre>
belongs_to :equipo
belongs_to :club
</pre>











