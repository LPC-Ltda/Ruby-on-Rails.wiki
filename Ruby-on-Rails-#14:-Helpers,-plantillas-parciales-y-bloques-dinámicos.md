Los helpers son módulos ruby ubicados en app/helpers dotados de un archivo principal llamado application_helper.rb. Los generadores de Rails crean automáticamente un nuevo archivo ayudante por cada controlador. La idea es establecer un orden porque todos los métodos están disponibles para todas las vistas.

En el libro hay ejemplo de creación de helpers, simplificando el link_to del menú y el menú mismo.

### Plantillas Parciales

Las plantillas parciales son llamadas a un trozo de código incluido en un archivo diferente. Con esto conseguimos tener mejor estructurado y dividido nuestro código, además de asegurarnos de cumplir el DRY.

El nombre del archivo parcial comienza siempre con un undercore, ejemplo: _parcial.html.erb Una vez llenos los códigos los llamamos usando el método render. Por ejemplo:

<%= render :partial => "layouts/contenedor" %>
<%= render :partial => "layouts/intro" %>

SE PUEDE ELIMINAR LA ETIQUETA :partial Y OBTENDREMOS EL MISMO RESULTADO.

### Pasar Valores

las opciones son:

- :locals

[application.html.erb]
<%= render :partial => "layouts/prueba", :locals => {:edad => 34, :nombre=>"Bego"} %>

[_prueba.html.erb]
<%= edad %>
<%= nombre %>

- :object 

[application.html.erb]
<%= render :partial => "layouts/prueba", :object => {:edad => 34, :nombre=>"Bego"} %>

[_prueba.html.erb]
<%= prueba[:edad] %>
<%= prueba[:nombre] %>

- :collect
Se usa para pasar registros tomados de una base de datos en forma de array

[application.html.erb]
@array = ["uno", "dos", "tres"]
<%= render :partial => "layouts/prueba", :collect => @array %>

[_prueba.html.erb]
<%= prueba %>

- :spacer_template

[application.html.erb]
@array = ["uno", "dos", "tres"]
<%= render :partial => "layouts/prueba", :collect => @array, :spacer_template => "layouts/espacio" %>

[_prueba.html.erb]
<%= prueba %>

[_espacio.html.erb]
<p> Estoy en la plantilla Espacio</p>

Salida por pantalla

uno 
dos
Estoy en la plantilla espacio
tres

- :layouts
Sólo se puede aplicar junto a las etiquetas :object o :locals

[application.html.erb]
<%= render :partial => "layouts/prueba", :object => @array, :layout => "layouts/espacio" %>

[_prueba.html.erb]
<%= prueba %>

[_espacio.html.erb]
<div class="hero-unit">
 <h1><%= yield %>
 <p> Estoy en la plantilla Espacio</p>
</div>

Llamará a la plantilla parcial _prueba.html.erb, y además con el diseño de la parcial _espacio.html.erb. la primera se inserta en el yield de la segunda.

### Bloques dinámicos

Para hacer un bloque dinámico el bloque <div> que se desea dinamizar se pone dentro del siguiente bloque:

[application.html.erb]
<%= yield :imagen %>

<% end %>

[servicios.html.erb]
<% content_for :image do %>
 <div class="row">
  <div class="span10 offset2"> <%= mostrar_imagen "qs.png" "800x100" %></div>
 </div>
<% end %>

Este ejemplo mostrará dos imágenes, en el ejemplo está la solucion.






