## Layout del formulario

Bootstrap le provee de los siguientes layouts de formularios:

* Formulario vertical (por defecto)
* Formulario inline
* Formulario horizontal

## FORMULARIO BÁSICO O VERTICAL

Para crear un formulario básico haga lo siguiente:

* Agregue un role form al elemento padre <form>.
* Despliegue etiquetas y controles dentro de un div con la clase form-group. Esto es necesario para un óptimo espaciado.
* Agregue la clase .form-control a todos los elementos <input> textuales, <textarea> y <select>.

```
<form role="form">
  <div class="form-group">
    <label for="name">Name</label>
    <input type="text" class=form-control" id="name" placehold="Enter name">
  </div>
  <div class="form-group">
    <label for="inputfile">File input</label>
    <input type="file" id="inputfile">
    <p class="help-block">Example block level help text here.</p>
  </div>
  <div class="checkbox">
    <label>
    <input type="checkbox"> Check me out
    </label>
  </div>
  <button type="submit" class="btn btn-default">Submit</button>
</form>
```

## FORMULARIO INLINE

Para crear un formulario donde todos los elementos estén inline, alineados a la izquierda y las etiquetas estén también a lo largo, agregue la clase .form-inline al tag <form>.

```
<form class="form-inline" role="form">
  <div class="form-group">
    <label class="sr-only" for="name">Name</label>
    <input type="text" class=form-control" id="name" placehold="Enter name">
  </div>
  <div class="form-group">
    <label class="sr-only" for="inputfile">File input</label>
    <input type="file" id="inputfile">
  </div>
  <div class="checkbox">
    <label>
    <input type="checkbox"> Check me out
    </label>
  </div>
  <button type="submit" class="btn btn-default">Submit</button>
</form>
```

* Por defecto los inputs, selects y textareas tienen un ancho del 100% en Bootstrap. Usted necesita setear un ancho de los controles del form cuando usa el formulario inline.
* Usando la clase .sr-only usted puede ocultar las etiquetas en un formulario inline.

## FORMULARIO HORIZONTAL

En este formulario la linea que limita etiquetas y controles es siempre vertical.

Para crear un formulario horizontal haga lo siguiente:

* Agregue la clase .form-horizontal al elemento <form> padre.
* Despliegue las etiquetas y controles dentro de in <div> con la clase .form-group.
* Agregue la clase .control-label a las etiquetas.

```
<form class="form-horizontal" role="form">
  <div class="form-group">
    <label for="firstname" class="col-sm-2 control-label">First Name</label>
    <div class="col-sm-10">
      <input type="text" class=form-control" id="firstname" placehold="Enter First Name">
    </div>
  </div>
  <div class="form-group">
    <label for="lastname" class="col-sm-2 control-label">Last Name</label>
    <div class="col-sm-10">
      <input type="text" class=form-control" id="lastname" placehold="Enter Last Name">
    </div>
  </div>
  <div class="form-group">
    <div class="col-sm-offset-2 col-sm-10"
      <div class="checkbox">
        <label>
          <input type="checkbox"> Check me out
        </label>
      </div>
    </div>
  </div>
  <div class="form-group">
    <div class="col-sm-offset-2 col-sm-10">
      <button type="submit" class="btn btn-default">Submit</button>
    </div>
  </div>
</form>
```

## Controles de formulario soportados

Bootstrap soporta los controles de formularios nativos comunes: input, textarea, checkbox, radio y select.

## INPUTS

El campo de formulario de texto más común es input, éste es donde los usuarios ingresarán la mayoría de los datos del formulario. Bootstrap ofrece soporte para todos los tipos nativos HTML de ingreso: text, password, datetime, datetime-local, date, month, time, week, number, email, url,search, tel y color. Una adecuada declaración de tipo es necesaria para aplicar adecuadamente el estilo.
```
<form role="form">
  <div class="form-group">
    <label for="name">Label</label>
    <input type="text" class="form-control" placeholder="Text input">
  </div>
</form>
```

## TEXTAREA
```
<form role="form">
  <div class="form-group">
    <label for="name">Text Area</label>
    <textarea class="form-control" rows="3"></textarea>
  </div>
</form>
```

## CHECKBOXES Y RADIOS

