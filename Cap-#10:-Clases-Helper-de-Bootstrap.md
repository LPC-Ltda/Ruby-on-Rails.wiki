## Ícono cerrar

Use el ícono cerrar para cerrar contenido como modales y alertas. Use la clase close para obtener el ícono cerrar.
```
<p>Close Icon Example
  <button type="button" class="close" aria-hidden="true">&times;</button>
</p>
```

## Carets 

Use carets para indicar funcionalidad dropdown y dirección. Para obtener esta funcionalidad use la clase caret en un elemento <span>.
```
<p>Caret Example
  <span class="caret"></span>
</p>
```

## Quick Floats

Usted puede hacer flotar un elemento a la izquierda o a la derecha con las clases pull-left o pull-right respectivamente.
```
<div class="pull-left">Quick float to left</div>
<div class="pull-right">Quick float to right</div>
```

Para alinear componenetes en un navbar use .navbar-left o .navbar-right.

## Block de contenido centrados

Use la clase center-block para centrar un elemento.
```
<div clas="row">
  <div class="center-block" style="width:200px;background-color:#ccc;">
    This is an example for center-block
  </div>
</div>
```

## Clearfix

Para mostrar el área de elementos flotantes (To clear the float of any elements) pero en el ejemplo aparece destacada el área donde están los elementos flotantes.
```
<div class="clearfix" style="background: #D8D8D8;border: 1px solid #000;padding: 10px;">
  <div class="pull-left">Quick float to left</div>
  <div class="pull-right">Quick float to right</div>
</div>
```

## Mostrar y ocultar contenido

Usted puede forzar que un elemento sea mostrado o oculto (incluso para screen readers) con el uso de las clases .show y .hidden.
```
<div class="row" style="padding: 91px 100px 19px 50px;">
  <div class="show" style="left-margin: 10px; width: 300px; background-color: #ccc;">
    Este es un ejemplo de la clase show
  </div>
  <div class="hidden" style="width: 200px; background-color: #ccc;">
    Este es un ejemplo de la clase hide
  </div>
</div>
```

## Contenido de creen reader

Usted puede ocultar un elemento de todos los dispositivos excepto screen readers con la clase .sr-only.
```
<div class="row">
  <form class="form-inline" role="form">
    <div class="form-group">
      <label class="sr-only" for="email">Email address</label>
      <input type="email" class="form-control" placeholder="Enter email">
    </div>
    <div class="form-group">
      <label class="sr-only" for="pass">Password</label>
      <input type="password" class="form-control" placeholder="Password">
    </div>
</div>
```