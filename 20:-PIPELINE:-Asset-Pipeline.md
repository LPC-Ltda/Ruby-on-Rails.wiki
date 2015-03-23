>No es suficiente con resolver los problemas; tenemos que tener el placer de hacerlo. -DHH, RailsConf 2011 keynote

El Asset Pipeline es una de esas características mágicas que hace fácil la vida de los desarrolladores una vez que usted la maneja, usted nunca deseará volver atrás. También mejora significativamente el rendimiento percibido de su aplicación y reducirá la carga del servidor de aplicaciones. Es una gran victoria para Rails en general, sin embargo, podría hacer que usted desea rasgar su pelo hacia fuera y cambiar a Django hasta que usted comprenda como funciona. Persevere! Le prometemos que la curva de aprendizaje vale la pena. De acuerdo a David, el Asset Pipeline fue su elemento favorito de la versión 3.1.

"Espere," usted podría preguntar, "que es un asset?"

Es simple: por asset entendemos imágenes, JavaScript, CSS, y otros archivos estáticos que necesitamos con el fin de renderear apropiadamente nuestras páginas.

La aplicaciones web construidas con la versiones anteriores de Rails compartían problemas comunes con el manejo de assets estáticos. Antes del Asset Pipeline, usted sólo vaciaba todos sus archivos JavaScript dentro del directorio `public/javascripts`, todos sus archivos CSS dentro de `public/stylesheets` y sus archivos de imágenes dentro de `public/images` sin una estructura. Después, usted puede cargar todos sus archivos JavaScript dentro de sus templates usando el helper `<%= javascript_include_tag :all %>`. Lo que ignora completamente los archivos en los subdirectorios de `public/javascripts`, así que si usted busca organizar sus assets dentro de subdirectorios, tiene que cargarlos manualmente dentro de sus layouts. Que desastre!

Hay otros inconvenientes también. Por ejemplo, si usted busca cargar el archivo en un cierto orden, tiene que reemplazar la directiva `:all` con una lista de "includes" mantenida manualmente en el orden exacto que usted necesita. Cuando usted busca usar una librería que viene con archivos JavaScript y CSS (por ejemplo Twitter Bootstrap), usted tiene que copiar esos archivos dentro del directorio public y ponerlo bajo el control de fuentes para que ellos estén disponibles para las aplicaciones que corren. Peor, usted tiene que leer el archivo readme cuidadosamente para deducir que archivos necesita exactamente copiar y en cual orden exacto tienen que cargarse. No es gracioso.

##20.1 Asset Pipeline

El mayor objetivo del asset pipeline es simplificar la administración de assets estáticos. -incluso trivial. En este capítulo, discutimos la organización de assets y cómo pueden ser empaquetados dentro de las pulcras dependencias de gemas externas, preprocesadores y compresores de assets disponibles, helpers que nos asisten con el Asset Pipeline y más.

Incidentalmente, la administración de assets automatizada no es un concepto nuevo. Este ha existido desde antes de la era Rails, y los plugins para agregar esta funcionalidad crítica a Rails comenzaron a aparecer hace algunos años atrás. El más exitoso es Sprockets, escrito inicialmente por Sam Stephenson de 37Signal y el famoso equipo del núcleo de Rails. Sprockets fue eventualmente incorporado dentro de Rails mismo y es el núcleo de la implementación del Asset Pipeline de Rails.

>En Rails 4, el AssetPipeline completo fue extraido en una gema separada "sprockets rails" y puede ser removido del Gemfile de su aplicación para deshabilitarlo.

##20.2 Lista de deseos

Cuáles características de una solución de administración de assets nos será más útil en la construcción de una aplicación Rails?

Para principiantes, podría ser _organizar_ los archivos de assets dentro de un árbol de directorios sensible en lugar de directorios "cajón de basura" llenados desordenadamente.

Podemos desear también _comprimir_ todos nuestros assets para que puedan ser servidos más rápido a los browser de web y consumir menos ancho de banda.

Podemos también _consolidar_ múltiples archivos fuentes del mismo tipo (JavaScript o CSS) dentro de archivos únicos, reduciendo el número de requerimeintos HTTP hechos por el browser y mejorar significativamente los tiempos de carga de páginas.

