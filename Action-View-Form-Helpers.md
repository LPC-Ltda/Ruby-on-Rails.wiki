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

Otros controles de formulario que vale la pena mencionar son textareas, campos de contraseña, campos ocultos, campos de búsqueda, campos de teléfono, campos de fecha, campos de color, campos de fecha y hora locales, campos de mes, campos de semana, campos de URL, campos de correo electrónico, campos de número y campos de rango:
```erb
<%= text_area_tag(:message, "Hi, nice site", size: "24x6") %>
<%= password_field_tag(:password) %>
<%= hidden_field_tag(:parent_id, "5") %>
<%= search_field(:user, :name) %>
<%= telephone_field(:user, :phone) %>
<%= date_field(:user, :born_on) %>
<%= datetime_local_field(:user, :graduation_day) %>
<%= month_field(:user, :birthday_month) %>
<%= week_field(:user, :birthday_week) %>
<%= url_field(:user, :homepage) %>
<%= email_field(:user, :address) %>
<%= color_field(:user, :favorite_color) %>
<%= time_field(:task, :started_at) %>
<%= number_field(:product, :price, in: 1.0..20.0, step: 0.5) %>
<%= range_field(:product, :discount, in: 1..100) %>
```

Salida:
```html
<textarea id="message" name="message" cols="24" rows="6">Hi, nice site</textarea>
<input id="password" name="password" type="password" />
<input id="parent_id" name="parent_id" type="hidden" value="5" />
<input id="user_name" name="user[name]" type="search" />
<input id="user_phone" name="user[phone]" type="tel" />
<input id="user_born_on" name="user[born_on]" type="date" />
<input id="user_graduation_day" name="user[graduation_day]" type="datetime-local" />
<input id="user_birthday_month" name="user[birthday_month]" type="month" />
<input id="user_birthday_week" name="user[birthday_week]" type="week" />
<input id="user_homepage" name="user[homepage]" type="url" />
<input id="user_address" name="user[address]" type="email" />
<input id="user_favorite_color" name="user[favorite_color]" type="color" value="#000000" />
<input id="task_started_at" name="task[started_at]" type="time" />
<input id="product_price" max="20.0" min="1.0" name="product[price]" step="0.5" type="number" />
<input id="product_discount" max="100" min="1" name="product[discount]" type="range" />
```

Los inputs hidden no se muestran al usuario, sino que contienen datos como cualquier entrada de texto. Los valores dentro de ellos pueden ser cambiados con JavaScript.

> Las entradas de búsqueda, teléfono, fecha, hora, color, fecha y hora, fecha y hora local, mes, semana, URL, correo electrónico, número y rango son controles de HTML5. Si necesita que su aplicación tenga una experiencia consistente en navegadores antiguos, necesitará un polyfill HTML5 (proporcionado por CSS y / o JavaScript). Definitivamente no hay escasez de soluciones para esto, aunque una herramienta popular en este momento es `Modernizr`, que proporciona una forma sencilla de agregar funcionalidad basada en la presencia de funciones HTML5 detectadas.

> Si está utilizando campos de entrada de contraseña (para cualquier propósito), es posible que desee configurar su aplicación para evitar que esos parámetros se registren. Puedes aprender sobre esto en la Guía de seguridad.

# 2 Tratar con objetos modelo

## 2.1 Model Object Helpers

Una tarea particularmente común para un formulario es editar o crear un objeto modelo. Si bien los helpers `*_tag` pueden usarse para esta tarea, son bastante detallados, ya que para cada etiqueta tendría que asegurarse de que se use el nombre de parámetro correcto y establecer el valor predeterminado de la entrada de manera apropiada. Rails proporciona helpers adaptados a esta tarea. Estos helpers carecen del sufijo `_tag`, por ejemplo, `text_field`, `text_area`.

Para estos helpers, el primer argumento es el nombre de una variable de instancia y el segundo es el nombre de un método (generalmente un atributo) para llamar en ese objeto. Rails establecerá el valor del control de entrada al valor de retorno de ese método para el objeto y establecerá un nombre de input apropiado. Si su controlador ha definido `@person` y el nombre de esa persona es Henry, entonces un formulario que contiene:
```erb
<%= text_field(:person, :name) %>
```

producirá una salida similar a
```html
<input id="person_name" name="person[name]" type="text" value="Henry"/>
```

