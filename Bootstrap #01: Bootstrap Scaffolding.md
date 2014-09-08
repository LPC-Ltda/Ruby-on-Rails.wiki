Bootstrap es un producto open source de Mark Otto y Jacob Thornton, quienes lo lanzaron cuando eran empleados de Twitter.

http://getbootstrap.com

Estructura de Archivos de Bootstrap

```
bootstrap
  |- css/
    |- bootstrap.css
    |- bootstrap.min.css
  |-js/
    |- bootstrap.js
    |- bootstrap.min.js
  |-img/
    |- glyphicons-halflings.png
    |- glyphicons-halflings-white.png
  |- README.md
```
Por simplicidad agregue los directorios a la raíz del proyecto. Use la versión descomprimida mientras desarrolla y la cambia a la comprimida al momento de pasar la aplicación a producción.

## Template HTML básico

Normalmente un proyecto web luce así:

```
<!DOCTYPE html>
<html>
 <head>
  <title>Bootstrap 101 Template</title>
 </head>
 <body>
  <h1>Hello, world!</h1>
 </body>
</html>
```
Para usar Bootstrap debemos incluir un par de líneas:

```
<!DOCTYPE html>
<html>
 <head>
  <title>Bootstrap 101 Template</title>
  <link href="css/bootstrap.min.css" rel="stylesheet">
 </head>
 <body>
  <h1>Hello, world!</h1>
  <script src="js/bootstrap.min.js"></script>
 </body>
</html>
```

## Estilos globales

