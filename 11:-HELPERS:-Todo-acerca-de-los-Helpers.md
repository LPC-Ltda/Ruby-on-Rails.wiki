>Gracias por ayudar a los Helpers a ayudar a los sin ayuda. Su ayuda fue muy ayudadora -Mrs. Doung in the movie The Weekenders

A través del libro, ya hemos cubierto algunos métodos helper provistos por Rails para ayudarle a ensamblar la interface de usuario de su aplicación web. Este capítulo lista y explica todos los módulos helper y sus métodos, seguido de instrucciones para crear sus propios helpers.

>_Note_: Este capítulo es esencialmente material de referencia. Aunque se han hecho todos los esfuerzos para que sea directamente legible, usted notará que la cobertura de los módulos helpers de Action View han sido organizados alfabéticamente, comenzando con `ActiveModelHelper` y terminando con `UrlHelper`. Dentro de cada sección del módulo, los métodos han sido separados en grupos lógicos si es apropiado.

Este capítulo es publicado sobre la licencia Creative Commons Attribution-ShareAlike 4.0, _http://creativecommons.org/licenses/by-sa/4.0/_.

##11.1 `ActiveModelHelper`

El módulo `ActiveModelHelper` contiene métodos helper para rápidamente crear formularios a partir de los objetos que siguen las convenciones de Active Model, partiendo con los modelos Active Record. El método `form` es capaz de crear un formulario completo para todos los tipos de contenido básicos de un registro dado. Sin embargo, no sabe como como ensamblar los componentes de la interface del usuario para manipular asociaciones. La mayoría de los desarrolladores Rails ensamblan sus propios formularios desde cero usando métodos desde `FormHelper` en lugar de usar este módulo. Sin embargo este módulo contiene algunos helpers útiles para reportar la validación de errores en sus formularios que usted usará regularmente.

Note que desde Rails 3, usted debe agregar la siguiente gema a su `Gemfile` para poder usar este módulo.
```
gem 'dynamic_form'
```

###11.1.1 Reportando la validación de errores

Los métodos `error_message_on` y `error_messages_for` le ayudan a agregar información de validación de errores formateada a sus templates en un estilo consistente.

**11.1.1.1 `error_message_on(object, method, *options)`**

Retorna un tag `div` que contiene el mensaje de error adjunto al método específico sobre el objeto, si existe uno. Esto es útil para mostrar errores de validación en la línea a continuación del campo del form correspondiente. El argumento `object` del método puede ser una referencia a un objeto actual o un símbolo correspondiente al nombre de una instancia variable. El `method` puede ser un símbolo correspondiente al nombre del atributo sobre el objeto para el cual rendereamos un mensaje de error.

El contenido puede ser especializado con opciones para texto pre y post y clases CSS personalizadas.

**prepend_text: string** Fragmento para anteponer al mensaje de error generado.

**append_text: string** Fragmento para agregar al mensaje de error generado.

**css_class: class_name** Nombre de la clase CSS para el `div` generado que envuelve el mensaje de error. Por defecto es `formError`.

El uso de este método es común cuando los requerimientos de interface de usuario especifican mensajes de validación individual por campo de ingreso de un formulario, como en el siguiente ejemplo de la vida real:
```
.form_field
  .field_label
    %span.required *
    %label First Name
  .textual
    = form.text_field :first_name
    = form.error_message_on :first_name
```

Como en el ejemplo, el helper `error_message_on` en en su mayoría accesado vía la variable del block `form` de `form_for` y sus variantes. Cuando es usado vía la variable `form`, usted deja el primer argumento (que especifica el objeto) ya que está implicito.

**11.1.1.2 `error_messages_for(*params)`**

Retorna un tag `div` que contiene los mensajes de error para todos los objetos contenidos en las variables de instancias identificadas como parámetros.
```
= form_for @person do |form|
  = form.error_messages
  .text-field
    = form.label :name, "Name"
    = form.text_field :name
```

Como en el ejemplo, el helper `error_message_for` es comúnmente accesado vía la variable de bloque `form` de `form_for` y sus variantes. Cuando se usa vía la variable `form`, se llamado como `error_messages` y usted no necesita el primer argumento ya que está implícito.

Este método fue usado por el scaffolding de Rails antes de la versión 3 pero rara vez en aplicaciones de producción reales, La documentación API de Rails le aconseja usar la implementación de este método como inspiración para encontrar sus propios reperimientos:

>Esta es una presentación empaquetada de los errores con strings embuidos y una cierta estructura HTML. Si lo que usted necesita es diferenciarse de la presentación por defecto, hace sentido que acceda a la instancia de objeto de errores y la setee usted mismo. Vea la fuente de este método para que vea lo fácil que es.

