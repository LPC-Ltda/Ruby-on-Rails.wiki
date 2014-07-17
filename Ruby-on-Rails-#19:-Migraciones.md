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

Al abrir una migración nos encontramos con:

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








