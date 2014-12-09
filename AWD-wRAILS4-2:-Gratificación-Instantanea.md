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