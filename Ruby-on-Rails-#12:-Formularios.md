Dos tipos de formularios:

- Que se relacionan con un objeto de ActiveRecord (es un registro de una tabla)
- No relacionados con una base de datos

Veremos el segundo caso:
```
ActionView::Helpers::FormTagHelper (módulo relacionado que contiene helpers)
```
```
<%= form_tag "/controlador/accion" %>
```
Esta es la forma básica del método _form_tag_, sin campos. Al ver el fuente veremos que usa _POST_ por defecto, junto a dos campos ocultos cuya misión es evitar los ataques _cross-site_. Si se desea utilizar otro método se puede especificar.
```
<%= form_tag "/controlador/accion", :method => "get" %>
```

## Form_tag con POST
```
<%= form_tag("home/contacto") do %>
 <%= label_tag "Nombre" %>
 <%= text_field_tag "Nombre" %>
 <%= submit_tag "Enviar" %>
<% end $>
```

Los _helpers_ **label_tag**, **text_field_tag** y **submit_tag** los convierte en etiquetas _HTML_.

Crearemos una clase llamda _Nombres_, que va a contener una colección de nombres propios. Tendremos dos tipos de formularios: uno para añadir nuevos elementos usando _POST_ y otro para uno de búsqueda con _GET_.

Existe una carpeta llamada _initializers_ ubicada dentro de _config_, custodia los archivos que se ejecutan al arrancar el servidor _WEBrick_. Tras cargar el framework, las gemas y los plugins llega el turno de los archivos que se ubican en esta carpeta. Generalmente la usaremos para cargar nuestras variables de entorno.

[NO SÉ DONDE SE DEJA EL ARCHIVO DE LA CLASE] PODRA SER INITIALIZER?
```
class Nombres
 def initialize
  @@array ||= ["Luis", "Inma", "Boris", "Hugo"]
 end

 def self.agregar=(nombre)
  @@array << nombre
 end

 def self.borrar(nombre)
  @@array.delete(nombre)
 end

 def self.obtener
  @@array
 end
end
```

(||= : asignación condicional, se asigna siempre y cuando sea la variable sea nula)

[home_controller.rb]
```
def contacto
 @titulo = "LPC - Contacto"
 if request.post?
  raise
  Nombres.agregar=(params[:nombre])
  redirect_to root_path
 else
  render :text => (Nombres.obtener.include?(params[:nombre]) ? "Si" : "No")
 end
end
```

### Form_tag con GET


AL CÓDIGO ANTERIOR TUVE QUE AGREGAR LA GENERACIÓN DE UN OBJETO Nombres PARA QUE SE INICIALIZARA @@array
En el código anterior agregamos el "else". QUIZA ESTO SE RESULEVA PONIENDO EL ARCHIVO EN INITIALIZE.

### CAMPOS

Los siguientes _helpers_ pertenecen a `ActionView::Helpers:FormTagHelper`. (ALGUNOS NO SON COMPATIBLES CON TODOS LOS NAVEGADORES, YA QUE LOS CONVIERTE EN _HTML5_) CONSULTAR EN: http://www.w3schools.com

### TEXT_FIELD_TAG(NOMBRE, VALUE=NIL, OPTIONS={})

Como hemos visto este helper crea un campo de texto estándar

Opciones

- **nombre** - Como primer parámetro le indicamos el nombre que tendrán las etiquetas _name_ e _id_ pertenecientes al input de HTML.

- **value** - Le incluimos un string si queremos un valor por defecto, en caso contrario recurrimos al _nil_.

- **:disable** - Para deshabilitar el campo hay que asignarle el valor true.

- **:size** - Es el número visible de caracteres dentro del campo de texto

- **:maxlength** - Número máximo de caracteres que podemos ingresar

- **:placeholder** - Especificamos una descripción corta (del largo del campo) propuesta. Una vez el campo tiene foco desaparece. (_HTML5_)

