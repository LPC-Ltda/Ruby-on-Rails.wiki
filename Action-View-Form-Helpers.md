Los formularios en las aplicaciones web son una interfaz esencial para el input del usuario. Sin embargo, el markup de formularios puede volverse tedioso para escribir y mantener debido a la necesidad de manejar los nombres de los controles de formularios y sus numerosos atributos. Rails elimina esta complejidad al proporcionar helpers de visualización para generar el markup de formularios. Sin embargo, dado que estos helpers tienen diferentes casos de uso, los desarrolladores deben conocer las diferencias entre los métodos de ayuda antes de utilizarlos.

Después de leer esta guía, sabrás:

* Cómo crear formularios de búsqueda y tipos similares de formularios genéricos que no representan ningún modelo específico en su aplicación.
* Cómo hacer formularios modelo-centrados para crear y editar registros de bases de datos específicas.
* Cómo generar select boxes para múltiples tipos de datos.
* ¿Qué fecha y hora provee Rails?
* Qué hace diferente un formulario de carga de archivos.
* Cómo publicar formularios de recursos externos y especificar la configuración de un `authenticity_token`.
* Cómo construir formas complejas.

# 1 Tratar con Formularios Básicos

El ayudante de formulario más básico es form_tag.
```erb
<%= form_tag do %>
  Form contents
<% end %>
```

Cuando se llama sin argumentos como este, crea una etiqueta `<form>` que, cuando se envía, POST a la página actual. Por ejemplo, asumiendo que la página actual es `/home/index`, el HTML generado se verá así (algunos saltos de línea agregados para facilitar la lectura):
```html
<form accept-charset="UTF-8" action="/" method="post">
  <input name="utf8" type="hidden" value="&#x2713;" />
  <input name="authenticity_token" type="hidden" value="J7CBxfHalt49OSHp27hblqK20c9PgwJ108nDHX/8Cts=" />
  Form contents
</form>
```

Notarás que el HTML contiene un elemento `input` con `type=hidden`. Este `input` es importante, porque el formulario no se puede enviar correctamente sin el. El elemento `input hidden` con el `name=utf8` obliga a los navegadores a respetar adecuadamente la codificación de caracteres de su formulario y se genera para todos los formularios, ya sea que su acción sea "GET" o "POST".

## 1.1 Un formulario de búsqueda genérico

Una de los formularios más simples que ves en la web es un formulario de búsqueda. Este formulario contiene:

* un elemento formulario con método "GET",
* una etiqueta para el input,
* un elemento de input de texto, y
* un elemento de envío (submit).

Para crear este formulario, utilizará `form_tag`, `label_tag`, `text_field_tag` ​​y `submit_tag`, respectivamente. De la siguiente forma:
```erb
<%= form_tag("/search", method: "get") do %>
  <%= label_tag(:q, "Search for:") %>
  <%= text_field_tag(:q) %>
  <%= submit_tag("Search") %>
<% end %>
```

Esto generará el siguiente HTML:
```html
<form accept-charset="UTF-8" action="/search" method="get">
  <input name="utf8" type="hidden" value="&#x2713;" />
  <label for="q">Search for:</label>
  <input id="q" name="q" type="text" />
  <input name="commit" type="submit" value="Search" />
</form>
```

> Para cada input de formulario, se genera un atributo de ID a partir de su nombre ("q" en el ejemplo anterior). Estas ID pueden ser muy útiles para el estilo CSS o la manipulación de controles de formulario con JavaScript.

Además de `text_field_tag` ​​y `submit_tag`, hay un helper similar para cada control de formulario en HTML.

> Siempre use "GET" como método de búsqueda. Esto permite a los usuarios marcar una búsqueda específica y volver a ella. En general, Rails lo alienta a usar el verbo HTTP correcto para una acción.

## 1.2 Hash múltiples en llamadas a helpers de formulario

El helper `form_tag` acepta 2 argumentos: la ruta de la acción y un hash de opciones. Este hash especifica el método de envío del formulario y las opciones HTML, como la clase del elemento del formulario.

