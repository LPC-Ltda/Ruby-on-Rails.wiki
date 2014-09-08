Es muy fácil setear y poenr en marcha Bootstrap.

## Bajando Bootstrap

Usted puede bajar la última versión de Bootstrap en http://getbootstrap.com.

En el sitio hay dos botones:

* Download Bootstrap: clickeando este botón, usted puede bajar una versión precompilada mínima de los CSS, Javascripts y Fonts de Bootstrap, no se incluye documentación ni código original.
* Download Source: clickeando aquí usted obtendrá el último código LESS y Javascript de Bootstrap directamente de GitHub.

Si usted trabaja con el código de Bootstrap sin compilar, necesita compilar los archivos LESS para producir archvios usables de CSS. Para compilar archivos LESS a CSS, oficialmente Bootstrap soporta sólo Recess, que es el hinter CSS de Twitter basado en less.js.

Para un mejor entendimiento y facilidad de uso, usaremos la versión pre-compilada de Bootstrap a través del tutorial. Cómo los archivos son compilados y minimizados usted no tiene que molestarse incluyendo archivos separados para funcionalidades individuales.

## Estructura de archivos

BOOTSTRAP PRECOMPILADO
Al extraer la versión compilada usted debe ver la siguienete extructura de directorios y archivos.
```
bootstrap/
|-- css/
    |-- bootstrap.css
    |-- bootstrap.min.css
    |-- bootstrap.theme.css
    |-- bootstrap.theme.min.css
|-- js/
    |-- bootstrap.js
    |-- bootstrap.min.js
|-- fonts/
    |-- glyphicons-halflings-regular.eot
    |-- glyphicons-halflings-regular.svg
    |-- glyphicons-halflings-regular.ttf
    |-- glyphicons-halflings-regular.wof
```

CÓDIGO FUENTE DE BOOTSTRAP
Si usted baja el código fuente verá la siguiente estructura.
```
|-- less/
|-- js/
|-- fonts/
|-- dist/
    |-- css/
    |-- js/
    |-- fonts/
|-- docs-assets/
|-- examples/
|-- *.html
```

* Los archivos bajo less/, js/ y fonts/ son los códigos fuentes de los CSS, JS y fonts de Bootstrap (respectivamente).
* La carpeta dist/ incluye todas las cosas listadas en la versión precompilada (arriba).
* Los directorios docs-assets/, examples/ y todos los archivos en *.html/ son documentación de Bootstrap.

## Template HTML

Un Template básico de HTML que usa Boostrap luce así:
```
<!Doctype html>
<html>
  <head>
    <title>Bootstrap 101 Template</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Bootsatrap -->
    <link href="css/bootstrap.min.css" rel="stylesheet">

    <!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn,t work if you view the page via file:// -->
    <!-- [if lt IE 9]>
      <script scr="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
      <script scr="https://oss.maxcdn.com/libs/respond.js/1.3.0/respond.min.js"></script>
    <![endif]-->
  </head>
  <body>
    <h1>Hello World!</h1>

    <!-- JQuery (necessary for Boostrap's JavaScripts plugins) -->
    <script src="https://code.jquery.com/jquery.js"></script>
    <!-- Include all compiled plugins (below), or include individual files as needed -->
    <script src="js/bootstrap.min.js"></script>
  </body>
</html>
```

Usted puede ver que los archivos **jquery.js**, **bootstrap.min.js** y **bootstrap.min.css** son incluidos para transformar un HTML normal en un template Bootstrap.

Esta estructura template ya está incluida como parte de la herramienta **Try it**. Por lo tanto en todos los ejemplos (en los capítulos siguientes) de este tutorial usted sólo verá el contenido del elemento body. Una vez que usted clickee la opción **Try it** disponible en la esquina superior derecha del ejemplo, usted verá el código entero.