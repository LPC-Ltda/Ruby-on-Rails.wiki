### Logger

La carpeta /log contiene la información detallada sobre los sucesos de nuestra aplicación, dependiendo del entorno de trabajo creará el archivo corrspondiente (development,production,test). Los archivos tienen extensión .log

Con la clase Logger de Ruby podemos insertar información sobre los registros, teniendo asociados varios métodos, en función de la importancia del mensaje que deseemos plasmar en el archivo log.

- Logger.fatal - Error que produce la caída de nuestro programa, y que no podemos gestionar.
- Logger.error - Error susceptible de ser tratado y gestionado
- Logger.warn - Advertencia que permite seguir con nuestra aplicación con normalidad
- Logger.info - Mensajes con información sobre las operaciones
- Logger.debug - información que nos alienta a depurar nuestra aplicación

Su implementación se realiza en la parte del controlador y nos puede resultar de gran utilidad para depurar y mostrar algunos resultados de nuestra aplicación

[home_controller,rb]
def index
 @titulo = "Curso Ruby on Rails - Inicio"
 logger.info("Estamos en #{action_name}")
end

def contacto
 @logger.debug("Array #{@array.inspect}")
end

En el primer método escribe en el registro cuando visitamos su acción. En el segundo método (contacto) podemos ver una variable de instancia con el método inspect donde nos muestra los valores de los objetos.

### Filtros

Son acciones que dependiendo de la finalidad que busquemos, ejecutamos antes, durante o después de la petición real del usuario hacia nuestra aplicación. Por ejemplo, una aplicación a la que únicamente pueden acceder o visitar aquellos usuarios que estén correctamente validados. Ejecutando un código de comprobación antes de la acción pretendida por la solicitud recibida, nos permitirá descartar a aquellos usuarios que no cumplan con los requisitos previamente establecidos y redirigirlos al formulario de acceso para su validación.

before_filter :nombre_metodo [:only, :except]
after_filter :nombre_metodo [:only, :except]

el método debe estar definido dentro del controlador y la instrucción se pone inmediatamente bajo la definición de la clase.

Ejemplo:

class HomeController < ApplicationCOntroller
 before_filter :autorization

 def index
  @titulo = "Curso Ruby on Rails - Inicio"
  looger.info("Estoy en la acción #{action_name}")
 end

private
 def autorization
  logger.info("Estoy en el filtro")
 end
end

En este ejemplo se pone el el log "Estoy en el filtro" antes que "Estoy en la acción", si cambiamos por after_filter será a la inversa. El caso especial ocurre con around_filter, en ese caso se usa el método yield dentro del método del filtro indicando el lugar donde se desea que se ejecute la acción.

Si en nuestra aplicación tenemos un filtro que aplica para la mayoría de nuestros controladores podemos indicarlo desde nuestro ApplicationController

Así nuestros controladores hijos heredarán el filtro indicado. En los controladores que deseemos evitar el filtro ponemos skip_before_filter o skip_after_filter

### Cookies

Podemos utilizar las cookies para guardar algunos datos entre solicitudes del usuario.

La vida de las cookies es muy limitada por defecto y se limita a una sesión del usuario, aunque veremos como Rails permite ampliarla especificándola con algunos métodos.

Trabajan con la misma estructura que un hash e indican el nombre cookies y la llave=>valor.

[sintaxis]
def obtener_ip
 cookies[:usuario] = request.remote_ip
end

[Lectura cookie]
def mostrar_ip
 render :text=> "su ip es #{cookies[:usuario]}"
end

### Mas operaciones con cookies

- :value - Valor introducido en la cookie
cookies[:peticiones] = {:value=>"10"}

- :expires - Con un objeto de la clase Time le indicamos la vida de la cookie
cookies[:peticiones] = {:value=>"10", :expires => 45.days.from_now }

- :path - Ruta donde se guarda la cookie, si no se indica nada es la raíz de la aplicación.

- :domain - Es eldominio donde aplicar las cookies, por defecto es nulo (no aplica dominio)

- :secure - Para transmitir las cookies solamente a servidores HTTPS, por defecto el valor es falso.

- :httponly - Si una cookie es accesible a través de comando o sólo por HTTP, por defecto el valor es falso.

Para borrar una cookie:

cookies.delete :peticiones

### Navegadores

El libro entrega un código que permite probar si el navegador acepta o no cookies

Class ApplicationController < ActionController::Base
 protect_from_forgery
 before_filter :activacion_cookie, :except => "probar_cookie"

 def probar_cookie
  unless cookies[:cookie_prueba] = "Hola"
   logger.warn("Desabilitada la cookie")
   render :template => "/layout/cookie_deshabilitada"
  else
   redirect_to root_path
  end
 end

private
 def activacion_cookie
  return true unless cookies[:cookie_prueba]. blank?

  cookies[:cookie_prueba] = "Hola"
  probar_cookie
 end
end

### Enviar Archivos

La función de los controladores es:

1.- dar respuesta al usuario en forma de plantilla en diferentes formatos
2.- Mandar información directamente al navegador
3.- solicitudes Ajax
4.- Envío de archivos

SEND_DATA

Enviamos datos al cliente en forma de string, es similar al método render :text=>, con la diferencia de que podemos indicarle al navegador si lo tiene que mostrar como un archivo adjunto o por el contrario hacerlo directamente en el navegador

send_data (data, opciones)

Opciones

- :filename - Nombre del archivo que tiene que utilizar el navegador
- :type - Tipo de contenido que tendrá el envío de la solicitud, por defecto tomará la extensión del archivo
- :disposition - Mediante el valor "attachment" indicamos que se descargará un archivo adjunto, o 'inline' para visualizarlo en el mismo navegador.
- :status - Especificamos el estado, por defecto es el 200

[Controlador home]
def servicios
 @titulo = "Ruby on Rails - Inicio"
 datos = "Hola Mundo"
 send_data datos, :filename => 'archivo.txt', :disposition => 'attachment'
end

Se descargará un archivo adjunto.

SEND_FILE

Envía archivo para ver en línea o descargar como adjunto. Hay que tener cuidado con el parámetro :path que puede ser usado maliciosamente.

send_file (ruta, opciones)

Opciones

- :filename - Nombre del archivo que tiene que utilizar el navegador
- :type - Indicamos el tipo de contenido que tendrá el envío de la solicitud, por defecto toma la extensión
- :disposition - Mediante el valor 'attachment' le indicamos que se descargará como archivo adjunto o, 'inline' para visualizarlo en el mismo navegador.
- :status - Le especificamos el estado, por defecto es el 200

[Controlador home]
def servicios
 @titulo = 'Curso Ruby on Rails - Inicio'
 send_file 'ruta/archivo.pdf', :type=> 'text/pdf', :disposition=>'attachment', :fileame=> "CV.pdf"
end

### Composición de URL

Hay un heper para construir URL personalizadas