- **:class** - clase dentro de la hoja de estilo

```
<%= text_field_tag "nombre", nil, :size => 10, :class => "imput" %>
#=> <input class="input" id="nombre"  name="nombre" type="text" />
```

### LABEL_TAG(FOR, NOMBRE=NIL, OPCIONES, &BLOCK)

Crea una etiqueta label, admitiendo bloques como argumento

- **for** - Valor del campo for ???

- **nombre** - Si insertamos valor en el nombre, cambiará el texto introducido e indicado entre etiquetas

```
<%= label_tag "apellidos" %>
#=> <label for="apellidos">Apellidos</label>

<%= label_tag "apellidos", "Indique sus apellidos" %>
#=> <label for="apellidos">Indique sus apellidos</label>

<%= label_tag :titulo do %>
 <% text_field_tag :título %>
<% end %>
```

### NUMBER_FIELD_TAG(NOMBRE, VALUE=NIL,OPCIONES)

Crea un campo numérico con botones para incrementar y decrementar

- **:min** - Mínimo valor permitido

- **:max** - Máximo valor permitido

- **:in** - Rango permitido desde un mínimo a un máximo

- **:step** - Indicamos cuantos pasos tendrá que avanzar o retroceder

```
<%= number_field_tag("numero", nil, :step => 10) %>
#=> <input id="numero" name="numero" step="10" type="number" />
```

### RANGE_FIELD_TAG(NOMBRE, VALUE=NIL, OPCIONES)

Muestra una barra horizontal desplazable para indicarle un valor comprendido entre el rango.

- **:min** - Mínimo del rango

- **:max** - Máximo del rango

```
<$= range_field_tag :rango, 5, :min => 0, :max => 10 %>
#=> <input id="rango" name="numero" min="0" max="10", type="range" />
```

### SEARCH_FIELD_TAG(NOMBRE, VALUE=NIL, OPCIONES)

Destinados a búsquedas

- **:disable** - Para deshabilitar se debe tener el valor true

- **:size** - numero visible de caracteres en el campo

- **:maxlenth** - Número máximo de caracteres

- **:placeholder** - Descripción corta que desaparece con el foco del campo

- **:class** - clase dentro de la hoja de estilo

```
<%= search_field_tag :busco, nil, :placeholder = "Buscar" %>
#=> <input id="busco" name="busco" placeholder="Buscar" type="search" />
```

### TELEPHONE_FIELD_TAG(NOMBRE, VALUE=NIL, OPCIONES) (phone_field_tag)

Recibe números telefónicos

- **:disable** - Para deshabilitar tienen que tener el valor true

- **:size** - numero visible de caracteres

- **:maxlength** - número máximo de caracteres

- **:placeholder** - Descripción corta que desaparece con el foco

- **:class** - Nombre de clase dentro de la hoja de estilo

```
<% phone_field_tag :busco, nil, :placeholder => "Teléfono" %>
#=> <input id="busco" name="busco" placeholder="Buscar" type=tel />
```

### EMAIL_FIELD_TAG(NOMBRE, VALUE=NIL, OPCIONES)

Recibe campos de emails

- **:disable** - = true deshabilita el campo

- **:size** - Número visible de caracteres

- **:maxlength** - Número máximo de caracteres

- **:placeholder** - Descripción corta que desaparece con el foco

- **:class** - clase dentro de la hoja de estilos

```
<%= email_field_tag :email, nil, :placeholder =>"Email" %>
#=> <input id="email" name="email" placeholder="Email" type="email" />
```

### PASSWORD_FIELD_TAG(NOMBRE, VALUE=NIL, OPCIONES)

Para ingresar contraseñas

- **:disable** - = true deshabilita el campo

- **:size** - Número visible de caracteres

- **:maxlength** - Número máximo de caracteres

- **:placeholder** - Descripción corta que desaparece con el foco

- **:class** - clase dentro de la hoja de estilos

