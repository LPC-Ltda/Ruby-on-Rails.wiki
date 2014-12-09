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

