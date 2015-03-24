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

