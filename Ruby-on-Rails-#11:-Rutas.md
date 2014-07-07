Las rutas tienen la misión de reconocer la URL y enviar la solicitud a la acción de un controlador determinado. Hasta ahora hemos usado la nomenclatura /:controlador/:acción/:id

El módulo que controla las rutas se llama ActionDispatch, hasta el momento hemos utilizado peticiones simples HTTP usando los verbos GET,POST,UPDATE, DELETE

Para realizar peticiones simples con más opciones de configuración usamos

match "home/index" => "home#index"

Asigna de una vez todas las opciones request (GET, POST, UPDATE, DELETE)

si queremos restringir podemos usar la etiqueta :via.

match "home/index" => "home#index", :via => :get

También podemos modificar la URL a la que responde nuestra aplicación.

match "servicios" = "home#index", :via => [:get, :post]

con ello conseguimos romper con la composición de URL por defecto y organizar nuestros apartados con rutas personalizadas.

Ejemplo:

Ponemos el método helpers button_to y re-direccionamos al método servicios.

routes.rb
match "servicios" => "home#index", :via => [:get, :post]

index.html.erb
<%= butto_to "Enviar", :action => "servicios" %>

Pero arroja un error! Lo que pasa es que home/servicios no esta configurada para requests POST. se usa rake routes para mirar las rutas.

Rake es un programa que nos permite definir un conjunto de tareas y sus correspondientes dependencias, con ellos conseguimos automatizar una tarea con un simple comando. Es el método estándar de automatización de trabajos para Ruby.

Al correr rake vemos que servicios está en GET|POST pero home/servicios no, podemos resolver esto usando un helper que reemplaza la etiqueta :action

<%= button_to "Enviar", servicios_path %>

IMAGINO QUE ESTE HELPER NOS ENVÍA POR EL PATH DE servicios, ES DECIR COMO SI SÓLO HUBIÉRAMOS INGESADO servicios.

### Personalización de nombres y rutas

Con la etiqueta :as podemos personalizar los nombres de las rutas auxiliares. (Named routes)

match 'quienes' => 'home#quienes_somos'. :as => 'quien'

NO ME FUNCIONA EL :as !!

En las últimas líneas del archivo routes.rb tenemos un patrón URL donde activamos los verbos GET de todos nuestros métodos, por tanto si lo habilitamos podremos eliminar el recurso GET duplicado.

match ':controller(/:action(/:id))(.:format)'

Tomará el primer parámetro como el nombre del controlador, el segundo como el nombre de la acción y el tercero como un parámetro con nombre id. Con la posibilidad de indicarle un formato (.pdf, ,.xml, etc.)

### Parámetros en URL

Nos brinda la posibilidad de configurar en la URL nombres de variables, indicadas como símbolos, que posteriormente podemos tratar.

match 'servicios/:id' => 'home#servicios', :via => [:post, :get], :as => "servicios"

EN ESTA SI ME FUNCIONÓ EL :as 

Para recuperar el valor

def servicios
 @valor_url = params[:id]
end

Si el usuario ingresó servicios/10 ya sea por GET o POST, se podra recuperar el valor usando params.

En los link se debe psar el valor

<% link_to "Enlace", servicios_path(valor) %>

EJEMPLO Despliegue de productos

<table>
 <tr>
<% @productos.each do |p| %>
  <td><%= link_to p.nombre, servicios_path(p) %></td>
<% end %>
 </tr>
</table>

match 'producto/:id/mostrar' => 'productos#mostrar'

### Redirección URL










