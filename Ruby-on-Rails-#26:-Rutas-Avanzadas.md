Aqui nos ocuparemos de los métodos Scope y Namespaces

ActionDispatch:Routing - Scope

Por ejemplo, al trabajar en un gestor de contenidos, tenemos usuarios con distintos derechos de acceso, para no duplicar los controladores podemos usar el módulo Scope de ActionDispatch::Routing para los recursos que dan acceso al panel de administración.

[routes.rb]
<pre>
Scope::Application.routes.draw do
 scope "admin" do
  resources :users
 end
 resource :user
end
</pre>

Si a continuación miramos las rutas veremos que redirecciona los distintos tipos de usuarios a los mismos recursos, lo que cambia es la ruta de acceso.

### Opciones

- :module - Añadimos un prefijo a la ruta del controlador, lo que conduce a ordenar nuestros controladores por subcarpetas dentro de la carpeta controller. Cada subcarpeta tendrá el mismo nombre que el módulo indicado.

[routes.rb]
<pre>
Scope::Application.routes.draw do
 scope :module=>"admin" do
  resources :usuers
  resource : user
 end
end
</pre>

Veremos en las rutas que se agregó el subdirectorio "admin" en la ruta de busqueda.

Debemos realizar algunas modificaciones en el código para que funcione. tendremos que almacenar en una subdirectorio admin el subdirectorio views/admin y cambiar el nombre de la clase del controlador a Admin::UsersController

[Ejemplo]
<pre>
class Admin::UserController &lt; ApplicationController
end
</pre>

- :as - agregamos el valor de la ruta auxiliar por defecto

[routes.rb]
<pre>
Scope::Application.routes.draw do
 scope :module=>"admin", :as=>"ruta" do
  resources :users
  resource :user
 end
end
</pre>

Al ver las rutas se agrega la palabra ruta a los nombres de las rutas (?)

- :path - Se puede equiparar al primer ejemplo sobre scope donde añadimos a la ruta un prefijo.

ActionDispatch:Routing - Namespace

Realiza la misma función que scope con sus tres opcines :module, :path y :as configuradas con el mismo valor.

[routes.rb]
<pre>
Scope::Application.routes.draw do
 namespace "admin" do
  resoruces :users
  resource :user
 end
end
</pre>

### Nested Resources (Recursos anidados)

Cuando nuestros recursos RESTful tienen rutas hijas necesitamos recurrir a los recursos anidados, lo que da como resultado una combinación de rutas.

Generamos los scaffold
Generamos la relación entre las tablas padre-hija
y aplicamos los recursos anidados

[routes.rb]
<pre>
resources :padres do
 resources :hijas
end
</pre>

### Test Unit - Rutas

Dentro de nuestras pruebas realizadas a los modelos, existen varios métodos auxiliares que nos permiten varificar que nuestro archivo routes genera correctaente las solicitudes a nuestros controladores.

- assert_generates(ruta esperada, opciones, extras={}, mensaje=nil) - Que las opciones indicadas generan la ruta indicada.

[test/unit]
<pre>
assert_generates("users", :controller=>"users", :action=>"index")
</pre>

en el parámetro extras podemos indicarle parámetros adicionales a la ruta

- assert_recognizes(opciones esperadas, ruta, extras={}, mensaje=nil) - lo contrario a lo anterior

[test/unit]
<pre>
assert_recognizes({:controller=>"users", :action=>"index"}, "users")
</pre>

- assert_routing(rutas, opciones, extras={}, mensaje=nil) - Combinación de las dos anteriores, realizando las dos comprobaciones.

[test/unit]
<pre>
assert_routing("users", :controller=>"users", :action=>"index")
</pre>