Por otro lado, comprimir y consolidar todos estos archivos fuentes pueden hacer del el _debugging_ durante el desarrollo una pesadilla, así que nuestra lista de deseos debe incluir la habilidad de apagar estas características excepto para ambientes de producción.

Que más? Para acelerar los tiempos de carga de las páginas aún más, podemos "precontraer" nuestros archivos de assets con el _máximo de compresión posible_, para que nuestro servidor web no desperdicie ciclos de CPU comprimiendo el mismo archivo repetidamente con cada requerimiento.

También podemos desear incluir características _cache-busting_, que nos den la habilidad de forzar la expiración de assets viciados desde todas las capas de cache (HTTP proxies, browsers, etc.) cuando contengan cambios.

Además, podemos desear la habilidad de _compilar_ lenguajes transparentemente tales como CoffeeScript para assets JavaScript y Sass y Less para stylesheets CSS.

Todas las características destacadas en la lista de deseos y más son parte del Asset Pipeline, haciendo este aspecto de la programación Rails más valiosa que en las versiones anteriores.

##20.3 El cuadro grande

Podríamos intentar describir como funciona el Asset Pipeline completo en el alto nivel ahora, pero esto podría requerir muchas referencias a cosas que aún no hemos explicado. Por lo tanto vamos a construir nuestro conocimiento de abajo hacia arriba. Tenga en mente el objetivo general: concatenar y servir archivos asset y "bundles" compuestos de múltiples archivos, los cuales pueden posiblemente ser pre y post procesados o compilados desde diferentes formatos.

Ahora sumergámonos dentro.

##20.4 Organización: Donde va a parar todo?

Los asset Pipeline continúan con la tradición de Rails de separar directorios para imágenes, stylesheets y scripts pero agrega una dimensión adicional a la organización. Hay ahora tres ubicaciones donde usted almacena assets en su directorio de proyecto. Estas son `app/assets`, `lib/assets` y `vendor/assets`.

Este pequeño cambio ya nos da una mejor forma de organizar los archivos de proyecto. Los archivos específicos del proyecto actual van en `app/assets`, las librerías externas dentro de `vendor/assets` y los assets para sus propias librerías van dentro de `lib/assets`.

>Usted puede aún poner archivos dentro del directorio `public` y Rails los servirá igual que entes sin proceso.

Usted ya no necesita copiar los assets estáticos bundleados con sus gemas dentro de su directorio de proyecto. El asset Pipeline los encontrará automáticamente y los hará disponibles para su aplicación (más acerca de esto después).

##20.5 Archivos Manifiesto

La estructura de organización no sólo involucra nuevos directorios. Si usted mira dentro del directorio `app/assets` de una aplicación Rails recién generada, notará un par de archivos con directivas include en ellos: `app/assets/javascripts/application.js` y `app/assets/stylesheets/application.css`. Ambos son llamados archivos manifiesto de assets, y ellos especifican instrucciones de donde los procesadores del pipeline pueden encontrar cada assets y en que orden cargarlos. Los archivos cargados son concatenados dentro de un único archivo "bundled" nombrado después del manifiesto.

Miremos el `application.js`:
```ruby
// This is a manifest file that'll be compiled into application.js,
// which will include all the following files.
//
// Any JavaScrip/Coffee file within this directory, lib/assets/javascripts,
// vendor/assets/javascript, or app/assets/javascripts of plugins,
// if any, can be referenced here using a relative path.
//
// It's not advisable to add code directly here, but if you do, it'll
// appear at the bottom of the compiled file.
//
// WARNING: THE FIRST BLANK LINE MARK THE END OF WHAT'S TO BE PROCESSED;
// ANY BLANK LINE SHOULD GO AFTER THE REQUIRES BELOW.
//
//= require jquery
//= require jquery_ujs
//= require turbolinks
//= require_tree .
```

Aquí está el archivo `application.css`:
```
/*
 * This is a manifest file that'll be compiled into application.css,
 * which will include all the files listed below.
 *
 * Any CSS and SCSS files within this directory, lib/assets/stylesheets,
 * vendor/assets/stylesheets, or app/assets/stylesheets of plugins,
 * if any, can be referenced here using a relative path.
 *
 * You're to add application-wide styles to this file and they'll
 * appear at the top of the compiled file, but it's generally better
 * to create a new file per style scope.
 *
 *= require_self
 *= require_tree .
 */
```

