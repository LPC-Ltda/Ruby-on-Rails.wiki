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

- :template