Al enviar el formulario, el valor ingresado por el usuario se almacenará en `params[:person][:name]`. El hash `params[:person]` es adecuado para pasar a `Person.new` o, si `@person` es una instancia de `Person`, `@person.update`. Si bien el nombre de un atributo es el segundo parámetro más común para estos helpers, esto no es obligatorio. En el ejemplo anterior, siempre que los objetos `person` tengan un `name` y un método `nombre=`, Rails estará contento.

> Debe pasar el nombre de una variable de instancia, es decir `:person` o `"person"`, no una instancia real de su objeto modelo.

Rails proporciona helpers para mostrar los errores de validación asociados con un objeto modelo. Estos están cubiertos en detalle por la guía de validación de Active Records.

## 2.2 Binding de un formulario a un objeto

Si bien esto es un aumento en la comodidad, está lejos de ser perfecto. Si la persona tiene muchos atributos para editar, estaremos repitiendo el nombre del objeto editado muchas veces. Lo que queremos hacer es vincular de alguna manera un formulario a un objeto modelo, que es exactamente lo que hace `form_for`.

Supongamos que tenemos un controlador para tratar con los artículos `app/controllers/articles_controller.rb`:
```ruby
def new
  @article = Article.new
end
```

La vista correspondiente `app/views/articles/new.html.erb` usando `form_for` se ve así:
```erb
<%= form_for @article, url: {action: "create"}, html: {class: "nifty_form"} do |f| %>
  <%= f.text_field :title %>
  <%= f.text_area :body, size: "60x12" %>
  <%= f.submit "Create" %>
<% end %>
```

Hay algunas cosas a tener en cuenta aquí:

* @article es el objeto real que se está editando.
* Hay un solo hash de opciones. Las opciones de enrutamiento se pasan en el hash `:url`, las opciones HTML se pasan en el hash `:html`. También puede proporcionar una opción `:namespace` para su formulario para garantizar la singularidad de los atributos de identificación en los elementos del formulario. El atributo namespace será prefijado con un guión bajo en la identificación HTML generada.
* El método `form_for` produce un *objeto generador* de formularios (la variable `f`).
* Los métodos para crear controles de formulario se invocan en el objeto generador de formularios `f`.

El HTML resultante es:
```html
<form class="nifty_form" id="new_article" action="/articles" accept-charset="UTF-8" method="post">
  <input name="utf8" type="hidden" value="&#x2713;" />
  <input type="hidden" name="authenticity_token" value="NRkFyRWxdYNfUg7vYxLOp2SLf93lvnl+QwDWorR42Dp6yZXPhHEb6arhDOIWcqGit8jfnrPwL781/xlrzj63TA==" />
  <input type="text" name="article[title]" id="article_title" />
  <textarea name="article[body]" id="article_body" cols="60" rows="12"></textarea>
  <input type="submit" name="commit" value="Create" data-disable-with="Create" />
</form>
```

El nombre pasado a `form_for` controla la clave utilizada en `params` para acceder a los valores del formulario. Aquí el nombre es `article` y, por lo tanto, todas las entradas tienen nombres del formulario `article[nombre_atributo]`. En consecuencia, en la acción `create`, `params[:article]` será un hash con claves `:title` y `:body`. Puede leer más sobre el significado de los nombres de input en la sección `parameter_names`.

Los métodos helpers llamados en el generador de formularios son idénticos a los helpers del objeto modelo, excepto que no es necesario especificar qué objeto se está editando, ya que el generador de formularios ya lo administra.

Puede crear un binding similar sin crear realmente etiquetas `<form>` con el helper `fields_for`. Esto es útil para editar objetos de modelo adicionales con la misma forma. Por ejemplo, si tuviera un modelo de `Person` con un modelo de `ContactDetail` asociado, podría crear un formulario para crear los dos así:
```erb
<%= form_for @person, url: {action: "create"} do |person_form| %>
  <%= person_form.text_field :name %>
  <%= fields_for @person.contact_detail do |contact_detail_form| %>
    <%= contact_detail_form.text_field :phone_number %>
  <% end %>
<% end %>
```

