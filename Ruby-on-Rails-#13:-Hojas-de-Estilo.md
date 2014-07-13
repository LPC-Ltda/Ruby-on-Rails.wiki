Gema para menejo de CSS es SASS (Syntactically Awesome Stylesheets). Es un metalenguaje de hojas de estilo CSS, donde se utilizan algunas técnicas de programación orientada al objeto para obtener un código más amplio, fácil de leer y que simplifique la gestión de las mismas. La extensión de estos archivos dentro del ambiente Rails es .scss y están ubicados en la carpeta /app/assets/stylesheets/ Por defecto en todos los proyectos viene implementado SASS, si acudimos a Gemfile o confirmaremos.

Cada vez que generemos un controlador con sus respectivas vistas, junto con los archivos que genera Rails, dentro de la carpeta stylesheets tendremos un archivo con el nombre del controlador y la extensión css.scss.

Más sobre SASS en http://www.sass-lang.com

### Proyecto con CSS

bajamos una plantilla encontrada en:

http://freehtml5templates.com/thinksimple-html5-and-css3-template/

Para incorporar la plantilla en nuestra aplicación debemos modificar el archivo layouts/application.html.erb

Una vez bajada la plantilla copiamos los archivos de estilo, javascript e imágenes en los directorios bajo app/assets.

copiamos en application.html.erb los códigos html de un la imagen y del menú
(EL MENÚ FUNCIONA SÓLO EN HOME POR AHORA)

Se insertan todos los códigos propuestos, se hacen pequeñas mejorías como agregar el id="Container" para reducir el tamaño del contenido general. Todo funciona.

### Firebug

Herramienta de software libre para modificar e inspeccionar el DOM (Document Object Model), para modificar los CSS, HTML y ver los resultados instantáneamente. Más otras opciones como debugear javascript, monitorizar llamadas AJAX, análisis de rendimiento. Es Open Source y Libre. ES PARA MOZILLA FIREFOX!!!

### Bootstrap

Instalé Bootstrap:

1.- Bajar los archivos que se dejan en los directorios de app/assets.
2.- Agregar en el archivo Gemfile: gem 'bootstrap-sass'
3.- Correr en el directorio de la aplicación: bundle install
4.- Incluir en el archivo application.js la línea: //=require bootstrap , antes de la línea: //=require_tree
5.- Renombrar application.css a application.css.scss y agregar el código

@import "bootstrap";
body { padding-top: 60px; }
@import "bootstrap-responsive";



