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

Detalles del código precedente:

* Para invocar la ventana modal, usted necesita tener un gatillo. Usted puede usar un botón o un link. Aquí usamos un botón.
* Si usted mira en el código de arriba, verá que el en tag <button>, el **data-target="#myModal"** es el modal que usted quiere desplegar en la página. Este código lo habilita para crear múltiples modales en la página y entonces tener diferentes gatillos para cada uno de ellos. Ahora, para ser claros, usted no carga múltiples modales al mismo tiempo, sino que se crean en diferentes momentos.

Hay dos clases en el primer <div>
* La primera en .modal, la cual simplemente identifica el contenido del <div> como un modal.
* La segunda es la clase .fade. Cuando el modal es desplegado esta clase le da el efecto fade.

* El atributo **aria-labelledby="myModalLabel"** referencia el título del modal.
* El atributo **aria-hidden="true" es usado para poner la ventana modal invisible hasta que se gatilla.

* <div class="modal-header">, .modal-header es la clase que define el estilo para el encabezado de la ventana modal.

* **class="close"**, es la clase CSS close que setea el estilo del botón Close de la ventana modal.
* **data-dismiss="modal"**, es un atributa HTML5 optimizado para setear el estilo del body de la ventana modal.
* **class="modal-body"**, es la clase CSS de Bootstrap CSS que define el estilo del body de la ventana modal.
* **class="modal-footer"**, es la clase CSS de Bootstrap CSS que define el estilo del footer de la ventana modal.
* **data-toggle="modal"**, atributa de data HTML5 optimizado para abrir la ventana modal.

##Opciones

Hay ciertas opciones las cuales pueden ser pasadas a través de atributos de data o JavaScript para optimizar el look and feel de la ventana modal. La siguiente tabla lista las opciones:

<table>
  <tr>
    <th>Nombre de la opción</th>
    <th>Tipo / Valor por defecto </th>
    <th>Nombre del atributo de data</th>
    <th>Descripción</th>
  </tr>
  <tr>
    <td>backdrop</td>
    <td>booleano o el string 'static' _Por defecto:_ true</td>
    <td>data-backdrop</td>
    <td>especifique _static_ para un backdrop, si usted no desea que la modal se cierre cuando el usuario clickee fuera de las modal</td>
  </tr>
  <tr>
    <td>keyborad</td>
    <td>booleano _Por defecto:_ true</td>
    <td>data-keyboard</td>
    <td>cierra la modal cuando se presiona ESC; se setea a fase para deshabilitar</td>
  </tr>
  <tr>
    <td>show</td>
    <td>booleano _Por defecto:_ true</td>
    <td>data-show</td>
    <td>muestra la modal cuando es inicializada</td>
  </tr>
  <tr>
    <td>remote</td>
    <td>path _Por defecto:_ false</td>
    <td>data-remote</td>
    <td>Usando el método _.load_ de jQuery, inyecte contenido dentro del cuerpo de la modal. Si un href con una URL válida es agregada cargará ese contenido. Ejemplo ``` <a data-toggle="modal" href="remote.html" data-target"#modal">Click me</a> ```</td>
  </tr>
</table>

##Métodos