Bootstrap provee utilidades para un desarrollo mobile-friendly. Estas pueden ser usadas mostrando y ocultando contenido para un dispositivo mediante una consulta de media combinada con dispositivos grandes medianos y medios.

Use esto con prudencia y evite crear versiones completamente diferentes para el mismo sitio. Las utilidades responsive están disponibles hoy sólo para el computo de blocks y tablas.

<table>
 <thead>
  <th>Clases</th>
  <th>Dispositivos</th>
 </thead>
 <tbody>
  <tr>
   <td>.visible-xs</td>
   <td>Extra small (menos de 768px) visible</td>
  </tr>
  <tr>
   <td>.visible-sm</td>
   <td>Small (hasta 768 px) visible</td>
  </tr>
  <tr>
   <td>.visible-md</td>
   <td>Medium (768 px a 991px) visible</td>
  </tr>
  <tr>
   <td>.visible-lg</td>
   <td>Larger (992 px y más) visible</td>
  </tr>
  <tr>
   <td>.hidden-xs</td>
   <td>Extra small (menos de 768px) oculto</td>
  </tr>
  <tr>
   <td>.hidden-sm</td>
   <td>Small (hasta 768 px) oculto</td>
  </tr>
  <tr>
   <td>.hidden-md</td>
   <td>Medium (768 px a 991px) oculto</td>
  </tr>
  <tr>
   <td>.hidden-lg</td>
   <td>Larger (992 px y más) oculto</td>
  </tr>
 </tbody>
</table>

## Clases para impresión

Se usan para marcar contenido para impresión.

<table>
 <thead>
  <th>Clases</th>
  <th>Print</th>
 </thead>
 <tbody>
  <tr>
   <td>.visible-print</td>
   <td>Yes Visible</td>
  </tr>
  <tr>
   <td>.hidden-print</td>
   <td>Sólo visible en el browser no en la empresión</td>
  </tr>
 </tbody>
</table>

## Ejemplo
```
<div class="container" style="padding: 40px;">
  <div class="row visible-on">
    <div class="col-xs-6 col-sm-3" style="background-color: #dedef8; box-shadow: inset 1px -1px 1px $444, inset -1px 1px 1px #444;">
      <span class="hidden-xs">Extra small</span>
      <span class="visible-xs"Visible on x-mall</span>
    </div>
    <div class="col-xs-6 col-sm-3" style="background-color: #dedef8; box-shadow: inset 1px -1px 1px $444, inset -1px 1px 1px #444;">
      <span class="hidden-sm">Extra small</span>
      <span class="visible-sm"Visible on small</span>
    </div>
    <div class="clearfix visible-xs"></div>
    <div class="col-xs-6 col-sm-3" style="background-color: #dedef8; box-shadow: inset 1px -1px 1px $444, inset -1px 1px 1px #444;">
      <span class="hidden-md">Medium</span>
      <span class="visible-md"Visible on medium</span>
    </div>
    <div class="col-xs-6 col-sm-3" style="background-color: #dedef8; box-shadow: inset 1px -1px 1px $444, inset -1px 1px 1px #444;">
      <span class="hidden-lg">Larger</span>
      <span class="visible-lg"Visible on Larger</span>
    </div>
</div>
```