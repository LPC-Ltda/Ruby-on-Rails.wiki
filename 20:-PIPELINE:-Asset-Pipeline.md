>No es suficiente con resolver los problemas; tenemos que tener el placer de hacerlo. -DHH, RailsConf 2011 keynote

El Asset Pipeline es una de esas características mágicas que hace fácil la vida de los desarrolladores una vez que usted la maneja, usted nunca deseará volver atrás. También mejora significativamente el rendimiento percibido de su aplicación y reducirá la carga del servidor de aplicaciones. Es una gran victoria para Rails en general, sin embargo, podría hacer que usted desea rasgar su pelo hacia fuera y cambiar a Django hasta que usted comprenda como funciona. Persevere! Le prometemos que la curva de aprendizaje vale la pena. De acuerdo a David, el Asset Pipeline fue su elemento favorito de la versión 3.1.

"Espere," usted podría preguntar, "que es un asset?"

Es simple: por asset entendemos imágenes, JavaScript, CSS, y otros archivos estáticos que necesitamos con el fin de renderear apropiadamente nuestras páginas.

La aplicaciones web construidas con la versiones anteriores de Rails compartían problemas comunes con el manejo de assets estáticos. Antes del Asset Pipeline, usted sólo vaciaba todos sus archivos JavaScript dentro del directorio `public/javascripts`, todos sus archivos CSS dentro de `public/stylesheets` y sus archivos de imágenes dentro de `public/images` sin una estructura. Después, usted puede cargar todos sus archivos JavaScript dentro de sus templates usando el helper `<%= javascript_include_tag :all %>`. Lo que ignora completamente los archivos en los subdirectorios de `public/javascripts`, así que si usted busca organizar sus assets dentro de subdirectorios, tiene que cargarlos manualmente dentro de sus layouts. Que desastre!

Hay otros inconvenientes también. Por ejemplo, si usted busca cargar el archivo en un cierto orden, tiene que reemplazar la directiva `:all` con una lista de "includes" mantenida manualmente en el orden exacto que usted necesita. Cuando usted busca usar una librería que viene con archivos JavaScript y CSS (por ejemplo Twitter Bootstrap), usted tiene que copiar esos archivos dentro del directorio public y ponerlo bajo el control de fuentes para que ellos estén disponibles para las aplicaciones que corren. Peor, usted tiene que leer el archivo readme cuidadosamente para deducir que archivos necesita exactamente copiar y en cual orden exacto tienen que cargarse. No es gracioso.

##20.1 Asset Pipeline