_Bootstrap 2.0_ usa _Normalize.css_ (http://necolas.github.com/normalize.css/), un proyecto de Nicolas Gallagher que es parte de _HTML Boilerplate_ (http://html5boilerplate.com). Este está incluido en el archivo _bootstrap.css_.

En particular, los siguientes estilos por defecto tienen un tratamiento especial en tipografías y links.

* Los márgenes (_margin_) han sido removido del cuerpo, y el contenido puede ser ajustado a los bordes de la ventana del browser.
* _background-color: white_, es aplicado al cuerpo.
* Bootstrap está usando los atributos _@baseFontFamily_, _@baseFontSize_, y _@baseLineHeight_ como nuestra base tipográfica.
* Bootstrap setea el color global de un link via _@linkColor_ y aplica el subrayado a un link sólo si está en _:over_.

> Recuerde que los colores se pueden cambiar los _globals_ de cualquiera de los archivos _.less_. Para hacer esto modifique el archivo _scaffolding.less_ o sobre-escriba los colores en su propia hoja de estilos.

## Sistema de Cuadrícula por defecto

La cuadrícula por defecto de Bootstrap utiliza 12 columnas, hechas para un contenedor de 940px de ancho sin la característica sensible (responsive) habilitada. Si agregamos el archivo CSS sensible, la cuadrícula se adapta a 724px o 1170px de ancho, dependiendo de su dispositivo de visualización. Bajo 767px, como en el caso de tablets o teléfonos, las columnas se convierten en fluidas y se apilan verticalmente.

En el ancho por defecto, cada columna es de 60px con un desplazamiento de 20px a la izquierda.

## Cuadrícula HTML básica

Para crear un _layout_ simple, hay que crear un contenedor con `<div>` que tenga la clase _row_ y agregar la cantidad apropiada de columnas _span_.

```
<div class="row">
 <div class="span8">...</div>
 <div class="span4">...</div>
</div>
```
## Columnas Desplazadas (_offset_)

Usted puede mover las columnas hacia la derecha usando la clase _offset_.

```
<div class="row">
 <div class="span2">...</div>
 <div class="span7 offset2">...</div>
</div>
```
## Columnas anidadas

```
<div class="row">
 <div class="span9">
  Nivel de una columna
  <div class="row">
   <div class="span6">Nivel 2</div>
   <div class="span3">Nivel 2</div>
  </div>
 </div>
</div>
```
## Sistema de Cuadrícula fluida

El sistema de cuadrícula fluida utiliza porcentajes en lugar de pixeles para definir el ancho de las columnas, cada _row_ inicializa la cantidad de columnas en 12. Por ejemplo si usted está dentro de un _span8_ puede generar dentro de él dos _span6_ en lugar de dos _span4_.

```
<div class="row-fluid">
 <div class="span8">
  Nivel de una columna
  <div class="row">
   <div class="span6">Nivel 2</div>
   <div class="span6">Nivel 2</div>
  </div>
 </div>
</div>
```

## Layout Contenedor (_container_)

Para agregar un layout de ancho fijo centrado en su página, simplemente ponga el contenido dentro de un `<div class="container">...</div>`. Si a usted le gustaría usar un layout fluid y poner todo en un contenedor use `<div class="container-fluid">...</div>`.

## Diseño Sensible (responsive)

Para habilitar las características sensibles de Bootstrap, usted necesita agregar un tag `<meta>` en el `<head>`de su página web. Si usted no ha bajado el fuente compilado, necesitará agregar agregar el archivo responsive CSS.

```
<!DOCTYPE html>
<html>
 <head>
  <title>Mi asombroso sitio Bootstrap!</title>
  <meta name="viewport" content="width=device-width", initial-scale=1.0">
  <link href="/css/bootstrap.css" rel="stylesheet">
  <link href="/css/bootstrap-responsive.css" rel="stylesheet">
 </head>
```
> Si usted comienza y le parece que las características sensibles no están funcionando, asegúrese de que el tag haya sido incluido.

## Que es diseño sensible?

El diseño sensible es un método que toma todo el contenido existente en una página y lo optimiza para el dispositivo en el que será visto. Bootstrap puede optimizar el contenido usando una combinación de proporciones y anchos, pero la mayoría depende de las propiedades _min-width_ y _max-width_.

En el núcleo, Bootstrap soporta cinco diferentes layouts, cada uno confiando en las consultas de medios de CSS. El layout más ancho tiene 70px, contrastado con los 60px del normal. El layout tablet tiene columnas de 42px de ancho, cuando es menor que eso se activa el comportamiento fluido poniendo cada columna en el ancho del dispositivo, apilándolas verticalmente.

TABLA EN EL LIBRO

Para agregar una CSS optimizada basada en la consulta de medios, usted puede incluir todas las reglas en un archivo CSS usando las consultas de medio que mostramos abajo, o usar un archivo CSS completamente diferente:

```
/* Large desktop */
@media (min-width: 1200px) {...}

/* Portrait tablet to ladscape and desktop */
@media (min-width: 768px) and (max-width: 979px) {...}

/* Landscape phone to portrait tablet */
@media (max-width: 767px) {...}

/* Landscape phones and down */
@media (max-width: 480px) {...}
```

Para sitios grandes, usted puede desear dividir cada consulta de medio en un archivo CSS separado. En el archivo HTML usted puede llamarlo usando el tag `<link>` en el _head_ de su documento. Esto es útil para mantener el tamaño de los archivos pequeño, pero los request HTTP crecen potencialmente si el sitio es sensible. Si usted esta usando LESS para compilar los CSS, usted puede tenerlos todos procesados en un sólo archivo.

```
<link rel="stylesheet" href="base.css" />
<link rel="stylesheet" media="(min-width: 1200px)" href="large.css" />
<link rel="stylesheet" media="(min-width: 768px) and (max-width: 979px)" href="tablet.css" />
<link rel="stylesheet" media="(max-width: 767px)" href="tablet.css" />
<link rel="stylesheet" media="(max-width: 480px)" href="phone.css" />
```
## Clases Helpers

Bootstrap tiene helpers para para hacer diseño sensible. Quizá usted tiene un encabezado maravilloso en el layout principal pero no quiere mostrarlo en un teléfono, para eso debe usar la clase .hidden-phone para ocultar el elemento para el encabezado.

```
.visible-phone
.visible-tablet
.visible-desktop
.hidden-phone
.hidden-tablet
.hidden-desktop
```

Hay dos caminos, muchos promueven partir con el teléfono y desde ahí avanzar hacia el desktop. Bootstrap promueve lo opuesto. Si usted busca un framework exclusivo para móviles Bootstrap es aún un buen recurso.



