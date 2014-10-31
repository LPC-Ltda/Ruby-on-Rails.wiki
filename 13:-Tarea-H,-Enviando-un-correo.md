En este punto, tenemos un website que responde a requerimientosy proveerá feeds permitirán la venta de títulos individuales a ser chequeados periódicamente. Hace sentido tener algó más que eso. Lo que necesitamos es la habilidad de dirigir un mensaje a alguien específico cuando un evento ocurre. Esto puede ser enviar una otificación al administrador del sistema cuando ocurre una excepción, puede ser un formulario de feedback del usuario. En este capítulo simplemente optaremos por enviar un mail de confirmación a las personas que nos ponen órdenes. Una vez completado esto, crearemos pruebas no śolo para el soporte de mail que hemos agregado sino para el escenario de usuario completo que hemos ido creando.

## 13.1 Iteración H1: Enviando mails de confirmación

Hay tres partes básicas para enviar un mail en Rails: configurar cómo el mail será enviado, determinar cuando enviar el mail, y especificar que desea usted decir.

**Configuración de Email**

La configuración de Email es una parte del ambiente de aplicación de Rails y envuelve un block _Depot::Application.configure_. Si usted desea usar la misma configuración para _development_, _testing_ y _production_, agregue la configuración a `environment.rb` en el directorio _config_ ; de otra forma, agregue diferentes configuraciones a los archivos apropiados en el directorio _config/environments_.

Dentro del block, necesitará tener una o más instrucciones. Usted debe primero decidir como desea que su mail sea enviado.
```
config.action_mailer.delivery_method = :smtp
```

Alternativas a _:smtp_ son _:sendmail_ y _:test_.

Las opciones _:smtp_ y _:sendmail_ son usadas cuando usted queire que Action Mailer intente enviar un email. Usted claramete usará uno de esos métodos en producción.

El seteo _:test_ es bueno para las pruebas de unidades (unit) y funcionales, de las cuales haremos uso en la sección _Probando un Email_. En esta opción el email no será enviado; a cambio, será agregado a un arraglo (Accesible vía el atributo ActionMailer::Base.deliveries). Este es el método de envío por defecto en el ambiente _test_, el método por defecto en el ambiente develpment es _:smtp_. Si usted desea que Rails envíe un email durante el desarrollo de su aplicación, esta opción es bueno. Si usted prefiere desabilitar el envío de emails en el modo development, edite el archivo _development.rb_ en el directorio _config/environments_, y agregue las siguientes líneas:
```
Depot::Application.configure do
  config.action_mailer.delivery_method = :test
end
```

El seteo _:sendmail_ delega el envío de emails en el programa _sendmail_ de su sistema local, el cual se asume está en _/usr/sbin_. Este mecanismo de envío no es particularmente portable, ya que _sendmail_ no siempre está instalado en ese mismo directorio en diferentes sistemas operativos. También se basa en su _sendmail_ el soporte de las opciones de comandos -i y -t.

Usted logra mas portabilidad al dejar esta opción en su valor por defecto _:smtp_. Si usted hace esto, necesitará especificar algo de configuración adicional para contarle a Action Mailer donde encontrar un servidor SMTP para manejar el email saliente. Esta puede ser la máquina que corre su aplicación web, o puede ser una caja (box) separada (quizá en su ISP si usted está corriendo Rails en un ambiente no coorporativo). Su administrador de sistema estará habilitado para darle el seteo para estos parámetros. Usted puede también estar habilitado para determinarlos desde su propia configuración de cliente de mail.

El siguiente es el seteo típico de Gmail, Adaptados a sus necesidades.
```
Depot::Application.configure do
  config.action_mailer.delivery_method = :smtp

  config.action_mailer.mailer.smtp_settings = {
    address: "smtp.gmail.com",
    port: "587",
    domain: "domain.of.sender.net",
    authentication: "plain",
    user_name: "dave",
    password: "secret",
    enable_starttls_auto: true
  }
end
```

