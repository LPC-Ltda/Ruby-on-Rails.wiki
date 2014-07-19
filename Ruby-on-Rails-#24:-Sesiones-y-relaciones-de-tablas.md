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