Al igual que con el helper `link_to`, el argumento de ruta no tiene que ser una cadena; Puede ser un hash de parámetros de URL reconocibles por el mecanismo de enrutamiento de Rails, que convertirá el hash en una URL válida. Sin embargo, dado que ambos argumentos para form_tag son hashes, puede encontrar fácilmente un problema si desea especificar ambos. Por ejemplo, digamos que escribes esto:
```erb
form_tag(controller: "people", action: "search", method: "get", class: "nifty_form")
# => '<form accept-charset="UTF-8" action="/people/search?method=get&class=nifty_form" method="post">'
```

Aquí, el método y la clase se anexan a la cadena de consulta de la URL generada porque, aunque usted quiere escribir dos hashes, en realidad solo especificó uno. Así que debes decirle a Ruby cuál es cuál al delimitar el primer hash (o ambos) con llaves. Esto generará el HTML que esperas:
```erb
form_tag({controller: "people", action: "search"}, method: "get", class: "nifty_form")
# => '<form accept-charset="UTF-8" action="/people/search" method="get" class="nifty_form">'
```

## 1.3 Helpers para generar elementos de formulario

Rails proporciona una serie de helpers para generar elementos de formulario como casillas de verificación, campos de texto y botones de radio. Estos helpers básicos, con nombres que terminan en `_tag` (como `text_field_tag` ​​y `check_box_tag`), generan un solo elemento `<input>`. El primer parámetro para estos es siempre el nombre del input. Cuando se envíe el formulario, el nombre se pasará junto con los datos del formulario y se abrirá paso a los parámetros en el controlador con el valor ingresado por el usuario para ese campo. Por ejemplo, si el formulario contiene `<% = text_field_tag ​​(:query)%>`, entonces podrá obtener el valor de este campo en el controlador con `params[:query]`.

Al nombrar imputs Rails utiliza ciertas convenciones que hacen posible enviar parámetros con valores no escalables, como matrices o hashes, que también estarán accesibles en parámetros. Puede leer más sobre ellos en el capítulo 7 de esta guía. Para obtener detalles sobre el uso preciso de estos helpers, consulte la documentación de la API.

### 1.3.1 Checkboxes

Las Checkboxes son controles de formulario que le dan al usuario un conjunto de opciones que pueden habilitar o deshabilitar:
```erb
<%= check_box_tag(:pet_dog) %>
<%= label_tag(:pet_dog, "I own a dog") %>
<%= check_box_tag(:pet_cat) %>
<%= label_tag(:pet_cat, "I own a cat") %>
```

Esto genera lo siguiente:
```html
<input id="pet_dog" name="pet_dog" type="checkbox" value="1" />
<label for="pet_dog">I own a dog</label>
<input id="pet_cat" name="pet_cat" type="checkbox" value="1" />
<label for="pet_cat">I own a cat</label>
```

El primer parámetro para `check_box_tag`, por supuesto, es el nombre del input. El segundo parámetro, naturalmente, es el valor del input. Este valor se incluirá en los datos del formulario (y estará presente en los parámetros) cuando se marque el checkbox.

### 1.3.2 Radio Buttons

Los radio buttons, aunque son similares a los checkboxes, son controles que especifican un conjunto de opciones que se excluyen mutuamente (es decir, el usuario solo puede elegir una):
```erb
<%= radio_button_tag(:age, "child") %>
<%= label_tag(:age_child, "I am younger than 21") %>
<%= radio_button_tag(:age, "adult") %>
<%= label_tag(:age_adult, "I'm over 21") %>
```

Salida:
```html
<input id="age_child" name="age" type="radio" value="child" />
<label for="age_child">I am younger than 21</label>
<input id="age_adult" name="age" type="radio" value="adult" />
<label for="age_adult">I'm over 21</label>
```

Al igual que con `check_box_tag`, el segundo parámetro para `radio_button_tag` es el valor del input. Debido a que estos dos botones de radio comparten el mismo nombre (age), el usuario solo podrá seleccionar uno de ellos, y `params[:age]` contendrán _"child"_ o _"adult"_.

> Siempre use etiquetas para checkboxes y radio buttons. Asocian el texto con una opción específica y, al expandir la región en la que se puede hacer clic, facilitan a los usuarios hacer clic en los inputs.

## 1.4 Otros helpers de interés

Otros controles de formulario que vale la pena mencionar son áreas de texto, campos de contraseña, campos ocultos, campos de búsqueda, campos de teléfono, campos de fecha, campos de color, campos de fecha y hora locales, campos de mes, campos de semana, campos de URL, campos de correo electrónico, campos de número y rango. campos: