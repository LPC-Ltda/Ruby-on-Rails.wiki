Los helpers son módulos ruby ubicados en app/helpers dotados de un archivo principal llamado application_helper.rb. Los generadores de Rails crean automáticamente un nuevo archivo ayudante por cada controlador. La idea es establecer un orden porque todos los métodos están disponibles para todas las vistas.

En el libro hay ejemplo de creación de helpers, simplificando el link_to del menú y el menú mismo.

### Plantillas Parciales

Las plantillas parciales son llamadas a un trozo de código incluido en un archivo diferente. Con esto conseguimos tener mejor estructurado y dividido nuestro código, además de asegurarnos de cumplir el DRY.

El nombre del archivo parcial comienza siempre con un undercore, ejemplo: _parcial.html.erb Una vez llenos los códigos los llamamos usando el método render. Por ejemplo:

<%= render :partial => "layouts/contenedor" %>
<%= render :partial => "layouts/intro" %>

SE PUEDE ELIMINAR LA ETIQUETA :partial Y OBTENDREMOS EL MISMO RESULTADO.

