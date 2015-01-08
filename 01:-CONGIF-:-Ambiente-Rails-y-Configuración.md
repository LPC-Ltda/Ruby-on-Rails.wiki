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

Ubicado en la raíz del directorio de su proyecto Rails es un archivo declaración de sus gemas basadas en Ruby llamado _Gemfile_. El archivo _Gemfile_ especifica todas las dependencias de su aplicación Rails, incluyendo la versión de Ruby que está siendo usada. La sintaxis del archivo _Gemfile_ es simple:
```
gem 'kaminari'
gem 'nokogiri'
```

Para cargar una dependencia sólo en un ambiente específico, póngala en un grupo especificando uno o más nombres de ambientes:
```
group :development do
  gem 'pry-rails'
end

group :test do
  gem 'capybara'
  gem 'database_cleaner'
end

group :development, :test do
  gem 'rspec-rails'
  gem 'factory_girl_rails'
end
```

> Haciendo upgrade desde Rails 3. Si usted está haciendo upgrade desde Rails 3, note que Rails 4 no usa más el grupo assets para las gemas relacionadas con el Asset Pipeline. Usted necesitará mover todas las gemas agrupadas en assets a las líneas.

La directiva `gem` toma un segundo argumento opcional que describe la versión de la RubyGem deseada. Si no se especifica la versión significa que se desea la última disponible y _estable_, la cual puede no ser la última disponible. Incluir una versión candidata o una gema de preversión, usted necesita especificar la versión explícitamente.

El formato del argumento versión coincide con el esquema de versionamiento de RubyGem, al que usted ya debe estar acostumbrado.
```
gem 'nokogiri', '1.5.6'
gem 'pry-rails', '> 0.2.2'
gem 'decent_exposure', '~> 2.0.1'
gem 'draper', '1.0.0.beta6'
```

Usted puede encontrar instrucciones completas sobre como construir un string de versión en la documentación de RubyGems (http://docs.rubygems.org/read/chapter/16).

Ocasionalmente, el nombre de la gema que debe ser usada en una instrucción _require_ (requerida) es diferente del nombre de la gema en el repositorio. En esos casos, la opción _:require_ resuleve esto en el _Gemfile_.
```
gem 'webmock', require: 'webmock/rspec'
```

**1.1.1.1 Cargando gemas directamente desde un repositorio Git**

Hasta ahora hemos cargado nuestras gemas desde _https://rubygems.org_. Es posible especificar una gema por su repositorio de código siempre que tenga un archivo _.gemspec_ en el directorio raíz. Solo agregue una opción `:git` al llamado a `gem`.
```
gem 'carrierwave', git: 'git@github.com:carrierwaveuploader/carrierwave.git'
```

Si el repositorio de código de la gema esta hosteado en GitHub y es público, usted puede usar la opción _:github_.
```
gem 'cerrierwave', github: 'carrierwaveuploader/carrierwave'
```

Gemspecs con binarios o extesiones C también son soportados.
```
gem 'nokogiri', git: 'git://github.com/tenderlove/nokogiri.git'
```

Si no hay un archivo _.gemspec_ en la raíz del directorio Git raíz de la gema, usted debe contarle a Bundler cual usar cuando resuelva sus dependencias.
```
gem 'deep_merge', '1.0', git: 'git://github.com/peritor/deep_merge.git'
```

Es también posible especificar que un repositorio Git contiene múltiples archivos _.gemspec_ y deben ser tratados como una fuente gem. Los siguientes ejemplos hacen exactamente eso para el repositorio Git más común que cumple ese criterio - El código base de Rails mismo. (Note que usted nunca necesitará poner este código en un _Gemfile_ para una de sus aplicaciones Rails!)
```
git 'git://github.com/rails/rails.git'
gem 'railties'
gem 'action_pack'
gem 'active_model'
```

Adicionalmente, usted puede especificar que un repositorio Git use una _ref_, _branch_, o _tag_ particular com opción de la directiva _git_:
```
git 'git://github.com/rails/rails.git'
  ref: '4aded'

git 'git://github.com/rails/rails.git'
  branch: '3-2-stable'

git 'git://github.com/rails/rails.git'
  tag: 'v3.2.11'
```

Especificando un _ref_, _branch_ o _tag_ para un repositorio Git especificado inline usa la misma sintaxis de una opción.
```
gem 'nokogiri', git: 'git://github.com/tenderlove/nokogiri.git', ref: '0eec4'
```

**1.1.1.2 Cargando Gemas desde el sistema de archivos**

Usted puede usar una gema que está desarrollando en su estación de trabajo local usando la opción _:path_.
```
gem 'nokogiri', path: '~/code/nokogiri'
```

### Instalando Gemas