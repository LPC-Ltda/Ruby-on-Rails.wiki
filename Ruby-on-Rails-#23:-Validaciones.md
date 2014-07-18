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

- :presence - verifica si el campo es nulo

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :nombre, :apellidos, :presence=&gt;true
end
</pre>

- :uniqueness - Verifica la unicidad del campo ingresado

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :nombre, :apellidos, :uniqueness=&gt;true
end
</pre>

Podemos añadir la etiqueta :case_sensitive con los valores true o false para indicar si queremos diferenciar mayúsculas o minúsculas.

- :length - Indicamos el tamaño que debe cumplir el campo, para lo cual tenemos diferentes opciones que se indican dentro de un hash.
 - :minimun - mínimo de caracteres
 - :maximun - máximo de caracteres
 - :in - Rango a respetar
 - :is - Número exacto de caracteres

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :nombre, :length =&gt; {:minimun => 2, :too_short =&gt; "muy pocos %{count}"}
 validates :nombre, :length =&gt; {:maximun => 500, :too_long =&gt; "%{count} Demasiados caracteres"}
 validates :nombre, :length =&gt; {:in => 6..10, :wrong_length =&gt; "Invalido número de caracteres"}
 validates :nombre, :length =&gt; {:is => 6}
end
</pre>

Acompañamos en varias opciones con mensajes que se muestran si no se cumple la validación.

- :numericality - verifica si es numérico
 - :only_integer - verifica si es entero
 - :greater_than - verifica que sea mayor que el número entregado
 - :greater_than_or_equal_to - Mayor o igual
 - :equal_to - igual a
 - :less_than - menor a
 - :less_than_or_equal_to - menor o igual
 - :odd - número impar
 - :even - número par

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validate :edad, :numericality { :only_integer =&gt; true }
end
</pre>

- :confirmation - verifica si dos campos tienen el mismo valor

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :password, :confirmation=>true
end
</pre>

