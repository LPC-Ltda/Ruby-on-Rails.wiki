Algunos de los elementos de tablas soportados por Bootstrap son:

* **<table>** : elemento envoltura para desplegar data en forma tabular.
* **<thead>** : elemento contenedor de la fila encabezado de la tabla, <tr> para para señalar la fila.
* **<tbody>** : elemento contenedor de las filas de la tabla, <tr> para para señalar la fila.
* **<tr>** : elemento contenedor para el conjunto de celdas (<td> o <th>) de un fila.
* **<td>** : celda de la tabla por defecto.
* **<th>** : celda especial para la línea de encabezado. Se usa dentro de <thead>.
* **<caption>** : Descripción del contenido de la tabla.

## Tabla básica

```
<table class="table">
  <caption>Basic Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr>
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```

## Clases de tabla opcionales

**Tabla con líneas**

```
<table class="table table-striped">
  <caption>Striped Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr>
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```

**Tabla Bordeada**

```
<table class="table table-bordered">
  <caption>Bordered Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr>
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```

**Tablas hover**

En esta tabla la fila que está bajo en cursor se selecciona.

```
<table class="table table-hover">
  <caption>Hover Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr>
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```

**Tabla Codensada**

En esta tabla el padding de la tabla es reducido a la mitad, condensando su contenido.

```
<table class="table table-condensed">
  <caption>Condensed Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr>
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```
## Clases contextuales

Le permiten cambiar el color de fondo de las filas o celdas de su tabla.

* **.active** : Selecciona la fila o celda.
* **.success** : Indica una acción exitosa o positiva
* **.warning** : Indica que algo puede necesitar atención.
* **.danger** : Indica una acció peligrosa o potencialmente negativa.

```
<table class="table">
  <caption>Contextual Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr class="active">
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr class="success">
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
    <tr class="warning">
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
    <tr class="danger">
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```

## Tablas sensibles

Al desplegar una tabla en la clase .table-responsive, usted hará que la tabla haga un scroll horizontal en dispositivos pequeños (bajo 768px). En dispositivos de mayor tamaño no notará ninguna diferencia.

```
<table class="table table-responsive">
  <caption>Condensed Table Layout</caption>
  <thead>
    <tr>
      <th>Names</th>
      <th>City</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Tanmay</td>
      <td>Bangalore</td>
    </tr>
    <tr>
      <td>Sachin</td>
      <td>Mumbai</td>
    </tr>
  </tbody>
</table>
```

