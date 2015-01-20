>Remueva toda la lógic de negocios desde su controlador y póngala en el modelo. [Mis] instrucciones son precisas, pero seguirlas requiere intuición y un razonamiento sutil. -Nick Kallen

Como cualquier programa computacional, su aplicación Rails envuelve un flujo desde una parte de su código a otra. El flujo del control del programa se hace complejo en las aplicaciones Rails. Hay muchas piezas en el framework, muchas de las cuales ejecutan a otra. Y parte de la tarea del framework es averiguar, al vuelo, cual sus archivos es llamado y que hay dentro de ellos, lo cual, por supuesto, varía desde una aplicación a otra.

El corazón de todo esto, aunque, es muy fácil de identificar. Es el controlador. Cuando alguien se conecta a su aplicación, lo que básicamente hace es pedirle a la aplicación que ejecute una acción del controlador. Por supuesto, hay muchas formas diferentes de que esto pueda ocurrir y casos extremos donde esto no ocurre exactamente del todo. Pero si usted conoce como los controladores calzan dentro del ciclo de vida de la aplicación, usted puede sujetar todo al rededor de ese conocimiento. Esa es la razón por la cual cubrimos los controladores antes que el resto de las APIs de Rails.

Los controladores son la C dentro de MVC. Ellos son el primer puerto de una llamada, después del dispatcher, para el requerimiento entrante. Ellos están a cargo del flujo del programa: Ellos se encuentran con la información y la hacen disponible para las vistas.

Los controladores están también muy relacionados a las vistas, más de lo que están con los modelos. Es posible escribir el nivel completo de modelos de una aplicación antes de crear un controlador o tener diferentes personas trabajando en el controlador y el en el modelo sin haber conversado nunca entre ellos. Sin embargo, vistas y controladores están más herméticamente emparejados el uno al otro. Ellos comparten mucha información y los nombres que usted elige para sus variables en el controlador tendrán un efecto en lo que usted hace en las vistas.

En este capítulo, veremos que pasa camino a que la acción de un controlador sea ejecutada y que pasa como resultado. En el medio, veremos en extenso el cómo las clases controller son seteadas, particularmente en lo que se refiere a diferentes formas en que podemos renderear vistas. Envolveremos el capítulo con un par de tópicos adicionales relacionados con controladores: callbacks de acciones y streaming.

##4.1 Rack

Rack es una interface modular para el manejo de requerimientos web, escrita en Ruby, soporta diferentes servidores web. Ella se abstrae del manejo de requerimientos HTTP y las respuestas dentro de un único y simple método _call_ que puede ser usado por cualquier cosa que venga de script Ruby plano de la misma forma que de Rails mismo.

>Listado 2.1 HelloWorld como una aplicación Rack

```
class HelloWorld
  def call(env)
    [200, {"Content-Type" => "text/plain"}, ["Hello world!"]]
  end
end
```

Un requerimiento HTTP invoca el método _call_ y pasa un hash con variables de ambiente, similar a la forma en que trabaja CGI. El método call puede retornar un array de tres elementos que consiste en el status, un hash encabezado de la respuesta, y finalmente, el cuerpo de la respuesta.

A partir de Rails 3.2, el manejo de requerimientos se movió al Rack y el concepto de _middleware_ fue introducido. Las clases que satisfacen la interface de llamados de Rack pueden ser encadenadas juntas como filtros. El Rack mismo incluye un número de clases de filtros útiles que hacen cosas como logging y manejo de excepciones.

Rails 3 llevó un paso más allá y fue rediseñado desde cero para aprovechar al máximo los filtros de rack de forma modular y extensible. Una completa explicación del apuntalamiento Rack de Rails está fuera del alcance de este libro, especialmente porque Rack no juega realmente en el día a día del desarrollo de una aplicación. Sin embargo es conocimiento esencial de Rails 4 entender que mucho del Action Controller es implementado como módulos middleware de Rack. Si desea ver cuales filtros Rack están habilitados para su aplicación Rails? Hay una tarea rake para ello!
```
$ rake middleware
use Rack::Runtime
use Rack::MethodOverride
use ActionDispatch::RequestId
use Rails::Rack::Logger
use ActionDispatch::ShowExceptions
use ActionDispatch::DebugExceptions
use ActionDispatch::RemoteIP
use ActionDispatch::Reloader
use ActionDispatch::Callbacks
use ActiveRecord::Migration::CheckPending
use ActiveRecord::ConnectionAdapters::ConnectionManagement
use ActiveRecord::QueryCache
use ActionDispatch::Cookies
use ActionDispatch::Session::CookieStore
use ActionDispatch::Flash
use ActionDispatch::ParamsParser
use Rack::Head
use Rack::ConditionalGet
use Rack::ETag
run Example::Aplication.routes
```

Lo que está en espera de la comprobación de las migraciones "Active Record" tienen que ver con el servicio de requerimientos de todos modos?
```
module ActiveRecord
  class Migration
    class CheckPending
      ...
        def call(env)
          ActiveRecord::Base.logger.silence do
            ActiveRecord::Migration.check_pending!
          end
          @app.call(env)
        end
    end
  end
end
```

Ah, esto no es que las migraciones de Active Record tengan algo específico que hacer con el servicio de requerimientos, Es que Rails 4 esta diseñado en tal forma que diferentes aspectos de su comportamiento son introducidos dentro de la cadena de llamados a requerimientos como componentes individuales del Rack middleware o _filtros_.

###Configurando su stack _middleware_

