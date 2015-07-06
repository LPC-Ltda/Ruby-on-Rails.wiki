_Es genial enviar emails sin una tonelada de código. Jake Scruggs_

La integración con emails en una parte crucial de los proyectos de aplicacions web más modernos.Ya sea si se trata de confirmación de ingreso, recuperación de password, o control de cuentas vía email, usted estará feliz de escuchar que Rails ofrece buen soporte tanto para el envío como para la recepción de emails, gracias al marco de trabajo Action Mailer.
 
En este capítulo, cubriremos todo lo necesario para setear su despliegue para estar habilitado para enviar y recibir mails con el marco de trabajo Action Mailer y lo que necesita para escribir modelos mailer, los cualesson la entidad en Rails que encapsula el código que tiene que ver con el manejo de emails.

##16.1 Setup

Por defecto, Rails intentará emails vía SMTP (puerto 25) del localhost. Si usted está corriendo Rails sobre un host que tiene un demonio SMTP corriendo y este acepta email SMTP localmente, usted no tiene que hacer nada más para enviar un mail. Si usted no tiene SMTP disponible sobre localhost, usted tiene que decidir cómo su sistema enviará un email.

Cuando no se usa SMTP directamente, las opciones principales son usar sendmail o darle a Rails la información ara conectarse a un servidor de mail externo. La mayoría de las organizaciones tienen servidores SMTP disponibles para este tipo de uso, aunque es bueno hace notar que, gracias al abuso, muchos proveedores de hosting han dejado de ofrecer servicio SMTP compartido.

Los despliegues de producción más serios usan servicios SMTP de terceros que se especializan en el envío automático de emails, evitando los filtros de spam de los usuarios y las listas negras.

##16.2 Modelos Mailer

Asumiendo que el sistema de mails está configurado, siga adelante y cree un modelo mailer que contenga el código que corresponde al anvío y cerecpción de una clase se email. Rails provee un generador que nos permite partir rápidamente. Nuestro mailer enviará una noticia a cualquier usuario de nuestra aplicación ejemplo que ha ingresado tarde su tiempo.

```text
rails generate mailer LateNotice
  create app/mailers/late_notice.rb
  invoke haml
  create   app/views/late_notice
  invoke rspec
  create   spec/mailers/late_notice_spec.rb
```

Una carpeta para vistas es creada en `app/views/late_notice`, y el mailer mismo es puesto en `app/mailers/late_notice.rb`:

```ruby
class LateNotice < ActionMailer::Base
  default from: "from@example.com"
end
```

Tal como con una subclase Active Record, no hay mucho aquá al comienzo.

###16.2.1 Preparando mensajes de email salientes