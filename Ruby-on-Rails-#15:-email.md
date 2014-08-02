Los correos están controlados por ActionMailer.

```
rails generate mailer [Nombre clase] [Vista_1] [Vista_2]
```

### Estructura y Funcionamiento

### Configuración

El primer paso consiste en  modificar las variables de entorno situadas en el archivo `config/environment.rb`, estas definen el comportamiento de la aplicación.

> NOTA: para diferenciar las configuraciones dependiendo del entorno (test | producción | desarrollo) en el que ejecutamos el servidor, usamos los archivos ubicados en la carpeta _environment/.$RAILS_ENV.rb_

[config/environment.rb]
```
Config.action_mailer.delivery_method = :test | :smtp | :sendmail | :file 
```

**TEST**

El modo **:test** no envía correos electrónicos, sólo crea una matriz con todos los enviados a través de la variable _ActionMailer::Base.deliveries_. Es utilizada para realizar las pruebas de nuestra aplicación.

**SMTP**

Se envían correos con el protocolo _SMTP_, hay que indicar algunos parámetros adicionales(_hash_) y realizar la asignación a la variable de entorno _config.action_mailer.smtp_settings_

- **:address** - Dirección del servidor de correo, normalmente tendremos que instalar localhost.
- **:port** - Por defecto estará en el puerto 25, tendremos que cambiarla si el servidor ocupa otra.
- **:domain** - Es el dominio que emplea cuando nos validamos con el servidor de correo, normalmente se utiliza el dominio introducido en la dirección de este.
- **:user_name** y **:password** - Nombre de usuario y contraseña.
- **:authentication** - Tipo de autenticacion requerida por nuestro servidor de correo, las opciones pueden ser :login (enviará la contraseña codificada en Base64), :plain, sin cifrar o, :cram_md5 (el tipo más complejo).
- **:enable_starttls_auto** - Con el valor true, detecta si STARTTLS está activado en el servidor SMTP y lo aplica.
- **:openssl_verify_mode** - Cuando se utiliza TLS, algunos servidores de correo proporcionan certificados propios que OpenSSL rechaza por defecto, para ello esta etiqueta indique un nombre válido para que OpenSSL pueda verificar.

Ejemplo configuración correo con SMTP por Gmail
```
config.action_mailer.delivery_method = :smtp
 config.action_mailer.smtp_settings = {
  :address => "smtp.gmail.com",
  :port => 587,
  :domain => "gmail.com",
  :user_name => "usuario",
  :password => "contraseña",
  :authentication => "plain",
  :enable_starttls_auto => true
}
```
_FILE_

Es un método de prueba para añadir archivos adjuntos en los correos electrónicos, estos se almacenarán en forma local en la carpeta _tmp/mail_.

Podemos modificar el lugar donde se graba el archivo utilizando la variable _ActionMailer::Base.file_settings_

```
ActionMailer::Base.file_settings = { :location => Rails.root.join('tmp/mail') }
```
_SENDMAIL_

Con esta opción asignamos el envío de correos al programa _sendmail_ del sistema local, por defecto el ejecutable lo busca en la ubicación _/usr/sbin/sendmail_. Se utiliza sobre todo en UNIX.

```
ActionMailer::Base.sendmail_settings = { :location => 'usr/sbin/sendmail' }
```
La siguiente variable permite, si el valor asignado es falso, ignorar los mensajes de error correspondientes al anvío.

[environment.rb]
```
config.action_mailer.raise_delivery_errors = true
```
Le podemos indicar si queremos que nuestra aplicación realmente envíe correos una vez que iniciamos el proceso, asignando el valor false al método perform_deliveries

[environment.rb]
```
config.action_mailer.perfom_deliveries = true
```
NO ME QUEDA CLARO SI LOS EJEMPLOS COINCIDEN CON EL TEXTO

### Nuestro primer correo

Implementaremos el envío de correos desde el formulario de contacto creado en nuestra aplicación anterior

Configuración de correo electrónico

Como estamos operando en modo desarrollo, desde el archivo config/development.rb indicaremos la configuración correspondiente a nuestro servidor de correo.

[config/develepment.rb]
```
#Configuración de correo electrónico
 config.action_mailer.delivery_method = :smtp
 config.action_mailer.smtp_settings = {
  :address => "smtp.gmail.com",
  :port => 587,
  :domain => "gmail.com",
  :user_name => "*******",
  :password => "****",
  :authentication => "plain",
  :enable_starttls_auto => true
}
```
config.action_mailer.raise_delivery_errors = true

### Generar estructura

rails generate mailer email recepcion

INTENTE CON rails g mailer email recepcion Y NO PASÓ NADA

El equivalente al controlador está bajo app/mailers y se llama email.rb (porque le pusimos ese nombre al controlador de mails)

