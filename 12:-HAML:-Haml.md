>HAML nos dio una gran forma en la que también se pueden hacer visitas. Se ve un poco críptico al principio, pero no dejes que te inquiete. Una vez has internalizado el significado de %, # y . todo estará bien (y usted ya sabe la mayoría de CSS)... Adicionalmente, no puedo dejar de tener respeto por un canadiense que se las arregla para jurar más de lo que hice durante mi diatriba de vendedor y beber cerveza al mismo tiempo. Un ejemplo perfecto de la diversidad en la comunidad Rails. Una parte muy importante de lo que nos hace espacial. -David hablando acerca de Haml y Hampton Catlin(http://david.heinemeierhansson/arc/2006_09.html)

Haml (http://haml.info) es un motor de templating de HTML "sensible a los espacios en blanco" que usa la indentación para determinar la jerarquía de un documento HTML. Haml fue creado porque su creador. Hampton Catlin, estaba cansado de tener que tipear markup y y deseo que toda la salida de su código estuviera hermosamente formateada. Lo que él inventó fue un nuevo motor de template que removió un montón de ruido repetitivo, tales como las llaves triangulares (de ERb), y terminó con la necesidad de cerrar los bloques y los tags HTML

Amamos Haml es verdaeramente mínimo, permitiéndole al desarrollador focalizarse simplemente en la estructura de la página y no en su contenido. Hoy día es común obtener vistas lógicas de sus templates, pero esa directiva ha sido el principio guía de Haml desde el comienzo. De acuerdo al Ruby Survey del 2012 (http://survey.hamptoncatlin.com/survey/stats) un 36.96% de los Rubistas prefieren Haml sobre ERb, y el 15.84% lo demanda en sus proyectos. Haml es un estándar en varias agencias de profesionales Ruby, tales como Hashrocket, Envy Labs, Remarkable Labs, y Astralis.

En este capítulo cubriremos los fundamentos de Haml, desde la creación de elementos HTML a usar filtros para crear otro tipo de contenido textual embuido en su docuemento.

##12.1 Partamos

Para comenzar a usar el lenguaje de template Haml en luar de ERb en su proyecto, primero agregue la gema `haml-rails` a su archivo `Gamfile` y corra `bundle install`.

```
# Gemfile
gem 'haml-rails'
```

El beneficio de usar `haml-rails` en lugar de sólo `haml` es que agrega soporte para características específicas de Rails. Por ejemplo, cuando usted usa un generador de controller o scaffold, `haml-rails` generará vistas Haml en lugar de usar el ERb de Rails por defecto. La gema `haml-rails` también configura templates Haml para trabajar con el lector de cache de Rails 4 en alto nivel.

##12.2 Lo básico

En este sección, cubriremos cómo crear elementos HTML y atributos usando Haml.

###12.2.1 Creando un elemento

Para crear un elemento HTML en Haml, uno simplemente necesita prefijar con un % el nombre del elemento. El nombre del elemento puede ser un string, permitiéndole usar los elementos recientemente agregados a HTML5, como un `header`.

>Haml
```
%header
```

>HTML
```
<header>content</header>
```

Haml manejará automáticamente la generación de la apertura y cierre del tag para el elemento en la compilación. Esto no sólo hace los templates más concisos y limpios, también elimina errores comunes como olvidar o no cerrar un tag HTML.

###12.2.2 Atributos

Los atributos en Haml son definidos usando dos estilos. El primer estilo involucra la definición de atributos entre llaves ({}). Estas "llaves" de atributos son como los hash de Ruby y son evaluados como tal. La razón de esto es que, las variables locales y la lógica Ruby puede ser usada cuando se definen atributos.
```
%a{ title: @article.title, href: article_path(@article) } Title
```

El segundo estilo sigue la forma más tradicional de definir atributos HTML usando parentesis, no te que los atributos están separados por espacios en blanco y no por comas.
```
%a(title=@article.title href=article_path(@article)) Title
```

>
_Atributos multi-línea_ Los hashes de atributos pueden ser separados en múltiples líneas por legibilidad. Todas las líneas nuevas deben ser ubicadas después de la coma:
```
%a{ title: @article.title,
       href: article_path(@article) } Title
```

**12.2.2.1 Atributos de data**

Introducido en HTML5, los atributos de data nos permiten embuir data personalizada en un elemento HTML prefijando un atributo con `data-`. En lugar de llenar de basura el hash de atributos con múltiples llaves de atributos prefijadas con `data-`, uno puede definir todos sus atributos data en un hash anidado asociado con la clave `:data`, así:

>Haml
```
%article{ data: { author_id: 1 } } Lorem Ipsum...
```

>HTML
```
<article data-author-id='1'> Lorem Ipsum... </article>
```

Note que los underscores son automáticamente reemplazados por guiones. No es lo que usted deseaba, pero usted puede cambiar este comportamiento seteando la opción de configuración Haml `hyphenate_data_attrs` a `false`. (Las opciones de configuración de Haml son cubiertas después en este capítulo).

Es posible también anidar hash de data a más de un nivel para reducir la verborrea cuando los atributos comparten la misma raíz.

>Haml
```
%article{ data: { author: { id: 1, name: "Kevin Wu" } } } Lorem Ipsum...
```

>HTML
```
<article data-author-id='123' data-author-name="Kevin Wu"> Lorem Ipsum... </article>
```

**12.2.2.2 Atributos booleanos**

En HTML, existen ciertos atributos que no tienen un valor asociado como ellos, como un `required`.
```
<input type="text" required>
```

A ellos nos referimos como atributos _booleanos_ en Haml, ya que su valor no importa -sólo si están o no presentes. Para representar estos atributos en la sintaxis de atributos estilo hash, setee el valor del atributo a `true`.
```
%input(type="text", required: true)
```
