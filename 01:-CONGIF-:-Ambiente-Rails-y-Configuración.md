> [Rails] ganó mucho de su foco y atractivo porque yo no trato de agradar a quien no compartían mis problemas. La diferenciación entre producción y desarrollo fue un problema real para mí, así que lo resolví en la mejor forma que conozco.  - David Heinemeier Hansson

Las aplicaciones Rails están pre-configuradas con tres modos estándar de operación: desarrollo, prueba y producción. Estos modos son básicamente ambientes de ejecución y tienen una colección de configuraciones asociadas que determinan cosas como a que base de dato conectar y si las clases de su aplicación pueden ser vueltas a cargar con cada requerimiento. Es también simple crear su propio ambiente personalizado si es necesario.

El ambiente actual puede ser especificado vía la variable de ambiente RAILS_ENV, la cual nombre al modo de operación deseado y corresponde a un archivo de definición de ambiente en la carpeta _config/environments_. Usted puede también configurar la variable RACK_ENV, o como último recurso, usted puede confiar en que el valor por defecto es _development_. Ya que esta configuración de ambiente gobierna algunos de los aspectos más fundamentales de Rails, como la carga de clases, para comprender la forma de trabajar de Rails usted debe comprender la configuración de su ambiente.

En este capítulo comenzaremos explicando el _Bundler_, una herramienta que administra las dependencias de las gemas para sus aplicaciones Ruby. Usa un archivo que declara las gemas y es capaz de obtener, descargar e instalar las gemas declaradas y todas sus dependencias hijas. Luego nos moveremos a cómo Rails inicia y maneja requerimientos, al examinar scripts como _boot.rb_ y _application.rb_ y las configuraciones que aplican a los tres configuraciones ambiente (modos).También cubriremos algo de las bases para que defina su propio ambiente y el porque usted puede elegir hacerlo.

Note que este libro no está escrito para los recién llegados a Rails en mente. Para hacer la mayoría de lo que este libro muestra, usted tiene que tener algo de familiaridad con Bootstrap y con el significado de MVC.

## 1.1 Bundler

Bundler no es una tecnología específica de Rails 4 (http://bundler.io), pero es la forma preferida para manejar las dependencias de las gemas de la aplicación. Las aplicaciones generadas con Rails 4 usan Bundler automáticamente, y usted no necesita instalar la gema _bundler_ separadamente ya que es una dependencia de Rails.

Ya que creemos que debe usar Bundler, encontrar la manera de no usar Bundler se deja como ejercicio para los lectores aventureros y/o inconformistas.

Una de las más importantes cosas que hace Bundler es la resolución de dependencias sobre la lista completa de gemas especificada en su configuración, todas de una vez. Esto difiere de la aprosimación de resolución de dependencias una a la vez empleada por RubyGem y las versiones previas de Rails, las cuales pueden (y frecuentemente lo hacen) resultar en el siguiente problema difícil de resolver:

Asuma que su sistema las siguientes versiones RubyGems instaladas.
```
activesupport 4.0.2
Activesupport 3.2.11
activemerchant 1.29.3
rails 3.2.11 
```

Y resulta que _activemerchant 1.29.3_ depende de _activesuport 3.2.14_; por lo tanto, cuando usted lo carga usando el comando `gem` (de la librería RubyGems),
``` 
gem 'activemerchant', '3.2.11'
```

resulta en la carga de _activemerchant_, así como las últimas versiones compatibles de sus dependencias, incluida la gema _activesupport 4.0.2_, ya que es mayor o igual a la versión 2.3.14. Subsecuentemente, al tratar de cargar Rails con 
```
gem 'rails', '3.2.11'
```

Resulta la siguiente excepción:
```
can't activate activesupport (=3.2.11, runtime)
for ["rails-3.2.11"], already activated
activesupport-4.0.2 for ["activemerchant-1.29.3"]
```

La excepción ocurre porque activemerchant tiene una dependencia más amplia que resulta en la activación de un Active Support que no satisface la dependencia más restringida de las versiones antiguas de Rails. Bundler resuelve este problema evaluando todas las dependencias de una vez y averiguando las versiones exactas de las gemas a cargar.

Para una interesante perspectiva acerca de la forma en que Bundler fue concebido, asegúrese de leer el post el el blog de Yehuda sobre el tema (http://yehudakatz.com/2010/04/21/named-gem-environments-and-bundler).

### 1.1.1 Gemfile