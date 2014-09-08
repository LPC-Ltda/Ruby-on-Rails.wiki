## Que es una Grilla?

Según Wikipedia:
> En diseño gráfico, una grilla es una estructura (usualmente en dos dimensiones) hecha de una serie de líneas rectas (verticales y horizontales) que se intersectan, usadas para estructurar el contenido. Es ampliamente usada para diseñar layouts y estructura de contenidos en diseño impreso: En el diseño web, es un método muy efectivo y consistente de crear un layout rápidamente utilizando HTML y CSS.

## Qué es el sistema de grillas de Bootstrap?

Según la documentación oficial de Bootstrap:

> Bootstrap incluye un sistema de grilla sensible, "mobile first fluid" que escala en 12 columnas en la medida que el dispositivo o el tamaño del despliegue (viewport) aumenta. Esto incluye clases pre-definidas para opciones simples de layout, así como una poderoza mezcla para generar layouts más semánticos.

Bootstrap es mobile-first en el sentido que el código de Bootstrap ahora se enfoca inicialmente en pantallas pequeñas como moviles, tablets, y entonces se expande a pantallas grandes como laptopt y descktops.

ESTRATEGIA MOBILE FIRST
CONTENIDO

* Determine que es más importante

LAYOUT

* Diseñe para anchos pequeños primero.
* La base CSS se dirige a dispositivos móviles primero; consultas de media se dirigen a tablets, desktops.

AMPLIACIÓN PROGRESIVA

* Agregue elementos en la medida que la pantalla crezca.

## Trabajando con el sistema de grilla de Bootstrap

El sistema de grilla es usado para crear el layout de la página a través de una serie de filas y columnas que albergan su contenido. El sistema trabaja así:
* Las filas (rows) deben estar dentro de una clase .conteiner para un alineamiento y padding apropiado.
* Use filas (rows) para crear grupos horizontales de columnas.
* El contenido debe ser puesto en columnas, y sólo columnas pueden ser los hijos inmediato de una fila.
* Hay clases predefinidas como .row y .col-xs-4 disponibles para rápidamente construir el layout de la grilla. Los mixins LESS pueden ser usados para layouts más semánticos.
* Las columnas crean canales (saltos entre el contenido de las columnas) via padding. Ese padding es desplazado en la primera y última columna via margenes negativos en .rows.
* Las columnas de la grilla son creadas especificando columnas (de un total de 12) que usted desea ocupar. Por ejemplo tres columnas iguales deben usar tres .col-xs-4.

## Consulta de Media

Consulta de Media es un termino elegante para "conditional CSS rule". Esta simplemente aplica algún CSS basado en que cierta condición sea verdadera. SI esa condición es cierta, el estilo se aplica.

las consultas de media en Bootstrap le permiten moverse, mostrar y ocultar contenido basados en el tamaño en que se despliega. Las siguientes consultas de media se utilizan en archivos LESS para crear los puntos de quiebre claves en el sistema de grilla de Bootstrap.

```
/* Extra small devices (phones, less than 768px) */
/* No media query since this is the default in Bootstrap */

/* Small devices (tablets, 768px and up) */
@media (min-width: @screen-sm-min) {...}

/* Medium devices (desktop, 992px and up) */
@media (min-width: @screen-md-min) {...}

/* Large devices (large desktop, 1200px and up) */
@media (min-width: @screen-lg-min) {...}
``` 

Ocasionalmente estos son expandidos para incluir un max-width para limitar CSS a un conjunto menor de dispositivos.
```
@media (max-width: @screen-xs-max) {...}
@media (min-width: @screen-sm-min) and (max-width: @screen-sm-max) {...}
@media (min-width: @screen-md-min) and (max-width: @screen-md-max) {...}
@media (min-width: @screen-lg-min) {...}
```

Las consultas de Media tienen dos partes, una especificación de dispositivo y luego una regla de tamaño.

Consideremos la siguiente línea:
```
@media (min-width: @screen-sm-min) and (max-width: @screen-sm-max) {...}
```

Para todos los dispositivos no importa que tipo con `min-width: @screen-sm-min` si el ancho de la pantalla es menor que `@screen-sm-max` entonces haga ...,

## Opciones de grilla

La siguiente tabla resume los aspectos de cómo el sistema de grilla de Bootstrap trabaja con distintos dispositivos.

