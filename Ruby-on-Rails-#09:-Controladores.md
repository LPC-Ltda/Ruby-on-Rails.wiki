Los controladores pueden hacer:

* Presentar un plantilla por pantalla con la posibilidad de diferentes formatos
* Mostrando la información directamente en el navegador sin pasar por las plantillas
* Gestionando solicitudes Ajax
* En forma de envíos de archivos ficheros

### Respuesta en varios formatos

para manejar distintos formatos nos debemos apoyar en el método (XML, HTML, JSON). Por defecto es HTML. JSON = Java Script Objects Notation
```
respond_to do |formato|
 formato.html
 formato.xml
end
```
Para que la respuesta se realice correctamente, Rails esperará encontrar dentro de las vistas el archivo correspodiente, o si no arrojará error.

[app/views/home/index.xml.erb]
```
<xml>
 <nombre><%= @titulo %></nombre>
</xml>
```
Se puso el título entre marcadores de XML y se probó!

Formatos con argumentos
```
 formato.html { redirect_to(@user) }
 formato.xml { render :xml => @user, :status => :created, :location => @user }
```
NO SÉ LO QUE HACEN LAS INSTRUCCIONES ANTERIORES!! --> SIGO SIN SABER!

_respond_with _& _respond_to_
```
class UsuariosController < ApplicationController::Base
 respond_to :html, :xml, :json

 def index
  respond_with(@usuarios = Usuario.all)
 end

 def crear
  @usuario = User.create(params[:usuario])
  respond_with(@usuario, :location => usuarios_url)
 end
end
```
Esta forma representa una economía de código, el respond_to se reduce a un única instrucción y el respond_with se usa sólo para pasar parámetros.

se puede usar `only` y `except` para limitar el uso de los respond_to
```
respond_to :html, :xml, :json, :only => :index, :quienes_somos
respond_to :html, :xml, :json, :except => :contacto
```
### Mostrar Plantillas

_Render_ es el método utilizado para indicarle a Rails que muestre la vista del método donde nos encontramos. Lo podemos acompañar con un hash con las diferentes opciones. En el mismo flujo de programa solamente podemos indicarlo una vez. ya que sino obtendremos un error.
```
def index
 render
end
```
Estamos haciendo la llamada a la plantilla _app/views/home/index.html.erb_, por defecto si no le indicamos el método, se mostrará al finalizar la ejecución del método.
```
def index

end
```
**Opciones**

Este método va acompañado de un hash con diferentes opciones que vemos a continuación.

- **:text** - le indicamos como valor al símbolo una cadena de caracteres, este se comunicará directamente con nuestro navegador para mostrar el resultado sin pasar por la plantilla.
```
def index
 @titulo = "Estamos en el inicio"
 render :text => "Directamente al navegador! #{@titulo}"
end
```
- **:action** - como valor introducimos una vista a mostrar, pero OJO sin pasar por el método de su controlador. Posible error por manejo de variables en el método.
```
def index
 @titulo = "Estamos en el inicio"
 render :action => :quienes_somos
end

def quienes_somos
 @titulo = "Apartado quienes_somos"
end
```
Si ejecutamos _index_, mostrará la plantilla quienes_somos, pero la variable _@titulo_ no se actualizo, aun tiene el valor definido en _index_.

- **:template** - en una cadena de caracteres introducimos la ruta del controlador y vista a mostrar.
```
def index
 @titulo = "Estamos en el inicio"
 render :template => "otro_controlador/acción"
end

def index
 @titulo = "Estamos en el inicio"
 render "otro_controlador/acción"
end
```
- **:inline** - podemos pasar código ERB (HTML + Ruby)
```
def
 @titulo = "Estamos en el inicio"
 render :inline => "<% 100.times do |num| %> <p><%= num %> </p> <% end %>"
end
```
- **:json**, **:xml** - en relación a el controlador devuelva una página en distintos formatos, se puede implementar un hash con estas etiquetas NO ENTIENDO LA UTILIDAD DE LO ÚLTIMO, PUEDE SER PASAR PARÁMETROS.
```
@personas = ["Juan", "Ivan", "Lidia"]
respond_to do |formato|
 formato.json { render :json => @personas}
 formato.xml { render : xml => @personas }
end
```
- **:nothing => true** - no devuelve nada al navegador
```
def
 @titulo = "Estamos en el inicio"
 render :nothing => true
end
```
### Redireccion

Esta opción SI ejecuta el código del controlador
```
redirect_to :controller => "home", :action => "index"
```
si se omite controller se asume que se usa el mismo controlador
```
def index
 @titulo = "Estamos en el inicio"
 redirect_to :action => "quienes_somos"
end

def quienes_somos
 @titulo = "Apartado quienes_somos"
end
```
### Redirección Externa
```
def index
 @titulo = "Estamos en el inicio"
 redirect_to "http://google.es"
end
```
### Redirección en String
```
def index
 redirect_to "/home/contacto"
end
```
### Regresar atrás

envía una solicitud al navegador para volver a la página visitada anteriormente 
```
def index
 redirect_to :back: 
end
```
si no existe generará un error.
```
ActionController::RedirectBackError in HomeController#index
```
este error en particular se almacena en _request.env["HTTP_REFERER"]_, que es donde se almacena el dato de la etiqueta _:back_. Se puede evitar implementando un rescate de excepciones:
```
class HomeController < ApplicationController
 def index
  begin
   @titulo = "Estamos en el inicio"
   redirect_to :back 
  rescue ActionController::RedirectBackError
   redirect_to root_path
  end
 end

 def quienes_somos
  @nombres = params[:id]
 end

 def contacto
 end
end
```
_root_path_ nos lleva a la página inicial según se definió en _config/routes.rb_

