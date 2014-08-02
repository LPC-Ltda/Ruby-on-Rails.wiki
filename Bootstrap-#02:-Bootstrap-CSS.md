## Tipografía

Bootstrap usa _Helvetica Neue_, _Helvetica_, _Arial_ y _sans-serif_ en su stack de fonts por defecto. Si por algún motivo esos fonts no están disponibles cae inmediatamente en _sans-serif_. Todas las copias de body tienen el _font-size_ seteado en _14px_, el _line-height_ seteado en _20px_. El tag `<p>` tiene un margen inferior de _10px_, o la mitad del _line-height_.

## Encabezados

Bootstrap tiene los seis encabezados estándar, desde `<h1>` con 36px de alto, hasta el `<h6>` con 12px d alto, (el alto por defecto es 14px). Adicionalmente agrega para cada tipo de encabezado un sub-encabezado directo, simplemente rodee un elemento con `<small>` y obtendrá un texto más pequeño en un color resaltado. En el caso de `<h1>`, el texto small tiene 24px de alto, el texto en normal.

```
h1 small {
 font-size:24px;
  font-weight:normal;
  line-height:1;
  color:#999;
}
```
## Cuerpo de texto principal (Lead Body Copy)

Para agregar algo de énfasis a un párrafo, agregue `class="lead"`. Esto le dará un font grande, con peso iluminado, y un alto de linea grande.

## Énfasis

El tag `<small>`puede ser usado también en el párrafo, lo cual reduce el tamaño del font a un 85%.

## negritas

Usando el tag `<strong>`, le agregaremos font-weight:bold al texto seleccionado.

## Itálicas

Para lograr itálicas ponga su contenido entre tags `<em>`, lo que deriva de la palabra "_emphasis_"

> No se usan los tradicionales `<b>` y `<i>` porque se uso se ha ido limitando a situaciones puntuales.

## Clases de énfasis

Entre el `<strong>` y el `<em>`, Bootstrap ofrece otras clases que pueden ser usadas para enfatizar, pueden ser aplicadas a párrafos o spans.

```
<p class="muted">This content is muted</p>
<p class="text-warning">This content carries a warning class</p>
<p class="text-error">This content carries an error class</p>
<p class="text-info">_This content carries an info class</p>
<p class="text-success">This content carries a success class</p>
<p> This content has <em>emphasis</em>, and can be <strong>bold</strong></p>
```

## Abreviaciones

Se despliega el texto como un tooltip.

```
<abbr title="Real Simple Syndication">RSS</abbr>
```

## Direcciones

Un elemento `<address>` en su página puede ayudar al lector o al motor de búsqueda a localizar una dirección o número telefónico en el texto. Ya que `<address>` despliega el block necesitamos agregar un `<br>` al final de cada línea.

```
<address>
 <strong>O´reilly Media, Inc,</strong><br>
 1005 Gravenstein HWY North<br>
 Sebastopol, CA 95472<br>
 <abbr title="Phone">P:</abbr> <a href="tel:+17078277000">(707) 827-7000</a>
</address>

<address>
 <strong>Jake Spurlock</strong><br>
 <a href="mailto:#">flast@oreily.com</a>
</address>
```

## Bloque de Citas

Rodee el texto entre tags `<blockquote>`, para un mejor resultado encierre cada sub-sección entre `<p>`. Bootstrap pone un borde gris que rodea la cita. Agregue el detalle de la cita entre tags `<small>` y el nombre del detalle entre tags `<cite>`.

```
<blockquote>
 <p> lskdfjñslkfj asdñfksadj fñsldklf sñdlkfj sdñlfjsañdlfksaj dñflkj </p>
 <small> Developer of RSS, <cite title="Source title">Dave Winer</cite> </small>
</blockquote>
```
> Si usted necesita que la cita esté alineada a la derecha agregue pull-right al tag. Adicionalmente a la alineación a la derecha, toda la cita está flotando a la derecha lo cual permite distribuir texto por su lado izquierdo.

## Listas

**Lista sin orden**

> Si se quiere remover los bullets de la lista poner `class="unstyled"` en el tag `<ul>` de apertura.

```
<h3>Favorite Outdoor Activities</h3>
<ul>
 <li>Backpacking in Yosemite</li>
 <li>Hiking in Arches
  <ul>
   <li>Delicate Arch</li>
   <li>Park Avenue</li>
  </ul>
 </li>
</ul>
```
> Para quienes tienen aversión a usar el `<br>` se puede implementar usando listas.

**Lista ordenada**

