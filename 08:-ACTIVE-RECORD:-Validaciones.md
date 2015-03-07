>He comprado esta máquina maravillosa - un ordenador. Ahora soy más bien una autoridad en dioses, así que identifiqué la máquina - me parece ser un dios del Antiguo Testamento con un montón de reglas y sin piedad. -Joseph Campbell

El API de validaciones de Active Model, junto con su funcionalidad suplementaria en Active Record, le permite definir declarativamente estados válidos para sus objetos de modelos. Los métodos de validación enganchan dentro del ciclo de vida de un objeto de modelo Active Record y está habilitado para inspeccionar el objeto para determinar si ciertos atributos estan seteados, tienen valores en un determinado rango, o pasan cualquier otro obstáculo que usted especifique.

En este capítulo, describiremos los métodos de validación disponibles y c´mo usarlos efectivamente. También exploraremos cómo estos métodos de validación interactúan con sus atributos del modelo y cómo el sistema de mensajes de error empaquetados pueden ser usados efectivamente en la interface de usuario de la aplicación para proveer feedback descriptivo.

Finalmente, cubriremos cómo usar la funcionalidad de validación de Active Model por usted mismo, - clases No-Active Record.

##8.1 Encontrando Errores

Los problemas de validación son también conocidos como (redoble de tambores, por favor..) errores! Cada objeto de modelo de Active Record contiene una colección de errores, accesibles (sorprendentemente) como el atributo `errors`.

Cuando un objeto modelo es válido, la colección `errors` está vacía. De hecho, cuando usted llama a `valid?` sobre un objeto modelo, realiza los siguientes tres pasos para buscar errores (levemente simplificado):

1. Limpia la colección `errors`
1. Corre las validaciones
1. Retorna si la colección `errors` del modelo esta ahora vacía o no

Si la colección `errors` final está vacía, el objeto es válido. En casos donde usted tiene que escribir la lógica de validación actual por usted mismo, usted marca un objeto inválido al agregar items a la colección de errores usando su método `add`. Tan simple como eso.

Cubriremos los métodos de la clase `Errors` en más detalle después. Hace más sentido ver los métodos de validación primero.

##8.2 Las validaciones declarativas simples

Cuando sea posible, usted debe setear validaciones para sus modelos declarativamente usando una o más de los siguientes métodos de clase disponibles para todas las clases Active Record. A menos que se indique lo contrario, todas los métodos `validates` aceptan un número variable de atributos más opciones. Hay algunas opciones para estos métodos de validaciones que son comunes para todos ellos, y serán cubiertas al final de esta sección.

###8.2.1 `validates_absence_of`

Nuevo en Rails 4, el método `validate_absence_of` se asegura que atributos específicos estén en blanco. Usa el método `blank?`, definido sobre `Object`, el cual retorna `true` para valores que son `nil` o el string en blanco "". Este es el opuesto de la validación comunmente usada `validates_presence_of` cubierta luego en esta sección.
```
class Account < ActiveRecord::Base
  validates_absence_of :something_unwanted
end
```

Cuando la validación `validates_absence_of` falla, un mensaje de error es almacenado en el objeto modelo leído "_attribute must be blank_".

###8.2.2 `validates_acceptance_of`

Muchas aplicaciones web tienen pantallas en las cuales el usuario es invitado a aceptar términos de servicio o algún concepto similar, que usualmente involucra el chequeo de un box. No se requiere ninguna columna de base de datos real que coincide con el atributo declarado en la validación. Cuando usted llama este método, creará atributos virtuales automáticamente para cada atributo nombrado que usted especifique. Yo veo esta validación como un tipo de azúcar sintáctica ya que es específica para la programación de aplicaciones web.
```
class Account < ActiveRecord::Base
  validates_acceptance_of :privacy_policy, :terms_of_service
end
```

Usted puede usar estas validaciones con o sin una columna booleana en la tabla que respalda su modelo. Un atributo transiente será creado si es necesario. Elija almacenar el valor en una base de datos sólo si usted necesita dar seguimiento de si el usuario aceptó los términos para auditoria u otras razones. Eso sí, no aceptando el término evitaría creación del registro, pero es bueno saber lo que se admite.

Cuando la validación `validates_acceptance_of` falla, un mensaje de error el almacenado en el obleto modelo "_attribute must be accepted_".

La opción `:accepted` permite de manera simple cambiar el valor que se considera aceptado. El valor por defecto es "1", lo cual coincide con el valor entregado por un checkbox generado usando los métodos helpers de Rails.
```
class Cancellation < ActiveRecord::Base
  validates_acceptance_of :account_cancellation, accept: 'YES'
end
```

Si usted usa el ejemplo precedente en conjunto con el campo de texto conectado al atributo `account_cancellation`, el usuario tendrá que tipear la palabra _YES_ con el fin de que el objeto cancellación sea válido.

###8.2.3 `validates_asociated`