Bajo app/views se crea el directorio email (nombre controlador) y bajo ese directorio el archivo tect.erb.

### Enviar Correo

[email.rb]
def recepcion
 @greeting = "Hola"
 mail :to "hugo@chinga.cl", :subject => "Mi primer correo"
end

La plantilla recepcion.text.erb será lo que el destinatario verá en su bandeja de entrada. Estos archivos son texto con código ruby.

Para lanzar el proceso de ejecución del correo, acudiremos al controlador home y a la acción contacto. Simplemente accediendo por la URL localhost:3000/home/contacto, accederá a nuestro método y se encontrará con el comando Email.recepcion.deliver.

[homeController]
def contacto
 Email.recepcion.deliver
end

Este comando es como decir envíe el método "recepción" del controlador "Email". la forma de ejecutar el controlador es diferente.

### Método Mail

desde el método mail podemos especificar el correo electrónico al cual deseamos realizar un envío, "un mail", las opciones son:

- default - en la primera línea de nuestra clase email podemos indicar los valores por defecto de las siguientes etiquetas que veremos a continuación:

#Todos los correos tendrán el mismo emisor
default from: "emisor@defecto.com"

- to: Destinatario (dirección de correo electrónico)
mail to: "destinatario@prueba.cl"

- :subject - Asunto del correo
mail to: "destinatario@prueba.cl", :subject => "Feliz Cumpleaños"

- :from - correo del emisor
mail to: "destinatario@prueba.cl", :subject => "Feliz Cumpleaños", :from => "emisor@prueba.cl"

- :bcc
mail to: "destinatario@prueba.cl", :subject => "Feliz Cumpleaños", :bcc => "copia@prueba.cl"

- :cc
mail to: "destinatario@prueba.cl", :subject => "Feliz Cumpleaños", :cc => "copia@prueba.cl"

- :reply_to - configura el encabezado Reply-To: especificado en el correo electrónico
mail to: "destinatario@prueba.cl", :subject => "Feliz Cumpleaños", :reply_to => "copia@prueba.cl"

- attachments - Adjunta archivos al correo
mail to: "destinatario@prueba.cl", :subject => "Feliz Cumpleaños", attachment['Foto.jpg'] = File.read('ruta/foto.jpg')

- template_path - indica sub carpeta dentro de la carpeta views donde está la plantilla correspondiente, la podemos acompañar con :template_name indicando el nombre de la vista.
mail (to: "correo@destino.cl", :subject=>"tema", :template_path => 'bienvenida', :template_name => 'registro')

- headers - Personaliza las cabeceras del correo, indicándoselo dentro de nuestro método mail.
mail (to: "correo@destino.cl", :subject => "tema", "X-Spam" => valor)
headers["X-Spam"] = value

NO SE PARA QUE SIRVE LO ANTERIOR

### Envío y Recepción de parámetros

1.- Se crea un form en la vista contacto para 
2.- Se cambia la difinición del método contacto, si el request es post, se envían dos correos usando dos métodos de la clase Email (creada con rails)
3.- Se agrega a la clase Email, los métodos utilizados
4.- Se cambian las planillas de los correos

### Plantillas principales

Podemos tener una plantilla en la carpeta layouts llamada como nuestra clase email.html.erb. Esta será la empleada para componer todos nuestros métodos.

Si queremos que nuestra plantilla se llame diferente de la clase se lo diremos al comienzo usando el método layout

class Email < ActionMailer::Base
 layout 'plantilla'
end

### Formatos de Correos Electrónicos

Rails nos permite insertar etiquetas html para mejorar el diseño del correo. Para ello debemos guardar nuestras plantilas con la extensión nombre.html.erb, así detectará que es una plantilla tipo html con código ruby.

[enviar.html.erb]
<p>Estimado(a) <% @nombre %>,</p>
<h2>Gracias por contactarnos</h2>

Si queremos que Actionmailer pueda mandar los dos plantillas al método mail, le pasamos un bloque indicando los formatos.

mail :to => email, :subject => asunto do |format|
 format.html { render :layout => "plantilla" }
 format.text
end

### Interceptar correos

Los interceptadores de correo se encuentran situados exactamente entre el paso del envío y el de la recepción de correo. Estos nos permiten modificar el mensaje que finalmente se transmite al destinatario.

Ejemplo. Anti-spam

1.- crear un programa ruby en la carpeta config/initializers, en ella se situan los archivos que serán leídos por Rails a la hora de arrancar nuestro servidor. El programa se llamará configurar_spam.rb

[config/initializers/configurar_spam.rb]
require 'comprobar_spam'
ActionMailer::Base.register_interceptor(InterceptorEmail)