TABLA

ESTRUCTURA BÁSICA DE LA GRILLA

```
<div class="container">
  <div clas="row">
    <div class="col-*-*"></div>
    <div class="col-*-*"></div>
  </div>
  <div class="row">... </div>
</div>
<div class="container">...
```

**Ejemplo: Stacked-to-horizontal**

Dos columnas, dos parrafos por columna.

```
<div class="container">
  <h1>Hello World!</h1>

  <div class="row">
    <div class="col-md-6" style="background-color: #dedef8; box-shadow: inset 1px -1px 1px #444, inset -1px 1px 1px #444;">
      <p> ................
      </p>
      <p>.................
      </p>
    </div>
    <div class="col-md-6" style="background-color: #dedef8; box-shadow: inset 1px -1px 1px #444, inset -1px 1px 1px #444;">
      <p> ................
      </p>
      <p>.................
      </p>
    </div>
  </div>
</div>
```

Detalles

* El elemento `<div class="container">... </div>` es agregado para garantizar un centrado apropiado y el ancho máximo para el layout.
* Una vez que el contenedor es agregado, tenemos que pensar en términos de filas. Agregue `<div class="row">...</div>`, y columnas `<div class="col-md-6"></div>` dentro de las filas.
* Cada fila en la grilla contiene 12 unidades y usted puede definir el tamaño deseado de sus columnas usando estas unidades.

**Ejemplo: Dispositivos medianos y grandes**

```
<div class="col-md-6">....</div>
<div class="col-md-6">....</div>
```

Pero en un diseño más largo puede ser mejor una proporción 33%/66%.
```
<div class="col-md-6 col-lg-4">....</div>
<div class="col-md-6 col-lg-8">....</div>
```

**Ejemplo: Móviles, Tablets, Desktops**
```
<div class="col-sm-3 col-md-6 col-lg-4">....</div>
<div class="col-sm-9 col-md-6 col-lg-8">....</div>
```

## Reseteo de comlumnas sensible

Con los cuatro niveles de grilla disponible usted tendrá que lidear con temas donde, en ciertos puntos de quiebre, no quedará del todo claro si una de sus columnas es más alta que otra. Para reparar esto, use una combinación de la clase .clearfix y las clases sensibles somo se muestra en el siguiente ejemplo:

```
<div class="container">
  <h1>Hello World!</h1>

  <div class="row">
    <div class="col-xs-6 col-sm-3">
      <p> ................
      </p>
      <p>.................
      </p>
    </div>
    <div class="col-xs-6 col-sm-3">
      <p> ................
      </p>
      <p>.................
      </p>
    </div>

    <div class="clearfix visible-xs"></div>

    <div class="col-xs-6 col-sm-3">
      <p> ................
      </p>
      <p>.................
      </p>
    </div>
    <div class="col-xs-6 col-sm-3">
      <p> ................
      </p>
      <p>.................
      </p>
    </div>
  </div>
</div>
```

## Desplazamiento de columnas

El desplazamiento es una característica útil para layout más especializado. Ellos pueden ser usados para poner columnas más espaciadamente. Las clases .col-xs=* no soportan desplazamientos, pero es fácil replicarlos usando celdas vacías.

Para usar desplazamientos en los despliegues grandes, use las clases .col-md-offset. Estas clases incrementan el margen izquierdo de una columna.

En el siguiente ejemplo se centra una columna usando un desplazamiento:
```
<div class="container">
  <h1>Hello, World!</h1>

  <div class="row">
    <div class="col-xs-6 col-md-offset-3" style="background-color: #dedef8; box-shadow: inset .....>
    <p>.............
    </p>
  </div>
</div>
```

## Columnas anidadas

Para anidar su contenido con la grilla por defecto, agregue una .row nueva y defina columnas .col-md-* dentro de una columna .col-md-* existente. Las filas anidadas pueden incluir un conjunto de columnas que sumen 12.

## Ordenamiento de columnas

Otra característica simpática del sistema de grilla de Bootstrap es que usted puede fácilmente escribir las columnas en un orden y mostrarlas en otro. Usted puede cambiar facilmente el orden con las clases modificadoras .col-md-push-* y .col-md-pull-*.

```
<div class="col-md-4 col-md-push-8">...</div>
<div class="col-md-8 col-md-pull-4">...</div>
``` 