## 2.1 Creando una nueva aplicación

Cuando usted instala el framework Rails adquiere una nueva herramienta en la línea de comandos, _rails_, que es usada para construir cada nueva aplicación Rails que usted escribe.

El comando _rails_ crea la estructura de directorios y los puebla con algo de código Rails estándar.

En nuestro ejemplo, crearemos nuestro proyecto en un directorio llamado _work_. En ese directorio use el comando _rails_ para crear una aplicación llamada _demo_.
```ruby
rubys> cd work
work> rails new demo

create
create README.rdoc
create Rakefile
create config.ru
:      :     :
create vendor/assets/stylesheets
create vendor/assets/stylesheets/.keep
   run bundle install
Fetching gem metadata from https://rubygems.org/................
:     :      :
Your bundle is completed!
Use `bundle show [genname]` to see where a bundled gem is installed.
work>
```

Examine su instalación usando el comando:
```
demo> rake about
```

Este comando detecta errores comunes de instalación. Por ejemplo, si no puede encontrar un JavaScript runtime, le proveerá links a runtimes disponibles.

Si usted ve un puñado de mensajes acerca de constantes ya inicializadas o a un posible conflicto con una extensión, considere borrar el directorio _demo_, crear un _gemset RVM_ (https://rvm.io/gemsets/basics/) separado, y partir de nuevo. Si esto no funciona, use `bundle exec` (http://gembundler.com/v1.3/bundle_exec.html) para correr comandos _rake_.

Ejecutar un servidor web stand-alone.
```
demo> rails server
=> Booting WEBrick
=> Rails 4.0.0 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2013-04-18 20:22:16] INFO WEBrick 1.3.1
[2013-04-18 20:22:16] INFO ruby 2.0.0 (2013-02-24) [x86_64-linux]
[2013-04-18 20:22:16] INFO WEBrick::HTTPServer#start: pid=25170 port=3000
```

Si hay otro servidor disponible `rails server` lo encontrará. Si se desea forzar el uso de WEBrick:
```
demo> rails server webrick
```

Como la última línea del reporte de inicio del servidor dice, sólo pusimos en marcha un servidor web sobre el puerto 3000, La parte 0.0.0.0 de la dirección significa que WEBrick acepta conecciones sobre todas las interfaces. Podemos acceder a la aplicación apuntando nuestro browser a la URL _http://localhost:3000_. El resultado es mostrado en la figura 1.

Si usted mira a la ventana donde pusimos en marcha el servidor, usted vera el rastreo de la puesta en marcha del su aplicación. Dejaremos correr el servidor en esta ventana de consola. Después, en la medida que vayamos escribiendo el código de la aplicación y corriéndolo vía nuestro browser, tendremos disponible esta ventana para rastrear las solicitudes entrantes. Cuando llegue el momento de apagar su aplicación, presione Ctrl-C en esta ventana para detener WEBrick.

## 2.2 Hello Rails!

De la misma forma que usamos el comando _rails_ para generar la aplicación utilizaremos el comando `rails generate` para generar un controlador llamdao _say_. Usaremos el comando pasando el nombre del controlador y de las acciones que queremos maneje el controlador.
```
demo> rails generate controller Say hello goodbye
create app/controllers/say_controller.rb
  route get "say/goodbye"
  route get "say/hello"
invoke erb
create    app/views/say
create    app/views/say/hello.html.erb
create    app/views/say/goodbye.html.erb
invoke test_unit
create    test/controllers/say_controller_test.rb
invoke helper
create    app/helpers/say_helper.rb
invoke    test_unit
create        test/helpers/say_helper_test.rb
invoke assets
invoke    coffee
create        app/assets/javascripts/say.js.coffee
invoke    scss
create        app/assets/stylesheets/say.css.scss
```

> [rails40/demo1/app/controllers/say_controller.rb]

```ruby
class SayController < ApplicationController
  def hello
  end
 
  def goodbye
  end
end
```

_SayController_ es una clase que hereda de _ApplicationController_, por ahora tenemos dos métodos de acción vacíos _hello()_ y _goodbye()_.

**Rails y las URLs solicitadas**

Si direccionamos nuestro browser a _http://localhost:3000/say/hello_ veremos nuestra primera vista.

**Nuestra primera acción**

Nosotros creamos un controlador llamado _say_ así que sus vistas deben estar en _app/views/say_.

Por defecto _Rails_ busca los templates en un archivo con el mismo nombre que la acción. En nuestro caso necesitamos reemplazar el archivo llamado _hello.html.erb_ en el directorio _app/views/say_.

> [rails40/demo1/app/views/say/hello.html.erb]

```html
<h1>Hello from Rails</h1>
```

Guardemos el archivo y refresquemos el browser.

Figura 2 - Ubicaciones estándar para controladores y vistas

**Haciéndolo dinámico**

Incluiremos la hora como un string. Para esto debemos resolver dos cosas: como agregamos contenido dinámico al template? y segundo; de donde obtenemos la hora?

**Contenido dinámico**
La forma más común es embuir código ruby en el template. Esta es la razón por la cual llamamos a nuestro archivo template _hello.html.erb_; el sufijo _html.erb_ le cuenta a Rails que expanda el contenido en el archivo usando el sistema llamado _ERB_.

ERB es un filtro que es instalado como parte de _Rails_ que toma un archivo _.erb_ y devuelve una versión transformada. El archivo de salida es frecuentemente HTML, pero puede ser cualquiera. El contenido normal es pasado sin hacer modificaciones pero el contenido entre `<%=` y `%>` es interpretado como código ruby y ejecutado. El resultado de esta ejecución es convertido a string y el valor es subtituido en lugar de la secuencia `<%=...%>.  El siguiente código despliega la hora:

> [rails40/demo2/app/views/say/hello.html.erb]

```
<h1>Hello from Rails!</h1>
> <p>
>  It is now <%= Time.now %>
> </p>
```

Ahora a refrescar el browser.

**Agregando la hora**

> [rails40/demo1/app/controllers/say_controller.rb]

```ruby
class SayController < ApplicationController
  def hello
>  @time = Time.now
  end
 
  def goodbye
  end
end
```

> [rails40/demo2/app/views/say/hello.html.erb]

```
<h1>Hello from Rails!</h1>
  <p>
>  It is now <%= @time %>
  </p>
```

>
**Haciendo el desarrollo más fácil**
Habrá notado que al agregar código a nuestra aplicación no necesitamos re-iniciar la aplicación.
En el modo _development_ a diferencia del los modos _testing_ o _production_, automáticamente vuelve a cargar los fuentes.
Esta flexibilidad tiene un costo, pues causa una pequeña demora después de ingresar un URL antes de que la aplicación responda.
>

**Linkeando páginas juntas**

>[rails40/demo4/app/views/say/hello.html.erb]

```
<h1>Hello from Rails</h1>
<p>
  It is now <%= @time %>
</p>
<p>
  Time to say
  <%= link_to "Goodbye", say_goodbye_path %>!
</p>
```

>[rails40/demo4/app/views/say/goodbye.html.erb]

```
<h1>Goodbye!</h1>
<p>
  It was nice having you here.
</p>
<p>
  Say <%= link_to "Hello", say_hello_path %> again.
</p>
```

**Hora de jugar**

```erb
<%= 1+2 %>
<%= "cow"+"boy" %>
<%= 1.hour.from_now.localtime %>
```

```ruby
@ files = Dir.glob('*')
```

```erb
<% for file in @files %>
  file name is: <%= file %>
<% end %>
```