### Parámetros para la redirección
```
def index
 @titulo = "Estamos en el inicio"
 redirect_to :action => "quienes_somos", :id => "Fernando"
end
```
Para rescatar el valor tenemos disponible el método _params _del tipo hash, donde le indicaremos que obtendremos el valor de _:id_. 
```
def quienes_somos
 nombre = params[:id]
 @titulo = "Apartado quienes_somos con #{nombre}"
end
```
Varios parámetros
```
def index
 @titulo = "Estamos en el inicio"
 redirect_to :action => "quienes_somos", :id => "Fernando", :Apellidos => "Fons"
end
```
parámetro del tipo array
```
def index
 @titulo = "Estamos en el inicio"
 redirect_to :action => "quienes_somos" :id => ["Feranando", "inma", "santiago", "jimmy"]
end
```
> si queremos ver qué es lo que estamos recibiendo, podemos provocar una excepcion (_raise_) o mostrar la informción directamente al navegador (_render :text_)

```
def quienes_somos
 @nombres = params[:id]
end
```
y en la vista _quienes_somos.html.erb_
```
<% @nombres.each do |nombre| %>
<p>
<%= nombre.capitalize %>
</p>
<% end %>
```
### Variables de entorno

Para cuidar las contraseñas al compartir información

CÓDIGO SIN USO DE VARIABLES DE ENTORNO
```
config.action_mailer.smtp.smtp_settings {
 address: "smtp.gmail.com",
 port: 587.
 domain: "gmail.com",
 authentication: "plain",
 enable_starttls_auto: true,
 user_name: "desarrollador",
 password: "publicada_al_mundo"
}
```
CÓDIGO CON VARIABLES DE ENTORNO
```
config.action_mailer.smtp.smtp_settings {
 address: "smtp.gmail.com",
 port: 587.
 domain: "gmail.com",
 authentication: "plain",
 enable_starttls_auto: true,
 user_name: ENV["CUENTA_CORREO"],
 password: ENV["CUENTA_CORREO_PASSWORD"]
}
```
los valores están asignados en un archivo local

[local_variables.rb]
```
CUENTA_CORREO : 'Mi cuenta de correo'
CUENTA_CORREO_PASSWORD : 'Mi contraseña'
```
Variables de entorno predefinidas

- **action_name **& **controller_name**
```
def quienes_somos
 @accion = action_name
 @controlador = controller_name
end
```
[quienes_somos.html.erb]
```
Controlador: <%= @controlador %>
Acción: <%= @accion %>
```
- **request**
 - **request_method**

muestra información respecto a las solicitudes recibidas, el conocerlas nos permite realizar una serie de instrucciones. Hay cuatro solicitudes admitidas por http: **GET**, **POST**, **DELETE **y **UPDATE**.
```
# Obtendrá el valor GET, POST, DELETE o UPDATE
def quienes_somos
 @solicitud = request_method
end
```
```
def quienes_somos
 if request.get?            #(post?, update?, delete?)
  ...
 else
  ...
 end
end
```
Por ejemplo, tratándose de un formulario de contacto, en el caso de recibir una petición _GET _mostraríamos el formulario, Si en cambio dicha petición fuese un _POST_, lo que haríamos en enviar los datos a nuestra base de datos.

Desde nuestro archivo _routes _debemos indicarle que tipo de petición simple admite nuestro recurso. Al generar un controlador por defecto los califica como solicitudes _GET_.
```
CursoRails::Application.routes.draw do

 get "home/index"
 get "home/quienes_somos"
 get "home/contacto"
```
debemos agregar
```
 post "home/contacto"
```
- **request.xml_http_request?**

Sirve para saber si estamos recibiendo una solicitud tipo Ajax, si es así devuelve true. Se puede abreviar xhr?

- **URL**

Con el objeto de obtener el protocolo, el host con el puerto utilizado y las secciones podemos acudir a _protocol_, _host_withport _y _fullpath_.
[Vista]
```
<%= "#{request.protocol}#{request.host_with_port}#{request.fullpath}"%>
```
con lo que obtenemos `http:localhost:3000/home/quienes_somos`

- `request.remote_ip` : retorna la ip desde la cual se está accediendo
- `request.domain` : dominio
- `request.subdomain` : subdominio

### Mensajes entre métodos

Para intercambiar información se usa una estructura tipo hash llamada **Flash**
```
Flash[:noticia] = "Todo Correcto"
redirect_to :contacto
```
La cadena de caracteres es almacenada por un tiempo limitada a una solicitud.

NOTA: _redirect_to_ tiene un etiqueta _:notice_ donde también podemos indicar un mensaje
```
redirect_to root_path, :notice => "Todo Correcto!!"
```
Normalmente tendremos varias etiquetas configuradas en nuestra plantilla principal, en diferente etiquietas _<div>_, por ello para que la estructura de nuestra web no tenga que mostrar estos separadores podemos condicionarl a si tenemos mensajes que mostrar o no.
```
<h2>Sección Contacto <h2>
<% if flash[:noticia] %>
 <div><%= flash[:noticia] %></div>
<% end %>

<% if flash[:error] %>
 <div><%= flash[:error] %><div>
<% end %>
```
NOTA: recordar que la condición `if` se cumple en Ruby cuando es distinta a `nil` o `false`.

Para evitar saturar todas las acciones con condicionales sobre posibles etiquetas flash, es común que en la plantilla principal se sitúen las etiquetas de información, error y advertencia.

NOTA: Siempre que podamos deberemos de evitar incluir código Ruby dentro de las vistas, por ello nos podemos apoyar en los helpers para mejorar la legibilidad de estas.

- **flash.keep** - persiste durante una solicitud más que por defecto
- **flash.now** - se muestra en la vista de la acción en la que nos encontramos.