Seguiremos adelante y reproduciremos la fuente del método aquí con la advertencia de que usted no debe intentar usarlo como inspiración a menos que tenga un buen conocimiento de Ruby! Por otro lado, si usted tiene tiempo para estudiar la forma en que este método fue implementado, le enseñará definitivamente mucho acerca de la forma en que Rails está implementado, lo cual es el sabor distintivo de Ruby.
```
def error_messages_for(*params)
  options = params.extract_options!.symbolize_keys

  objects = Array.wrap(options.delete(:object)||params).map do |object|
    object = instance_variable_get("@#{object}") unless object.respond_to?(:to_model)
    object = convert_to_model(object)
  
    if object.class.respond_to?(:model_name)
      options[:object_name] ||= object.class.model_name.human.downcase
    end

    object
  end

  objects.compact!
  count = objects.inject(0) { |sum, object| sum + object.errors.count }

  unless count.zero?
    html = {}
    [:id, :class].each do |key|
      if options.include?(key)
        value = options[key]
        html[key] = value unless value.blank?
      else
        html[key] = 'error_explanation'
      end
    end
    options[:object_name] ||= params.first

    I18n.with_options locale: options[:locale],
      scope: [:activerecord, :errors, :template] do |locale|
      header_message = if options.include?(:header_message)
        options[:header_message]
      else
        locale.t :header, count: count, model: options[:object_name].to_s.gsub('_', ' ')
      end
      message=options.include?(:message) ? options[:message] :locale.t(:body)

      error_messages = objects.sum do |object|
        object.errors.full_messages.map do |msg|
          content_tag(:li, msg)
        end
      end.join.html_safe
      contents = ''
      contents << content_tag(options[:header_tag]) ||
          :h2, header_message) unless header_message.blank?
      contents << content_tag(:p, message) unless message.blank?
      contents << content_tag(:ul, error_messages)

      content_tag(:div, contents.html_safe, html)
    end
  else
    ''
  end
end
```

Después en este capítulo hablaremos en extenso de la construcción de sus propios métodos helper.

###11.1.2 Creación automática de formularios

El siguiente par de métodos son usados para la creación de campos automáticos. Usted intentar usarlos también, pero sospecho que su utilidad es limitada en alguna forma en las aplicaciones reales.

**11.1.2.1 `form(name, options)`**

Retorna un formulario completo con tags de ingreso y todo para un objeto de modelo nombrado. Aquí esta el código ejemplo dado en la documentación API del formulario dinámico, que usa un objeto `Post` hipotético de una aplicación pizarra de anuncios como un ejemplo:
```
form("post")
# => <form action='/post/create' method='post'>
#      <p>
#        <label for="post_title">Title</label><br />
#        <input id="post_title" name="post[title]" size="30" value="Hello World" />
#      </p>
#      <p>
#        <label for="post_body">Body</label><br />
#        <textarea cols="40" id="post_body" name="post[body]" rows="20"></textarea>
#      </p>
#      <input name="commit" type="submit" value="Create" />
#     </form>
```

Internamente, el método llama a `record.persisted? para inferir si la acción del formulario debe ser `create` o `update`. Es posible explicitar específicamente la acción del formulario (y el valor del botón submit además) usando la opción `:action`.

Si usted necesita que el formulario tenga su `enctype` seteado a `multipart`, útil para la carga de archivos, setee `options[:multipart]` a `true`.

Usted puede pasar también una opción `:input_block`, usando el idioma `Proc.new` de Ruby para crear un nuevo bloque de código anónimo. El block que usted entrega será invocado para cada columna de contenido de su modelo, y retorna su valor retornado será insertado dentro del formulario.
```
form("Entry", action: "sign", input_block: Proc.new {|record, column|
        "#{column.human_name}: #{input(record, column.name)}<br />"})
# => <form action="/entries/sign" method="post">
#      Message:
#      <input id="entry_message" name="entry[message]" size="30" type="text" <br />
#      <input name="commit" type="submit" value="Sign" />
#    </form>
```

Ese constructor de block del ejemplo, como es mencionado en la documentación API del formulario dinámico, usa el método helper `input`, el cual también es parte de este módulo y es cubierto en la siguiente sección de este capítulo.

Finalmente, también es posible agregar contenido adicional al formulario al darle un bloque a la llamada `form`, como en el siguiente fragmento:
```
form("entry", action: "sign") do |form|
  form << content_tag("b", "Department")
  form << collection_select("department", "id", @department, "id", "name")
end
```

El block usa (yield) un acumulador de string (llamado `form` en el ejemplo), al cual le agrega cualquier contenido adicional que usted desea aparezca entre el contenido principal y el tag submit.

**11.1.2.2 `input(name, method, options)`**