Usado para asegurarse que _todos_ los objetos asociados son válidos al grabar. Trabaja con cualquier tipo de asociación y es específica de Active Recors (no para Active Model). Enfatizamos el _todos_ porque el comportamiento por defecto de las asociaciones `has_many` es asegurar la validez de los nuevos registros hijos al grabar.

>Sugerencia: usted probablemente no necesita esta validación particular hoy en día ya que las asociaciones `has_many` por defecto tienen `validate: true`. Adicionalmente, note que una de las implicancias es que setear `validate: true` sin cuidado en una asociación `belongs_to` puede causar plroblemas de loops infinitos.

Un `validates_associated` sobre `belongs_to` no fallará si la asociación es `nil`. Si usted necesita asegurarse de que la asociación está llena y válida, usted debe usar `validates_associated` en conjunto con `validates_presence_of`.

>Es posible obtener un comportamiento similar usando una combinación de las opciones `:autosave` y `:validate` sobre un `has_many`.

###8.2.4 `validates_confirmation_of`

El método `validates_confirmation_of es otro caso de azucar sintáctica para aplicaciones web, ya que es común incluir ingresos duales de campos de texto para asegurarnos que el usuario ingrese correctamente datos críticos como la password o la dirección de email. Esta validación creará un atributo virtual para el valor de confirmación y compara los dos atributos para asegurarse que ellos coincidan con el propósito de que el modelo sea válido.

Aquí un ejemplo, usando nuestro modelo ficticio `Account` nuevamente:
```
class Account < ActiveRecord::Base
  validates_confirmation_of :password
end
```

La interface de usuario usada para setear los valores del modelo `Account` necesitará incluir campos de texto extra nombrados con el sufijo `_confirmation`, y cuando sea enviado, el valor de estos campos deberá coincidir para pasar la validación. Un ejemplo simplificado del código de la coincidencia en la vista es provisto.
```
= form_for account do |f|
  = f,label :login
  = f.text_field : login
  = f.label :password
  = f.password_field :password
  = f.label :password_confirmation
  = f.password_field :password_confirmation
  = f.submit
```

###8.2.5 `validate_each`

El método `validates_each` es una forma un poco más libre que sus compañeros en la familia de validaciones en el sentido que no tiene  una función de validación predefinida. A cambio, usted le entrega un arreglo de nombres de atributos para chequear y proporciona un block Ruby para ser usado en el chequeo de la validez de cada atributo. Note que los parámetros para la instancia del modelo _(record)_, el nombre del atributo es un símbolo, y el valor a chaquear es pasado como parámetro del block. La función block designa el objeto modelo como válido o no en la medida que agrega a su arreglo `errors` o no. El valor que retorna el block es ignorado.

Hay muchas sitiaciones donde este método es necesario, pero un ujemplo plausible es cuando interactuamos con servicios externos de validación. Usted puede envolver la validación externa en una fachada específica para su aplicación y entonces llamarla usando un block `validates_each`.
```
class Invoice < ActiveRecord::Base
  validates_each :supplier_id, :purchase_order do |record, attr, value|
    record.errors.add(attr) unless PurchasingSystem.validate(attr, value)
  end
end
```

###8.2.6 `validate_format_of`

Para usar `validates_format_of`, usted debe conocer como usar expresiones regulares de Ruby (http://rubular.com). Pase al método uno o más atributos para chequear y una expresión regular como la opción (requerida) `:with`. Un buen ejemplo, como se muestra en la documentación Rails, es chequear el formato de un email válido:
```
class Person < ActiveRecord::Base
  validates_format_of :email, with: /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]{2,})\z/
end
```

Por cierto, este ejemplo no es un corrector de formato de dirección de correo electrónico RFC compilant. Si usted necesita validar direcciones de email, intente el plugin en http://github.com/spectator/validates_email

>
Las expresiones regulares son increíbles pero pueden ser muy complejas, particularmente cuando validan nombres de dominios o direcciones de correo. Usted puede usar #{} dentro de una expresión regular, así divide su expresión regular en pedazos como este:
```
validates_format_of :name, with: /\A((localhost)|#{DOMAIN}|#{NUMERIC_IP})#{PORT}\z/
```

Esta expresión en más directa y fácil de comprender. Las constantes mismas no son fáciles de entender pero más simples de si ellas fueran enredadas juntas:
```
PORT = /(([:]\d+)?)/
DOMAIN = (/[a-z0-9\-]+\.?)*([a-z0-9]{2,})\.[a.z]{2,}/
NUMERIC_IP = /(?>(?:1?\d?\d|2[0-4]\d|25[0-5])\.){3}(?:1?\d?\d|2[0-4]\d|25[0-5])(?:\/(?:[12]?\d|3[012])|-(?:1\d?\d|2[0-4]\d|25[0-5])\.){3}(?:1?\d?\d|2[0-4]\d|25[0-5]))?/
```
>

>Voy a tomar tu legibilidad y levantar su prueba de aislamiento. Tu expresión regular misma es una constante así que se puede probar

###8.2.7 `validates_inclusion_of` y `validates_exclusion_of`