Un manifiesto es sólo un archivo JavaScript o CSS con un bloque comentado al comienzo del archivo que incluye instrucciones especiales en él que especifican otros archivos del mismo formato para concatenar en el orden exacto. Muchos formatos de comentarios son soportados:
```
// This is a single-line comment (JavaScript, SCSS):
//= require foo

/* This is a multiline comment (CSS, SCSS, JavaScript):
 *= require foo
 */

# This is a single-line comment, too (CoffeScript):
#= require foo
```

>Note el signo igual el comienzo de las líneas. Si usted se lo salta, la directiva no funciona.

Haga tantos archivos manifiesto como necesite. Por ejemplo, los manifiestos `admin.css` y `admin.js` pueden contener los archivos JS y CSS que son usados para la sección admin de una aplicación.

###20.5.1 Directivas del manifiesto

Hay muchas directivas de manifiestos disponibles:

**require** La más básica, concatena el contenido del archivo referenciado que usted especifica dentro del bundle final de asset empaquetados. Sólo lo hace una vez, incluso si el nombre del archivo aparece muchas veces en el manifiesto, ya sea directamente o como parte de `require_tree` (discutido después).

**inlcude** Es como `require` con la excepción de que inserta el archivo nuevamente si aparece en el manifiesto más de una vez.

**require_self** Inserta el contenido del archivo mismo (después de las directivas). Esto es frecuentemente usado cuando usted quiere estar seguro que el código JavaScrip de un manifiesto viene antes de cualquier otro código que es cargado con `require_tree`. Vemos un ejemplo de esto en el `application.css` por defecto.

**require_directory** Carga todos los archivos del mismo formato en el directorio especificado en un orden alfabético. Se salta los archivos que ya han sido cargados.

**require_tree** Es como `require_directory` excepto que esta carga recursivamente todos los archivos en los subdirectorios también. Se salta los archivos que ya han sido cargados también.

**depend_on** Declara una dependencia sobre un archivo sin realmente cargarlo dentro del bundle. Esto puede ser útil para forzar a Rails a compilar el bundle de assets en cache en respuesta al cambio de esos archivos, incluso si no está concatenado dentro del bundle directamente.

Las directivas son procesadas en el orden en que son leídas en el archivo, pero cuando usted usa `require_tree`, no hay garantías del orden en el cual los archivos serán incluídos.

Si por rasones de dependencia usted necesita asegurarse de cierto orden, sólo haga el require de los archivos explícitamente.

###20.5.2 Ruta de búsqueda

Cuando usted require un asset desde un archivo de manifiesto, Rails lo busca en todos los directorios de su ruta de búsqueda. Usted no necesita especificar la extensión del archivo. El procesador asume que usted está buscando archivos que coinciden con el tipo de archivo manifiesto.

>
La ruta de búsqueda puede ser accesada a través de la variable de configuración de Rails `config.assets.paths`. la cual es sólo un arreglo de nombres de directorios que sirven como rutas de búsquedas. Al modificarlo usted puede agregar su propia ruta a la lista.
```
config.assets.paths << Rails.root.join("app", "flash", "assets")
```
>

La ruta de búsqueda incluye todos los directorios que están _directamente_ bajo las ubicaciones de assets `app/assets`, `lib/assets` y `vendor/assets` por defecto. lo cual significa que usted que usted puede simplemente agregar otros directorios para nuevos tipos de assets al crearlos debajo de cualquiera de las ubicaciones de assets estádar -por ejemplo. `app/assets/fonts`.

Los archivos en subdirectoios pueden ser accesados usando una ruta relativa:
```
// This will load the app/assets/javascripts/library/foo,js.
//= require 'library/foo'
```

Los directorios son atravesados en el orden en que aparecen en la ruta de búsqueda. El primer archivo con el nombre requerido "gana".

