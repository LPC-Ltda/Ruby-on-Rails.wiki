Las rutas tienen la misión de reconocer la URL y enviar la solicitud a la acción de un controlador determinado. Hasta ahora hemos usado la nomenclatura `/:controlador/:acción/:id`

El módulo que controla las rutas se llama _ActionDispatch_, hasta el momento hemos utilizado peticiones simples _HTTP_ usando los verbos _GET_, _POST_, _UPDATE_, _DELETE_

Para realizar peticiones simples con más opciones de configuración usamos

[routes.rb]
```
match "home/index" => "home#index"
```
Asigna de una vez todas las opciones request (GET, POST, UPDATE, DELETE)

si queremos restringir podemos usar la etiqueta **:via**.

[routes.rb]
```
match "home/index" => "home#index", :via => :get
```
También podemos modificar la URL a la que responde nuestra aplicación.

[routes.rb]
```
match "servicios" = "home#index", :via => [:get, :post]
```
con ello conseguimos romper con la composición de URL por defecto y organizar nuestros apartados con rutas personalizadas.

Ejemplo:

Ponemos el método _helpers_ _button_to_ y re-direccionamos al método _servicios_.

[routes.rb]
```
match "servicios" => "home#index", :via => [:get, :post]
```

[index.html.erb]
```
<%= button_to "Enviar", :action => "servicios" %>
```
Pero arroja un error! Lo que pasa es que home/servicios no esta configurada para requests POST. se usa `rake routes` para mirar las rutas.

_Rake_ es un programa que nos permite definir un conjunto de tareas y sus correspondientes dependencias, con ellos conseguimos automatizar una tarea con un simple comando. Es el método estándar de automatización de trabajos para Ruby.

Al correr _rake_ vemos que _servicios_ está en GET|POST pero _home/servicios_ no, podemos resolver esto usando un _helper_ que reemplaza la etiqueta _:action_

[index.html.erb]
```
<%= button_to "Enviar", servicios_path %>
```
IMAGINO QUE ESTE HELPER NOS ENVÍA POR EL PATH DE servicios, ES DECIR COMO SI SÓLO HUBIÉRAMOS DIGITADO _servicios_.

### Personalización de nombres y rutas

Con la etiqueta **:as** podemos personalizar los nombres de las rutas auxiliares. (_Named routes_)

[routes.rb]
```
match 'quienes' => 'home#quienes_somos', :as => 'quien'
```

En las últimas líneas del archivo _routes.rb_ tenemos un patrón URL donde activamos los verbos _GET_ de todos nuestros métodos, por tanto si lo habilitamos podremos eliminar el recurso _GET_ duplicado.

[routes.rb]
```
match ':controller(/:action(/:id))(.:format)'
```
Tomará el primer parámetro como el nombre del controlador, el segundo como el nombre de la acción y el tercero como un parámetro con nombre id. Con la posibilidad de indicarle un formato (.pdf, .xml, etc.)

### Parámetros en URL

Nos brinda la posibilidad de configurar en la URL nombres de variables, indicadas como símbolos, que posteriormente podemos tratar.

[routes.rb]
```
match 'servicios/:id' => 'home#servicios', :via => [:post, :get], :as => "servicios"
```

Para recuperar el valor

[Controlador home#servicios]
```
def servicios
 @valor_url = params[:id]
end
```
Si el usuario ingresó `servicios/10` ya sea por _GET_ o _POST_, se podrá recuperar el valor usando _params_.

En los link se debe pasar el valor

[vista]
```
<% link_to "Enlace", servicios_path(valor) %>
```
EJEMPLO Despliegue de productos

[vista]
```
<table>
 <tr>
<% @productos.each do |p| %>
  <td><%= link_to p.nombre, servicios_path(p) %></td>
<% end %>
 </tr>
</table>
```

[routes.rb]
```
match 'producto/:id/mostrar' => 'productos#mostrar'
```
### Redirección URL

Redirección simple a otro método

[routes.rb]
```
match '/home/localization/:id' => redirect('/home/quienes_somos/%{id}')
```
Por último podemos pasarle un bloque y tratar la variable dentro de éste.

match '/home/contacto/:nombre' => redirect { |p| "/home/quienes_somos/#{p[:nombre].capitalize}"}

### Limitaciones

Cuando pasamos un parámetro por URL, podemos comprobar si cumple un determinado patrón.

match '/perfil/:id' => 'home#contacto', :constraints => {:id => /\d{1,3}/}

verifica un número de 1 a 3 dígitos.

Si no se cumple se informa un error "Routing Error"

### Opciones

- Constraints

Hay variables globales que sirven  en las limitaciones

match '/perfil/:id' => 'home#contacto', constraints => {:ip => "128.0.0.1"}

Limita acceso por IP : "si no accedemos de forma locar arroja un error"

con la variable user_agent restringimos los navegadores

match '/perfil/:id' => 'home#contacto', :constraints => {:user_agent => /Firefox/}

También podemos indicar una clase, y así ancapsulamos nuestro código y evitamos implementarlo desde nuestro archivo routes.rb. Ejemplo

root :to => 'home#index', :constraints => UsuarioLogueado

app/constraints/usuario_logueado.rb

class UsuarioLogueado
 def self.matches?(request)
  !request.session[:user_id].blank?
 end
end

Recibe como parámetro la variable global request que nos habilita para acceder a métodos globales como las sesiones de usuario y le preguntamos por la existencia de alguna sesión creada.

### Globales

En las rutas implementadas existe un orden de preferencia, la leída en último lugar es la preferente. Es posible definir una ruta global para decirle donde irse si no encuentra ninguna ruta, esto es para evitar el error de enrutamiento.

match '*a' => 'home#index'

con esta instrucción, si no encuentra la ruta se dirige a la página principal.

### Error 404

Lo habitual cuando la URL no existe es mostrar el error 404, su plantilla está ubicada en /public.

1.- Crearemos un controlador para los errores, con un único método: rutas

rails g controller Errores rutas

2.- Implementaremos el método rutas

class ErroresController < AplicationController
 def rutas
  render :file "#{Rails.root}/public/404.html", :layout => false
 end
end

En el método rutas mandamos al navegador directamente al archivo 404.html usando render y evitando que use la plantilla principal. (Rails.root nos devuelve la ruta de la apicación)

match '*a' => 'errores#rutas'

### Consola Rails

rails C

En esta ocasión vamos a probar las rutas expuestas y verificar que todo funciona como esperamos.

Cargaremos en una variable llamada rutas, las rutas configuradas en nuestra aplicación con la variable Rails.application.routes y con ayuda del método recognize_path

rutas = Rails.application.routes

rutas.recognize_path "/sin_ruta" 
=> {:controller => "errores", :action => "rutas", :a => "sin_ruta"}

rutas.recognize_path "/" 
=> {:controller => "home", :action => "index"}

La operación inversa:

rutas.generate :controller => "home", :action => "servicios"
=> ["home/servicios", {}]

rutas.generate :controller => "home", :action => "contacto", :id => "10"
=> ["home/servicios/10", {}]