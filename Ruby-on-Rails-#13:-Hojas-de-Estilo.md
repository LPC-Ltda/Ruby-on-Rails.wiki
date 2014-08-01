Gema para menejo de _CSS_ es _SASS_ (_Syntactically Awesome Stylesheets_). Es un metalenguaje de hojas de estilo _CSS_, donde se utilizan algunas técnicas de programación orientada al objeto para obtener un código más amplio, fácil de leer y que simplifique la gestión de las mismas. La extensión de estos archivos dentro del ambiente Rails es _.scss_ y están ubicados en la carpeta _/app/assets/stylesheets/_ Por defecto en todos los proyectos viene implementado _SASS_, si acudimos a _Gemfile_ o confirmaremos.

Cada vez que generemos un controlador con sus respectivas vistas, junto con los archivos que genera Rails, dentro de la carpeta stylesheets tendremos un archivo con el nombre del controlador y la extensión _css.scss_.

Más sobre _SASS_ en http://www.sass-lang.com

### Proyecto con CSS

bajamos una plantilla encontrada en:

http://freehtml5templates.com/thinksimple-html5-and-css3-template/

Para incorporar la plantilla en nuestra aplicación debemos modificar el archivo _layouts/application.html.erb_

Una vez bajada la plantilla copiamos los archivos de estilo, javascript e imágenes en los directorios bajo _app/assets_. PROBAR COPIAR CARPETAS COMPLETAS.

copiamos en application.html.erb los códigos html de un la imagen y del menú
(EL MENÚ FUNCIONA SÓLO EN HOME POR AHORA)

> Se insertan todos los códigos propuestos, se hacen pequeñas mejorías como agregar el id="Container" para reducir el tamaño del contenido general. Todo funciona.

### Firebug

Herramienta de software libre para modificar e inspeccionar el _DOM_ (_Document Object Model_), para modificar los _CSS_, _HTML_ y ver los resultados instantáneamente. Más otras opciones como debugear javascript, monitorizar llamadas AJAX, análisis de rendimiento. Es Open Source y Libre. ES PARA MOZILLA FIREFOX!!!

### Bootstrap

Instalé Bootstrap:

[Gemfile]

Integrará la gema usando SASS (podría hacerse usando LESS, su rival)

1.- Bajar los archivos que se dejan en los directorios de _app/assets_.

2.- Agregar en el archivo [Gemfile]: `gem 'bootstrap-sass'`

3.- Correr en el directorio de la aplicación: `bundle install`

4.- Incluir en el archivo application.js la línea: `//=require bootstrap` , antes de la línea: `//=require_tree`

5.- Renombrar `application.css` a `application.css.scss` y agregar el código

[application.css.scss]
```
@import "bootstrap";
body { padding-top: 60px; }
@import "bootstrap-responsive";
```
Con el cual importaremos los estilos necesarios para nuestras plantillas. La segunda instrucción reserva un espacio de 60 pixeles para poder implementar una barra fija en la parte superior.

## Crear Plantilla

Bootstrap utiliza htlm5 por lo cual nuestros documentos deben tener la siguiente apariencia general:

[application.html.erb]
```
<!DOCTYPE html>
<html lang="es">
...
...
</html>
```

Por defecto, Bootstrap utiliza un sistema de cuadrículas de 12 columnas por fila con un ancho fijo adaptativo que dependerá del dispositivo en el cual estamos visualizando, con medidas fijas que van desde 724px, 940, y 1170px. También se puede usar un ancho fluido donde se adapta por el porcentaje disponible. Para su visualización le suele acompañar a la clase la palabra _fluid_.

Hay dos contenedores principales para albergar nuestros elementos: un cuerpo completo y dos cuerpos donde el de la izquierda esta pensado para un menú o para información de links. El primero se denomina _container_ y el segundo _container-fluid_.

[application.html.erb]
```
<body>
 <div class="container">
 ...
 </div>
</body>
```

Cada fila tiene una división de 12 columnas con unos márgenes por defecto entre celda y celda. Para ubicar los elementos se usan las clases _row_ y _spam_.

[application.html.erb]
```
<body>
 <div class="container">
  <!-- Le indicamos que comienza una nueva línea -->
  <div class="row">
   <! Espacio de dos columnas para el logo -->
   <div class="span2">
   ...
   </div>
   
   <! Espacio de seis columnas para e menú principal -->
   <div class="span6 offset3">
   </div>
  </div>
 </div>
</body>
```
* Dos primeras columnas para el logo, _span2_.
* Tres columnas en blanco, _offset3_.
* Seis columnas para el menú, _span6_.

La suma son once, nos queda espacio para dejar a la derecha.

## Menú

Clases para los estilos de un menú.

[Cabecera]
```
<html lang="es"
<head>
 <meta charset="UTF-8">
 <title><%= @titulo ||= "Curso Rails" %><title>
 <%= stylesheet_link_tag "application", :media => "all" %>
 <%= javascript_include_tag "application" %>
</head>
<body>
 <!-- Contenedor -->
 <div class="container">
 
  <!-- Cabecera -->
  <div class="row"

   <!-- Logotipo -->
   <div class="span2">
   <%= link_to image_tag("logo.gif", :size=>"200x200"), {:action=>"index"} %>
   </div>
   <!-- Fin Logo -->

   <div class="span6 offset2">
    <!-- Menú Navegación -->
    <ul class"nav nav-pills">
     <li class="active"><%= link_to "inicio", {:action=>"index"} %></li>
     <li><%= link_to "Quienes Somos?", {:action=>"quienes_somos"} %></li>
     <li><%= link_to "Servicios", {:action=>"servicios"} %></li>
     <li><%= link_to "Contacto", {:action=>"contacto"} %></li>
     <li><%= link_to "Localización", {:action=>"localizacion"} %></li>
    </ul>
   </div>
  <!--  Row Cabecera -->
  </div>
  
  <!-- Intro -->
  <div class="row hero-unit espacio">
   <div class="span4">
    <h3>Curso Ruby on Rails</h3>
    <p>Hugo Chinga</p>
    <p></p>
    <%= button_to "Entrar", {:action=>"index"}, :class=>"btn btn-large btn-primary" %>
   </div>
   <div>
    <%= image_tag "picture.png", :size=>"500x500" %>
   </div>
  </div>
 <!-- Contenedor -->
 </div>
```
Además de las clases introducidas para el color de fondo hero-unit, tenemos una clase personalizada llamada espacio, que hemos incluido en nuestra hoja de estilo y cuya finalidad es aumentar el margen superior a 20 pixeles.

Observando las clases para el botón, con la primera: _btn_, le indicamos que es un botón, de entre todos ellos seleccionamos un estilo larga llamado btn-large y el color azul con btn-primary.

[Secciones]
```
<div class="row">
 <div class="span4">
  <h2>¿Quienes Somos?</h2>
  <p>Lorem ipsum dolor sit ame.</p>
 </div>
 <div class="span4">
  <h2>Localización</h2>
  <p>Lorem ipsum dolor sit ame.</p>
 </div>
 <div class="span4">
  <h2>Servicios</h2>
  <p>Lorem ipsum dolor sit ame.</p>
 </div>
</div>
```
No olvidemos introducir el método yield dentro de un nuevo `<div>` con su respectivo estilo

