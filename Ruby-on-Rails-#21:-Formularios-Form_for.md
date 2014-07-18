Formularios que se vinculan con las clases Active Record

<code>
<%= form_for @objeto, :url=>{}, :html=>{} do |form| %>
<% end %>
</code>

Ruby on Rails conoce si el objeto introducido al formulario contiene un nuevo objeto (Usuario.new), o datos de un registro (Usuario.find(1)). En función de esto estaremos realizando un nuevo registro o la edición de uno.

En el bloque indicaremos los campos que deseamos introducir dentro del formulario correspondiente a los ayudantes del módulo: ActionView::Helpers::FormHelper.

Partes de la sintaxis:

- form_for - Método helpers para implementar el formulario
- Parámetro Objeto - encapsula el objeto que envolvemos en el formulario
- :url{} - Indicaremos la ruta de destino donde enviaremos los parámetros indicados en los campos del formulario.
- :html{} - Indicaremos etiquetas HTML como las clases e identificadores
