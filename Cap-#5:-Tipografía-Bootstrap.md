Bootstrap usa Helvetica Neue, Helvetica, Arial y Sans-serif en su stack de fonts por defecto. Usando la tipografía de Bootstrap usted puede crear encabezados, parrafos, listas y otros elementos inline.

## Encabezados

Los seis encabezados de HTML son estilados en Bootstrap.
```
<h1>I'm Heading1 h1</h1>
<h2>I'm Heading2 h2</h2>
<h3>I'm Heading3 h3</h3>
<h4>I'm Heading4 h4</h4>
<h5>I'm Heading5 h5</h5>
<h6>I'm Heading6 h6</h6>
```

## SUBENCABEZADOS INLINE

Para agregar un sub-encabezado inline a cualquier encabezado, simplemente agregue <small> al rededor de un elemento o agregue la clase **.small** y usted tendrá un texto de menor tamaño en un color luminoso.
```
<h1>I'm Heading1 h1. <small>I'm secondary Heading1 h1</small></h1>
<h2>I'm Heading2 h2. <small>I'm secondary Heading2 h2</small></h2>
<h3>I'm Heading3 h3. <small>I'm secondary Heading3 h3</small></h3>
<h4>I'm Heading4 h4. <small>I'm secondary Heading4 h4</small></h4>
<h5>I'm Heading5 h5. <small>I'm secondary Heading5 h5</small></h5>
<h6>I'm Heading6 h6. <small>I'm secondary Heading6 h6</small></h6>
```

## Cuerpo de texto principal (Lead)

Para agregar énfasis a un párrafo, agregue class="lead". Esto le dará un tamaña amplio de font, un peso luminoso y un peso de línea mas alta.
```
<p class="lead"> .................
</p>
```

## Énfasis

Los tags de énfasis por defecto de HTML tales como <small> (setea el texto a un 85% del tamaño del padre), <strong> enfatiza usando font-weight y <em> emfatiza usando itálizas.

Bootstrap ofrece algunas clases para enfatizar textos:
```
<small>Este texto está dentro de un tag small</small>
<strong>Este texto está dentro de un tag strong</strong>
<em>Este texto está dentro de un tag em</em>
<p class="text-left">Texto alineado a la izquierda.</p>
<p class="text-center">Texto alineado al centro.</p>
<p class="text-right">Texto alineado a la derecha.</p>
<p class="text-muted">Este contenido es muted</p>
<p class="text-primary">Este contenido lleva una clase warning</p>
<p class="text-success">Este contenido lleva una clase success</p>
<p class="text-info">Este contenido lleva una clase info</p>
<p class="text-warning">Este contenido lleva una clase warning</p>
<p class="text-danger">Este contenido lleva una clase danger</p>
```

## Abreviaciones

Los elementos HTML proveen un tratamiento para abreviaciones y acronimos, como WWW o HTTP. Bootstrap maneja los elementos <abbr> con un borde punteado suave abajo y revela el texto completo en over (tan extenso como usted lo ha agregado en el atributo title de <abbr>. Para obtener un tamaño de font livianamente más pequeño agregue .initialism al <abbr>.
```
<abbr title="World Wide Web">WWW</abr><br>
<abbr title="Real Simple Syndication" class="initialism">RSS</abbr>
```

## Direcciones

Usando el tag <address> usted puede desplegar la información de contacto. Ya que <address> usa el por defecto display:block usted necesita usar tags para agregar nuevas líneas.
```
<address>
  <strong>Some Company, Inc.</strong><br>
  007 street<br>
  Some City, State XXXXX<br>
  <abbr title="Phone">P:</abbr> (123) 456-7890
</address>

<address>
  <strong>Full Name</strong><br>
  <a href="mailto:#">mailto@somedomain.com</a>
</address>
```

## Citas

Usted puede usar el tag <blockquote> alrededor de cualquier texto HTML. Otras opciones incluyen, agregar un tag <small> para identificar la fuente de la cita y alineamiento a la derecha para la cita usando la clase .pull-right.
```
<blockquote><p>
Esta es una cita de ejemplo.</p></blockquote>
<blockquote>
Esta es una cita de ejemplo con título de la fuente.<small>Alguien famoso en<cite title="Source Title">Título de la fuente</cite></small></blockquote>
<blockquote class="pull-right">
Esta es una cita alineada a la derecha.<small>Alguien famoso en<cite title="Source Title">Título de la fuente</cite></small></blockquote>
```

## Listas

Bootstrap soporta listas ordenadas, sin orden y listas de definición.
* **Listas ordenadas**: Es una lista ordenada por números consecutivos.
* **Lista sin orden**: Es una lista que no tiene un orden particular y que es tradicionalmente señalada con bullets. Si usted no desea bullets los puede remover usando la clase .list-unstyled. También se puede poner todos los ítems en na sólo línea usando la clase .list-inline.
* **Lista de definición**: En ella cada ítem de la lista contienen dos elementos, <dt> y <dd>, <dt> es el término a definir (definition term), y <dd> es la definición de <dt>.
```
<ol>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ol>

<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>

<ul class="list-unstyled">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>

<ul class="list-inline">
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>

<dl>
  <dt>Concepto 1</dt>
  <dd>Definición 1</dd>
  <dt>Concepto 2</dt>
  <dd>Definición 2</dd>
</dl>

<dl clas="dl-horizontal">
  <dt>Concepto 1</dt>
  <dd>Definición 1</dd>
  <dt>Concepto 2</dt>
  <dd>Definición 2</dd>
</dl>
```