Active Record cuenta con una serie de helpers predefinidos en el módulo ActiveRecord::Validations. Las validaciones facilitan la comprobación de los datos insertados en nuestras tablas. La comprobación se realiza en los modelos por lo que es un proceso simple y rápido de implementar.

[Sintaxis]
<pre>
validates <campo_a_validar>, [opciones]
</pre>

Ejemplo Validaciones

<pre>
class Usuario &lt; ActiveRecord:Base
 #validación campo nombre
 validates :nombre, :presence=&gt;true
end
</pre>

El campo no puede estar vacío!

### Funcionamiento Interno

para nuestro ejemplo suponemos que el usuario llenó un formulario:

1.- El usuario llena el formulario
2.- Recibimos los datos en el método llamado registro por el request POST. En el preciso momento de intentar guardar el objeto con sus respectivos parámetros (@usuario.save) el foco se centra en los modelos y por tanto intervienen las validaciones.

<pre>
class UsuariosController &lt; ApplicationController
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
</pre>

Al guardar el objeto se hacen las validaciones corrspondientes

<pre>
class Usuario &lt; ActiveRecord::Base
 before_save :encrypt

 attr_accessible :email, :nombre, :password
 
 validates :nombre, :email, :uniqueness=&gt;true

 validates :nombre, :lenght =&gt; {:in=&gt;6..20}
 validates :email. lenght =&gt; {:maximun =&gt; 40}
 validates :password, :lenght =&gt; {:in=&gt;6..20}
end
</pre>

Si se cumplen todas las validaciones el registro se inserta en nuestra base de datos, si no no se inserta. En ambos casos se vuelve al controlador y acción donde estábamos.

Hay métodos que actúan como modificadores de la tabla de la base de datos sin pasar por las validaciones.

Sin validaciones

- decrement!(:campo, valor) - Decrecimiento en el valor de la columna del tipo numérica
- decrement_counter(:campo,valor) - Idéntico al anterior
- increment!(:campo, valor) - 
- increment_counter!(:campo, valor)
- toggle!(:campo) - Actúa sobre campos tipo boolean, invierte se valor
- touch(:campo) - Guarda en el campo indicando la fecha actual de modificación, si no le indicamos campo buscará el correspondiente a update_at
- update_all(campos, condiciones, opciones) - Actualiza todos los campos con los valores asignados
- update_attribute(:campo, valor) - Actualización de un campo con el valor indicado.
- update_column(:campo, valor) - Actualiza un campo con el valor indicado
- update_counters(id, campos_contadores) - Le especificamos el registro a modificar y los contadores con los valores a asignar.

Con Validaciones

- create
- create!
- save
- save!
- update_attributes
- update_atributes!
- update

### Opcion de Validaciones






