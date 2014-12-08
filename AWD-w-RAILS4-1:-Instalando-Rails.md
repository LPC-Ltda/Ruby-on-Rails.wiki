Para dejar corriendo Rails en su sistema usted necesita lo siguiente:

* Un interprete Ruby, Rails está escrito en Ruby, y usted escribirá su aplicación en Ruby también. Rails 4.0 Recomienda Ruby versión 2.0.0 pero corre sobre 1.9.3, y no corre sobre versiones 1.8.7 o Ruby versión 1.9.2.

* Ruby on Rails. Este libro fue escrito usando Rails versión 4.0.0.

* Un intérprete JavaScript. Tanto Mocrosoft Windows como Mac OS tienen intérpretes JavaScript empaquetados, y Rails usará la versión ya instalada en su sistema. Sobre otros sistema usted necesitará instalar un intérprete JavaScript separadamente.

* Algunas librerías, dependiendo del sistema operativo.

* Una base de datos. En este libro usamos SQlite 3 y MySQL 5.5.

Para una máquina de desarrollador usted necesitará además un editor.

Si usted ve a desplegar su aplicación, usted también necesitará instalar un servidor web de producción (como mínimo) junto con algo de código de soporte para hacer que Rails corra eficientemente.

## 1.1 Instalando sobre Windows

La forma más fácil de instalar Rails en Windows es usando el paaquete RailsInstaller (http://railsinstaller.org/). En el momento en que esto se escribe, la última versión de RailsInstaller es la 2.2.1, la cual incluye Ruby 1.9.3 y Rails 3.2.

La instalación base es un chasquido. Después de descargar, click Run y luego click Next. Seleccione "I accept all of the Licenses" y luego click Next. Install y Finish.

Esto abre una ventana que le pedirá su nombre y email. Esto es para setear el sistema de control de versiones _git_. Para el propósito de este libro, usted no necesita preocuparse de la clave _ssh_ generada.

Cierre esta ventana y abra un nuevo command prompt. En Windows 8, tipee _cmd_ sobre la pantalla 