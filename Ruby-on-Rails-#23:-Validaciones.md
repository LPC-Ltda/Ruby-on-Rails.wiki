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

Por ejemplo en el formulario tendremos dos campos:

password_field :password
password_field :password_confirmation

- :inclusion - Comprueba que el dato se encuentre dentro de un array de elemento tipo string indicado en la etiqueta :in.

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :nombre, :inclusion=&gt;{:in => %w{Bruno Saturno}}
end
</pre>

- :exclusion - debe ser distinto a los incluidos en un array

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :nombre, :exclusion=&gt;{:in => %w{Bruno Saturno}}
end
</pre>

- :format - Especifica el formato que debe cumplir (Expresion Regular)

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :email, :format=&gt;{:with => /Expresion Regular/}
end
</pre>

- :acceptance - Verifica que ha sido marcado un campo checkbox
 - :accept - Para grupos de campos checkbox indica la respuesta esperada por parte del usuario

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :aceptar, :acceptance=&gt;true
end
</pre>

### Opciones en común

para los dos tipos de validación

- :allow_nil - Indica si están permitidos los valores nulos
- :allow_blank - Indica si se permiten los valores en blanco
- :message - Mensaje en caso que no supere la validación
- :on - Indicaremos los métodos para los cuales la validación es comprobada

### Validación Condicional

existen validaciones utilizando las condiciones :if o :unless

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :profesion, :if=&gt;es_carpintero?

 def es_carpintero?
  usuario == "carpintero"
 end
end
</pre>


[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :profesion, :unless=&gt;es_carpintero?

 def es_carpintero?
  usuario == "carpintero"
 end
end
</pre>

### Validaciones Personalizadas

Es posible crear una validación personalizada

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :comprobar_fecha

 def comprobar_fecha
  if fecha &gt; Date.today
   errors.add(:fecha, "Fecha incorrecta")
  end
 end
end
</pre>

La novedad en el código anterior es el error mostrado por la validación

### Tratamiento de errores

Metodo valid?

tomemos como ejemplo el siguiente modelo

[Modelo]
<pre>
class Usuario &lt; ActionRecord::Base
 validates :nombre, :email, :edad, :presence=>true
end
</pre>

Creamos un nuevo objeto desde la consola

[Consola Rails]
<pre>
usuario = Usuario.new(:nombre=>"Leandro")
usuario.valid?
#=&gt; false

usuario = Usuario.new(:nombre=>"Leandro", :apellidos=>"Murcia", :edad=>33)
usuario.valid?
#=&gt; true
</pre>

### Errores

Cuando valid? responde negativamente, habilita otro método llamado errors perteneciente a la clase ActiveModels::Errors, donde se almacena información sobre los errores que contiene el objeto validado.

usuario.errors arroja toda una estructura de errores.

contiene una variable @message con una estructura tipo hash donde cada llave es un campo del registro y el valor es su correspondiente error.

[Consola Rails]
<pre>
usuario.errors[:edad]
#=&gt; ["Can´t be blank"]
</pre>

### Errors.add(campo, mensaje)

Es para añadir errores sobre un campo determinado con el mensaje corespondiente

<pre>
usuario.errors.add(:nombre, "Error de prueba")
</pre>

### Errors.full_messages

Muestra todos los errores junto a sus respectivos campos en un array

[Consola Rails]
<pre>
usuario.errors.full_messages
#=&gt; ["Nombre Error de Prueba", ..., ...]

usuario.errors.full_message[0]
#=&gt; ["Nombre Error de Prueba"]
</pre>

### Errors[:base]

Podemos definir una frase base para los mensajes

[Consola Rails]
<pre>
usuario.errors[:base] &lt;&lt; "Ha fallado porque..."
</pre>

### Errors.clear

Elimina los elementos de errores, lo cual no significa que se eliminan las validaciones

[Consola Rails]
<pre>
usuario.errors.clear
usuario.errors.empty?
#=&gt; true
</pre>

Callback

Un objeto de ActiveRecord pasa por diferentes fases desde su nacimiento hasta su destrucción. Existen métodos predefinidos llamados callback, estos son llamados antes y después de ciertas acciones. Por ejemplo, antes de realizar una validación sobre los objetos se ejecute una operación en un método determinado. en ese caso al callback before_validation que realice la llamada.

[Ejemplo]
<pre>
class Usuario &lt; ActiveRecord::Base
 attr_accessible :edad, :email, :nombre
 before_validation :comprobar_nombre
 #Si tiene presencia
 validates :nombre, :edad, :email, :presence=>true

 def comprobar_nombre
  if self.nombre == "Alberto"
   self.nombre = nil
  end
 end
end
</pre>

En el ejemplo, si el nombre es Alberto, se asigna el valor nil, por lo tanto no pasará la validación.

### Métodos callback

CREACIÓN DE OBJETOS
- before_validation
- after_validation
- before_save
- around_save
- before_create
- around_create
- after_create
- after_save
ACTUALIZACIÓN DEL OBJETO
- before_validation
- after_validation
- before_save
- around_save
- before_update
- around_update
- after_update
- after_save
DESTRUCCIÓN DEL OBJETO
- before_destroy
- around_destroy
- after_destroy

### Afterinitialize

class Usuario &lt; ActiveRecord::Base
 attr_accessible :edad, :email, :nombre
 
 after_initialize :mensaje

 def mensaje
  puts "Hemos creado un nuevo objeto #{self}"
 end
end

### After_find

[Modelo]
<pre>
class Usuario &lt; ActiveRecord::Base
 attr_accessible :edad, :email, :nombre

 after_find :mensaje

 def mensaje
  puts "Realizando búsqueda"
 end
end
</pre>

### Mensajes personalizados

En el directorio config/locale hay que crear un archivo es.yml donde implementaremos la traducción respetando el formato YAML (Ver libro)

Además debemos especificar que la próxima vez que arranquemos el servidor lo haga en español (Ver libro)




