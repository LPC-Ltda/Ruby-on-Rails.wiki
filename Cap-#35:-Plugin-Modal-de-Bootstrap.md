Una modal es una ventana hija que aparece como una capa sobre la ventana madre. Típicamente, el propósito es desplegar contenido desde una fuente separada que puede tener cierta interacción sin dejar la ventana padre. Las ventanas hijas pueden proveer información, interacción, o más.

Si usted desea incluir esta funcionalidad de plugins individualmente, entonces usted necesita modal.js.

## Uso

Usted puede computar el contenido oculto del plugin modal:

* **Vía tributos de datos**: Setee el atributo **data-toggle="modal"** en un elemento de control, como un botón o link, seguido por un **data-target="#identifier"** or **href="#identifier"** para apuntar a un modal específico (con el id="identifier") para computarlo.
* Vía JavaScript: usando esta técnica usted puede llamar un modal con el id="identifier" con una ssimple línea de JavaScript:
```
$('#identifier').modal(options)
```

## EJEMPLO
```
<!-- Button trigger modal -->
<button class="btn btn-primary btn-lg" data-toggle="modal" data-target="#myModal">
  Launch demo modal
</button>

<!-- Modal -->
<div class="modal fade" id="myModal" tabindex="-1" role="dialog" aria-labelledby="myModalLabel" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header"
        <button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>
        <h4 class="modal-title" id="myModalLabel">This modal title</h4>
      </div>
      <div class="modal-body">
        Add some text here
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-default" data-dismiss="modal"Close</button>
        <button type="button" class="btn btn-primary">Submit changes</button>
      </div>
    </div>
  </div>
</div>
``` 