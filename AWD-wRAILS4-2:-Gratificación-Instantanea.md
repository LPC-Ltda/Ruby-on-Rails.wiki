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