```
<h3>Self-referential Task List</h3>
<ol>
 <li>Turn off the internet</li>
 <li>Write the book.</li>
 <li>... Profit?</li>
</ol>
```

**Lista de Definiciones**

En esta lista un item no sólo tiene un valor: `<li>`, sino que puede contar con dos: `<dt>` y `<dd>`. 'dt' viene de "Término de Definición" y 'dd' es la definición.

```
<h3>Common Electronics Parts</h3>
<dl>
 <dt>LED</dt>
 <dd>A light-emitting diode (LED) is a semiconductor light source.</dd>
 <dt>Servo</dt>
 <dd>Servos are small, cheap, mass-produced actuators used for radio control and small robotics.</dd>
</dl>
```
Para cambiar el `<dl>`a una posición horizontal, con el `<dt>` a la izquierda del `<dd>`, simplemente agregue `class="dl-horizontal" al tag de apertura.

> Las listas de descripción horizontal pueden truncar términos que son muy largos para la columna de la izquierda. En ocasiones esto significa que automáticamente cambia al modo normal.

## Código

Hay dos formas de desplegar  código con Bootstrap, la primera es el tag `<code>` y la segunta es el tag `<pre>`. Si es un código inline usaremos la primera y si tiene varias líneas, la segunda.

```
<p>Instead of always using divs, in html5, you can use new elements like <code>&lt;section&gt;</code>,
<code>&lt;header&gt;</code>, and <code>&lt;footer&gt;</code>. The html look something like this:</p>
<pre>
 &lt;article&gt;
  &lt;h1&gt;ArticleHeading&lt;/h1&gt;
 &lt;/article&gt;
</pre>
```
> Cuando use `<pre>` o `<code>` asegúrese de utilizar `&lt;` y `&gt;`.

## Tablas

Elementos de tablas soportados por Bootstrap

`<table>` - Elemento envase para desplegar información en forma de tabla en su interior.

`<thead>` - Elemento contenedor del encabezado de una tabla

`<tbody>` - Elemento contenedor para filas de tablas (`<tr>`) en el cuerpo de la tabla.

`<tr>` - Elemento contenedor para un conjunto de celdas de un atabla (`<td>` o `<th>`) que aparecen en una única línea.

`<td>` - Celda de una tabla.

`<th>` - etiqueta para filas o columnas, debe ser usada dentro de un `<thead>`.

`<caption>` - Descripción del contenido de la tabla.

Un ejemplo de tabla sencilla con divisores entre filas:

```
<table class="table">
 <caption>...</caption>
 <thead>
  <tr>
   <th>...</th>
   <th>...</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>...</td>
   <td>...</td>
  </tr>
 </tbody>
</table>
```
## Clases de tablas opcionales

- .table-striped
- .table-bordered
- .table-hover
- .table-condensed

**table-striped** (a rayas)

Esta clase llena línea por medio generando una tabla rayada.

**table-bordered**

Pone una línea de borde en cada elemento y en la tabla completa.

**table-hover**

Este tipo de tabla señala la fila que está actualmente seleccionada.

**table-condensed**

Es una tabla que utiliza menos espacio para desplegarse, una tabla condensada.

## Clases de filas de tablas

- .success - Indica una acción positiva o exitosa - Fondo verde
- .error - Indica una acción peligrosa o negativa - Fondo rojo
- .warning - Indica una advertencia que puede necesitar atención - Fondo Amarillo
- .info - Usada como una alternativa de los estilos por defecto - Fondo Azul

## Formularios 

```
<form>
 <fieldset>
  <legend>Legend</legend>
   <label for="name">Label name</label>
   <input type="text" id="name" placeholder="Type something..."
   <span class="help-block">Example block-level help text here.</span>
   <label class="checkbox" for="checkbox">
    <input type="checkbox" id="checkbox">
   </label>
 </fieldset>
</form>
```
## Layouts opcionales para Formularios

**Formulario de búsqueda**

Define una caja de _input_ con puntas redondeadas y un botón _submit_ en la misma línea.
```
<form class="form-search"
 <input type="text" class="input-medium search-query">
 <button type="submit" class="btn">Search</button>
</form>
```
**Formulario en linea**

Campos hacia el lado

```
<form class="form-inline">
 <input type="text" class="input-small" placeholder="Email">
 <input type="password" class="input-small" placeholder="Password">
 <label class="checkbox">
  <input type="checkbox"> Remember me
 </label>
 <button type="submit" class="btn">Search</button>
</form>
```

**Formulario horizontal**














