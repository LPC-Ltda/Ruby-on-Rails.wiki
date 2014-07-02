### Plantilla Principal - Layout

Las vistas heredan los métodos ayudantes del módulo ActionView. Los Helpers nos prestan ayuda. Se convierten en eqtiquetas html.

A la hora de generar un nuevo proyecto se genera automáticamente una plantilla básica que estará en:

views/layouts/application.html.erb

Tiene el siguiente aspecto:

<!DOCTYPE html>
<html>
<head>

<!DOCTYPE html>
<html>
<head>
  <title>LPC</title>
  <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true %>
  <%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>
  <%= csrf_meta_tags %>
</head>
<body>

<%= yield %>

</body>
</html>