```
<%= password_field_tag :pass, nil %>
#=> <input id="pass" name="pass" type="password" />
```

### RADIO_BUTTON_TAG(NOMBRE, VALUE, CHECKED=FALSE, OPCIONES)

Crea un grupo de radio button haciéndolo coincidir con el nombre.

- **:value** - Valor enviado por parámetro si es seleccionado por el usuario

- **:checked** - si tiene el valor true esta seleccionado por defecto.

```
<%= label_tag :edad, "Mayor" %>
<%= radio_button_tag :edad, "mayor", :checked=>true %>
<%= label_tag :edad, "Menor" %>
<%= radio_button_tag :edad, "menor" %>

<label for="edad">Mayor</label>
<input checked="checked" id="edad_mayor" name="edad" type="radio"value="mayor" />
<label for="edad">Menor</label>
<input id="edad_menor" name="edad" type="radio" value="menor"
```

### CHECK_BOX_TAG(NOMBRE, VALUE="1", CHECKED=FALSE, OPCIONES)

Para insertar un campo de chequeo, el segundo valor será el mandado por parámetro

```
<%= label_tag :fumador %>
<%= check_box_tag :fumador, "si", true %>
```

### SELECT_TAG(NOMBRE, ETIQUETAS=NIL, OPCIONES)

Campo de lista desplegable

- **:multiple** - Si es marcada (agregada?) podemos marcar varios valores

- **:disabled** - Deshabilitamos el campo si se le pasamos true

- **:include_blank** - Crea una línea en blanco si le pasamos true

- **:prompt** - Texto descriptivo, por ejemplo "Seleccione país"

```
<% select_tag "Color", "<option>Rojo</option><option>Amarillo</option>".html_safe %>"   NO ESTA CERRADO!

<select id="color" name="color"><option>Rojo</option><option>Amarillo</option></select>
```

El método _html_safe_ nos permite que interprete el código como _html_. RUBY CONSIDERA QUE TODO ES POR DEFECTO MALICIOSO, POR ELLO HAY QUE DECIRLE CUANDO NO LO ES CON ESTE METODO.

### SUBMIT_TAG(VALUE, OPCIONES)

- **:value** - Nombre a mostrar en el botón

- **:confirm** - Muestra una ventana emergente con el mensaje introducido en la etiqueta para confirmar el envío

- **:disable** - Deshabilita el campo =true

### SUBIR ARCHIVOS

```
<%= form_tag("home/contacto", :multipart=>true) do %>
 <%= label_tag :archivo %>
 <%= file_field_tag :archivo %>
 <%= submit_tag "Enviar" %>
<% end %>
```

1.- Seleccionamos el archivo imagen de nuestro disco duro y pulsamos enviar

2.- Obtenemos el parámetro desde la accion del controlador con params[:archivo]

3.- Obtenemos el nombre del archivo mandado por el usuario, usaremos el mismo nombre en el disco duro, con el método _original_filename_ obtendremos la separación entre la extensión y el nombre.

4.- Declaramos una variable que tendrá el directorio dentro de nuestro disco duro donde guardaremos el archivo.

5.- Con la clase File abrimos en modo binario un nuevo archivo y vamos escribiendo linea a linea, mientras vamos leyendo línea a línea.

```
def contacto
 @titulo = "LPC - Contacto"
 if request-post?
  # Recuperamos la variable pasada desde le request
  imagen = params[:archivo]

  nombre_imagen = imagen.original_filename

  ver_si_es_imagen_png = /^\w+\.(\S{3})$/.match(nombre_imagen)

  if ver_si_es_imagen_png[1] == "png"
   directorio = "/users/Hugo/Desktop/prueba/" + nombre

   File.open(directorio, "wb") { |f| f.write(imagen.read)}
  else
   Flash[:mensaje] = "Error al subir la imagen"
  end
  redirect_to root_path
 end
end
``` 
Si usamos las expresiones regulares podemos comprobar facilmente si se trata de un archivo .png

