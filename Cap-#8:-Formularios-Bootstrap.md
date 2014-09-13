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

Checkboxes y radio buttons son ideales cuando usted necesita que los usuarios elijan desde una lista de opciones presentes.

* Use checkboxes si el usuario puede elegir más de una opción.
* Use radio buttons si el usuario puede elegir sólo una opción.
* Use .checkbox-inline o .radio-inline para que los controles aparezcan en una sólo línea.

```
<label for="name">Example of Default Checkbox and radio buttons</label>
<div class="checkbox">
  <label><input type="checkbox" value="">Option 1</label>
</div>
<div class="checkbox">
  <label><input type="checkbox" value="">Option 2</label>
</div>

<div class="radio">
  <label>
    <input type="radio" name="optionsRadios" id="optionsRadios1", value="Option1" checked> Option 1
  </label>
</div>
<div class="radio">
  <label>
    <input type="radio" name="optionsRadios" id="optionsRadios2", value="Option2"> Option 2 - selecting it will deselect option 1
  </label>
</div>

<label for="name">Example of Inline Checkbox and radio buttons </label>
<div>
  <label class="checkbox-inline">
    <input type="checkbox" id="inlineCheckbox1" value="option1" >Option 1
  </label>
  <label class="checkbox-inline">
    <input type="checkbox" id="inlineCheckbox2" value="option2" >Option 2
  </label>
  <label class="checkbox-inline">
    <input type="checkbox" id="inlineCheckbox3" value="option3" >Option 3
  </label>
  <label class="checkbox-inline">
    <input type="radio" name="optionsRadiosinline" id="optionsRadios3" value="option1" checked>Option 1
  </label>
  <label class="checkbox-inline">
    <input type="radio" name="optionsRadiosinline" id="optionsRadios4" value="option2" checked>Option 2
  </label>
</div>

```

## SELECTS

Un select es usado cuando usted desea entregarle al usuario multiples opciones, pero por defecto sólo una.

* Use <select> para listas las opciones con las cuales el usuario es familiar.
* Use multiple="multiple" para permitirle al usuario seleccionar más de una opción.

```
<form role="form">
  <div class="form-group">
    <label for="name">Select list</label>
    <select class="form-control">
      <option>1</option>
      <option>2</option>
      <option>3</option>
      <option>4</option>
      <option>5</option>
    </select>

    <label for="name">Mltiple Select list</label>
    <select multiple class="form-control">
      <option>1</option>
      <option>2</option>
      <option>3</option>
      <option>4</option>
      <option>5</option>
    </select>
  </div>
</form>
```

## Control Static

Use la clase .form-control-static en un <p>, cuando usted necesite poner texto plano a continuación de una etiqueta dentro de un form horizontal.
```
<form class="form-horizontal" role="form">
  <div class="form-group">
    <label class="col-sm-2 control-label">Email</label>
    <div class="col-sm-10">
      <p class="form-control-static">email@example.com</p>
    </div>
  </div>
  <div class="form-group">
    <label for="inputPassword" class="col-sm-2 control-label">Password</label>
    <div class="col-sm-10">
      <input type="password" class="form-control" id="inputPassword" placeholder="Password">
    </div>
  </div>
</form>
```

## Estados de control de formulario

Adicionalmente al estado :focus (un usuario hace click en el input o llega a él a traves del tab), Bootstrap ofrece estilos para inputs deshabilitados y clases para la validación del formulario.

**INPUT FOCUS**

Cuando un input recibe :focus se remueve el outline y se aplica el box-shadow.

**DISABLED INPUT**

Si usted necesita deshabilitar un input, simplemente agregue el atributo disabled el cual no sólo lo deshabilitará sino que cambiará su estilo y el cursor cuando esté sobre el elemento.

**DISABLED FIELDSET**

Agregue el atributo disabled al elemento <fieldset> para deshabilitar todos los controles dentro de él.

**ESTADOS DE VALIDACIÓN**

Bootstrap incluye estilos de validación para mensajes de error, warning y success. Para usarlos sólo aplique la clase apropiada (.has-warning, .has-error o .has-success) en el elemento padre.
```
<form class="form-horizontal" role="form">
  <div class="form-group">
    <label class="col-sm-2 control-label">Focused</label>
    <div class="col-sm-10">
      <input class="form-control" id="foxusedInput" type="text" value="This is focused...">
    </div>
  </div>

  <div class="form-group">
    <label for="inputPassword" class="col-sm-2 control-label">Disabled</label>
    <div class="col-sm-10">
      <input class="form-control" id="disabledInput" type="text" placeholder="Disabled input here..." disabled>
    </div>
  </div>

  <fieldset disabled>
    <div class="form-group">
      <label for="disabledTextInput" class="col-sm-2 control-label">Disabled input (Fieldset disabled)</label>
      <div class="col-sm-10">
        <input type="text" id="disabledTextInput" class="form-control" placeholder="Disabled input">
      </div>
    </div>
    <div class="form-group">
      <label for="disabledSelect" class="col-sm-2 control-label">Disabled select menu (fieldset disabled)</label>
      <div class="col-sm-10">
        <select id="disabledSelect" class="form-control"><option>Disabled select</option></select>
      </div>
    </div>
  </fieldset>

  <div class="form-group has-success">
    <label class="col-sm-2 control-label" for="inputSuccess">Input with success</label>
    <div class="col-sm-10">
      <input type="text" class="form-control" id="inputSuccess">
    </div>
  </div>

  <div class="form-group has-warning">
    <label class="col-sm-2 control-label" for="inputWarning">Input with warning</label>
    <div class="col-sm-10">
      <input type="text" class="form-control" id="inputWarning">
    </div>
  </div>

  <div class="form-group has-error">
    <label class="col-sm-2 control-label" for="inputError">Input with error</label>
    <div class="col-sm-10">
      <input type="text" class="form-control" id="inputError">
    </div>
  </div>

</form>
```

## Dimensionando controles del formulario

Usted puede setear el peso y el ancho de los formularios usando clases como .input-lg y -col-lg-* respectivamente:
```
<form role=form">
  <div class="form-group">
    <input class="form-control input-lg" type="text" placeholder=".input-lg">
  </div>

  <div class="form-group">
    <input class="form-control" type="text" placeholder="Default input">
  </div>

  <div class="form-group">
    <input class="form-control input-sm" type="text" placeholder=".input-sm">
  </div>

  <div class="form-group">
  </div>

  <div class="form-group">
    <select class="form-control input-lg"><option value="">.input-lg</option></select>
  </div>

  <div class="form-group">
    <select class="form-control"><option value="">Default select</option></select>
  </div>

  <div class="form-group">
    <select class="form-control input-sm"><option value="">.input-sm</option></select>
  </div>

  <div class="row">
    <div class="col-lg-2">
      <input type="text" class="form-control" placeholder=".col-lg-2">
    </div>

    <div class="col-lg-3">
      <input type="text" class="form-control" placeholder=".col-lg-3">
    </div>

    <div class="col-lg-4">
      <input type="text" class="form-control" placeholder=".col-lg-4">
    </div>
  </div>
</form>
```

## Texto ayuda

Los controles del formulario de Bootstrap pueden tener ayuda a nivel de block que fluye con el input. Para agregar agregar un bloque de contenido a todo el ancho use .help-block después del <input>.
```
<form role="form">
  <span>Example of Help text</span>
  <input class="form-control" type="text" placeholder="">
  <span class="help-block">A longer block of help text that breaks onto a new line and may extend beyond one line.</span>
</form>
```
