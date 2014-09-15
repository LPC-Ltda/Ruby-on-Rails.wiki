Los botones se agrupan en una misma línea.
<table>
  <theader>
    <tr>
      <th>Clase</th>
      <th>Descripción</th>
    </tr>
  </theader>
  <tbody>
    <tr>
      <td>.btn-group</td>
      <td>Grupo básico de botones: botones de case <strong>.btn</strong> agrupados en div <strong>btn-group</strong></td>
    </tr>
    <tr>
      <td>.btn-toolbar</td>
      <td>combina cnjuntos de botones <strong>.btn-group</strong> dentro de un div <strong>.btn-toolbar</strong></td>
    </tr>
    <tr>
      <td>.btn-group-lg<br>.btn-group-sm<br>.btn-group-xs</td>
      <td>se pueden aplicar a un grupo de botones en lugar de aplicar a cada botón</td>
    </tr>
    <tr>
      <td>.btn-group-vertical</td>
      <td>los botones se agrupan verticalmente en lugar de horizontalmente</td>
    </tr>
  </tbody>
</table>

## Grupo de botones básico

```
<div class="btn-group">
  <button type="button" class="btn btn-default">Button 1</button>
  <button type="button" class="btn btn-default">Button 2</button>
  <button type="button" class="btn btn-default">Button 3</button>
</div>
```
## Toolbar de botones

```
<div class="btn-toolbar" role="toolbar">
  <div class="btn-group">
    <button type="button" class="btn btn-default">Button 1</button>
    <button type="button" class="btn btn-default">Button 2</button>
    <button type="button" class="btn btn-default">Button 3</button>
  </div>
  <div class="btn-group">
    <button type="button" class="btn btn-default">Button 4</button>
    <button type="button" class="btn btn-default">Button 5</button>
    <button type="button" class="btn btn-default">Button 6</button>
  </div>
  <div class="btn-group">
    <button type="button" class="btn btn-default">Button 7</button>
    <button type="button" class="btn btn-default">Button 8</button>
    <button type="button" class="btn btn-default">Button 9</button>
  </div>
</div>
```
## Tamaño del botón

```
<div class="btn-group btn-group-lg">
  <button type="button" class="btn btn-default">Button 1</button>
  <button type="button" class="btn btn-default">Button 2</button>
  <button type="button" class="btn btn-default">Button 3</button>
</div>
<div class="btn-group btn-group-sm">
  <button type="button" class="btn btn-default">Button 4</button>
  <button type="button" class="btn btn-default">Button 5</button>
  <button type="button" class="btn btn-default">Button 6</button>
</div>
<div class="btn-group btn-group-xs">
  <button type="button" class="btn btn-default">Button 7</button>
  <button type="button" class="btn btn-default">Button 8</button>
  <button type="button" class="btn btn-default">Button 9</button>
</div>
```

## Anidamiento

```
<div class="btn-group">
  <button type="button" class="btn btn-default">Button 1</button>
  <button type="button" class="btn btn-default">Button 2</button>
  <div class="btn-group">
    <button type="button" class="btn btn-default dropdown-toggle" data-toggle="dropdown">
      Dropdown
    </button>
    <ul>
      <li><a href="#">Dropdown link 1</a></li>
      <li><a href="#">Dropdown link 2</a></li>
    </ul>
  </div>
</div>
```

## Grupos de botones vertical
```
<div class="btn-group-vertical">
  <button type="button" class="btn btn-default">Button 1</button>
  <button type="button" class="btn btn-default">Button 2</button>
  <div class="btn-group">
    <button type="button" class="btn btn-default dropdown-toggle" data-toggle="dropdown">
      Dropdown
    </button>
    <ul>
      <li><a href="#">Dropdown link 1</a></li>
      <li><a href="#">Dropdown link 2</a></li>
    </ul>
  </div>
</div>
```
