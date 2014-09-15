Dropdowns menus son menús que despliegan links

```
<div class="dropdown">
  <button type="button" class="btn dropdown-toggle" id="dropdownMenu1" data-toggle="dropdown"
    Topics
  </button>
  <ul class="dropdown-menu" role="menu" aria-labelledby="dropdownMenu1">
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Java</a>
    </li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Data Mining</a>
    </li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Data communication/Networking</a>
    </li>
    <li role="presentation" class="divider"></li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Separated link</a>
    </li>
  </ul>
</div>
```

## OPCIONES

## Alineamiento

Alinie el dropdown a la derecha agregando la clase .pull-right a .dropdown-menu.

```
<div class="dropdown">
  <button type="button" class="btn dropdown-toggle" id="dropdownMenu1" data-toggle="dropdown"
    Topics
  </button>
  <ul class="dropdown-menu pull-right" role="menu" aria-labelledby="dropdownMenu1">
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Java</a>
    </li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Data Mining</a>
    </li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Data communication/Networking</a>
    </li>
    <li role="presentation" class="divider"></li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Separated link</a>
    </li>
  </ul>
</div>
```

## Encabezados

Se agrega en encabezados usando la clase .dropdown-header.

```
<div class="dropdown">
  <button type="button" class="btn dropdown-toggle" id="dropdownMenu1" data-toggle="dropdown"
    Topics
  </button>
  <ul class="dropdown-menu pull-right" role="menu" aria-labelledby="dropdownMenu1">
    <li role="presentation" class="dropdown-header">Dropdown header</li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Java</a>
    </li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Data Mining</a>
    </li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Data communication/Networking</a>
    </li>
    <li role="presentation" class="divider"></li>
    <li role="presentation" class="dropdown-header">Dropdown header</li>
    <li role="presentation">
      <a role="menuitem" tabindex="-1" href="#">Separated link</a>
    </li>
  </ul>
</div>
```
