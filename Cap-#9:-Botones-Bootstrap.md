Las clases de Bootstrap para botones son las siguientes:

* **btn** : botón estándar por defecto
* **btn-primary** : provee un peso visual extra e identifica la acción primaria en un conjunto de botones.
* **btn-success** : indica una acción exitosa o positiva.
* **btn-info** : botón contextual para botónes de alerta.
* **btn-warning** : indica que esta acción debe ser tomada con precaución.
* **btn-danger** : indica un acción peligrosa o potencialmente negativa.
* **btn-link** : Desenfatiza un botón para que parezca un link pero manteniendo el comportamiento de botón.

```
<!-- Standard button -->
<button type="button" class="btn btn-default">Default Button</button>
<button type="button" class="btn btn-primary">Primary Button</button>
<button type="button" class="btn btn-success">Success Button</button>
<button type="button" class="btn btn-info">Info Button</button>
<button type="button" class="btn btn-warning">Warning Button</button>
<button type="button" class="btn btn-danger">Danger Button</button>
<button type="button" class="btn btn-link">Link Button</button>
```

## Tamaño del botón

Las siguientes son las clases para dar tamaño a los botones:

* **.btn-lg** : large 
* **.btn-sm** : small
* **.btn-xs** : extra small
* **.btn-block** : botón a nivel de block, toma el ancho del padre.

```
<p>
  <button type="button" class="btn btn-primary btn-lg">Large Primary button</button>
  <button type="button" class="btn btn-default btn-lg">Large button</button>
</p>

<p>
  <button type="button" class="btn btn-primary">Default Size Primary button</button>
  <button type="button" class="btn btn-default">Default Size button</button>
</p>

<p>
  <button type="button" class="btn btn-primary btn-sm">Small Primary button</button>
  <button type="button" class="btn btn-default btn-sm">Small button</button>
</p>

<p>
  <button type="button" class="btn btn-primary btn-xs">Extra Small Primary button</button>
  <button type="button" class="btn btn-default btn-xs">Extra Small button</button>
</p>

<p>
  <button type="button" class="btn btn-primary btn-lg btn-block">Block Level Primary button</button>
  <button type="button" class="btn btn-default btn-xs btn-block">Block Level button</button>
</p>
```

## Estado del Botón

## ESTADO ACTIVO

El botón aparecerá presionado (con un fondo oscuro, borde oscuro y sombra interna) cuando se active. Tanto <button> como <a> usan la clase para señalar que están activos.

```
<p>
  <button type="button" class="btn btn-default btn-lg">Default Button</button>
  <button type="button" class="btn btn-default btn-lg active">Active Button</button>
</p>

<p>
  <button type="button" class="btn btn-primary btn-lg">Primary Button</button>
  <button type="button" class="btn btn-primary btn-lg active">Active Primary Button</button>
</p>

<p>
  <a href="#" class="btn btn-default btn-lg" role="button">Link</a>
  <a href="#" class="btn btn-default btn-lg active" role="button">Active Link</a>
</p>

<p>
  <a href="#" class="btn btn-primary btn-lg" role="button">Primary Link</a>
  <a href="#" class="btn btn-primary btn-lg active" role="button">Active Primary Link</a>
</p>
```

## ESTADO DESHABILITADO

<button> usa un atributo y <a> usa una clase.

```
<p>
  <button type="button" class="btn btn-default btn-lg">Default Button</button>
  <button type="button" class="btn btn-default btn-lg" disabled="disabled">Disabled Button</button>
</p>

<p>
  <button type="button" class="btn btn-primary btn-lg">Primary Button</button>
  <button type="button" class="btn btn-primary btn-lg" disabled="disabled">Disebled Primary Button</button>
</p>

<p>
  <a href="#" class="btn btn-default btn-lg" role="button">Link</a>
  <a href="#" class="btn btn-default btn-lg disabled" role="button">Disabled Link</a>
</p>

<p>
  <a href="#" class="btn btn-primary btn-lg" role="button">Primary Link</a>
  <a href="#" class="btn btn-primary btn-lg disabled" role="button">Disabled Primary Link</a>
</p>
```

## Tags de Botones

Usted puede usar clases de botones con los elementos <a>, <button> o <input>. Pero es recomendable que los use con <button> para evitar inconsistencias entre browsers.
```
<a class="btn btn-default" href="#" role="button">Link</a>
<button class="btn btn-default" type="submit">Button</button>
<input class="btn btn-default" type="button" value="Input">
<input class="btn btn-default" type="submit" value="Submit">
```