Note que todos los directorios en la ruta de búsqueda son "iguales" y pueden almacenar archivos de cualquier formato. Esto significa que usted puede poner sus archivos JavaScript en `app/assets/stylesheets` y los CSS en `app/assets/javascripts` y Rails funcionará igual. Pero sus colegas desarrolladores se detendrán a hablar con usted.

###20.5.3 Assets Gemificados

Como mencionamos previamente, las gemas pueden contener assets, y hay gemas que existen con el único propósito de empaquetar archivos assets para el Asset Pipeline.

Para hacer que los assets de una gema estén disponibles para la aplicación, la gema tiene que definir un "engine" -que es, una clase que hereda de `Rails::Engine`. Una vez "required" agregará los directorios `app/assets`, `lib/assets` y `vendor/asstes` de la gema a la ruta de búsqueda.

Veamos un ejemplo desde jquery-rails. Usted puede encontrar su "engine" en el archivo `lib/jquery/ui/rails/engine.rb` del código fuente de la gema:
```
module Jquery
  module Ui
    module Rails
      class Engine < ::Rails::Engine
      end
    end
  end
end
```

Este archivo Ruby es cargado cuando usted incluye esta gema en su aplicación; como resultado, todos los subdirectorios del directorio `vendor/assets` de la gema son agregados a la ruta de búsqeuda.

###20.5.4 Archivos indexados

Los archivos indexados hacen la inclusión de "bundles" de archivos fácil. Si, por ejemplo, su librería Foobar tiene un directorio `lib/assets/foobar` con un archivo index.js dentro, Rails reconocerá este archivo como un manifiesto y le permitirá incluir el bundle completo con una única directiva:
```
//= require 'foobar'
```

Como con su proyecto Rails, los archivos manifiesto pueden encapsular todos los archivos de assets de la gema y asegura la carga en el orden apropiado sin ningun esfuerzo adicional de su parte.

###20.5.5 Manejadores de formatos

El Asset Pipeline no es llamado un pipeline por nada. Los archivos fuentes entran en él con un fin, ser procesados y compilados (si es necesario), concatenados y comprimidos, y luego salen por el otro lado del pipeline como bundles. Hay múltiples estaciones que el archivo fuente atraviesa mientras va por el pipeline.

Hay muchos manejadores de formatos disponibles con Rails, la mayoría disponibles como gemas de terceros. Algunos de ellos son compiladores, como CoffeeScript, que compilan un formato en otro, Otros son pre-procesadores más simples como el engine "Interpolated String", el cual realiza la sustitución Ruby -por ejemplo, #{...}- sin importar el formato subyacente del archivo, así puede procesar un archivo CoffeeScript antes que sea compilado en JavaScript.

Antes de continuar con los manejadores individuales, discutiremos el schema de nombrado de archivos, porque las extensiones de archivo usadas sobre un asset determina que manejador es invocado.

Los archivos Asset que se intentan compilar/prepsocesar pueden tener más de una extensión concatenada una después de la otra.

Cuando pedimos servir `products` en un manifiesto, ya sea explícitamente o como parte de una directiva require compuesta, el Asset Pipeline construye la salida procesando iterativamente el archivo desde un formato al siguiente. Esto comienza con el proceso de la extensión de más a la derecha y continua hasta que el formato de extensión de más a la izquierda es requerido.

Por ejemplo, separemos el proceso de un archivo fuente de asset llamado `products.css.sass.erb.str`.

El pipeline pasará primero este archivo por el engine Interpolated String y luego el engine de template ERb , después de lo cual el archivo es tratado como un archivo Sass. Los archivos Sass son compilados a un CSS normal, el cual es en su turno servido al browser como el resultado final (estamos ignorando el postproceso por el momento).

En caso de que no sea obvio, el orden en el cual usted especifica la extensión del archivo es importante. Si usted nombra al archivo `foo.css.erb.sass`, el primer procesador en tomar el archivo será el compilador Sass, el que se caerá cuando encuentre los tags ERb.

