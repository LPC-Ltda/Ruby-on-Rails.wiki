>Ajax no es una tecnología, son realmente muchas tecnologías, cada una resplandeciendo pore derecho propio, reuniéndose en nuevas formas poderosas  -Jesse J. Garrett, who coined the name Ajax

_Ajax_ es un acrónimo de asynchronous JavaScript and XML. Esto engloba técnicas que nos permiten avivar páginas web con comportamientos que ocurren fuera del ciclo de vida normal de un requerimiento HTTP (sin refrescar la página).

Algunos casos de uso ejemplos de Ajax son los siguientes:

* Sugerencia de input "type ahead", en una búsqueda Google
* Envío de datos en forma asíncrona
* Navegación sin costura sobre mápas presentados en la web, como en Google Maps
* Listas y tablas actualizadas dinámicamente, como en Gmail y otros servicios de email basados en la web
* Hojas de calculo basadas en la web
* Formularios que permiten edición en el lugar
* Previsualización viva de escritura formateada a lo largo de un input de text

Ajax es posible gracias a `XMLHttpRequestObject` (o XHR abreviado), una API que está disponible en todos los browsers modernos. Esta permite código JavaScript en el browser para intercambiar data con el servidor y usarla para para cambiar la inteface de usuario de su aplicación al vuelo sin necesidad de refrescar la página. Trabajar directamente con XHR en una forma transversal compatible con el browser es dificil, por decir al menos sin embargo, somos afortunados ya que el eco-sistema open-source esta repleto de librerías Ajax JavaScript.

Incidentalente, Ajax, especialmente en Rails, tiene muy poco que ver con XML, a pesar de que está ahí al final del acronismo. De hecho, por defecto Rails 4 no incluye parsing de XML (sin embargo puede ser habilitado). La carga útil de estos requerimientos asíncronos que van y vienen del servidor puede ser cualqueir cosa. Frecuentemente sólo se ocupa de parámetros de formuario posteado al servidor y recibe fragmentos de HTML de vuelta para la inserción dinámica en el DOM de la página. Muchas veces hace más sentido para el servidor retornar data codificada en un tipo simple de JavaScript llamado JavaScript obejct notation (JSON).

Está fuera del alcance de este libro enseñarle los fundamentos de JavaScript y/o Ajax. Está también fuera de nuestro alcance bucear dentro de las consideraciones de diseño para agregar Ajax a su aplicación, elementos que son extensos y ocasionalmente controversiales. Una covertura propia de estos temas requeriría un libro completo y hay muchos de esos libros para elegir en el mercado. Por lo tanto, el resto del capítulo asumo que usted comprende que es Ajax y porque usted lo usa en sus aplicaciones. También asumo que usted tiene un entendimiento básico de la programación de JavaScript.

###19.0.1 Firebug

Firebug (http://www.getfirebug.com) es una extensión extremadamente poderosa para Firefox y una heramienta que debe tener para hacer funcionar Ajax. Esta le permite inspeccionar requerimientos Ajax y prueba el DOM de la página en extenso, incluso le permite cambiar elementos y estilos CSS al paso y ver el resultado en la pantalla de su browser. Es también un depurador de JavaScript muy poderoso que puede ser usado para mirar expresiones y puntos de quiebre.

Firebug también tiene una consola interactiva que le permite experimentar con JavaScript en el browser tal como si usted usara `irb` en Ruby. En algunos casos, el código de ejemplo en este capítulo es copiado desde la consola Firebug, la cual tienen un prompt `>>>`.

Como yo le cuento en tono de broma a mis alumnos de Ruby on Rails cuando cubrimos Ajax on Rails, "Incluso si usted no ha escuchado nada más yo digo, use Firebug! La productividad incrementa su experiencia, lo cual hará mi cuota rápidamente".

>Alternativamente, si usted usa Chrome o Safari, ambos browsers tienen herramienta similares empaquetadas. Mi preferencia personal es Chrome DevTools (http://developers.google.com/chrome-developer-tools/), la cual es continuamente mejorada en cada nueva versión de Chrome.

##19.1 JavaScript discreto (unobtrusive)

La característica unobtrusive JavaScript (UJS) en Rails provee una API independiente de librería para especificar acciones Ajax. El aquipo de Rails ha provisto implementaciones UJS tanto para jQuery como para Prototype, disponible en https://github.com/rails/jquery-ujs y https://github.com/rails/prototype-rails, respectivamente. Por defecto, las aplicaciones recién creadas de Rails usan jQuery como su librería JavaScript elegida.

Integrar jQuery dentro de su aplicación Rails, simplemente incluya la gema `jquery-rails` en su `Gemfile` y ejecute `bundle install`. A continuación, asegúrese que las instrucciones correctas estén presentes en su archivo manifiesto JavaScript (como se ve en el siguiente texto).
```
# Gemfile
gem 'jquery-rails'

// app/assets/javascripts/application.js
//= require jquery
//= require jquery_ujs
```

Incluyendo estas instrucciones require en su archivo manifiesto JavaScript, tanto la librería jQuery como `jquery_ujs` son automáticamente empaquetados junto al resto de sus activos y servidos al browser eficientemente. El uso de archivos manifiesto en cubierto en detalle en el Capítulo 20, "Assets Pipeline"

###19.1.1 Uso de UJS