que produce el siguiente resultado:
```html
<form class="new_person" id="new_person" action="/people" accept-charset="UTF-8" method="post">
  <input name="utf8" type="hidden" value="&#x2713;" />
  <input type="hidden" name="authenticity_token" value="bL13x72pldyDD8bgtkjKQakJCpd4A8JdXGbfksxBDHdf1uC0kCMqe2tvVdUYfidJt0fj3ihC4NxiVHv8GVYxJA==" />
  <input type="text" name="person[name]" id="person_name" />
  <input type="text" name="contact_detail[phone_number]" id="contact_detail_phone_number" />
</form>
```

El objeto generado por `fields_for` es un generador de formularios como el generado por `form_for` (de hecho, `form_for` llama a `fields_for` internamente).

## 2.3 Confiando en la identificación del registro

El modelo `Article` está directamente disponible para los usuarios de la aplicación, por lo que, siguiendo las mejores prácticas para desarrollar con Rails, debe declararlo como un `resource`:
```ruby
resources :articles
```

> Declarar un `resource` tiene un número de efectos laterales. Vea _Rails Routing From the Outside In_ para más información acerca del seteo y uso de `resources`.

Al tratar con recursos REST, las llamadas a `form_for` pueden ser significativamente más fáciles si confía en la identificación de registros. En resumen, puede pasar la instancia del modelo y hacer que Rails descubra el nombre del modelo y el resto:
```ruby
## Creating a new article
# long-style:
form_for(@article, url: articles_path)
# same thing, short-style (record identification gets used):
form_for(@article)
 
## Editing an existing article
# long-style:
form_for(@article, url: article_path(@article), html: {method: "patch"})
# short-style:
form_for(@article)
```

Observe cómo el estilo corto para la invocación `form_for` es convenientemente el mismo, independientemente de que el registro sea nuevo o existente. La identificación del registro es lo suficientemente inteligente como para saber si el registro es nuevo al solicitar `record.new_record?`. También selecciona la ruta correcta para enviar y el nombre basado en la clase del objeto.

Rails también establecerá automáticamente la `class` y el `id` del formulario de forma adecuada: un formulario que crea un `article` tendría el `id` y la `class` `new_article`. Si estuviera editando el artículo con `id 23`, la clase se establecería en `edit_article` y la `id` en `edit_article_23`. Estos atributos se omitirán por brevedad en el resto de esta guía.

Cuando utiliza STI (single-table inheritance) con sus modelos, no puede confiar en la identificación de registros en una subclase si solo su clase primaria se declara un recurso. Deberá especificar el nombre del modelo, la `:url` y el método explícitamente.

### 2.3.1 Tratando con Namespaces

Si ha creado rutas con namespaces, `form_for` tiene una taquigrafía ingeniosa para eso también. Si su aplicación tiene un namespace admin entonces
```ruby
form_for [:admin, @article]
```

creará un formulario que se envía al `ArticlesController` dentro del namespace admin (que se envía a `admin_article_path(@article)` en el caso de una actualización). Si tiene varios niveles de namespaces, la sintaxis es similar:
```ruby
form_for [:admin, :management, @article]
```

Para obtener más información sobre el sistema de enrutamiento de Rails y las convenciones asociadas, consulte la guía de enrutamiento.

## 2.4 ¿Cómo funcionan los formularios con los métodos PATCH, PUT o DELETE?

El framework Rails fomenta el diseño RESTful de sus aplicaciones, lo que significa que hará muchas solicitudes de "PATCH" y "DELETE" (además de "GET" y "POST"). Sin embargo, la mayoría de los navegadores no admiten otros métodos que no sean "GET" y "POST" cuando se trata de enviar formularios.

Rails resuelve este problema emulando otros métodos sobre POST con un input oculto llamada "_method", que se establece para reflejar el método deseado:
```ruby
form_tag(search_path, method: "patch")
```

salida:
```html
<form accept-charset="UTF-8" action="/search" method="post">
  <input name="_method" type="hidden" value="patch" />
  <input name="utf8" type="hidden" value="&#x2713;" />
  <input name="authenticity_token" type="hidden" value="f755bb0ed134b76c432144748a6d4b7a7ddf2b71" />
  ...
</form>
```

Al analizar los datos de POSTed, Rails tendrá en cuenta el parámetro _method especial y actuará como si el método HTTP fuera el especificado dentro ("PATCH" en este ejemplo).

# 3 Construyendo Select Boxes con Ease