Naturalmente, para que este schema completo funcione, los preprocesadores y/o compiladores deben estar disponibles para todos los formatos relevantes. Una amplia andanada de poder de proproceso es provista para Rails por una gema llamada Tilt, una interface genérica a múltiples motores de template Ruby (https;//github.com/rtomayko/tilt).

>Tabla 20.1 Engines de template soportados por Tilt

<table>
<thead>
  <tr>
    <th>Engine</th>
    <th>File Extensions</th>
    <th>Required libraries</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Asciidoctor</td>
    <td>.ad, .adoc, .asciidoc</td>
    <td>asciidoctor (>= 0.1.0)</td>
  </tr>
  <tr>
    <td>ERb</td>
    <td>.erb, .rhtml</td>
    <td>none (inlcuded ruby stdlib)</td>
  </tr>
  <tr>
    <td>Interpolated String</td>
    <td>.str</td>
    <td>none (included ruby core)</td>
  </tr>
  <tr>
    <td>Erubis</td>
    <td>.erb, .rhtml, .erubis</td>
    <td>erubis</td>
  </tr>
  <tr>
    <td>Haml</td>
    <td>.haml</td>
    <td>haml</td>
  </tr>
  <tr>
    <td>Sass</td>
    <td>.sass</td>
    <td>haml (< 3.1) or sass (>= 3.1)</td>
  </tr>
  <tr>
    <td>Scss</td>
    <td>.scss</td>
    <td>haml (< 3.1) or sass (>= 3.1)</td>
  </tr>
  <tr>
    <td>Less CSS</td>
    <td>.builder</td>
    <td>builder</td>
  </tr>
  <tr>
    <td>Liquid</td>
    <td>.liquid</td>
    <td>liquid</td>
  </tr>
  <tr>
    <td>RDiscount</td>
    <td>.markdown, .mkd, .md</td>
    <td>rdiscount</td>
  </tr>
  <tr>
    <td>Redcarpet</td>
    <td>.markdown, .mkd, .md</td>
    <td>redcarpet</td>
  </tr>
  <tr>
    <td>BlueCloth</td>
    <td>.markdown, .mkd, .md</td>
    <td>bluecloth</td>
  </tr>
  <tr>
    <td>Kramdown</td>
    <td>.markdown, .mkd, .md</td>
    <td>kramdown</td>
  </tr>
  <tr>
    <td>Maruku</td>
    <td>.markdown, .mkd, .md</td>
    <td>maruku</td>
  </tr>
  <tr>
    <td>RedCloth</td>
    <td>.textile</td>
    <td>redcloth</td>
  </tr>
  <tr>
    <td>RDoc</td>
    <td>.rdoc</td>
    <td>rdoc</td>
  </tr>
  <tr>
    <td>Radius</td>
    <td>.radius</td>
    <td>radius</td>
  </tr>
  <tr>
    <td>Markaby</td>
    <td>.mab</td>
    <td>markaby</td>
  </tr>
  <tr>
    <td>Nokogiri</td>
    <td>.nokogiri</td>
    <td>nokogiri</td>
  </tr>
  <tr>
    <td>CoffeeScript</td>
    <td>.coffee</td>
    <td>coffee-script (+ javascript)</td>
  </tr>
  <tr>
    <td>Creole (wiki markup)</td>
    <td>.wiki, .creole</td>
    <td>creole</td>
  </tr>
  <tr>
    <td>WikiCloth (wiki markup)</td>
    <td>.wiki, .mediawiki, .mw</td>
    <td>wikicloth</td>
  </tr>
  <tr>
    <td>Yajl</td>
    <td>.yajl</td>
    <td>yajl-ruby</td>
  </tr>
  <tr>
    <td>CSV</td>
    <td>.rcsv</td>
    <td>none (Ruby >= 1.9), fastercsv (Ruby < 1.9)</td>
  </tr>
</tbody>
</table>

>_Nota_: algunas pocas extensiones reconocidas por Tilt tienen dependencias sobre gemas que no vienen automáticamente con Rails.

##20.6 Manejadores de formato personalizados

Aunque Tilt provee un buen número de formatos, usted puede necesitar implementar el suyo propio. Las clases manejadoras de templates tienen una interface simple. Ellas definen un atributo de clase llamado `default_handler` que contiene el tipo MIME del contenido deseado y un método de clase con la firma `call(template)` que recibe el contenido del template y retorna el resultado procesado.

Por ejemplo, aquí está la clase handler para la gema Rabl (https://github.com/nesquena/rabl), usada para generar JSON usando templates.
```
module ActionView
  module Template::Handlers
    class Rabl
      class_attribute :default_format
      self.default_format = Mime::JSON

      def self.call(template)
        # omitted for clarity
      end
    end
  end
end
```

Note que por convención, los handlers de templates son definidos en el módulo `ActionView::Template::Handlers`. Una vez que su código personalizado está disponible para su aplicación el la carpeta `lib` o como una gema, registrela usando el método `register_template_handler`, entregándole la extensión que debe hacer coincidir y la clase handler:
```
ActionView::Template.register_template_handler :rabl, ActionView::Template::Handlers::Rabl
```

##20.7 Post-proceso

Adicionalmente a pre-procesar distintos formatos a javascript y stylesheets, el Asset Pipeline puede tambíen post-procesar el resultado. Por defecto tenemos disponibles compresores para ambos formatos en el post-proceso.

###20.7.1 Stylesheets

Por defecto las stylesheets son comprimidas usando el compresor YUI (http://yui.github.io/yuicompressor/css.html), el cual es el único compresor de stylesheets de alto nivel disponible para Rails.

Usted puede controlarlo al cambiar la opción de configuración `config.assets.css_compressor` la cual está seteada a `yui` por defecto.

Cuando use Sass en un proyecto Rails, puede setear el compresor CSS para usar el estándar de compresión sass con la opción `config.assets.css_compressor = :sass`.

###20.7.2 JavaScripts

Hay muchas opciones de compresión JavaScript disponibles: `:closure`, `uglifier`, y `yui` provistas por las gemas `closure-compiler`, `uglifier` y `yui-compresor` respectivamente.

`:uglifier` es la opción por defecto, pero usted puede controlarlo al cambiar la opción de configuración `config.assets.js_compressor`.

###20.7.3 Compresores personalizados

Usted puede usar un post-procesador personalizado definiendo una clase con un método `compress` que acepte un string y asignandole una interface de él a una de las opciones de configuración previas, asi:
```
class MyProcessor
  def compress(string)
    # do something
  end
end

config.assets.css_compressor = MyProcessor.new
```

##20.8 Helpers

Para linkear assets dentro de sus templates Rails, usted usa los mismos viejos helpers de siempre: `javascript_include_tag` y `stylesheet_link_tag`. Llame a estos helpers en el `<head>` de su template layout, pasándoles el nombre de su archivo manifiesto.
```
<%= stylesheet_link_tag "application" %>
<%= javascript_include_tag "application" %>
```

Una de las mayores frustraciones de la curve de aprendizaje de Asset Pipeline es averiguar que usted no necesita linkear explicitamente a todos los archivos asset en su template layout nunca más. A menos que usted rompa grandes porciones de assets para diferentes partes de su app (más comunmente, para secciones admin), usted sólo necesitará una para el archivo `application.js` y otra para el archivo `application.css`. Si usted trata de incluir o linkear explícitamente assets que están empaquetados (bundled), su aplicación trabajará en modo desarrollo donde es posible servir assets dinámicamente. Sin embargo, no en producción donde los assets deben ser pre-compilados. Los assets empaquetados simplemente no existen.

Usted sabrá que que está corriendo hacia este problema cuando obtenga el siguiente error:
```
ActionView::Template::Error (Foo.js isn't precompiled)
```

Para reparar este problema, asegúrese de que `foo.js` es requerido en uno de sus archivos manifiestos, y nos deshacemos de la llamada a javascript_include_tag "foo".

Por defecto, Rails sólo busca precompilar los assets llamados "application". Si usted tiene una buena razón para dividirlo en paquetes de assets adicionales, como para la sección admin de su aplicación, cuéntele al pipeline que precompile esos paquetes al agregarle los nombres de los archivos de manifiestos al arreglo `config.assets.precompile` en `config/application.rb`
```
config.assets.precompile += %w(admin.js optional.js)
```

Note que la encarnación más enloquecedora de este problema ocurre con las antiguas gemas pluins de Rails que fueron escritas antes de la llagada de Asset Pipeline y que contiene requerimientos explícitos a sus dependencias de assets. Afortunadamente, en la medida que las gemas son actualizadas, este problema es cada vez menos común de lo que lo fue en los tiempos de Rails 3.x.

###20.8.1 Imágenes

Los helpers `asset_path` y `asset_url` pueden ser usados si usted necesita generar la URL de un asset. Pero usted necesita asegurarse que incluyó la extensión de de archivo `.erb` en la posición de más a la derecha. Poe ejemplo, considerando el siguiente fragmento de JavaScript tomado de un archivo llamado `transitions.js.erb`:
```
this.loadImage('<%= asset_path "noise.jpg" %>');
```

El Asset Pipeline ejecuta el código a través del proceso ERb primero e intepola en la ruta correcta al archivo JPG deseado.

###20.8.3 Helpers de rutas Asset SASS empaquetados

Similarmente, en una stylesheet SASS llamada `layout.css.scss.erb` usted podría tener el siguiente código, pero no puede por razones que explicaremos mementáneamente:
```
header {
  background-image: url("<%= asset_path "header-photo-vert.jpg");
}
```

Reutilizando un patrón familiar, `image-url("rails.png")` se transforma en `url(/assets/rails.png) e `image-path("rails.png") se transforma en "(assets/rails.png". La forma más genérica puede ser usada también pero la ruta del asset y la clase deben ser especificados: `asset-url("rails.png", image)` se transforma en `url(/assets/rails.png)` y `asset-path("rails.png", image)` se transforma en `/assets/rails.png`

###20.8.4 URIs de data

Usted puede fácilmente embuir la fuente de una imagen directamente dentro de un archivo CSS usando el esquema URL (http://tools.ietf.org/html/rtc2397) con el método `asset_data_uri` así:
```
icon {
  background: url(<%= asset_data_uri 'icon.png' &>)
}
```

Distintos tipos de contenido pueden ser enlineados usando URL de data, aunque una explicación de cada uno está fuera del alcance de este libro. En general, usted desea mantener el tamaño de su data enlineada pequeño para no hacer explotaar el tamaño de su archivo CSS.

##20.9 Toma de huellas dactilares (Fingerprinting)

En el pasado, Rails codificó y agregó una timestamp de archivo de assets para todas las rutas de assets, como este:
```
<link href="/assets/foo.css?1385926153" media="sceern" rel="stylesheet" />
```

Este esquema simple le permite setear una fecha de expiración del cache para el asset lejos en el futuro pero aun instantánemente invalidado para la actualización del archivo. El timestamp actualizado cambia la URL resultante, lo cual revienta el cache.

Note que con el fin de que este esquema funcione correctamente, todos sus servidores de aplicaciones deben retornar el mismo timestamp. En otras palabras, ellos necesitan tener sus relojes sincronizados. Si uno de ellos se desvía de la sincronización, usted puede ver diferentes timestamps como aleatorios, y el cahe no funcionará apropiadamente.

Otro problema con la antigua aproximación fue que agregaba los timestamps como un parámetro de consulta. No todas las implementaciones de cache tratan los parámetros de consulta como parte de su clave de cache, que lleva a aciertos de cache añejos o al no almacenamiento en cache en absoluto.

Otro problema fue que con mucho métodos de despliegue, los timestamps pueden cambiar con cada despliegue. Esto nos lleva a invalidaciones de cache innecesarias después de cada despliegue.

Los nuevos Asset Pipeline eliminan en esquema de timestamp y usan a toma de huellas de contenido a cambio. La toma de huellas hacen que el nombre del archivo dependa del contenido del archivo, así al nombre del archivo cambiará sólo cuando el contenido del archivo es cambiado.

Vale la pena conocer que estas dos líneas
```
<%= javascript_include_tag "application" %>
<%= stylesheet_link_tag "application" %>
```

Lucirá así en producción:
```
<script src="assets/application-908e25f4bf641868d8683022a5b62f54.js"></script>
<link href="/assets/application-4dd5b109ee3439da54f5bdfd78a80473.css" media="screen" rel="stylesheet"></link>
```

##20.10 Sirviendo los archivos

Para tomar ventaja completa de la toma de huellas de assets provista por el Asset Pipeline, usted debe configurar su servidor web para setear encabezados sobre sus assets precompilados a una fecha de expiración en el futuro lejano. Con los encabezados del cache en su lugar, un cliente sólo puede requerir un asset una vez hasta que el nombre de archivo es cambiado o cuando el cache ha expirado.

Aquí un ejemplo para Apache:
```
# The expires* directives require the Apache module `mod_expires` to be enabled
<Location /assets/>
  # Use of ETag is discouraged when Last-Modified is present.
  Header unset ETag
  FileETag None
  # RFC says only cache for one year.
  ExpiresActive On
  ExpiresDefault "access plus 1 year"
</Location>
```

Y aquí una para Nginx:
```
location ~ ^/assets/ {
  expires ly;
  add_header Cache-Control public;
  add_header Last-Modified "";
  add_header ETag "";
  break;
}
```

La característica de toma de huella es controlada por el seteo de Rails `config.assets.digest`. Por defecto esta es sólo seteada en el ambiente "production".

Note que el Asset Pipeline siempre hace copias de los archivos asset que no tienen toma de huellas disponibles en el mismo directorio `/assets`.

Mientras usted está pensando en el cómo sus archivos assets están siendo servidos, vale la pena invetigar la posibilidad de mejorar seriamente el desempeño de la app al tener a su servidor sirviendo archivos assets directamente en lugar de involucrando el stack de Rails. Apache y Nginx soportan esta opción en alto nivel, y usted la habilita encendiendo la opción correcta en `production.rb`:
```
# config.action_dispatch.x_sendfile_header = "X-Sendfile" # for Apache
# config.action_dispatch.x_sendfile_header = 'X-Accel-Redirect' # for nginx
```

###20.10.1 Compresión GZip

Cuando el Asset Pipeline precompila un archivo, genera una versión gzipped completamente comprimida también. Luego, junto a `/assets/applications.css`, está también `/assets/application.css.gz`. El beneficio de hacerlo durante el proceso de precompilación y no al vuelo (lo cual es soportado por defecto por la mayoría de las configuraciones de servidores cuerdas) es que sólo ocurre una vez, permitiéndole el uso del máximo nivel de compresión para minimizar el tamaño del archivo.

Se necesita alguna configuración del lado del servidor web para servir estos archivos comprimidos.

Para Nginx usted sólo necesita agregar `gzip_static on; a la configuración:
```
location ~ ^/assets/ {
  expires ly;
  add_header Cache-Control public;
  add_header Last-Modified "";
  add_header ETag "";
  gzip_static on;
  break;
}
```

##20.11 Tareas rake

En modo production, Rails asume que todos los manifiestos y archivos asset están precompilados en disco y disponibles para ser servidos por su servidor web fuera de la ubicación especificada en el seteo `config.assets.prefix`, el cual por defecto apunta a `public/asstes`. Los archivos Asset compilados no deben ser versionados en el control de fuentes, y el archivo `.gitignore` por defecto para Rails incluye una línea para `public/assets/*`.

Como parte del despliegue de su aplicación en producción, llamará a la siguiente tarea rake pra crear versiones compiladas de sus assets directamente en el servidor:
```
$ RAILS_ENV=production bundle exec rake assets:precompile
```

Note que Heroku hace este automáticamente este paso para usted en tal forma que es compatible con su sistema de archivos readonly. Sin embargo, Heroku también previene a su aplicación Rails de ser inicializada como parte del precompilado de asset, y ciertas referencias a objetos o métodos no estarán disponibles, causando que el proceso de compilación falle. Para obtener estos errores, precompile assets sobre su máquina de desarrollo, notando cualquier error que se levante.

También note que la precompilación local resultará en un manojo de archivos no buscados en su directorio `/public/assets` que será servido en lugar de los originales. Usted se romperá la cabeza preguntándose por qué los cambios en sus archivos JS y CSS no se reflejan en su browser. Si esto pasa, usted necesita borrar los assets compilados. Use la tarea rake `assets:clobber` para borrarlos.

La guía oficial del Asset Pipeline (http://guides.rubyonrails.org/asset_pipeline.html#local-precompilation) se adentra en el detalle del uso de assets precompilados con el modo desarrollo o incluso seteando Rails para compilar assets al vuelo. Es raro que usted desee o necesite hacerlo.