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

De otra forma, si usted está utilizando la sintaxis de atributo estilo HTML, un atributo booleano no debe ser seteado.
```
%input(type="text" required)
```

>
XHTML
Si el formato de Haml es seteado a `:xhtml`, los atributos booleanos serán seteados a sus nombre. Para ilustrar, dado el ejemplo previo, Haml rendereará el sigueinte HTML:
```
<input type="text" required="required" />
```
>

###12.2.3 Clases e IDs

Haml fue diseñado para promover el principio DRY (no repetir código innecesariamente). Como tal, provee una sintaxis abreviada para agregar atributos de clase e ids a un elemento. Esta sintaxis es prestada de CSS, donde los ids son representados por un (#) y las clases por un (.). Ambos signos deben ser puestos inmediatamente después del elemento y antes del hash de atributos.
>Haml
```
#content
  .entry.featured
    %h3.title Haml
    %p.body Lorem Ipsum
```

>HTML
```
<div id='content'>
  <div class='entry featured'>
    <h3 class='title'> Haml</h3>
    <p class='body'>Lorem Ipsum...</p>
  </div>
</div>
```

Como el ejemplo previo muestra, pueden ser especificados múltiples nombres de clase similarmente a CSS al encadenar los nombres de clases con un punto. En un escenario un poco más complicado, las clases estilo CSS abreviado pueden ser combinadas con atributos. Ambos valores se mezclan juntos cuando se compilan hacia HTML.

>Haml
```
%article.featured{ class: @article.visibility }
```

>HTML
```
<article class='feature visible'>...</article>
```

Haml tiene algunos buenos trucos bajo la manga para tratar con clases e ids complejos. Por ejemplo, un arreglo de nombres de clase puede ser automáticamente joineado con un espacio.
>Haml
```
%article{ class: [@article.visibility, @article.category] }
```

>HTML
```
<article class='visible breakingnews'>...</article>
``` 

Un arreglo de ids será joineado con un underscore.

>Haml
```
%article{ id: [@article.category, :article, @article.id] }
```

>HTML
```
<article id='sports_article_1234'>...</article>
```

Note que el arreglo es aplanado y cualquier elemento que evalue como falso o nil será botado automáticamente. Esto le permite hacer trucos muy inteligentes al posible costo de la legibilidad y mentenibilidad.
``` 
%article{ class: [@article.visibility, @article.published_at < 4.hors.ago && 'breakingnews'] }
``` 

En el ejemplo, si el artículo fue publicado hace menos de cuatro horas, entonces `breakingnews` será agregado a una de las clases CSS de el elemento. Mientras estamos en el tema, recuerde que es aconsejable migrar este tipo de lógica dentro de sus clases Ruby. En este ejemplo particular, podemos dar a la class `Article` (una de sus clases presentadoras o decoradoras) un metodo `breakingnews?` en lugar de meter en la línea la lógica del negocio.
```
def breaking?
  published_at < 4.hours.ago
end

%article{ class: [@article.visibility, @article.breaking? && 'breakingnews'] }
```

Si `breaking?` retorna falso, entonces la expresión Ruby cortocicuitea a falso, y Haml ignora ese nombre de clase particular.

###12.2.4 Divs implícitos

