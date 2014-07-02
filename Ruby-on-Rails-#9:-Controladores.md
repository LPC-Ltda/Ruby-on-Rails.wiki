Los controladores pueden hacer:

* Presentar un plantilla por pantalla con la posibilidad de diferentes formatos
* Mostrando la información directamente en el navegador sin pasar por las plantillas
* Gestionando solicitudes Ajax
* En forma de envíos de archivos ficheros

### Respuesta en varios formatos
tos con
para manejar distintos formatos nos debemos apoyar en el método (XML, HTML, JSON). Por defecto es HTML

respond_to do |formato|
 formato.html
 formato.xml
end

Se puso el título entre marcadores de XML y se probó!

Formatos con argumentos

 format.html { redirect_to(@user) }
 format.xml { render :xml => @user, :status => :created, :location => @user }

NO SÉ LO QUE HACEN LAS INSTRUCCIONES ANTERIORES!!

respond_with & respond_to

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

Esta forma representa una economía de código, el respond_to se reduce a un única instrucción y el respond_with se usa sólo para pasar parámetros.

se puede usar "only" y "except" para limitar el uso de los respond_to

respond_to :html, :xml, :json, :only => :index, :quienes_somos
respond_to :html, :xml, :json, :except => :contacto

### Mostrar Plantillas

Render es el método utilizado para indicarle a Rails que muestre la vista del método donde nos encontramos. Lo podemos acompañar con un hash con las diferentes opciones. En el mismo flujo de programa solamente podemos indicarlo una vez. ya que sino obtendremos un error.

def index
 render
end

Estamos haciendo la llamada a la plantilla app/views/home/index.html.erb, por defecto si no le indicamos el método, se mostrará al finalizar la ejecución del método.

def index

end

Opciones

Este método va acompañado de un hash con diferentes opciones que vemos a continuación.

- :text : le indicamos como valor al símbolo una cadena de caracteres, este se comunicará directamente con nuestro  navegador para mostrar el resultado sin pasar por la plantilla.

def index
 @titulo = "Estamos en el inicio"
 render :text => "Directamente al navegador! #{@titulo}"
end

- :action : como valor introducimos una vista a mostrar, pero OJO sin pasar por el método de su controlador. Posible error por manejo de variables en el método.

def index
 @titulo = "Estamos en el inicio"
 render :action => :quienes_somos
end

def quienes_somos
 @titulo = "Apartado quienes_somos"
end

Si ejecutamos index, mostrará la plantilla quienes_somos, pero la variable @titulo no se actualizo, aun tiene el valor definido en index.

- :template : en una cadena de caracteres introducimos la ruta del controlador y vista a mostrar.

def
 @titulo = "Estamos en el inicio"
 render :template => "otro_controlador/acción"
end

def
 @titulo = "Estamos en el inicio"
 render "otro_controlador/acción"
end

- :inline : podemos pasar código ERB (HTML + Ruby)

def
 @titulo = "Estamos en el inicio"
 render :inline => "<% 100.times do |num| %> <p><%= num %> </p> <% end %>"
end

- :json, :xml : en relación a el controlador devuelva una página en distintos formatos, se puede implementar un hash con estas etiquetas NO ENTIENDO

@personas = ["Juan", "Ivan", "Lidia"]
respond_to do |formato|
 formato.json { render :json => @personas}
 formato.xml { render : xml => @personas }
end

- :nothing => true : no devuelve nada al navegador

def
 @titulo = "Estamos en el inicio"
 render :nothing => true
end

### Redireccion

Esta opción SI ejecuta el código del controlador

redirect_to :controller => "home", :action => "index"

si se omite controller se asume que se usa el mismo controlador

def index
 @titulo = "Estamos en el inicio"
 redirect_to :action => "quienes_somos"
end

def quienes_somos
 @titulo = "Apartado quienes_somos"
end

### Redirección Externa

def index
 @titulo = "Estamos en el inicio"
 redirect_to "http://google.es"
end

### Redirección en String
def index
 redirect_to "/home/contacto"
end

### Regresar atrás

envía una solicitud al navegador para volver a la página visitada anteriormente 

def index
 redirect_to :back: 
end

si no existe generará un error.

ActionController::RedirectBackError in HomeController#index

este error en particular se almacena en request.env["HTTP_REFERER"], que es donde se almacena el dato de la etiqueta :back. Se puede evitar implementando un rescate de excepciones:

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

root_path nos lleva a la página inicial según se definió en config/routes.rb

### Parámetros

