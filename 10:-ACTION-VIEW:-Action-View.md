>El muy poderoso y el muy estúpido tienen una cosa en común. En lugar de alterar sus puntos de vista para adaptarse a los hechos, si alteran los hechos para encajar sus puntos de vista ... lo que puede ser muy incómodo si quieres pasar a ser uno de los hechos que se debe alterar. -Doctor Who

Los controladores son el esqueleto y la musculatura de su aplicación Rails. En cuyo caso, los modelos forman el corazón y la mente, y sus templates de view (basados en Action View, el tercer mayor componente de Rails) es la piel de su aplicación -la parte visible para el mundo exterior.

 Action View es la API de Rails para reunir los componentes visuales de su aplicación -a saber, el HTML y contenido asociado que será rendereado en el browser de web cuando quiera que alguien use su aplicación Rails. Realmente, en este bravo nuevo mundo de recursos REST, Action View esta involucrado en generar casi cualquier tipo de salida que usted genere.

Action View contiene un sistema completo de templates basado en una librería de Ruby llamada ERb. Toma data preparada por el nivel de controlador y la intercala con el código de la vista para crear un nivel de presentación para el usuario final.  Esta es una de las primeras cosas que usted aprende de Rails y parte de la librería estándar de Ruby. Yo prefiero mucho más una solución de templates llamada Haml la que he usado en este libro para los ejemplos. Yo pienso que Haml es mucho más superior que Erb por ello no cubre ERb para nada.

En este capítulo cubrimos los fundamentos del framework Action View, desde el uso efectivo de parciales a la carga al aumento significativo de rendimiento via el uso del almacenamiento en cache. Si usted necesita aprender Haml, lo cubrimos en detalle en el Capítulo 12, "Haml".

##10.1 Layouts y Templates

Rails tiene convenciones simples para el uso de templates relacionada con la ubicación de templates en los directorios de proyecto de Rails.

El directorio `app/views` contiene subdirectorios correspondientes al nombre del controlador en su aplicación. Dentro de cada subdirectorio de vista de controlador, usted pone un template cuyo nombre debe coincidir con su acción correspondiente.

El directorio especial `app/views/layout` contiene templates layout destinado a ser contenedores reusables para sus vistas. De nuevo, convenciones de nombre son usadas para determinar cuales templates renderear, except que esta vez es el nombre del controlador el que es usado para la coincidencia.

###10.1.1 Convenciones de nombres de archivo de templates

El nombre de archivo de un template en Rails trae consigo mucho significado. Sus partes, delimitadas por puntos, corresponden a la siguiente información:

* Nombre (usualmente mapeados a la acción)
* Locale (opcional)
* Tipo de contenido
* Template engine(s)
* Variant (opcional, nuevo en Rails 4.1)

###10.1.2 Layouts

Action View decide que layout renderear basado en la herencia jerárquica de los controladores que están siendo ejecutados. La mayoría de las aplicaciones Rails tienen un archivo `application.html.haml` en su directorio layout. Este comparte su nombre con el `ApplicationController`, el cual es típicamente extendido por todos los otros controladores en la aplicación; por lo tanto, es elegido como el layout por defecto para todas las vistas.

Es elegido, a menos, por supuesto, que un template de layout más específico este en el lugar, pero frecuentemente usar sólo un template para toda la aplicación, como el simple mostrado en el Listado 10.1.
```
!!! 5
%html
  %head
    %meta{ charset: 'utf-8' }
    %title TRW4 Time and Expenses Sample Application
    = csrf_meta_tag
    = stylesheet_link_tag 'application', media: 'all'
  %body
    = yield
```

###10.1.3 Contenido producido

La palabra clave del lenguaje Ruby `yield` es puesta para la colaborar en la construcción de templates de layout y acción. Note el uso de `yield` al final del template de layout:
```
%body
  = yield
```

En este caso, `yield` por si mismo es un mensaje especial al sistema de rendereo. Marca el lugar donde insertar la salida del rendereo de la acción, la cual es generalmente el template correspondiente a la acción.

Usted puede agregar lugares extras en su layout donde usted desea poder hacer un yield de contenido para incluir invocaciones de yield adicionales -sólo asegúrese que usted pasa un único identificador como argumento. Un buen ejemplo es un layout que tiene contenido lateral a la derecha e izqueirda (simplificado por supuesto):
```
%body
  .left.sidebar
    =yield :left
  .content
    = yield 
  .right.sidebar
    = yield :right
```

El div `.content` recibe el template marcado principal generado. Pero cómo obtiene Rails contenido para los laterales de la derecha e izquierda? Es fácil: sólo use el método `content_for` donde quiera en el código de su template. Yo usualmente lo pongo en la cima del template así esto obvio.
```
- content_for :left do
  %h2 Navigation
  %ul
    %li ...

- content_for :right do
  %h2 Help
  %p Lorem ipsum dolor sit amet, consectetur adipisicing elit...

%h1 Page Heading
%p ...
```

Junto a los laterales y otros tipos de bloques visibles de contenido, Sugiero hacer un yield del contenido adicional agregado al elemento `HEAD` de su página, como se muestra en el Listado 10.2.

>Listado 10.2 Produciendo contenido adicional de Head

```
!!! 5
%html
  %head
    %meta{ charset: 'utf-8' }
    %title TRW4 Time and Expenses Sample Application
    = csrf_meta_tag
    = stylesheet_link_tag 'application', media: 'all'
    = yield :head
  %body
    = yield
```

>Un yield en el `HEAD` es también una buena técnica para incluir tags `meta` específicos de una página, como los requeridos por Facebook Open Graph.

###10.1.4 Salida condicional

Uno de los idiomas más comunes que usará cuando codifique vistas Rails es la salida de contenido condicional a la vista. La forma más elemental de controlar salidas condicionales es usar la instrucción `if`.
```
- if show_subtitle?
  %h2= article.subtitle
```

Muchas veces usted puede usar la condición `if` en línea para abreviar su código, ya que el `=` de salida no se preocupa si usted lo alimenta con un valor nil. Solo agregue una condición `if` al final de la instrucción:
```
%h2= article.subtitle if show_subtitle?
```

Por supuesto, hay un problema con el ejemplo anterior. La instrucción if en una línea separada eliminará completamente el tag `<h2>` pero el segundo ejemplo en línea no.

Hay un par de formas de tratar con el problema y mantenerlo en una línea. Primero, hay una solución fea que ocasionalmente veo en las aplicaciones Rails, la cual es la única razón por la cual la menciono aqui!
```
= "<h2>#{h(article.subtitle)}</h2>".html_safe if show_subtitle?
```

Una solución más elegante involucra el método helper `content_tag` de Rails, pero admitimos que la solución en una línea es probablemente infereior a la equivalente en dos líneas en este caso.
```
content_tag('h2', article.subtitle) if show_subtitle?
```

Los métodos helper, tanto los incluidos en Rails como `content_tag` como los que puede escribir por usted mismo, son su herramienta principal para construir templates de vistas elegantes. Los helpers serán cubiertos en extenso el en Capítulo 11, "Todo acerca de los Helpers".

###10.1.5 Exposición decente

