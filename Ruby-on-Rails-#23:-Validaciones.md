Active Record cuenta con una serie de helpers predefinidos en el módulo ActiveRecord::Validations. Las validaciones facilitan la comprobación de los datos insertados en nuestras tablas. La comprobación se realiza en los modelos por lo que es un proceso simple y rápido de implementar.

[Sintaxis]
<code>
validates <campo_a_validar>, [opciones]
</code>

Ejemplo Validaciones

<code>
class Usuario < ActiveRecord:Base
 #validación campo nombre
 validates :nombre, :presence=>true
end
</code>

El campo no puede estar vacío!

### Funcionamiento Interno

para nuestro ejemplo suponemos que el usuario llenó un formulario:

1.- El usuario llena el formulario
2.- Recibimos los datos en el método llamado registro por el request POST. En el preciso momento de intentar guardar el objeto con sus respectivos parámetros (@usuario.save) el foco se centra en los modelos y por tanto intervienen las validaciones.

<code>
class UsuariosController < ApplicationController
 def index
 end

 def registro
  @usuario = Usuario.new
  if request.post?
   @usuario = Usuario.new(params[:usuario])
  
   if @usuario.save
    flash[:noticia] = "#{usuario.nombre} se ha registrado correctamente"
    redirect_to root_path
   end
  end
 end
end
</code>

Al guardar el objeto se hacen las validaciones corrspondientes

<code>
class Usuario < ActiveRecord::Base
 before_save :encrypt

 attr_accessible :email, :nombre, :password
 
 validates :nombre, :email, :uniqueness=>true

 validates :nombre, :lenght => {:in=>6..20}
 validates :email. lenght => {:maximun => 40}
 validates :password, :lenght => {:in=>6..20}
end
</code>







