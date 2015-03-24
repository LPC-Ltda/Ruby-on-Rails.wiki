>Gracias a Dios [sic], sólo hay alrededor de mil millones de estos porque DHH no piensa aut / aut pertenece al núcleo -George Hotelling

Si usted está construyendo una aplicación web, frecuentemente usted necesitará alguna forma de seguridad de usuario. La seguridad de usuario puede ser rota en en dos categorías: autenticación, la cual verifica la identidad del usuario y autorización, la cual verifica lo que ellos pueden hacer.

En la versión 3.1 Rails introduce `has_secure_password`, lo que agrega métodos para setear y autenticar contra una password BCrypt. Aunque esta funcionalidad ahora existe en el framework, es sólo una pequeña parte de una solución de autenticación robusta. Aun nececitamos escribir nuestro propio código de autenticación o mirar fuera del núcleo de Rails por una solución adecuada.

En este capítulo, cubriremos la librería de autenticación Devise, escribiendo su propio código de autenticación con `has_secure_password` y la librería de autorización Pundit.

##14.1 Devise

Devise (https://github.com/plataformatec/devise) es un framework de autenticación basado en Rack altamente modular que se sienta en la cima de Warden. Tiene un conjunto robusto de características y refuerza el uso de los generadores de Rails, y usted sólo necesita usar lo adecuado para su aplicación.

###14.1.1 Poniendolo en marcha

Agregue la gema `devise` al `Gemfile` de su proyecto y corra `bundle install`. Luego usted puede generar la configuración de Devise al correr lo siguiente:
```
$ rails generate devise:install
```

Esto creará el inicializador para Devise y un YAML I18n en ingles para los mensajes de Devise. Devise también le alertará en este paso sobre algunos pasos obligatorios en la configuración de Rails si es que ya no los ha hecho. Esto incluye setear su host por defecto para Active Mailer, setar su ruta raíz y asegurarse de que los mensajes flash se rendereen en el layout por defecto de la aplicación.

###14.1.2 Módulos

Agregar funcionalidad de autenticación a sus modelos usando Devise se basa en el concepto de agregar diferentes módulos a su clase sólo en lo que necesita. Los módulos disponibles para su uso son los siguientes:

**database-authenticatable** Maneja la autenticación de un usuario así como la ancriptación de passwords.

**confirmable** Agrega la habilidad de requerir confirmación de emails para las cuentas de usuarios.

**lockable** Puede lockear una cuenta después de _n_ intentos de login fallidos.

**recoverable** Provee la funcionalidad de reseteo de password.

**registerable** Altera el sign-up del usuario para ser manejado en un proceso de registro, junto con la administración de cuenta.

**rememberable** Provee la funcionalidad _recuerdame_.

**timeoutable** Permite que las sesiones expiren en un marco de tiempo configurable.

**trackable** Almacena recuentos de login, timestamps y direcciones IP.

**validatable** Agrega validaciones personalizabes para email y password.

**omniauthable** Agrega soporte Omniauth (https://github.com/intridea/omniauth).

Saber qué módulos desea incluis en su modelo es importante para setear sus modelos, migraciones y opciones de configuración más adelante.

###14.1.3 Modelos

