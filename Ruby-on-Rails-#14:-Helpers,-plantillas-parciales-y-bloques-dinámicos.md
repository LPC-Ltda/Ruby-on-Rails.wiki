Los helpers son módulos ruby ubicados en _app/helpers_ dotados de un archivo principal llamado _application_helper.rb_. Los generadores de Rails crean automáticamente un nuevo archivo ayudante por cada controlador. La idea es establecer un orden porque todos los métodos están disponibles para todas las vistas.

## Implementar ejemplo

[application.html.erb]
```
<!-- Menú de navegación -->
 <ul class="nav nav-pills">
  <li class="active"><%= link_to "Inicio", {:action=>"index"} %></li>
  ...
 </ul>
<!-- Fin de Menú de Navegación -->
```

Sustituiremos el enlace _link_to_ por _enlace_, el que será un método ubicado en su auxiliar _home_helper.rb_ donde pasaremos dos parámetros, que son el nombre de la acción junto con la acción.

[application.html.erb]
```
<%= enlace "Inicio", "index" %>
```

[home_helper.rb]
```
module HomeHelper
 def enlace(nombre, accion)
  link_to nombre, :action=>accion
 end
end
```

Es llamado como cualquier función. Evidentemente no debemos usar `<% %>` para indicar que es código ruby. (está en un archivo que sólo usa ese lenguaje).

Podemos codificar todo el código del menú principal incluso con el código html.

[application.html.erb]
```
<%= menu_navegación ({"Inicio"=>"index", "Quiénes somos"=>"quienes_somos", "Servicios"=>"servicios", ...}
```
El número de líneas de nuestro menú principal se reducirá a tres líneas. Veamos que debemos resolver para ejecutar lo anterior.

[home_helper.rb]
```
def menu_navegación(opciones)
 html = '<ul class="nav nav-pills">'
 opciones.each do |nombre, accion|
  html += '<li>' + enlace(nombre, accion) + '</li>'
 end
 html += '</ul>'

 return html.html_safe
end
```

### Plantillas Parciales

Las plantillas parciales son llamadas a un trozo de código incluido en un archivo diferente. Con esto conseguimos tener mejor estructurado y dividido nuestro código, además de asegurarnos de cumplir el DRY.

El nombre del archivo parcial comienza siempre con un undercore, ejemplo: _parcial.html.erb. Una vez llenos los códigos los llamamos usando el método render. Por ejemplo:

```
<%= render :partial => "layouts/contenedor" %>
<%= render :partial => "layouts/intro" %>
```

SE PUEDE ELIMINAR LA ETIQUETA :partial Y OBTENDREMOS EL MISMO RESULTADO.

### Pasar Valores

las opciones son:

- **:locals**

[application.html.erb]
```
<%= render :partial => "layouts/prueba", :locals => {:edad => 34, :nombre=>"Bego"} %>
```

[_prueba.html.erb]
```
<%= edad %>
<%= nombre %>
```

- **:object** 

[application.html.erb]
```
<%= render :partial => "layouts/prueba", :object => {:edad => 34, :nombre=>"Bego"} %>
```
[_prueba.html.erb]
```
<%= prueba[:edad] %>
<%= prueba[:nombre] %>
```

- **:collect**
Se usa para pasar registros tomados de una base de datos en forma de array

[application.html.erb]
```
@array = ["uno", "dos", "tres"]
<%= render :partial => "layouts/prueba", :collect => @array %>
```
[_prueba.html.erb]
```
<%= prueba %>
```
Veremos al visualizar por la pantalla nos mostrará una lista de los campos, como si usara el método _each_.

- **:spacer_template**

[application.html.erb]
```
@array = ["uno", "dos", "tres"]
<%= render :partial => "layouts/prueba", :collect => @array, :spacer_template => "layouts/espacio" %>
```
[_prueba.html.erb]
```
<%= prueba %>
```
[_espacio.html.erb]
```
<p> Estoy en la plantilla Espacio</p>
```
Salida por pantalla
```
uno 
dos
Estoy en la plantilla espacio
tres
```

- **:layouts**
Sirve para indicar que vamos a visualizar con una plantilla diferente. Sólo se puede aplicar junto a las etiquetas _:object_ o _:locals_

[application.html.erb]
```
<%= render :partial => "layouts/prueba", :object => @array, :layout => "layouts/espacio" %>
```
[_prueba.html.erb]
```
<%= prueba %>
```
[_espacio.html.erb]
```
<div class="hero-unit">
 <h1><%= yield %>
 <p> Estoy en la plantilla Espacio</p>
</div>
```
Llamará a la plantilla parcial _prueba.html.erb, y además con el diseño de la parcial _espacio.html.erb. la primera se inserta en el yield de la segunda.

### Bloques dinámicos

Para hacer un bloque dinámico el bloque `<div>` que se desea dinamizar se pone dentro del siguiente bloque:

[application.html.erb]
```
<%= yield :imagen %>

<% end %>                  # ES POSIBLE QUE NO SEA NECESARIO EL END
```

[servicios.html.erb]
```
<% content_for :imagen do %>
 <div class="row">
  <div class="span10 offset2"> <%= mostrar_imagen "qs.png" "800x100" %></div>
 </div>
<% end %>
```
Este ejemplo mostrará dos imágenes, la solución es preguntar:

[application.html.erb]
```
<% if hay_banner? %>
 <%= yield :imagen %>
<% else %>
 <div class="row hero-unit espacio">
  <div class="span4">
   <h3>Curso ruby...
   ...
```

[home_helper.rb]
```
def hay_banner?
 if content_for?(:imagen)
  return true
 end
end
```

NO CACHO QUE PASA CON ESTA SOLUCIÓN!!