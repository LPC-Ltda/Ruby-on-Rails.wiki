Dos tipos de formularios:

- Que se relacionan con un objeto de ActiveRecord (es un registro de una tabla)
- No relacionados con una base de datos

Veremos el segundo caso:

ActionView::Helpers::FormTagHelper (módulo relacionado que contiene helpers)

<%= form_tag "/controlador/accion" %>

Esta es la forma básica del método form_tag, sin campos. Al ver el fuente veremos que usa POST por defecto, junto a dos campos ocultos cuya misión es evitar los ataques cross-site.

<%= form_tag "/controlador/accion", :method => "get" %>

Form_tag con POST

<%= form_tag("home/contacto") do %>
 <%= label_tag "Nombre" %>
 <%= text_field_tag "Nombre" %>
 <%= submit_tag "Enviar" %>
<% end $>

Los helpers label_tag, text_field_tag y submit_tag los convierte en etiquetas HTML.

Crearemos una clase llamda Nombres, que va a contener una colección de nombres propios. Tendremos dos tipos de formularios: uno para añadir nuevos elementos usando POST y otro para uno de búsqueda con GET.

Existe una carpeta llamada initializers ubicada dentro de config, custodia los archivos que se ejecutan al arrancar el servidor WEBrick. Tras cargar el framework, las gemas y los plugins llega el turno de los archivos que se ubican en esta carpeta. Generalmente la usaremos para cargar nuestras variables de entorno.





